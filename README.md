# GeoServer Migration Manager (gsmm)

Narzędzie dla administratorów GIS do przeniesienia **wielu starych GeoServerów** (wersje 2.5 – 2.26,
różne układy katalogów, także w Dockerze) na **jedną nowoczesną platformę**: GeoServer 3.1, wektory
w PostGIS, rastry jako Cloud Optimized GeoTIFF — **bez zmiany adresów i nazw warstw**, z których
korzystają klienci (QGIS, ArcGIS, aplikacje www).

Działa na komputerze operatora (Windows 10/11 lub Linux) jako pełnoekranowa aplikacja w terminalu
(TUI w stylu Midnight Commandera) oraz jako zestaw poleceń do skryptów (CLI).

**[⬇ Pobierz najnowszą wersję](https://github.com/RobMacStudio/GeoServer-Migration-Manager/releases/latest)**
· **[📖 Instrukcja użytkownika](docs/INSTRUKCJA.md)**
· [Opisy pól i poradniki](docs/POMOC.md)
· [Przykładowa konfiguracja](docs/przyklad-project.yaml)
· [Zgłoś problem](https://github.com/RobMacStudio/GeoServer-Migration-Manager/issues)

---

## Spis treści

- [Problem, który rozwiązuje](#problem-który-rozwiązuje)
- [Instalacja](#instalacja)
- [Szybki start](#szybki-start)
- [14 etapów migracji](#14-etapów-migracji)
- [Najważniejsze cechy](#najważniejsze-cechy)
- [Jak to działa](#jak-to-działa)
- [Bezpieczeństwo](#bezpieczeństwo)
- [Wymagania](#wymagania)
- [Aktualizacja](#aktualizacja)
- [Ograniczenia](#ograniczenia)
- [Dokumentacja](#dokumentacja)
- [Licencja](#licencja)

## Problem, który rozwiązuje

Kilka GeoServerów, które latami rosły niezależnie: różne wersje, konfiguracja raz osobno, raz razem
z danymi, raz w wolumenie Dockera; Shapefile i GeoTIFF rozrzucone po dyskach, pliki nieużywane obok
używanych; klienci wołający kilka różnych subdomen, czasem z `/geoserver`, czasem bez, czasem
z `username=` w adresie. Ręczna migracja oznacza tygodnie porównywania plików XML i ryzyko, że po zmianie
DNS część map przestanie działać.

gsmm prowadzi przez całą migrację jako powtarzalny, mierzalny proces:

1. **rozpoznaje** każde źródło (SSH, sudo, Docker, katalog danych, wersja, układ katalogów);
2. **inwentaryzuje** pliki i konfigurację do wspólnego modelu (warstwa → zasób → magazyn → plik),
   wskazuje pliki nieużywane, brakujące pliki i ryzyka bezpieczeństwa;
3. **wykrywa konflikty** wynikające ze scalenia kilku serwerów w jeden (ta sama nazwa warstwy z innymi
   danymi, style, grupy, przestrzenie nazw, siatki kafli…) i zbiera **decyzje** operatora z uzasadnieniem;
4. buduje **plan docelowy** i go **wykonuje**: Shapefile → PostGIS, rastry → COG, transfer z sumami SHA-256,
   archiwum plików nieużywanych, publikacja przez REST GeoServera;
5. **weryfikuje** nowy serwer względem starych tak, jak widzą go klienci (capabilities, porównanie obrazów
   GetMap piksel po pikselu, liczby obiektów WFS);
6. przygotowuje **przełączenie**: konfiguracja nginx dla starych subdomen, `proxyBaseUrl`, test aliasów
   przez proxy przed zmianą DNS, checklista i raport końcowy.

Każdy krok jest **wznawialny**: przerwana operacja kontynuuje od niezrobionych pozycji, a ponowne
uruchomienie wykonuje tylko to, co się zmieniło. Stare serwery są **wyłącznie czytane**.

## Instalacja

Instalatory zawierają własnego Pythona i wszystkie biblioteki — nie trzeba niczego instalować wcześniej.
Pliki: **[najnowsze wydanie](https://github.com/RobMacStudio/GeoServer-Migration-Manager/releases/latest)**.

| System | Plik | Jak |
|---|---|---|
| **Windows 10 / 11** | `gsmm-X.Y.Z-windows-x64-setup.exe` | uruchom i kliknij „Dalej” — bez uprawnień administratora; polecenie `gsmm` w każdym nowym terminalu, skrót w menu Start |
| **Ubuntu 22.04+ / Debian 12+** | `gsmm_X.Y.Z_amd64.deb` | `sudo apt install ./gsmm_X.Y.Z_amd64.deb` |
| **inny Linux x86_64** (glibc 2.35+) | `gsmm-X.Y.Z-linux-x86_64.tar.gz` | `tar -xzf gsmm-*-linux-x86_64.tar.gz && ./gsmm-*/install.sh` — bez sudo do `~/.local`, z sudo do `/opt/gsmm` |

- Windows SmartScreen może ostrzec o „nieznanym wydawcy” (instalator nie jest podpisany certyfikatem):
  **Więcej informacji → Uruchom mimo to**.
- Sumy kontrolne plików: `SHA256SUMS.txt` w każdym wydaniu.
- Instalacja na wielu stanowiskach bez okien: `gsmm-X.Y.Z-windows-x64-setup.exe /VERYSILENT /CURRENTUSER`.
- Odinstalowanie: Windows — Ustawienia → Aplikacje; `.deb` — `sudo apt remove gsmm`;
  archiwum — `./install.sh --uninstall`. Projekty zostają.

Po instalacji uruchom **`gsmm doctor`** — sprawdza wszystko, czego potrzebują etapy migracji (klient SSH,
GDAL lub Docker, magazyn haseł systemu, terminal) i podpowiada, jak uzupełnić braki.

## Szybki start

```bash
gsmm doctor                                # czy środowisko jest gotowe
gsmm new "Migracja GIS 2026"               # projekt z opisanym plikiem project.yaml
gsmm                                       # aplikacja: F5 otwiera projekt, F7 tworzy nowy
```

Po otwarciu projektu **kreator** prowadzi przez kolejne etapy. Każdy etap ma opis, wyniki i przyciski akcji:

```
┌ Projekt  Źródła  Analiza  Migracja  Weryfikacja  Narzędzia  Pomoc ──────────────┐
│ Etap 5/14 ▸ Konflikty i decyzje  do zrobienia — blokujące: 1        ━━━━━━━──── │
│ ✔1 Źródła ✔2 Skan plików ✔3 Inwentaryzacja ○4 Analiza użycia ●5 Konflikty …    │
│  opis etapu · stan · tabela wyników · szczegóły zaznaczonej pozycji             │
│  [ Zdecyduj (F6) ] [ Przyjmij ] [ Przyjmij typ ] [ Odłóż ] [ Cofnij ] …         │
│ ◂ Wstecz (PgUp)        ◂ Analiza użycia · Cel migracji ▸        Dalej (PgDn) ▸  │
│1Pomoc 2Stan 3Podgląd 4Edytuj 5Uruchom 6Decyzja 7Filtr 8 9Menu 10Wyjdź          │
└─────────────────────────────────────────────────────────────────────────────────┘
```

**F5** uruchamia główną akcję etapu, **F4** otwiera formularz, **F3** podgląd, **PgUp/PgDn** zmienia etap,
**F9** otwiera menu, **Ctrl+P** — wyszukiwanie poleceń po nazwie, **Ctrl+F** — szukaj w tabeli,
**F1** — pomoc i wszystkie klawisze. Myszka też działa.

Ten sam przebieg w CLI (skrypty, `tmux` na serwerze; `<p>` — identyfikator projektu):

```bash
gsmm source test <p>                          # połączenia, sudo, Docker, katalog danych, wersje
gsmm scan <p>                                 # pliki
gsmm inventory <p>                            # konfiguracja, pliki nieużywane, audyt, konflikty
gsmm estimate <p> --sample                    # ile miejsca zajmą dane na celu
gsmm conflicts <p> ; gsmm decide <p> …        # decyzje
gsmm plan <p>                                 # plan docelowy
gsmm import-vectors <p>                       # Shapefile → PostGIS
gsmm convert-rasters <p>                      # rastry → COG
gsmm publish <p> --dry-run ; gsmm publish <p> # GeoServer 3.1 przez REST
gsmm verify <p>                               # stary ↔ nowy
gsmm proxy <p> ; gsmm aliases <p> --via https://<proxy>
gsmm cutover <p>                              # checklista i raport końcowy
```

## 14 etapów migracji

| Etap | Co się dzieje |
|---|---|
| 1. Źródła | test SSH, sudo, Dockera, wykrycie katalogu danych i wersji każdego starego GeoServera |
| 2. Skan plików | jeden przebieg po dyskach źródeł (także miliony plików), klasyfikacja: wektor, raster, plik pomocniczy, archiwum… |
| 3. Inwentaryzacja | konfiguracja GeoServera (formaty 2.5 – 2.26), powiązania warstwa → plik, pliki nieużywane i brakujące, audyt bezpieczeństwa, raport HTML, **szacunek miejsca** na celu |
| 4. Analiza użycia | logi dostępowe: które warstwy, kto i jakimi adresami ich używa (opcjonalnie) |
| 5. Konflikty i decyzje | kolizje nazw i konfiguracji przy scalaniu serwerów, porównanie danych, propozycje i decyzje z uzasadnieniem |
| 6. Cel migracji | serwer docelowy, PostGIS, katalogi, zakres migracji (formularze, hasła w magazynie haseł) |
| 7. Plan docelowy | tabele PostGIS, ścieżki COG, style, grupy, siatki kafli — nazwy dla klientów bez zmian |
| 8. Wektory → PostGIS | Shapefile → PostGIS (`ogr2ogr`), kontrola liczby obiektów, geometrii, zasięgu i kolumn |
| 9. Rastry → COG | konwersja z kontrolą wymiarów, georeferencji i nodata; osobna kompresja ortofotomap (JPEG / WEBP) |
| 10. Archiwum sierot | archiwum plików-sierot — plików, których nie używa żaden GeoServer (opcjonalnie) |
| 11. Publikacja | REST GeoServera, idempotentnie; test GetMap każdej warstwy |
| 12. Weryfikacja | capabilities, porównanie obrazów stary ↔ nowy, liczby obiektów WFS |
| 13. Seed cache GWC | seed GWC najważniejszych warstw (wg analizy użycia) |
| 14. Przełączenie | nginx dla starych adresów (z `/geoserver` i bez), `proxyBaseUrl`, test aliasów przed zmianą DNS, checklista, raport końcowy |

## Najważniejsze cechy

| Obszar | Co robi |
|---|---|
| Źródła | SSH z kluczem (awaryjnie hasłem — niezalecane), `~/.ssh/config`, `ProxyJump`; `sudo` bez hasła lub z hasłem z magazynu haseł; GeoServer w Dockerze (wolumeny, mapowanie ścieżek kontener ↔ host); zgodność z BusyBox |
| Konflikty | 15 typów kolizji, porównanie danych warstw o tej samej nazwie (duplikat czy różne dane), różnice konfiguracji, propozycje, decyzje z autorem i datą |
| Wektory | `ogr2ogr` lokalnie albo w kontenerze GDAL; nazwy kolumn bez zmian, kodowanie znaków ze starej konfiguracji |
| Rastry | COG na celu albo lokalnie, SHA-256 i zapis atomowy, mozaiki, praca równoległa, kompresje DEFLATE / ZSTD / LZW / JPEG / WEBP |
| Szacunek miejsca | kopia 1:1, PostGIS, COG w kilku kompresjach, cache, staging i transfer — z pomiarem na próbce danych projektu |
| Weryfikacja | anonimowo, jak klient: GetCapabilities, GetMap z progiem tolerancji i obrazami różnic, WFS |
| Przełączenie | konfiguracja nginx dla wszystkich starych adresów, macierz alias × ścieżka przez proxy, checklista automatyczna i ręczna |
| Interfejs | kreator 14 etapów, menu (F9), klawisze F1–F10, paleta poleceń, wyszukiwanie i sortowanie tabel, eksport do CSV, formularze konfiguracji, notatki projektu, przeglądarka raportów, operacje w tle z przerwaniem (F8), praca od terminala 80×24 |
| Odporność | pełny dysk, zablokowany plik, uszkodzona baza stanu, błąd programu — okno z wyjaśnieniem i wyborem dalszego kroku zamiast zamknięcia programu |
| Instalacja | instalatory z wbudowanym Pythonem (bez uprawnień administratora), `gsmm doctor`, **aktualizacja z programu** (Pomoc → Aktualizacja programu) |

## Jak to działa

```
 komputer operatora (Windows / Linux)                                      serwery
┌──────────────────────────────────────────────┐
│ TUI ───────────┐                             │   ssh  ┌───────────────────────────┐
│ CLI ───────────┼─► silnik migracji ──────────┼───────►│ stare GeoServery (odczyt) │
│                ▼                             │        └───────────────────────────┘
│   projekt: project.yaml + baza stanu         │   ssh  ┌───────────────────────────┐
│            raporty, dzienniki                ├───────►│ serwer docelowy: COG,     │
└──────────────────────────────────────────────┘  REST  │ GeoServer 3.1, PostGIS    │
                                                        └───────────────────────────┘
```

- **Serwery nie muszą się widzieć nawzajem**: dane płyną strumieniem przez komputer operatora, z sumą
  SHA-256 liczoną w locie i sprawdzaną na celu przed zapisaniem pliku pod docelową nazwą.
- **Projekt** to katalog z konfiguracją (`project.yaml`, rozwijaną stopniowo — `gsmm check` pokazuje,
  czego brakuje do każdego etapu) i bazą stanu (skany, katalog, konflikty, decyzje, plan, wyniki, historia).
- **Zakres migracji**: wybór, które warstwy przenieść (wektory / rastry, wzorce „tylko” i „pomiń”).

## Bezpieczeństwo

- Źródła są **wyłącznie czytane**; zapis na celu tylko do wskazanych katalogów.
- W `project.yaml` hasła są **tylko odwołaniami** do magazynu haseł systemu (`keyring:…`) albo zmiennych
  środowiskowych (`env:…`); jawne hasło w pliku jest błędem.
- Hasła są maskowane w dziennikach, historii, komunikatach i raportach; do programów zewnętrznych
  trafiają przez zmienne środowiskowe lub standardowe wejście, nigdy w argumentach procesów.
- Pliki bezpieczeństwa GeoServera są analizowane tylko w pamięci; magazyn kluczy nie jest pobierany.
- Program łączy się z internetem tylko po to, by sprawdzić nową wersję (raz na dobę; można wyłączyć).

## Wymagania

**Komputer operatora:** Windows 10/11 x64 albo Linux x86_64 (Ubuntu 22.04+, Debian 12+), terminal
min. 80×24, klient OpenSSH, GDAL ≥ 3.7 ze sterownikiem PostgreSQL **lub** Docker (do konwersji
i importu). `gsmm doctor` sprawdza to wszystko.

**Stare serwery:** dostęp SSH kluczem (awaryjnie hasłem — niezalecane), `sudo` tam, gdzie pliki GeoServera nie są czytelne dla zwykłego
użytkownika; narzędzia `find`, `tar`, `du`, `sha256sum` (wystarczy BusyBox).

**Serwer docelowy:** GeoServer z dostępem REST (konto administratora), PostGIS, katalog na rastry.

## Aktualizacja

Menu **Pomoc → Aktualizacja programu** albo `gsmm update`. Program pobiera nową wersję, sprawdza jej sumę
SHA-256 i podmienia się sam (instalator Windows, archiwum Linux, pakiet `.deb`) —
projekty i stan migracji zostają bez zmian. Przy starcie program raz na dobę sprawdza w tle, czy jest
nowsza wersja; wyłączenie: `gsmm update --auto off` albo zmienna `GSMM_NO_UPDATE_CHECK=1`.

## Ograniczenia

- Import wektorów uruchamiany jest na komputerze operatora (wariant na serwerze docelowym nie jest
  dostępny).
- Konwersję mozaik (ImageMosaic) warto przed migracją produkcyjną sprawdzić na jednej warstwie
  (`-l przestrzeń:warstwa`).
- Migracja użytkowników i ról GeoServera jest opcjonalna; audyt bezpieczeństwa jest wykonywany zawsze.
- Interfejs i dokumentacja są po polsku.

## Dokumentacja

**[Instrukcja użytkownika](docs/INSTRUKCJA.md)** — pełny opis:

1. [Pojęcia](docs/INSTRUKCJA.md#1-pojęcia)
2. [Wymagania i instalacja](docs/INSTRUKCJA.md#2-wymagania-i-instalacja)
3. [Przygotowanie dostępu do serwerów](docs/INSTRUKCJA.md#3-przygotowanie-dostępu-do-serwerów)
4. [Projekt i plik project.yaml](docs/INSTRUKCJA.md#4-projekt-i-plik-projectyaml)
5. [Praca w TUI](docs/INSTRUKCJA.md#5-praca-w-tui)
6. [Przebieg migracji krok po kroku](docs/INSTRUKCJA.md#6-przebieg-migracji-krok-po-kroku)
7. [Konflikty i decyzje](docs/INSTRUKCJA.md#7-konflikty-i-decyzje--szczegóły)
8. [Przerywanie, wznawianie, powtarzanie](docs/INSTRUKCJA.md#8-przerywanie-wznawianie-powtarzanie)
9. [Pliki tworzone przez narzędzie](docs/INSTRUKCJA.md#9-pliki-tworzone-przez-narzędzie)
10. [Bezpieczeństwo i sekrety](docs/INSTRUKCJA.md#10-bezpieczeństwo-i-sekrety)
11. [Rozwiązywanie problemów](docs/INSTRUKCJA.md#11-rozwiązywanie-problemów)
12. [Dokumentacja konfiguracji](docs/INSTRUKCJA.md#12-dokumentacja-konfiguracji-wszystkie-pola)
13. [Polecenia CLI](docs/INSTRUKCJA.md#13-dokumentacja-poleceń-cli)
14. [Klawisze TUI](docs/INSTRUKCJA.md#14-klawisze-tui)

Instrukcja jest też w programie: menu **Pomoc → Instrukcja obsługi**.

**[Opisy pól, kolumn i poradniki](docs/POMOC.md)** — co oznacza każde pole formularza i każda kolumna tabel,
oraz poradniki „jak to zrobić”: klucz SSH, sudo, GeoServer w Dockerze, PostGIS, katalog rastrów, HTTPS,
hasła, konflikty, kompresja, aliasy, proxy nginx, przełączenie DNS. W programie: **F1** w formularzu i w
etapie oraz menu **Pomoc → Poradniki**; w terminalu: `gsmm guide`.
[Przykładowa konfiguracja kilku serwerów](docs/przyklad-project.yaml).

## Licencja

Program jest **bezpłatny** do użytku prywatnego i zawodowego, także w firmach; kod źródłowy nie jest
publiczny. Pełne warunki: [LICENSE.txt](LICENSE.txt). Program zawiera oprogramowanie innych autorów
na ich licencjach (MIT, BSD, PSF, MPL-2.0 i in.) — teksty w pliku `THIRD-PARTY-LICENSES.txt`
w katalogu programu.

Program jest dostarczany „taki, jaki jest”, bez gwarancji — przed migracją systemów produkcyjnych wykonaj
kopie zapasowe.
