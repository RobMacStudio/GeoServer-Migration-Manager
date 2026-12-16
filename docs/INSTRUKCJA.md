# Instrukcja użytkownika — GeoServer Migration Manager (gsmm)

Instrukcja prowadzi przez całą migrację: od przygotowania dostępu do starych serwerów, przez
inwentaryzację, decyzje i przeniesienie danych, po przełączenie DNS. Każdy krok jest opisany
w dwóch wariantach — w TUI (interfejs tekstowy, `gsmm`) i w CLI (polecenia `gsmm …`). Oba działają
na tym samym projekcie i tej samej bazie stanu, więc można je dowolnie mieszać.

Opis każdego pola formularza, kolumny tabel i liczb w etapach oraz poradniki „jak to zrobić” (klucz SSH,
sudo, PostGIS, aliasy, przełączenie DNS…) są w aplikacji: **F1** w formularzu i w etapie, menu
**Pomoc → Poradniki**, w wierszu poleceń `gsmm guide`, a w jednym pliku: [POMOC.md](POMOC.md).

Spis treści

1. [Pojęcia](#1-pojęcia)
2. [Wymagania i instalacja](#2-wymagania-i-instalacja)
3. [Przygotowanie dostępu do serwerów](#3-przygotowanie-dostępu-do-serwerów)
4. [Projekt i plik project.yaml](#4-projekt-i-plik-projectyaml)
5. [Praca w TUI](#5-praca-w-tui)
6. [Przebieg migracji krok po kroku](#6-przebieg-migracji-krok-po-kroku)
7. [Konflikty i decyzje — szczegóły](#7-konflikty-i-decyzje--szczegóły)
8. [Przerywanie, wznawianie, powtarzanie](#8-przerywanie-wznawianie-powtarzanie)
9. [Pliki tworzone przez narzędzie](#9-pliki-tworzone-przez-narzędzie)
10. [Bezpieczeństwo i sekrety](#10-bezpieczeństwo-i-sekrety)
11. [Rozwiązywanie problemów](#11-rozwiązywanie-problemów)
12. [Dokumentacja konfiguracji (wszystkie pola)](#12-dokumentacja-konfiguracji-wszystkie-pola)
13. [Dokumentacja poleceń CLI](#13-dokumentacja-poleceń-cli)
14. [Klawisze TUI](#14-klawisze-tui)

---

## 1. Pojęcia

| Pojęcie | Znaczenie |
|---|---|
| **Projekt** | Jedna migracja: katalog z `project.yaml`, bazą stanu `state.db`, raportami i logami. Narzędzie obsługuje wiele projektów. |
| **Źródło** | Stary GeoServer (np. `gs-stary` 2.5.5.1, `gs-docker` 2.26.0). Źródła są wyłącznie **czytane**. |
| **Cel** | Nowa platforma: jeden GeoServer (domyślnie 3.1), PostGIS na wektory, katalog rastrów COG. |
| **data_dir** | Katalog konfiguracji GeoServera (`global.xml`, `workspaces/`, `styles/`…). Bywa osobno, razem z danymi albo w wolumenie Dockera — narzędzie wykrywa to samo. |
| **Inwentaryzacja** | Odczyt konfiguracji źródła do wspólnego modelu: workspace, store, warstwy, style, grupy, GWC, bezpieczeństwo. |
| **Sierota** | Plik w katalogach danych, do którego nie prowadzi żaden store ani warstwa (np. stare kopie, archiwa zip). |
| **Konflikt** | Kolizja przy scalaniu kilku źródeł w jedną instancję (np. ta sama nazwa warstwy z różnymi danymi). |
| **Decyzja** | Wybór operatora dla konfliktu, z uzasadnieniem; zapisywana w bazie i w `decisions.yaml`. |
| **Plan docelowy** | Lista wszystkiego, co powstanie na celu: workspace, store, tabele PostGIS, pliki COG, style, warstwy, grupy, konfiguracja kafli. |
| **Alias** | Stary adres (np. `mapy2.example.com`), który po przełączeniu DNS ma trafiać na nową platformę. |

Zasady, którymi kieruje się narzędzie:

- **klienci nie zmieniają adresów ani nazw warstw** — stare subdomeny stają się aliasami, ścieżki
  `/geoserver/wms` i `/wms` działają dalej, nazwy `ws:warstwa` zostają (chyba że operator zdecyduje inaczej);
- **cache kafli (GWC) nigdy nie jest kopiowany** — na celu jest generowany od nowa (seed);
- **każdy krok jest wznawialny i idempotentny** — przerwanie lub błąd nie wymaga zaczynania od zera;
- **nic na źródłach nie jest zmieniane ani usuwane**.

## 2. Wymagania i instalacja

### Komputer operatora (Windows 10/11 lub Linux)

Program z instalatora ma wbudowanego Pythona i wszystkie biblioteki. Do pracy potrzebne są jeszcze:

- klient OpenSSH (`ssh` — w Windows 10/11 wbudowany; pakiet `.deb` doinstalowuje go sam);
- GDAL ≥ 3.7 ze sterownikiem PostgreSQL **albo** Docker — tylko do importu wektorów i konwersji rastrów
  u operatora (etapy 8–9); narzędzie samo użyje kontenera `ghcr.io/osgeo/gdal`, gdy lokalnego GDAL brak
  lub nie ma sterownika (częste na Windows);
- terminal min. 80×24 znaków (wygodnie 120×40): Windows Terminal, konsola Linuksa, terminal pulpitu.

**Instalacja z instalatora (zalecana).** Pliki są w publicznym repozytorium wydań: <https://github.com/RobMacStudio/GeoServer-Migration-Manager/releases>

| System | Plik | Jak |
|---|---|---|
| Windows 10 / 11 | `gsmm-X.Y.Z-windows-x64-setup.exe` | uruchom i kliknij „Dalej” — bez uprawnień administratora (w oknie wyboru można zainstalować dla wszystkich użytkowników); polecenie `gsmm` działa w każdym **nowym** terminalu, skrót „GeoServer Migration Manager” w menu Start |
| Ubuntu 22.04+ / Debian 12+ | `gsmm_X.Y.Z_amd64.deb` | `sudo apt install ./gsmm_X.Y.Z_amd64.deb` (albo dwuklik w menedżerze pakietów) |
| inny Linux x86_64 (glibc 2.35+) | `gsmm-X.Y.Z-linux-x86_64.tar.gz` | `tar -xzf gsmm-*-linux-x86_64.tar.gz && ./gsmm-*/install.sh` — bez `sudo` do `~/.local`, z `sudo` dla wszystkich (`/opt/gsmm`) |

Po instalacji sprawdź środowisko — polecenie pokazuje, czego brakuje i jak to uzupełnić na tym systemie:

```bash
gsmm doctor      # instalacja, katalog roboczy, ssh, GDAL / Docker, magazyn haseł, terminal, start interfejsu
gsmm             # aplikacja
```

To samo w aplikacji: menu **Pomoc → Diagnostyka środowiska**; instrukcja (ten plik) — **Pomoc → Instrukcja obsługi**.

- **Windows SmartScreen** („System Windows ochronił ten komputer”, nieznany wydawca): instalator nie jest
  podpisany certyfikatem — **Więcej informacji → Uruchom mimo to**. Sumy SHA-256 plików: `SHA256SUMS.txt` w wydaniu.
- **Aktualizacja**: menu **Pomoc → Aktualizacja programu** albo `gsmm update` — program sprawdza najnowsze
  wydanie, pobiera plik dla swojego sposobu instalacji, sprawdza sumę SHA-256 (`SHA256SUMS.txt` z wydania)
  i przekazuje podmianę osobnemu procesowi, bo działający program nie podmienia własnych plików:

  | Instalacja | Kto podmienia program |
  |---|---|
  | Windows `setup.exe` | nowy instalator (w tle, `/SILENT`); po instalacji uruchamia nową wersję |
  | Linux `.tar.gz` (`install.sh`) | `install.sh` z nowej wersji, w terminalu po zamknięciu interfejsu (instalacja w `/opt` — `sudo`) |
  | Linux `.deb` | `sudo apt-get install <pakiet>` w terminalu po zamknięciu interfejsu |
  | z kodu źródłowego | ręcznie (`git pull`, `pip install -e .`) |

  Projekty i stan migracji zostają bez zmian. Przy starcie interfejsu program sprawdza w tle (najwyżej raz
  na dobę, bez komunikatu przy braku sieci), czy jest nowsza wersja, i pokazuje powiadomienie. Wyłączenie:
  w oknie aktualizacji (**W**), `gsmm update --auto off` albo zmienna `GSMM_NO_UPDATE_CHECK=1` (np. sieć
  bez dostępu do internetu). Wydania są w publicznym repozytorium — token nie jest potrzebny (gdyby
  repozytorium wydań stało się prywatne: token GitHub z prawem odczytu w zmiennej `GSMM_GITHUB_TOKEN` albo
  w magazynie haseł — `gsmm secret set keyring:gsmm/github-token`). Kopia wydań
  w sieci firmowej: `GSMM_UPDATE_URL` = adres JSON w formacie GitHub API (`releases/latest`).
  Ręcznie: zainstaluj nowszą wersję tak samo jak pierwszą (bez odinstalowywania).
- **Odinstalowanie**: Windows —
  Ustawienia → Aplikacje; `.deb` — `sudo apt remove gsmm`; archiwum — `./install.sh --uninstall`.
  Projekty (katalog roboczy) zostają w obu przypadkach.
- **Instalacja na wielu stanowiskach** (Windows, bez okien): `gsmm-X.Y.Z-windows-x64-setup.exe /VERYSILENT /CURRENTUSER`
  (dla wszystkich użytkowników: `/ALLUSERS` z konsoli administratora).
- Katalog roboczy (projekty, stan, raporty): Windows `%LOCALAPPDATA%\gsmm`, Linux `~/.local/share/gsmm`;
  zmiana: `gsmm --home KATALOG` albo zmienna `GSMM_HOME`.
- **Komputer bez prawa instalowania**: instalator Windows i archiwum Linux (`install.sh` bez `sudo`)
  instalują program tylko dla bieżącego użytkownika — uprawnienia administratora nie są potrzebne.
  Projekty na dysku sieciowym lub nośniku: `gsmm --home KATALOG` albo zmienna `GSMM_HOME`.

**Instalacja z kodu źródłowego** — tylko dla osób rozwijających program (kod źródłowy nie jest publiczny); wymaga Pythona 3.13:

```bash
git clone <repozytorium> geoserver-migration-manager
cd geoserver-migration-manager
python3.13 -m venv .venv
# Windows:  .venv\Scripts\activate
# Linux:    source .venv/bin/activate
pip install -e .
gsmm --version
```

### Serwery

- **źródła**: dostęp SSH kluczem (awaryjnie hasłem — niezalecane); `sudo` (bez hasła albo z hasłem w keyring) tam, gdzie pliki
  GeoServera nie są czytelne dla zwykłego użytkownika (wolumeny Dockera zawsze); narzędzia `find`, `tar`,
  `du`, `sha256sum` (wystarczy BusyBox);
- **cel**: GeoServer z dostępem REST (konto administratora), PostGIS, katalog na rastry; do konwersji
  COG na celu — GDAL na hoście albo Docker; dostęp SSH do serwera docelowego (lub uruchomienie narzędzia
  bezpośrednio na nim: `target.server.access: local`).

## 3. Przygotowanie dostępu do serwerów

1. **Klucz SSH** (zalecane) — zaloguj się kluczem na każdy serwer (`ssh gs-stary` musi działać bez hasła).
   Narzędzie używa `ssh -o BatchMode=yes`, więc nie zapyta o hasło do konta. Działają wpisy
   z `~/.ssh/config` (Host, User, Port, ProxyJump) — w `project.yaml` wystarczy alias hosta.
   Jeśli serwer na razie wpuszcza tylko hasłem, dodaj na nim swój klucz — hasło podajesz jeden raz:

   ```powershell
   # Windows (PowerShell); klucz tworzy się tylko raz — Enter przyjmuje domyślne miejsce
   ssh-keygen -t ed25519
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh UŻYTKOWNIK@SERWER "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
   ```

   ```bash
   # Linux
   ssh-keygen -t ed25519
   ssh-copy-id UŻYTKOWNIK@SERWER
   ```

   Klucz w innym miejscu: pole „Opcje ssh” źródła (`-i ~/.ssh/klucz`) albo wpis w `~/.ssh/config`.
   Klucz chroniony hasłem (passphrase): dodaj go raz do agenta — `ssh-add` (Windows: usługa
   „OpenSSH Authentication Agent” musi być uruchomiona). Pierwsze połączenie z nowym serwerem wykonaj
   ręcznie w terminalu (`ssh UŻYTKOWNIK@SERWER`) i potwierdź klucz serwera (`yes`) — program nie
   akceptuje nieznanych serwerów sam (chyba że w „Opcje ssh” dodasz
   `-o StrictHostKeyChecking=accept-new` — zaufanie przy pierwszym połączeniu, potem kontrola jak zwykle).

   **Hasło SSH (niezalecane)** — gdy klucza nie da się dodać na serwerze: pole „Hasło SSH” w formularzu
   źródła albo celu (zapis w keyring systemu; w `project.yaml` tylko referencja `ssh_password`). Każda
   operacja loguje się wtedy osobno — wolniej, a kilka błędnych haseł może zablokować adres (fail2ban);
   test połączenia pokazuje ostrzeżenie. Wymaga klienta OpenSSH 8.4 lub nowszego — `gsmm doctor`
   pokazuje wersję (Windows 11 i aktualne dystrybucje Linuksa go mają).
2. **sudo** — sprawdź `ssh gs-stary sudo -n true`. Jeśli kończy się błędem „a password is required”:
   - albo skonfiguruj sudo bez hasła dla potrzebnych poleceń,
   - albo zapisz hasło w keyring: `gsmm secret set keyring:gsmm/sudo-gs-stary` i w źródle ustaw
     `sudo_password: keyring:gsmm/sudo-gs-stary`.
3. **Docker** — dla źródła w kontenerze podaj nazwę kontenera (`docker ps` na serwerze).
   Narzędzie odczyta `docker inspect`: wersję, `GEOSERVER_DATA_DIR`, wolumeny i mapowanie ścieżek
   kontener → host.
4. **Hasła celu** — `gsmm secret set keyring:gsmm/target-admin` (administrator GeoServera)
   i `gsmm secret set keyring:gsmm/target-pg` (PostGIS). W `project.yaml` wpisujesz tylko te referencje.

> Sekrety nigdy nie trafiają do `project.yaml`, bazy, logów ani raportów. Wpisanie hasła wprost
> w YAML jest błędem walidacji.
>
> W formularzach pola haseł są puste także wtedy, gdy hasło jest zapisane (stan pod polem: „ustawione”).
> Puste pole — bez zmian; nowa wartość — zastępuje hasło; sam znak `-` — usuwa hasło z konfiguracji
> (np. po przejściu z hasła SSH na klucz).

## 4. Projekt i plik project.yaml

```bash
gsmm new "Migracja GIS produkcja 2026"      # identyfikator: migracja-gis-produkcja-2026
gsmm new "Test" --slug test --description "próba na kopii"
gsmm list                                   # projekty i liczba źródeł (następny krok: lista w TUI)
```

W TUI: `gsmm` → lista projektów → **F7** (nowy projekt) → nazwa i identyfikator → kreator otwiera się
na etapie 1 (Źródła).

**Konfiguracja w TUI — formularze** (nie trzeba edytować YAML):

| Co | Gdzie |
|---|---|
| źródła (stare GeoServery) | etap 1: „Dodaj źródło”, F4 — edycja zaznaczonego, „Usuń”; w formularzu „Testuj połączenie” (F5) sprawdza dane przed zapisem |
| cel migracji (GeoServer, PostGIS, serwer i magazyn, konwersja, domena i aliasy, sieroty, bezpieczeństwo) | etap 6: F4; zakładki formularza odpowiadają sekcjom |
| nazwa i opis projektu | menu Projekt → Ustawienia projektu |

Hasła (sudo, administrator GeoServera, PostGIS) wpisuje się w polach formularza. Trafiają do systemowego
keyring, a do `project.yaml` zapisuje się tylko referencja (np. `keyring:gsmm/migracja-geoserver-admin`).
Formularz waliduje dane tymi samymi regułami co wczytanie pliku i pokazuje błędy przy zapisie (F2).

Zapis z formularza nadpisuje `project.yaml` w zwięzłej postaci (bez pól z wartościami domyślnymi
i bez komentarzy szablonu); poprzednia wersja zostaje w `project.yaml.bak`. Plik można nadal edytować
ręcznie: menu Projekt → „Edytuj project.yaml w edytorze zewnętrznym”, potem „Przeładuj konfigurację”
(przy błędzie zostaje poprzednia, poprawna konfiguracja). W CLI — dowolnym edytorem.

Minimalna konfiguracja w YAML źródeł (pełny przykład czterech serwerów: [przyklad-project.yaml](przyklad-project.yaml)):

```yaml
schema_version: 1
name: Migracja GIS produkcja 2026
sources:
  - id: gs-docker
    host: gs-docker
    privilege: sudo
    docker: { container: geoserver }
    data_roots: [/data1/data]
  - id: gs-stary
    host: gs-stary
    privilege: sudo
    geoserver_version: "2.5.5.1"
    data_roots: [/data]
    exclude: [cache, cache_old, big, lost+found, .Trash-*]
```

Sprawdzenie konfiguracji i gotowości etapów:

```bash
gsmm check migracja-gis-produkcja-2026            # walidacja + tabela gotowości wszystkich etapów
gsmm check migracja-gis-produkcja-2026 --stage plan   # kod wyjścia 2, gdy etapu nie da się zacząć
```

Konfigurację można uzupełniać stopniowo: do skanu wystarczą źródła, do planu — PostGIS i katalog
rastrów, do publikacji — adres i hasło GeoServera, do przełączenia — domena i aliasy.
Brakujące pola pokazuje `gsmm check`, w TUI etap 6 (Cel migracji) i stan projektu (F2).

## 5. Praca w TUI

```bash
gsmm                         # lista projektów
gsmm open <projekt>          # od razu kreator projektu
```

Interfejs działa jak Midnight Commander czy nano: pełnoekranowa aplikacja z **menu na górze** (F9 lub
Alt + podkreślona litera) i **paskiem klawiszy F1–F10 na dole**. Wszystkie opcje są w menu, najczęstsze
mają klawisze funkcyjne. Działa też mysz: kliknięcie tytułu menu, przycisku, pola paska F-klawiszy, etapu na pasku etapów
(przejście do etapu) lub nagłówka kolumny tabeli (sortowanie).

**Lista projektów** — tabela projektów z bieżącym etapem kreatora i postępem (np. „5. Konflikty i decyzje
(3/14)”), panel szczegółów (przy błędnej konfiguracji: treść błędu; gdy projekt ma ktoś otwarty — kto i od
kiedy). Kursor startuje na ostatnio otwartym projekcie, więc Enter wraca do pracy. F5 / Enter otwiera projekt,
F7 (Ctrl+N, Ins) tworzy nowy, **F6 kopiuje konfigurację** do nowego projektu (źródła, cel, ustawienia — bez
wyników; do kolejnej podobnej migracji albo próby na kopii), **F8 / Del przenosi do kosza**
(`<home>/trash/`, odzyskanie: przeniesienie katalogu z powrotem), F3 pokazuje `project.yaml`, F10 kończy.

**Kreator projektu** prowadzi przez 14 etapów migracji:

```
┌ Projekt  Źródła  Analiza  Migracja  Weryfikacja  Narzędzia  Pomoc ──────────────┐
│ Etap 5/14 ▸ Konflikty i decyzje  do zrobienia — blokujące: 1        ━━━━━━━──── │
│ ✔1 Źródła ✔2 Skan plików ✔3 Inwentaryzacja ○4 Analiza użycia ●5 Konflikty …    │
│ ─────────────────────────────────────────────────────────────────────────────── │
│  opis etapu · stan · tabela wyników · szczegóły zaznaczonej pozycji             │
│  [ Zdecyduj (F6) ] [ Przyjmij ] [ Przyjmij typ ] [ Odłóż ] [ Cofnij ] …         │
│ ◂ Wstecz (PgUp)        ◂ Analiza użycia · Cel migracji ▸        Dalej (PgDn) ▸  │
│1Pomoc 2Stan 3Podgląd 4Edytuj 5Uruchom 6Decyzja 7Filtr 8 9Menu 10Wyjdź          │
└─────────────────────────────────────────────────────────────────────────────────┘
```

| Etap | Zawartość | F5 (główna akcja) |
|---|---|---|
| 1 Źródła | stare GeoServery, wynik testu (kroki, wersja, data_dir, układ, mapowanie ścieżek) | test wszystkich źródeł |
| 2 Skan plików | pliki per źródło, rozszerzenia, ostrzeżenia | skan |
| 3 Inwentaryzacja | obiekty GeoServera, sieroty, bezpieczeństwo, ustalenia | inwentaryzacja |
| 4 Analiza użycia (opcjonalny) | logi dostępowe, rozmiar starego cache GWC | analiza logów |
| 5 Konflikty i decyzje | konflikty, szczegóły z diffem, decyzje | (F6 — decyzja) |
| 6 Cel migracji | podsumowanie celu, hasła, braki konfiguracji | (F4 — formularz) |
| 7 Plan docelowy | pozycje planu (rodzaj: F7), stan wykonania i publikacji | budowa planu |
| 8 Wektory → PostGIS | warstwy wektorowe, wynik importu | import |
| 9 Rastry → COG | warstwy rastrowe, wynik konwersji | konwersja (okno z szacunkiem) |
| 10 Archiwum sierot (opcjonalny) | sieroty per źródło, stan listy i archiwum | zatwierdzenie i kopia |
| 11 Publikacja | publikacja per rodzaj obiektu | publikacja (okno z podsumowaniem) |
| 12 Weryfikacja | wyniki stary ↔ nowy | weryfikacja |
| 13 Seed cache GWC (opcjonalny) | plan seedu wg użycia | uruchomienie seedu |
| 14 Przełączenie | checklista, wynik testu aliasów | test aliasów przez proxy |

Zasady interfejsu:

- kreator otwiera się na **pierwszym niewykonanym etapie**; pasek etapów pokazuje stan każdego
  (✔ wykonany, ● do zrobienia, ○ opcjonalny), a **PgUp / PgDn** (lub przyciski Wstecz / Dalej i menu
  Migracja) przechodzą między etapami — kolejność jest podpowiedzią, nie przymusem;
- **F1** — pomoc do etapu (opis, wszystkie etapy ze stanem, klawisze); **F2** — stan projektu: gotowość
  konfiguracji i historia zdarzeń (Esc wraca);
- **Ctrl+P** — paleta poleceń: wystarczy wpisać fragment nazwy operacji (np. „seed”), bez szukania jej w menu;
  **Ctrl+F** lub **/** — szukaj w tabeli etapu; cyfry **1–9, 0** i **Ctrl+G** — skok do etapu;
- linia nad paskiem F-klawiszy pokazuje skróty bieżącego etapu (np. w konfliktach: Enter decyzja,
  a przyjmij, o odłóż, u cofnij; w źródłach: Enter edytuj, Ins dodaj, Del usuń) — pełna lista w rozdziale 14;
- **F3** — podgląd we wbudowanej przeglądarce: zależnie od etapu `project.yaml`, zestawienie skanu, raport,
  diff konfiguracji, `plan.csv`, polecenia `ogr2ogr`, szacunek konwersji, lista sierot, zapytania publikacji
  (dry-run), stan zadań seed, konfiguracja nginx; raporty HTML otwierają się w przeglądarce www (na serwerze
  bez środowiska graficznego, np. przez SSH, program podaje tylko ścieżkę pliku do skopiowania);
- operacje długie działają w tle; **nagłówek** pokazuje trwającą operację z każdego etapu, **F8** ją przerywa
  (najpóźniej przed kolejnym źródłem / plikiem); w trakcie operacji pozostałe operacje w tle są wyłączone
  w menu, przeglądanie wyników działa normalnie;
- operacje kosztowne (konwersja rastrów, archiwum, publikacja, seed, proxyBaseUrl, usunięcie źródła) najpierw
  pokazują **okno z podsumowaniem** — nic się nie dzieje bez potwierdzenia;
- **żaden błąd nie zamyka programu bez słowa** — pojawia się okno z wyjaśnieniem, co się stało, co z tym
  zrobić i wyborem dalszego kroku (litera w nawiasie albo strzałki + Enter; Esc = Kontynuuj):
  - pełny dysk — wolne miejsce, rozmiar plików roboczych projektu, porady (zwolnij miejsce, przenieś staging,
    zawęź zakres migracji); **Ponów (P)** · **Diagnostyka (D)** · **Kontynuuj (K)**;
  - plik zablokowany przez inny program (Excel, podgląd, OneDrive, antywirus), brak prawa zapisu, baza stanu
    zajęta przez równoległe polecenie `gsmm` — podobnie, z poradą właściwą dla przyczyny;
  - błąd programu — **Ponów** · **Szczegóły (S)** (ślad stosu) · **Kontynuuj** · **Zakończ program (Z)**;
    ślad trafia do `logs/gsmm.log` projektu albo `<katalog roboczy>/logs/bledy.log` — dołącz go do zgłoszenia;
  - „Ponów” wykonuje tę samą akcję jeszcze raz (operacja w tle — od miejsca, w którym przerwała;
    wykonane kroki są zapisane); wszystkie okna błędów zostają też w Ctrl+L;
- nagłówek pokazuje czas trwającej operacji; operacja dłuższa niż 30 s kończy się sygnałem dźwiękowym
  terminala (praca w innym oknie); wyjście w trakcie operacji (F10, Ctrl+Q) pyta o potwierdzenie;
- **Ctrl+L** — wszystkie komunikaty tej sesji (powiadomienia znikają po kilku sekundach);
- tabele: **Ctrl+O** lub klik w nagłówek — sortowanie, **Ctrl+Ins** — kopia wiersza, menu Narzędzia →
  „Eksportuj tabelę do CSV” — plik `reports/tabela-<nazwa>-<czas>.csv` (`;`, Excel) w bieżącej kolejności;
- **notatki projektu** (menu Projekt → Notatki projektu): kontakty, ustalenia, przekazanie zmiany; plik
  `notes.md`, pierwszy wiersz widać na liście projektów i w stanie projektu (F2);
- **przywrócenie konfiguracji** (menu Projekt → Przywróć poprzednią wersję): zapis formularza zostawia
  `project.yaml.bak`; przywrócenie pokazuje różnice i zamienia pliki miejscami (ponowne użycie cofa przywrócenie);
- formularz z niezapisanymi zmianami pyta przed zamknięciem (Esc), fokus startuje na pierwszym polu.

**Różne warunki pracy**

| Sytuacja | Zachowanie |
|---|---|
| mały terminal (np. 80×24 przez SSH) | pasek etapów skraca się do numerów ze stanem i nazwy bieżącego etapu, okna dopasowują szerokość; poniżej 80×24 — ostrzeżenie |
| szeroki terminal | pasek etapów z pełnymi nazwami |
| jasne tło terminala, słaba czytelność | Ctrl+P → „Motyw kolorów” (np. jasny); kolory stanów (ostrzeżenia, błędy, OK) dopasowują się do motywu; wybór zapamiętany w `<home>/settings.json` |
| kilku operatorów, wspólny katalog roboczy | przy otwarciu projektu, który ma otwarty ktoś inny, pojawia się ostrzeżenie (kto, od kiedy), a lista projektów pokazuje „Otwarty teraz”; praca nie jest blokowana, kosz jest zablokowany do zamknięcia |
| zerwane połączenie SSH | znacznik otwarcia wygasa po 2 minutach; operacje są wznawialne — po ponownym uruchomieniu kontynuujesz od niezrobionych pozycji |
| tylko klawiatura / tylko mysz | wszystkie operacje mają klawisz lub pozycję menu i przycisk; menu, przyciski, pasek F-klawiszy i tabele reagują na kliknięcie |
| setki konfliktów / tysiące pozycji planu | Ctrl+F — szukaj, Ctrl+O — sortuj (np. po stanie lub rozmiarze), F7 — filtr / rodzaj, eksport do CSV do uzgodnień z zespołem; duże tabele etapów są budowane przy wejściu do etapu, więc odświeżenie po operacji nie zatrzymuje ekranu |
| zmiana obsady w trakcie migracji | notatki projektu (kontakty, ustalenia, co dalej) + historia zdarzeń w stanie projektu (F2) |
| pomyłka przy zapisie formularza | menu Projekt → Przywróć poprzednią wersję konfiguracji (z podglądem różnic) |
| kolejna migracja o podobnym układzie | F6 na liście projektów (lub `gsmm copy`) — kopia konfiguracji bez stanu |
| skrypty, praca bez TUI | pełne CLI (rozdział 13) z kodami wyjścia |

## 6. Przebieg migracji krok po kroku

Kolejność kroków (w TUI — etapy kreatora; numer etapu podany przy każdym kroku):

```
test źródeł → skan → inwentaryzacja → [cache GWC] → [logi] → konflikty → plan
→ import wektorów → rastry COG → [archiwum sierot] → publikacja → weryfikacja → seed → przełączenie
```

### Krok 1. Test źródeł

| TUI | CLI |
|---|---|
| etap 1, F5 | `gsmm source test <p> [-s źródło]` |

Dla każdego źródła: połączenie SSH, uprawnienia (sudo / docker exec), narzędzia (`find -printf`
albo wolniejszy wariant przez `stat` na BusyBox), Docker (`docker inspect`), mapowanie ścieżek,
katalogi danych, **wykrycie data_dir** (z konfiguracji, z procesu Java `GEOSERVER_DATA_DIR`, z wolumenu
Dockera, przez wyszukanie `global.xml`), **wersja GeoServera** (obraz Dockera albo `gs-main-*.jar`)
i **układ** (osobno / razem z danymi / wolumen Dockera).

Sprawdź: wszystkie kroki „ok”. Ostrzeżenie „kilka data_dir” oznacza, że znaleziono więcej katalogów
konfiguracji — wskaż właściwy w `config_dir`. Wersja wykryta różna od zadeklarowanej → ostrzeżenie.

### Krok 2. Skan plików

| TUI | CLI |
|---|---|
| etap 2, F5 | `gsmm scan <p> [-s źródło]` |

Jeden przebieg `find` po `data_roots` i data_dir (strumieniowo, miliony plików są w porządku).
Pomijane: katalogi z `exclude` i kafle GWC w data_dir. Wynik: liczba i rozmiar plików per rozszerzenie
i klasa (wektor, raster, sidecar, archiwum, dokument…), raporty `reports/scan-<źródło>-<nr>.json|csv`
(CSV z BOM — Excel poprawnie pokazuje polskie znaki) i `reports/scan-overview.csv`.

Sprawdź ostrzeżenia: **niedostępne ścieżki** (brak uprawnień — zwykle potrzebne sudo),
**nazwy spoza UTF-8** (stare serwery z latin2 — zapisane w surowej postaci), **niekompletne Shapefile**
(brak `.shx`/`.dbf`).

### Krok 3. Inwentaryzacja

| TUI | CLI |
|---|---|
| etap 3, F5 | `gsmm inventory <p> [-s źródło] [--details]` |

Pobiera konfigurację (archiwum tar przez SSH — bez danych, kafli i keystore), parsuje formaty
GeoServera 2.5 – 2.26 i zapisuje graf zależności: warstwa → zasób → store → plik. Wylicza:
**sieroty** (wymaga skanu), **brakujące pliki** (konfiguracja wskazuje plik, którego nie ma),
**odwołania poza skanem** (dodaj katalog do `data_roots`), **audyt bezpieczeństwa** (użytkownicy, schematy
haseł, reguły, authkey, zewnętrzni dostawcy — bez przechowywania haseł i hashy) oraz ustalenia
(blokujące / ostrzeżenia / informacje). Po inwentaryzacji wykrywane są konflikty między źródłami.

Raport HTML: `reports/inventory.html` (TUI: etap 3, F3; CLI: `gsmm report <p>`).

**Szacunek miejsca — ile zajmą dane na celu w różnych wariantach.** Po skanie i inwentaryzacji, jeszcze bez
konfiguracji celu: TUI — etap 3, **s** (albo menu Analiza → Szacunek miejsca); CLI — `gsmm estimate <p>`.
Nic nie jest zmieniane na źródłach ani na celu.

| Część raportu | Skąd liczby |
|---|---|
| **Zestawienia** — miejsce na serwerze docelowym: wg ustawień projektu, wszystko 1:1, najmniej miejsca, bez rastrów (z bieżącym zakresem migracji) | suma wariantów poniżej |
| dane na źródłach: wszystkie pliki, używane przez warstwy, sieroty, cache GWC | dokładnie, ze skanu i inwentaryzacji |
| wektory: kopia 1:1 plików `.shp` · import do PostGIS (tabele + indeksy) | 1:1 dokładnie; PostGIS — z próbki |
| rastry i ortofotomapy: kopia 1:1 · COG DEFLATE / ZSTD / LZW (bezstratnie) · COG JPEG / WEBP (stratnie, 8-bit — ortofotomapy) | 1:1 dokładnie; COG — z próbki |
| cache GWC: kopia kafli · odbudowa seedem | ze skanu / pomiaru cache |
| miejsce robocze (staging) i transfer przez komputer operatora | z ustawień konwersji i importu |

Bez próbki raport pokazuje **przedziały typowe** (szerokie). **Pomiar na próbkach** (TUI: **s** w oknie szacunku;
CLI: `gsmm estimate <p> --sample`) daje współczynniki dla Twoich danych:

- **rastry** — do 6 plików (każdy ≤ 1 GB, `--max-download`) z największych warstw trafia do katalogu roboczego;
  środkowy wycinek 2048×2048 px jest konwertowany do COG w każdej kompresji (wraz z piramidami). Kompresja
  stratna, która nie pasuje do rastra (np. DEM 16-bit), jest w tej części liczona jak DEFLATE;
- **wektory** — do 5 warstw Shapefile jest importowanych tym samym poleceniem `ogr2ogr` co przy migracji do
  **schematu tymczasowego PostGIS celu** (gdy skonfigurowany; usuwany po pomiarze) albo do **jednorazowego
  kontenera PostGIS w Dockerze** (`--postgis docker`; usuwany po pomiarze); mierzony jest rozmiar tabeli z indeksami;
- wymaga GDAL (lokalnie albo w Dockerze, jak import); trwa od kilku do kilkunastu minut; TUI: F8 przerywa,
  pliki robocze są usuwane także po przerwaniu.

Wynik: `reports/szacunek.html` i `szacunek.json`; kolejne otwarcie szacunku używa ostatniej próbki (data w
pierwszym wierszu). Kompresję wybiera się w ustawieniach celu (`raster_profile.compress` dla rastrów,
`raster_profile.ortho_compress` — osobno dla ortofotomap, zob. krok 9), zakres danych — Projekt → Zakres migracji.

### Krok 4 (opcjonalny). Rozmiary starego cache GWC

| TUI | CLI |
|---|---|
| etap 4, „Zmierz cache GWC” | `gsmm cache <p> [-s źródło]` |

`du` po blobstore'ach źródła (i katalogach z `gwc_dirs`), rozbicie per warstwa / siatka / zoom. Cache nie
jest kopiowany — wynik służy do ustalenia kolejności seedu. Na dużym cache trwa długo (można przerwać F8).

### Krok 5 (opcjonalny, zalecany). Analiza logów dostępowych

TUI: etap 4, F5 · CLI: `gsmm usage <p> [-s źródło] [--max-lines N]`

Logi nginx/Apache/Tomcat (wykrywane, także `.gz`; albo `usage_logs` w źródle). Odpowiada na pytania,
których nie da się rozstrzygnąć z konfiguracji:

- **jakimi ścieżkami** klienci wołają serwer (`/wms`, `/geoserver/wms`, usługi wirtualne
  `/geoserver/<ws>/wms`) — to wyznacza warianty ścieżek aliasów i konfigurację nginx;
- czy w adresach są **`username=` / `authkey=`** (`password=` → ustalenie blokujące) — wartości haseł
  i kluczy nie są zapisywane;
- **najczęściej używane warstwy** (priorytet seedu), warstwy nieużywane, zapytania o nieistniejące warstwy;
- **klienci** (QGIS, ArcGIS, przeglądarki) i aplikacje (Referer) — kogo uprzedzić o zmianach.

### Krok 6. Konflikty i decyzje

| TUI | CLI |
|---|---|
| etap 5, F6 lub Enter na konflikcie | `gsmm conflicts <p> [--all] [--show KLUCZ]` |
| „Przyjmij”, „Przyjmij typ” | `gsmm decide <p> --accept-proposals [--type T]` |
| „Odłóż”, „Cofnij” | `gsmm decide <p> KLUCZ defer` / `gsmm decide <p> KLUCZ --undo` |
| F7 filtr, „Wykryj” | `gsmm conflicts <p> --no-detect` |

Okno decyzji pokazuje opcje (strzałki + `Enter`) i pole uzasadnienia (`Enter` zapisuje). Szczegóły
konfliktu zawierają odcisk danych każdego źródła (store, nazwa natywna, SRS, liczba i rozmiar plików)
i **diff konfiguracji** (XML/SLD) między źródłami.

Decyzje zapisywane są w bazie i w `decisions.yaml` w katalogu projektu (do przeglądu przez zespół lub
w repozytorium). Edytowany plik wczytasz z powrotem: `gsmm conflicts <p> --import decisions.yaml`.
Typy konfliktów i opcje — [rozdział 7](#7-konflikty-i-decyzje--szczegóły).

### Krok 7. Plan docelowy

| TUI | CLI |
|---|---|
| etap 7, F5 (lub „Zbuduj z pominięciem”) | `gsmm plan <p> [--allow-open] [--show layer]` |

Wymaga: rozstrzygniętych konfliktów blokujących (albo `P` / `--allow-open` — warstwy bez decyzji
zostaną oznaczone „zablokowane” i pominięte), `target.postgis.host/db` i `target.storage.rasters`.

Plan zawiera: workspace + namespace, store PostGIS per workspace, tabele (nazwy bezpieczne dla PostgreSQL,
kolizje z sufiksem `_2`), ścieżki COG, style (zmiany nazw po decyzjach), warstwy (te same nazwy dla
klientów), grupy, niestandardowe siatki kafli i konfigurację kafli. Każda pozycja ma uwagi, np. „kodowanie
ISO-8859-1 — sprawdź polskie znaki”, „brak .prj — przypisany SRS z GeoServera”, „nietypowy store rastrowy”.

Plan zapisywany jest w bazie i w `reports/plan.csv`. Przebudowa planu (np. po nowej decyzji) zachowuje
już wykonany import wektorów, jeśli dana warstwa się nie zmieniła.

**Zakres migracji — które warstwy przenieść.** Menu Projekt → „Zakres migracji (które warstwy)…” albo
**Z** w etapie 7 (CLI: sekcja `scope` w `project.yaml`, rozdział 12). Można wyłączyć całe warstwy wektorowe
albo rastrowe (np. ortofotomapy zostają na starym serwerze) i podać wzorce:

| Chcę… | Ustawienie |
|---|---|
| tylko Shapefile, bez ortofotomap i innych rastrów | odznacz „Warstwy rastrowe” (albo „Tylko pasujące”: `*.shp`) |
| wszystko oprócz plików `.tif` | „Pomiń pasujące”: `*.tif` |
| bez jednego workspace / katalogu | „Pomiń pasujące”: `orto:*` albo `*/archiwum/*` |
| tylko jedno źródło | „Tylko pasujące”: `gs-portal/*` |

Wzorce (glob, wielkość liter bez znaczenia) dopasowują nazwę warstwy `ws:warstwa`, nazwę ze źródłem
`źródło/ws:warstwa` albo ścieżkę pliku danych na źródle; „Pomiń” wygrywa z „Tylko”; samo rozszerzenie
(`.tif`) oznacza `*.tif`. Formularz od razu
pokazuje skutek na ostatnim planie (ile warstw i danych zostanie przeniesionych, ile pominiętych) i na czerwono
wskazuje wzorce, które nie pasują do żadnej warstwy — zwykle literówka (`*.shpp` w „Tylko pasujące” wyłączyłby wszystko).
Po zapisaniu zmiany program od razu proponuje przebudowę planu. Plan niezgodny z zakresem nie zostanie
wykonany: import, konwersja i publikacja (TUI i CLI) najpierw każą go przebudować, a warstw wykluczonych
bieżącym zakresem import i konwersja nie wezmą nigdy. Po przebudowie warstwy spoza zakresu mają stan „pominięte” z powodem
w uwagach, nie trafiają do importu, konwersji, publikacji ani seedu; grupy warstw tracą te elementy
(grupa bez żadnego elementu jest pomijana). Pliki takich warstw **zostają na źródle bez zmian** — są
nadal używane przez stary GeoServer, więc nie trafiają też do archiwum sierot. **Uwaga:** po przełączeniu DNS
stare adresy prowadzą na nową platformę, gdzie tych warstw nie ma — checklista przełączenia (etap 14) ma wtedy
dodatkową pozycję do świadomego odhaczenia (poinformuj użytkowników albo udostępnij stary serwer pod innym adresem).

### Krok 8. Import wektorów do PostGIS

| TUI | CLI |
|---|---|
| etap 8, F5 (F3 — polecenia ogr2ogr) | `gsmm import-vectors <p> [-l ws:warstwa] [--force] [--dry-run]` |

Shapefile → PostGIS przez `ogr2ogr`. Dla klientów nie zmienia się: nazwa warstwy, **nazwy kolumn**
(bez „launderingu”, z wielkością liter — style i filtry CQL działają dalej), kolumna geometrii `the_geom`,
kodowanie (z `charset` store'a, potem `.cpg`, na końcu ISO-8859-1), SRS. Zmienia się typ geometrii na
`Multi*` (`promote_to_multi`).

Po imporcie porównanie źródło ↔ PostGIS: liczba obiektów, typ geometrii, zasięg, kolumny. Rozbieżność
oznacza zadanie jako nieudane z opisem. `--dry-run` pokazuje polecenia `ogr2ogr` (hasło przekazywane
przez `PGPASSWORD`, nigdy w poleceniu).

### Krok 9. Rastry → COG

| TUI | CLI |
|---|---|
| etap 9, F5 (okno z szacunkiem; F3 — sam szacunek) | `gsmm convert-rasters <p> [--estimate] [-l ws:warstwa] [--yes] [--force]` |

Tryb ustawiasz w `target.raster_conversion.where` (lub per źródło w `raster_conversion`):

- **`target`** (domyślnie) — plik płynie źródło → komputer operatora → staging na celu, konwersja
  `gdal_translate -of COG` na serwerze docelowym; przez łącze operatora przechodzi raz;
- **`local`** — pobranie → konwersja u operatora → wysłanie na cel; **każdy plik dwa razy przez łącze
  operatora** i potrzebne lokalne miejsce (`max_parallel × 2 × największy plik`). Narzędzie pokazuje
  szacunek i wymaga potwierdzenia (`--yes` w CLI, okno w TUI).

Każdy plik: SHA-256 liczony w locie i sprawdzany na celu, zapis pod `*.gsmm-part`, zmiana nazwy dopiero
po weryfikacji. Wynik COG porównywany ze źródłem (wymiary, kanały, typy, georeferencja — także z `.tfw`,
SRS, nodata). Pliki już będące COG są kopiowane bez ponownej kompresji. Mozaiki (ImageMosaic): każda
granula osobno, indeks zbuduje GeoServer przy publikacji.

**Kompresja — osobno dla ortofotomap.** `raster_profile.compress` (domyślnie DEFLATE, bezstratnie) dotyczy
wszystkich rastrów. Po ustawieniu `raster_profile.ortho_compress: JPEG` (albo `WEBP`) ortofotomapy dostają
kompresję stratną — zwykle ok. 10× mniej miejsca niż DEFLATE przy niewidocznej różnicy na mapie — a DEM,
mapy klasyfikacji i inne rastry zostają bezstratne. TUI: Projekt → Cel migracji → 4 Konwersja.

| Raster | Kompresja |
|---|---|
| 8-bit, 3 kanały (RGB), bez wartości nodata | `ortho_compress` (WEBP także 4 kanały — RGBA) |
| z wartością nodata | `compress` — kompresja stratna zatarłaby granicę obszaru bez danych |
| warstwa pasująca do `ortho_exclude` (np. `Mapy:skan_*` — skany map, gdzie JPEG rozmywa napisy) | `compress` |
| pozostałe (DEM 16/32-bit, 1 kanał, paleta) | `compress` |

Jakość: `ortho_quality` (1–100, domyślnie 75 — wartość domyślna GDAL). Podsumowanie konwersji podaje, ile
plików dostało którą kompresję, a tabela rastrów w etapie 9 — kompresję każdej warstwy. Ile to da na Twoich
danych, pokazuje szacunek miejsca z próbką (etap 3, **s**). Zmiana kompresji po konwersji działa dla
warstw jeszcze nieprzekonwertowanych; gotowe pliki trzeba przekonwertować ponownie (`--force`).

### Krok 10 (opcjonalny). Archiwum plików-sierot

| TUI | CLI |
|---|---|
| etap 10, F5 (podsumowanie → potwierdzenie; F3 — lista plików) | `gsmm orphans <p> [--list 50]` → `--approve` → `--archive` |

Lista sierot per źródło i klasa plików. **Zatwierdzenie** zapamiętuje odcisk listy — jeśli po nowym
skanie lista się zmieni, trzeba zatwierdzić ponownie. Kopia do `orphans.destination` (lokalnie lub na celu)
w układzie `{źródło}/{ścieżka względna}`, z weryfikacją SHA-256 i `MANIFEST.csv`. **Źródła pozostają
nietknięte** — usunięcie plików ze starych serwerów to osobna decyzja administratora.

### Krok 11. Publikacja na GeoServerze docelowym

| TUI | CLI |
|---|---|
| etap 11, F5 (okno z podsumowaniem; F3 — podgląd zapytań) | `gsmm publish <p> --dry-run [--show-body]`, potem `gsmm publish <p> [--no-smoke]` |

Przez REST, idempotentnie (istniejące obiekty są aktualizowane): blobstore GWC, workspace/namespace,
store PostGIS, style SLD, featureType / coverageStore + coverage, warstwy ze stylami, grupy, siatki kafli,
konfiguracja kafli warstw. Publikowane są tylko warstwy z gotowymi danymi (po krokach 8–9) — pozostałe są
pomijane z powodem. Po każdej warstwie **test GetMap** (obraz z zasięgu warstwy).

Zalecenie: najpierw `--dry-run` i przegląd listy zapytań.

### Krok 12. Weryfikacja stary ↔ nowy

| TUI | CLI |
|---|---|
| etap 12, F5 | `gsmm verify <p> [-l ws:warstwa] [--tolerance 0.02] [--no-images]` |

Zapytania **anonimowe**, tak jak klienci: obecność warstwy w GetCapabilities nowego serwera, obrazy
GetMap (pełny zasięg i fragment środka) porównane piksel po pikselu ze starym serwerem (udział zmienionych
pikseli i średnia różnica ≤ tolerancji), liczba obiektów WFS. Przy różnicy zapisywane są obrazy stary /
nowy / różnica (`reports/verify/`, także w raporcie). Dodatkowo lista warstw obecnych na starych serwerach,
których nie ma na nowym — z powodem z planu.

Stary serwer jest odpytywany pod `rest_url` źródła albo przez alias przypisany do źródła.

### Krok 13. Seed cache GWC

TUI: etap 13 — F5 uruchomienie (okno z listą), F3 stan zadań, „Zatrzymaj” · CLI: `gsmm seed <p> [--top 20] [--zoom-stop 14]` (plan), `--start` (uruchomienie), `--status`, `--kill`

Kolejność: najpierw warstwy najczęściej używane (logi, krok 5), potem o największym starym cache
(krok 4). Zakres zoom z konfiguracji GWC źródła; `--zoom-stop` go ogranicza. Bez `--start` nic nie
jest uruchamiane.

### Krok 14. Przełączenie

W TUI wszystko jest w etapie 14 (oraz w menu Weryfikacja).

1. **Konfiguracja proxy** — `gsmm proxy <p>` (TUI: F3 w etapie 14 — zapis i podgląd) tworzy
   `reports/nginx-gsmm.conf`: domena docelowa + aliasy, ścieżki `/geoserver/…` i bez prefiksu
   (`/wms`, `/wfs`, `/gwc`…), przekierowanie http → https, nagłówki `X-Forwarded-*`. Wdróż na serwerze proxy.
2. **Adresy w odpowiedziach** — `gsmm cutover <p> --apply-proxy-settings [--dry-run]` (TUI: przycisk „proxyBaseUrl”) ustawia
   `proxyBaseUrl` z nagłówków: capabilities zawierają adres aliasu, przez który przyszedł klient.
3. **Test przed DNS** — `gsmm aliases <p> --via https://<adres-proxy>` (TUI: F5 w etapie 14, adres proxy w oknie): każdy alias × wariant ścieżki
   z nagłówkiem `Host`, plus kontrola hosta w capabilities; sama część DNS: `gsmm aliases <p>`.
4. **Checklista** — `gsmm cutover <p>` (TUI: tabela w etapie 14, spacja odhacza). Pozycje automatyczne
   (konflikty, dane, publikacja, weryfikacja, seed, aliasy, proxyBaseUrl, archiwum, konfiguracja) i ręczne,
   odhaczane z autorem i datą: `--check tls`, `dns_ttl`, `proxy_deployed`, `window`, `rollback`,
   `dns_switch`, `post_check` (cofnięcie: `--uncheck`).
5. **Zmiana DNS** aliasów na proxy nowej platformy, potem `gsmm aliases --via https://<alias>`
   i `gsmm verify` jeszcze raz.

Raport końcowy: `reports/final.html` (checklista, plan, weryfikacja z obrazami różnic, aliasy, decyzje,
archiwum).

**Plan powrotu**: stare serwery pozostają nietknięte i włączone; powrót = przywrócenie zapisanych
rekordów DNS (pozycja checklisty `rollback`).

## 7. Konflikty i decyzje — szczegóły

| Typ | Kiedy | Opcje | Waga |
|---|---|---|---|
| `layer.name_collision` | ta sama `ws:warstwa` w kilku źródłach, **różne dane** | `keep:<źródło>`, `rename:<źródło>:<nowa nazwa>`, `defer` | blokujący |
| `layer.unknown_data` | jw., ale danych nie da się porównać (brak skanu lub odwołań) | jw. | blokujący |
| `layer.duplicate` | ta sama warstwa, te same dane | `keep:<źródło>` (jedna kopia) | informacja |
| `layergroup.name_collision` | ta sama grupa, różna zawartość | `keep:<źródło>`, `union` (suma elementów), `defer` | blokujący |
| `layergroup.duplicate` | ta sama zawartość | `keep:<źródło>` | informacja |
| `style.collision` | ten sam styl, różna treść | `keep:<źródło>`, `suffix` (osobny styl per źródło), dla nazw wbudowanych `target_builtin` | ostrzeżenie |
| `style.duplicate` | identyczny styl | jedna kopia | informacja |
| `namespace.uri_mismatch` | ten sam prefiks, różne URI | `use:<źródło>` | ostrzeżenie |
| `workspace.shared` | workspace w kilku źródłach | `merge` | informacja |
| `store.name_collision` | ta sama nazwa store | `suffix` | informacja |
| `gwc.config_mismatch` | różna konfiguracja kafli warstwy | `union` (suma siatek i formatów, największy zakres), `keep:<źródło>` | ostrzeżenie |
| `gwc.gridset_mismatch` | ta sama nazwa siatki, różna definicja | `keep:<źródło>` | ostrzeżenie |
| `security.user_multi` | ten sam użytkownik w kilku źródłach | `merge_roles`, `keep:<źródło>` | ostrzeżenie przy migracji bezpieczeństwa |
| `security.rule_conflict` | sprzeczne reguły dostępu | `restrictive`, `keep:<źródło>` | jw. |
| `settings.proxy_base_url` | różne proxyBaseUrl | `target_domain` | informacja |

Wskazówki:

- **zmiana nazwy warstwy** (`rename`) oznacza, że klienci jednego ze źródeł muszą zmienić parametr
  `LAYERS` — wybieraj ją tylko, gdy obie wersje są potrzebne;
- **odłożenie** (`defer`) wyklucza warstwę z migracji, dopóki nie zapadnie decyzja;
- decyzja staje się **nieaktualna**, gdy po ponownej inwentaryzacji wybrana opcja przestaje istnieć —
  konflikt wraca do listy „do decyzji” i jest oznaczony na czerwono;
- propozycje (`a` / `A` / `--accept-proposals`) nie rozstrzygają zbiorczo konfliktów blokujących; w CLI można
  to wymusić `--include-blocking` — tylko po przejrzeniu listy (`gsmm conflicts <p>`).

## 8. Przerywanie, wznawianie, powtarzanie

- **Przerwanie**: TUI F8, CLI `Ctrl+C` (kod wyjścia 130). Częściowe pliki (`*.gsmm-part`) są
  sprzątane lub nadpisywane przy wznowieniu.
- **Wznowienie**: uruchom ten sam krok ponownie. Import i konwersja pomijają zadania ukończone
  (zadania mają klucz zależny od treści pozycji planu), archiwum pomija pliki już skopiowane,
  publikacja aktualizuje istniejące obiekty.
- **Wymuszenie powtórki**: `--force` (import wektorów, konwersja rastrów).
- **Zmiana na źródle w trakcie migracji**: ponów skan i inwentaryzację tego źródła (`-s źródło`),
  potem plan. Zmienione pozycje planu zostaną wykonane ponownie, niezmienione — nie.

## 9. Pliki tworzone przez narzędzie

Katalog roboczy: `--home`, zmienna `GSMM_HOME`, domyślnie `%LOCALAPPDATA%\gsmm` (Windows) lub
`~/.local/share/gsmm` (Linux). Projekt: `<home>/projects/<identyfikator>/`.

| Ścieżka | Zawartość |
|---|---|
| `project.yaml` | konfiguracja (edytowana przez operatora) |
| `state.db` | baza stanu SQLite: skany, obiekty, konflikty, decyzje, plan, zadania, weryfikacja, historia |
| `decisions.yaml` | decyzje do przeglądu / edycji (eksport automatyczny) |
| `logs/gsmm.log` | log z maskowaniem sekretów; pełne ślady nieoczekiwanych błędów |
| `<katalog roboczy>/logs/bledy.log` | ślady błędów programu poza projektem (lista projektów, polecenia CLI) |
| `staging/<źródło>/config/` | kopia plików konfiguracji GeoServera (XML/SLD), bez `security/` |
| `staging/vectors/`, `staging/rasters/` | pliki tymczasowe importu / konwersji lokalnej (sprzątane) |
| `reports/scan-<źródło>-<nr>.json`, `.csv`, `scan-overview.csv` | wyniki skanu |
| `reports/inventory.html` | raport inwentaryzacji |
| `reports/szacunek.html`, `szacunek.json` | szacunek miejsca (warianty, wynik próbki) |
| `staging/szacunek/` | pliki robocze próbki szacunku (usuwane po pomiarze) |
| `reports/plan.csv` | plan docelowy |
| `reports/verify/` | obrazy stary / nowy / różnica z weryfikacji |
| `reports/nginx-gsmm.conf` | konfiguracja proxy |
| `reports/archive-manifest-*.csv` | manifesty archiwum sierot |
| `reports/final.html` | raport końcowy migracji |
| `notes.md` | notatki projektu (Markdown) |
| `project.yaml.bak` | konfiguracja sprzed ostatniego zapisu formularza (menu Projekt → Przywróć poprzednią wersję) |
| `reports/tabela-*.csv` | eksport tabel z TUI |
| `tui.lock` | znacznik „projekt otwarty w TUI” (kto, od kiedy); usuwany przy zamknięciu, wygasa po 2 min |

W katalogu roboczym: `settings.json` (motyw kolorów, ostatnio otwarty projekt, sprawdzanie aktualizacji — bez sekretów), `update-check.json` (data ostatniego sprawdzenia nowej wersji) i `trash/` (projekty przeniesione do kosza).

## 10. Bezpieczeństwo i sekrety

- Sekrety w `project.yaml` to wyłącznie referencje: `keyring:usluga/nazwa` (systemowy magazyn haseł)
  albo `env:ZMIENNA`. `gsmm secret set <ref>` zapisuje wartość (wpisywaną bez echa, z potwierdzeniem;
  w skrypcie jeden wiersz ze standardowego wejścia, np. z menedżera haseł:
  `pass show geoserver/admin | gsmm secret set keyring:gsmm/target-admin`),
  `gsmm secret status <p>` pokazuje, które są ustawione. Bez magazynu haseł systemu (serwer bez pulpitu)
  `secret set` od razu to zgłasza — użyj wtedy `env:ZMIENNA`.
- Rozwiązane wartości są maskowane (`***`) w logach, historii i komunikatach; hasło PostGIS trafia do
  `ogr2ogr` tylko przez zmienną `PGPASSWORD`, hasło sudo — przez stdin.
- Pliki `security/` GeoServera (użytkownicy, hashe) są analizowane tylko w pamięci; zapisywany jest schemat
  hasła i flaga „hasło domyślne”. Keystore (`*.jceks`, `masterpw*`) nie jest pobierany.
- Migracja użytkowników i ról jest opcjonalna (`security.migrate`); audyt wykonywany jest zawsze.

## 11. Rozwiązywanie problemów

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| nie wiadomo, czego brakuje na komputerze operatora | `gsmm doctor` (albo menu Pomoc → Diagnostyka środowiska) — każdy brak z podpowiedzią |
| Aktualizacja: „nie znaleziono wydań” | brak wydania w repozytorium wydań albo jest ono prywatne — wtedy token GitHub z prawem odczytu (`GSMM_GITHUB_TOKEN` albo `gsmm secret set keyring:gsmm/github-token`) albo kopia wydań (`GSMM_UPDATE_URL`) |
| Aktualizacja: „certyfikat serwera nie jest zaufany” | firmowe proxy podmienia certyfikaty HTTPS — pobierz instalator ręcznie ze strony wydania albo wskaż kopię wydań w sieci firmowej (`GSMM_UPDATE_URL`) |
| `gsmm` — „nie rozpoznano polecenia” zaraz po instalacji | otwórz **nowy** terminal (PATH czyta się przy starcie); Linux z archiwum: dopisz `~/.local/bin` do PATH, jak podpowiada `install.sh` |
| „Nie uruchomiono edytora” / „System nie otworzył pliku” (Projekt → Edytuj project.yaml) | zmienna `VISUAL` / `EDITOR` wskazuje nieistniejący program albo Windows nie ma programu dla plików `.yaml` — ustaw np. `EDITOR=notepad` (ścieżka ze spacjami może być bez cudzysłowów) albo otwórz plik ręcznie |
| okno „Brak miejsca na dysku” | konwersja rastrów i import potrafią zapełnić dysk. Okno pokazuje wolne miejsce i pliki robocze projektu; zwolnij miejsce, przenieś katalog roboczy (ustawienia celu) albo wyłącz zbędne dane (Projekt → Zakres migracji), potem **Ponów** — wykonane kroki są zapisane |
| okno „Plik jest używany przez inny program” / „Baza stanu projektu jest zajęta” | zamknij plik w Excelu / podglądzie, wstrzymaj OneDrive lub skanowanie antywirusowe; albo poczekaj na koniec polecenia `gsmm` w drugim terminalu — potem **Ponów**; niezapisane notatki wracają w oknie z wpisanym tekstem |
| okno / lista: „Baza stanu projektu jest uszkodzona” | plik `state.db` nieczytelny (np. przerwany zapis na pełnym dysku). Przy otwieraniu projektu wybierz **Odtwórz bazę (O)**: uszkodzony plik zostaje odłożony obok (`state.db.uszkodzony-…`), decyzje skopiowane (`decisions-kopia-….yaml`), projekt startuje od etapu 1 z tą samą konfiguracją; decyzje wczytasz po inwentaryzacji: `gsmm conflicts <p> --import <kopia>` |
| import / konwersja / publikacja: „zakres migracji zmieniono po zbudowaniu planu” | zbuduj plan ponownie (TUI: przycisk w oknie, CLI: `gsmm plan <p>`) |
| okno „Nieoczekiwany błąd programu” | błąd w gsmm, nie w Twoich danych: **Kontynuuj** pracę albo **Ponów**; zgłoś błąd z plikiem dziennika podanym w oknie (**Szczegóły** pokazuje ślad) |
| CLI: „Program zakończył się nieoczekiwanym błędem” | j.w.; projekt i wykonane kroki są zapisane — uruchom `gsmm` ponownie, ślad w `logs/bledy.log` |
| `install.sh`: „~/.local/bin/gsmm już istnieje i nie pochodzi z tego instalatora” | wcześniej zainstalowano gsmm ze źródeł (`pip`/`pipx`); odinstaluj tamtą wersję i uruchom `install.sh` ponownie — instalator nie nadpisuje cudzego polecenia |
| `sudo ./install.sh`: „gsmm jest zainstalowany z pakietu .deb” | `/opt/gsmm` należy do pakietu — aktualizuj przez `sudo apt install ./gsmm_*.deb` albo usuń pakiet (`sudo apt remove gsmm`) |
| Windows: „System Windows ochronił ten komputer” | instalator bez podpisu cyfrowego — Więcej informacji → Uruchom mimo to |
| Linux: „brak magazynu haseł systemu” (`gsmm doctor`) | serwer bez pulpitu nie ma keyring — w `project.yaml` użyj `env:ZMIENNA` i ustaw zmienne przed uruchomieniem; na pulpicie: `sudo apt install gnome-keyring` |
| „lokalny GDAL … za stary” | Debian 12 / Ubuntu 22.04 mają GDAL < 3.7 — zainstaluj Docker (kontener GDAL) albo nowszy GDAL |
| `Permission denied (publickey…)` | serwer nie przyjął klucza — dodaj klucz na serwerze (rozdz. 3, „Klucz SSH”), wskaż go w „Opcje ssh” (`-i ~/.ssh/klucz`) albo `ssh-add`; sprawdź `ssh <host>` w terminalu |
| „serwer nie przyjął hasła SSH” | złe hasło lub użytkownik, albo serwer nie pozwala logować się hasłem (`PasswordAuthentication no`) — wtedy tylko klucz |
| `Host key verification failed` | nowy serwer — połącz się raz ręcznie (`ssh <host>`) i potwierdź `yes` albo dodaj w „Opcje ssh” `-o StrictHostKeyChecking=accept-new` (zaufanie przy pierwszym połączeniu); „REMOTE HOST IDENTIFICATION HAS CHANGED”: klucz serwera się zmienił — jeśli to spodziewane, `ssh-keygen -R <host>` |
| „sudo wymaga hasła” | ustaw `sudo_password: keyring:…` i `gsmm secret set …`, albo sudo bez hasła |
| „kilka data_dir” przy teście | wskaż właściwy w `config_dir` |
| „nie istnieją lub brak dostępu” (Katalogi danych) | literówka w `data_roots` lub brak sudo |
| sieroty „brak skanu plików” | wykonaj skan przed inwentaryzacją |
| „odwołań do plików poza skanowanymi katalogami” | dopisz wskazane katalogi do `data_roots` i ponów skan + inwentaryzację |
| plan: „konfliktów blokujących bez decyzji” | rozstrzygnij w etapie 5 albo zbuduj przyciskiem „Zbuduj z pominięciem” / `--allow-open` |
| import: „brak lokalnego GDAL ze sterownikiem PostgreSQL” | zainstaluj GDAL ≥ 3.7 albo Docker (`vector_import.gdal: docker`) |
| import: liczba obiektów różna | uszkodzony Shapefile lub geometrie puste — sprawdź `ogrinfo` źródła; szczegóły w tabeli etapu 8 (kolumna Wynik) |
| konwersja: „zapis z sudo wymagającym hasła nie jest możliwy” | katalog docelowy z prawem zapisu albo sudo bez hasła na celu |
| publikacja: „nie można połączyć się z GeoServerem” | adres `rest_url` / `technical_url`, VPN, zapora |
| publikacja: HTTP 401 | hasło administratora (`gsmm secret status`) |
| weryfikacja: warstwy „brak w GetCapabilities” | warstwa wyłączona, ukryta albo wymaga logowania na nowym serwerze |
| weryfikacja: „oba obrazy puste” | fragment bez obiektów — zwykle w porządku; sprawdź pełny zasięg |
| formularz: „Popraw: …” | błąd przy nazwie pola (np. „Port: może wynosić najwyżej 65535”); popraw wartość i zapisz ponownie (F2) |
| TUI: komunikat zniknął, zanim go przeczytałeś | Ctrl+L — wszystkie komunikaty tej sesji |
| TUI: „Projekt otwarty w innym oknie” | ktoś (lub Twoja inna sesja) ma projekt otwarty — uzgodnijcie, kto uruchamia operacje; znacznik po zerwanym połączeniu wygasa sam po 2 minutach |
| TUI w terminalu VS Code: F1 / F5 / F9 / F10 / Ctrl+P nie działają | VS Code przechwytuje te klawisze — użyj Alt+cyfra (Alt+5 = F5, Alt+0 = F10), ? (pomoc), Alt+litera (menu); albo ustaw w VS Code `terminal.integrated.sendKeybindingsToShell: true`, albo uruchom w Windows Terminal |
| „Katalog projektu jest niedostępny” | katalog otwartego projektu usunięto, przeniesiono (np. do kosza) albo odłączono dysk/udział sieciowy — Esc, wróć do listy projektów; projekt z kosza (`<katalog roboczy>/trash`) przywrócisz, przenosząc katalog z powrotem do `projects/` |
| TUI: ucięte napisy, ściśnięte okna | terminal mniejszy niż 80×24 — powiększ okno lub zmniejsz czcionkę |
| TUI: brak kolorów / słabo czytelne kolory | Ctrl+P → „Motyw kolorów” (np. jasny dla jasnego tła terminala) — wybór jest zapamiętywany |
| polskie znaki w atrybutach po imporcie | ustaw `charset` store'a w starym GeoServerze lub dodaj `.cpg`, przebuduj plan, `--force` |

## 12. Dokumentacja konfiguracji (wszystkie pola)

Nieznane pola są błędem (literówka nie zostanie po cichu zignorowana). Sekrety: tylko `keyring:…` / `env:…`.

### Projekt

| Pole | Domyślnie | Opis |
|---|---|---|
| `schema_version` | `1` | wersja formatu pliku |
| `name` | — | nazwa projektu (wymagana) |
| `description` | `""` | opis |

### `sources[]` — stare GeoServery

| Pole | Domyślnie | Opis |
|---|---|---|
| `id` | — | identyfikator (małe litery, cyfry, `-`, `_`) |
| `access` | `ssh` | `ssh` albo `local` (narzędzie uruchomione na tym serwerze) |
| `host`, `port`, `user` | —, `22`, — | adres SSH (może być aliasem z `~/.ssh/config`) |
| `ssh_options` | `[]` | dodatkowe opcje ssh, np. `["-i", "~/.ssh/klucz", "-o", "ProxyJump=bastion"]` |
| `ssh_password` | — | **niezalecane** — referencja hasła SSH (logowanie hasłem zamiast klucza) |
| `credentials` | — | referencja sekretu (zarezerwowane) |
| `privilege` | `none` | `none`, `sudo`, `docker-exec` |
| `sudo_password` | — | referencja hasła sudo (gdy `sudo -n` nie wystarcza) |
| `docker.container` | — | nazwa kontenera GeoServera |
| `geoserver_version` | — | wersja zadeklarowana (porównywana z wykrytą) |
| `config_dir` | `auto` | data_dir; `auto` = wykrycie (SSH lub Docker) |
| `data_roots` | `[]` | katalogi z danymi do skanu |
| `path_map` | `auto` | mapowanie ścieżek GeoServera na hosta, np. `{"/opt/geoserver/data": "/data1/data"}` |
| `rest_url` | — | adres starego GeoServera (weryfikacja stary ↔ nowy) |
| `exclude` | `[lost+found, .Trash-*]` | pomijane katalogi (nazwy lub wzorce glob, ze `/` — względem katalogu) |
| `gwc_dirs` | `[]` | dodatkowe katalogi cache GWC do pomiaru |
| `usage_logs` | `auto` | `auto`, `off` albo lista ścieżek logów |
| `raster_conversion` | — | nadpisanie trybu konwersji dla tego źródła: `target` / `local` |

### `target` — cel

| Pole | Domyślnie | Opis |
|---|---|---|
| `domain` | — | domena docelowa (wymagana do przełączenia); sama nazwa hosta, np. `gis.example.pl` — bez `https://`, ścieżki i portu |
| `technical_url` | — | adres techniczny GeoServera (gdy brak `geoserver.rest_url`) |
| `aliases[].host` | — | stary adres — sama nazwa hosta (np. `mapy.example.com`), bez `https://`, ścieżki i portu; zapisywana małymi literami |
| `aliases[].source` | `auto` | źródło, któremu odpowiada alias (`auto` = z DNS) |
| `aliases[].path_variants` | `["/geoserver", "/"]` | warianty ścieżek obsługiwane przez proxy; każda zaczyna się od `/` |
| `geoserver.rest_url` | — | np. `http://10.0.0.10:8080/geoserver` |
| `geoserver.version` | `3.1` | wersja docelowa |
| `geoserver.instances` | `1` | liczba instancji |
| `geoserver.admin_user` / `admin` | `admin` / — | konto i referencja hasła administratora |
| `geoserver.verify_tls` / `timeout_s` | `true` / `120` | weryfikacja certyfikatu, limit czasu zapytań |
| `postgis.host`, `port`, `db`, `user`, `password` | —, `5432`, —, —, — | PostGIS (hasło jako referencja) |
| `postgis.schema_strategy` / `schema_name` | `per_workspace` / `public` | schemat per workspace albo jeden wspólny |
| `postgis.geoserver_host` / `geoserver_port` | — | PostGIS widziany przez GeoServer (np. nazwa usługi docker-compose) |
| `postgis.max_connections` | `20` | pula połączeń store'a |
| `storage.rasters` | — | katalog COG na celu |
| `storage.rasters_geoserver` | — | ten sam katalog widziany przez GeoServer (np. w kontenerze) |
| `storage.gwc_blobstores[]` | `[]` | `{id, path, default}` — blobstore'y GWC; warstwom przypisywany jest domyślny |
| `raster_profile.compress` / `blocksize` / `overviews` / `predictor` | `DEFLATE` / `512` / `auto` / `auto` | parametry COG |
| `raster_profile.ortho_compress` | — | `JPEG` / `WEBP`: osobna, stratna kompresja ortofotomap (8-bit RGB bez nodata); puste — jak pozostałe rastry |
| `raster_profile.ortho_quality` | `75` | jakość JPEG / WEBP (1–100) |
| `raster_profile.ortho_exclude` | `[]` | warstwy RGB zostawiane bezstratnie (wzorce glob `ws:warstwa`, np. skany map) |
| `raster_conversion.where` | `target` | `target` albo `local` |
| `raster_conversion.local_staging` | — | katalog roboczy konwersji lokalnej (wymagany dla `local`) |
| `raster_conversion.max_parallel` | `2` | pliki konwertowane równolegle |
| `vector_import.where` | `local` | import uruchamiany u operatora |
| `vector_import.gdal` / `gdal_image` | `auto` / `ghcr.io/osgeo/gdal:ubuntu-small-3.10.0` | lokalny GDAL lub kontener |
| `vector_import.local_staging` | — | domyślnie `<projekt>/staging/vectors` |
| `vector_import.geometry_name` | `the_geom` | nazwa kolumny geometrii |
| `vector_import.launder` | `false` | `false` = nazwy kolumn bez zmian |
| `vector_import.promote_to_multi` / `keep_staging` | `true` / `false` | typy Multi*, zachowanie plików tymczasowych |
| `server.access` / `host` / `port` / `user` / `ssh_options` | `ssh` / — / `22` / — / `[]` | serwer docelowy (transfer, COG, archiwum) |
| `server.ssh_password` | — | **niezalecane** — hasło SSH zamiast klucza (jak w źródle) |
| `server.privilege` / `sudo_password` | `none` / — | zapis wyłącznie przez `sudo -n` |
| `server.gdal` / `gdal_image` | `auto` / obraz GDAL | GDAL na celu (host lub kontener) |
| `server.staging_dir` | — | domyślnie `<storage.rasters>/.gsmm-staging` |

### `scope` — zakres migracji

| Pole | Domyślnie | Opis |
|---|---|---|
| `vectors` | `true` | migrować warstwy wektorowe (Shapefile → PostGIS) |
| `rasters` | `true` | migrować warstwy rastrowe (GeoTIFF, ortofotomapy, mozaiki → COG) |
| `include` | `[]` | tylko warstwy pasujące do któregoś wzorca (puste = wszystkie) |
| `exclude` | `[]` | pomiń pasujące (wygrywa z `include`) |

Wzorce dopasowują `ws:warstwa`, `źródło/ws:warstwa` albo ścieżkę pliku danych na źródle, np.
`exclude: ["*.tif", "orto:*"]`. Szczegóły i przykłady: krok 7.

### `orphans` — pliki-sieroty

| Pole | Domyślnie | Opis |
|---|---|---|
| `action` | `move` | `move` (archiwum) albo `report-only` |
| `destination.where` / `path` | `target` / — | archiwum na celu lub lokalnie, ścieżka |
| `layout` | `{source}/{relative_path}` | układ archiwum |
| `include_junk` | `true` | czy pliki śmieciowe (`*~`, `.bak`, `Thumbs.db`…) są na liście sierot |
| `exclude` | `[]` | wzorce glob ścieżek pomijanych |

### `security`

| Pole | Domyślnie | Opis |
|---|---|---|
| `inventory` | `always` | audyt zawsze |
| `migrate` | `false` | migracja użytkowników i ról |
| `password_strategy` | `reset` | `reset`, `copy-hashes`, `skip` |

### Wymagania etapów (`gsmm check`)

| Etap | Wymaga |
|---|---|
| skan, inwentaryzacja, konflikty | źródła; dla każdego `data_roots` albo wykrywalny `config_dir` |
| plan | `target.storage.rasters`, `target.postgis.host` i `db` |
| wykonanie | `target.server`, adres GeoServera, `orphans.destination.path` (dla `move`), `local_staging` dla konwersji lokalnej |
| publikacja | `target.geoserver.admin` |
| przełączenie | `target.domain`, `target.aliases` |

## 13. Dokumentacja poleceń CLI

Opcja globalna: `--home KATALOG` (lub `GSMM_HOME`). Pomoc: `gsmm --help`, `gsmm <polecenie> --help`.

| Polecenie | Opcje | Działanie |
|---|---|---|
| `gsmm` | | TUI — lista projektów |
| `gsmm doctor` | `--no-tui` | diagnostyka środowiska: instalacja, katalog roboczy, ssh, GDAL / Docker, magazyn haseł, terminal, próbny start TUI; kod `1` przy błędach |
| `gsmm guide [TEMAT]` | | poradniki „jak to zrobić” (klucz SSH, sudo, Docker, PostGIS, HTTPS, hasła, aliasy, przełączenie…); bez tematu — lista; temat: identyfikator albo fragment tytułu, np. `gsmm guide klucz-ssh` |
| `gsmm update` | `--check`, `-y/--yes`, `--auto on\|off` | nowa wersja programu: sprawdzenie (`--check`: kod `10` — jest nowsza), pobranie z kontrolą SHA-256 i instalacja; `--auto` — sprawdzanie przy starcie interfejsu |
| `gsmm new NAZWA` | `--slug`, `--description` | nowy projekt z szablonem `project.yaml` |
| `gsmm list` | | projekty |
| `gsmm copy PROJEKT NAZWA` | `--slug` | nowy projekt z konfiguracją istniejącego (bez stanu migracji) |
| `gsmm trash PROJEKT` | | przeniesienie projektu do `<home>/trash/` (odmowa, gdy otwarty w TUI) |
| `gsmm open P` | | TUI na projekcie |
| `gsmm check P` | `--stage ETAP` | walidacja i gotowość etapów |
| `gsmm secret set REF` | | zapis sekretu w keyring |
| `gsmm secret status P` | | stan sekretów projektu |
| `gsmm source test P` | `-s ŹRÓDŁO` | test źródeł |
| `gsmm scan P` | `-s` | skan plików |
| `gsmm inventory P` | `-s`, `--details` | inwentaryzacja |
| `gsmm cache P` | `-s` | rozmiary starego cache GWC |
| `gsmm report P` | | raport HTML inwentaryzacji |
| `gsmm estimate P` | `-s/--sample`, `--rasters N`, `--vectors N`, `--postgis auto\|target\|docker\|none`, `--max-download GB` | szacunek miejsca w wariantach migracji (z próbką: pomiar GDAL / PostGIS) |
| `gsmm usage P` | `-s`, `--max-lines N` | analiza logów dostępowych |
| `gsmm conflicts P` | `--all`, `--show KLUCZ`, `--import PLIK`, `--export PLIK`, `--no-detect` | konflikty |
| `gsmm decide P KLUCZ OPCJA` | `--note`, `--undo`, `--accept-proposals`, `--type`, `--include-blocking` | decyzje |
| `gsmm plan P` | `--allow-open`, `--show RODZAJ` | plan docelowy |
| `gsmm import-vectors P` | `-l WARSTWA`, `--force`, `--dry-run` | Shapefile → PostGIS |
| `gsmm convert-rasters P` | `-l`, `--force`, `--yes`, `--estimate` | rastry → COG |
| `gsmm orphans P` | `-s`, `--list N`, `--approve`, `--archive` | sieroty i archiwum |
| `gsmm publish P` | `--dry-run`, `--show-body`, `--no-smoke` | publikacja REST |
| `gsmm seed P` | `-l`, `--top N`, `--zoom-stop Z`, `--threads N`, `--start`, `--status`, `--kill` | seed GWC |
| `gsmm verify P` | `-l`, `--tolerance T`, `--no-images` | weryfikacja stary ↔ nowy |
| `gsmm aliases P` | `--via URL` | DNS aliasów i test przez proxy |
| `gsmm proxy P` | `-o PLIK`, `--certificate`, `--key` | konfiguracja nginx |
| `gsmm cutover P` | `--check ID`, `--uncheck ID`, `--apply-proxy-settings`, `--dry-run` | checklista i raport końcowy |

Kody wyjścia: `0` — sukces; `1` — błąd lub niepowodzenie części operacji (np. nieudany import jednej
warstwy, różnice w weryfikacji); `2` — `check --stage`: etap zablokowany; `130` — przerwano (`Ctrl+C`).
Kody pozwalają używać poleceń w skryptach i w `tmux` na serwerze.

## 14. Klawisze TUI

Linia nad paskiem F-klawiszy (jak w nano) pokazuje skróty aktywne w bieżącym etapie. Pełna lista: F1.

Całą aplikację obsłużysz z klawiatury bez przechodzenia fokusem (Tab): każda akcja ma klawisz — przyciski etapów
(klawisz na przycisku), pozycje menu (podkreślona litera), okna (F2, Esc, T, Enter). Element z fokusem
jest wyróżniony: tabela — pasek koloru akcentu z lewej i podświetlony nagłówek, przycisk — tło akcentu,
pole formularza — pasek przy polu i wyróżniona etykieta.

**Klawisze funkcyjne**

| Klawisz | Działanie |
|---|---|
| **F1** | pomoc do bieżącego etapu (wszystkie etapy ze stanem, klawisze) |
| **F2** | stan projektu: gotowość konfiguracji, historia zdarzeń (Esc wraca do kreatora) |
| **F3** | podgląd zależny od etapu (plik, raport, diff, plan, polecenia, szacunek, zapytania, nginx) |
| **F4** | formularz: źródło (etap 1), cel migracji (pozostałe etapy; w etapie 14 — domena i aliasy) |
| **F5** | główna akcja etapu (pierwszy przycisk w panelu) |
| **F6** | decyzja dla zaznaczonego konfliktu (etap 5; także Enter w tabeli) |
| **F7** | filtr konfliktów (etap 5) / rodzaj pozycji planu (etap 7) |
| **F8** | przerwij trwającą operację |
| **F9** | menu (także Alt + podkreślona litera: Alt+P Projekt, Alt+R Źródła, Alt+A Analiza, Alt+M Migracja, Alt+W Weryfikacja, Alt+N Narzędzia, Alt+O Pomoc) |
| **F10** | wyjście (gdy trwa operacja — najpierw pytanie; w oknie lub menu — zamyka okno) |
| **Alt+1 … Alt+0** | to samo co F1 … F10 — gdy terminal lub edytor przechwytuje F-klawisze (np. terminal VS Code: F1, F5, F9, F10) |

**Nawigacja i szybkie polecenia**

| Klawisz | Działanie |
|---|---|
| **Ctrl+P** | paleta poleceń: wpisz fragment nazwy dowolnej operacji (np. „publ”, „seed”, „nginx”), Enter uruchamia — przyciski bieżącego etapu i wszystkie pozycje menu |
| **Ctrl+F** lub **/** | szukaj w tabeli etapu: kursor przeskakuje do pierwszego trafienia już w trakcie pisania (dowolna kolumna, bez rozróżniania wielkości liter), Enter — następne, Esc — koniec |
| **1 … 9, 0** | etap o tym numerze (0 = etap 10) |
| **Ctrl+G** | idź do etapu: lista 14 etapów z zaznaczonym bieżącym (cyfra lub strzałki, Enter) |
| PgUp / PgDn | poprzedni / następny etap (także Ctrl+← / Ctrl+→) |
| **Ctrl+O** | sortuj zaznaczoną tabelę: lista kolumn (ta sama kolumna ponownie — odwrotnie; „Kolejność domyślna” na końcu listy); także kliknięcie nagłówka. Rozmiary i liczby sortowane liczbowo, sortowanie zostaje po odświeżeniu |
| **Ctrl+Ins** | kopiuj zaznaczony wiersz do schowka (kolumny rozdzielone tabulatorem — wklejenie do arkusza) |
| **Ctrl+L** | komunikaty tej sesji (najnowsze na górze) |
| **Ctrl+R** | przeładuj konfigurację i odśwież widoki (np. po edycji `project.yaml` poza programem) |
| **Ctrl+E** | edytuj `project.yaml` w edytorze zewnętrznym |
| Ctrl+C | w trakcie operacji — przerwij (jak F8); poza tym podpowiedź, jak wyjść |
| Ctrl+Q | wyjście (jak F10) |
| Tab / Shift+Tab | przejście między tabelą, przyciskami i nawigacją |
| Esc | zamknij wyszukiwanie / okno / menu; w kreatorze — lista projektów (ze stanu projektu — powrót do kreatora) |
| ? | pomoc |

**Klawisze etapów** — każdy przycisk etapu ma klawisz, pokazany na przycisku (pogrubiony, przed nazwą);
litery, Ins, Del i Spacja działają tylko w swoim etapie (nie w polu wyszukiwania). W konfliktach także Ctrl+Z — cofnij.

| Etap | Klawisze |
|---|---|
| 1 Źródła | **F5** testuj wszystkie · **Ins** dodaj źródło · **F4** edytuj · **Del** usuń · **Enter** (w tabeli) edytuj |
| 2 Skan plików | **F5** skanuj pliki · **F3** raport zbiorczy |
| 3 Inwentaryzacja | **F5** inwentaryzuj · **F3** raport HTML · **s** szacunek miejsca (w oknie: **s** — pomiar na próbkach) |
| 4 Analiza użycia | **F5** analizuj logi · **g** zmierz cache GWC |
| 5 Konflikty i decyzje | **F6** zdecyduj · **a** przyjmij · **A** przyjmij typ · **o** odłóż · **u** cofnij · **F3** różnice · **F7** filtr · **w** wykryj · **Enter** (w tabeli) decyzja |
| 6 Cel migracji | **F4** edytuj cel · **d** domena i aliasy |
| 7 Plan docelowy | **F5** zbuduj plan · **p** zbuduj z pominięciem · **F7** rodzaj pozycji · **F3** plan.csv · **z** zakres migracji |
| 8 Wektory → PostGIS | **F5** importuj · **F3** polecenia ogr2ogr |
| 9 Rastry → COG | **F5** konwertuj · **F3** szacunek |
| 10 Archiwum sierot | **F5** archiwizuj · **F3** lista plików |
| 11 Publikacja | **F5** publikuj · **F3** podgląd zapytań |
| 12 Weryfikacja | **F5** weryfikuj · **F3** raport końcowy |
| 13 Seed cache GWC | **F5** uruchom seed · **F3** stan zadań · **z** zatrzymaj |
| 14 Przełączenie | **F5** test aliasów · **Spacja** odhacz · **F3** nginx · **p** proxyBaseUrl · **r** raport końcowy · **Enter** (w tabeli) odhacz |

**Menu, okna i formularze**

| Gdzie | Klawisze |
|---|---|
| menu (F9, Alt+litera, Ctrl+G) | **podkreślona litera** uruchamia pozycję od razu (np. Alt+P, N — notatki projektu); w liście etapów (Ctrl+G) — cyfra etapu (0 = etap 10, dalsze — litera); strzałki i Enter; ←/→ i Alt+litera — inne menu; Esc zamyka |
| formularze | **F1** — pełny opis pola z fokusem razem z poradnikiem (krótki opis jest stale pod polami; poza polem — opisy wszystkich pól); **F2** lub **Ctrl+S** — zapisz, Esc — anuluj (przy niezapisanych zmianach — pytanie), **Enter** — następne pole; fokus startuje na pierwszym polu |
| formularz celu migracji | **Ctrl+PgUp / Ctrl+PgDn** — poprzednia / następna sekcja, **Alt+1 … Alt+6** — wskazana sekcja |
| formularz źródła | **F5** lub **Ctrl+T** — testuj połączenie na niezapisanych danych |
| okno decyzji | **1 … 9** — wybór opcji (przejście do uzasadnienia), Enter w uzasadnieniu lub **Ctrl+S** — zapis |
| okno potwierdzenia | **T** — wykonaj, **N** lub Esc — anuluj; ← / → i Enter — wybór przycisku (domyślnie Anuluj) |
| podgląd (F3) | **F7**, **Ctrl+F** lub **/** — szukaj, Enter / **n** — następne, **N** — poprzednie; Ctrl+Home / Ctrl+End — początek / koniec; Esc, F3, q — zamknij |
| paleta poleceń | wpisywanie zawęża listę, ↑/↓, Enter, Esc |

Na liście projektów: F5 / Enter otwórz, F7 / **Ctrl+N** / **Ins** nowy projekt, **F6** kopiuj konfigurację,
**F8 / Del** do kosza, F3 podgląd `project.yaml`, Ctrl+F lub / — szukaj, Ctrl+R — odśwież, Ctrl+L — komunikaty,
Ctrl+P — paleta poleceń, F9 menu, F10 / Ctrl+Q wyjście.
