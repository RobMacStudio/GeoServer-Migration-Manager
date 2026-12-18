# Pomoc — opisy pól, kolumn i poradniki

<!-- Plik generowany: python packaging/gen_help_docs.py — nie edytuj ręcznie. -->

Ta sama treść jest w aplikacji: **F1** w formularzu (opis pola), **F1** w etapie (co widać w tabelach), menu **Pomoc → Poradniki** oraz w wierszu poleceń: `gsmm guide` (lista), `gsmm guide <temat>`.

## Spis treści

- [Poradniki](#poradniki)
- [Formularze — opisy pól](#formularze--opisy-pól)
- [Etapy — tabele i liczby](#etapy--tabele-i-liczby)

## Poradniki

- [Klucz SSH — logowanie bez hasła](#klucz-ssh--logowanie-bez-hasła) (`klucz-ssh`) — Utworzenie klucza, wgranie go na serwer (Windows i Linux) i sprawdzenie.
- [Alias w ~/.ssh/config](#alias-w-sshconfig) (`ssh-config`) — Jeden wpis z adresem, użytkownikiem, portem, kluczem i serwerem pośrednim — w aplikacji tylko alias.
- [Klucz serwera — pierwsze połączenie i „Host key verification failed”](#klucz-serwera--pierwsze-połączenie-i-host-key-verification-failed) (`pierwsze-polaczenie`) — Potwierdzenie klucza nowego serwera, zmiana klucza po reinstalacji, opcja accept-new.
- [Klucz z hasłem — agent SSH](#klucz-z-hasłem--agent-ssh) (`agent-ssh`) — Jak używać klucza chronionego hasłem (passphrase), żeby program nie pytał o nie przy każdym połączeniu.
- [sudo — odczyt plików należących do roota](#sudo--odczyt-plików-należących-do-roota) (`sudo`) — Kiedy potrzebne, jak sprawdzić, reguła sudo bez hasła albo hasło sudo w magazynie haseł.
- [GeoServer w Dockerze](#geoserver-w-dockerze) (`docker`) — Nazwa kontenera, wolumeny, data_dir i uprawnienia dla źródła w kontenerze.
- [Jak znaleźć data_dir i katalogi danych](#jak-znaleźć-data_dir-i-katalogi-danych) (`data-dir`) — Gdzie GeoServer trzyma konfigurację, a gdzie dane — i jak to sprawdzić na serwerze.
- [Porty i zapory — co musi być dostępne z Twojego komputera](#porty-i-zapory--co-musi-być-dostępne-z-twojego-komputera) (`porty`) — Lista połączeń wykonywanych przez program i jak je sprawdzić.
- [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym) (`postgis`) — Baza, użytkownik, rozszerzenie, uprawnienia i dostęp sieciowy przed importem wektorów.
- [Host bazy widziany przez GeoServer (Docker Compose)](#host-bazy-widziany-przez-geoserver-docker-compose) (`postgis-docker`) — Kiedy wypełnić „Host / Port widziany przez GeoServer” i co tam wpisać.
- [Katalog rastrów COG i blobstore GWC](#katalog-rastrów-cog-i-blobstore-gwc) (`katalog-rastrow`) — Gdzie leżą pliki COG, ścieżka na hoście a w kontenerze, miejsce na kafle.
- [GDAL — lokalnie czy w Dockerze](#gdal--lokalnie-czy-w-dockerze) (`gdal`) — Gdzie program uruchamia ogr2ogr i gdal_translate i jak sprawdzić, co jest dostępne.
- [HTTPS i certyfikaty](#https-i-certyfikaty) (`tls`) — Adres https nowego GeoServera, certyfikat wewnętrzny i opcja „Weryfikuj certyfikat TLS”.
- [Hasła — magazyn haseł, zmienne środowiskowe, skrypty](#hasła--magazyn-haseł-zmienne-środowiskowe-skrypty) (`hasla`) — Gdzie program trzyma hasła, jak je ustawić w CLI i na serwerze bez pulpitu.
- [Decyzje w konfliktach](#decyzje-w-konfliktach) (`konflikty`) — Jak czytać konflikty, które opcje wybierać i kiedy odłożyć.
- [Zakres migracji — które warstwy przenieść](#zakres-migracji--które-warstwy-przenieść) (`zakres`) — Wzorce „Tylko pasujące” i „Pomiń pasujące” z przykładami.
- [Kompresja COG — rastry i ortofotomapy](#kompresja-cog--rastry-i-ortofotomapy) (`kompresja`) — Którą kompresję wybrać i jak sprawdzić, ile miejsca da na Twoich danych.
- [Logi dostępowe — gdzie są i co dają](#logi-dostępowe--gdzie-są-i-co-dają) (`logi`) — Lokalizacja logów nginx, Apache, Tomcat i co program z nich odczytuje.
- [Pliki-sieroty i archiwum](#pliki-sieroty-i-archiwum) (`sieroty`) — Co to są sieroty, jak je przejrzeć i zarchiwizować, czego program nie robi.
- [Polskie znaki w Shapefile](#polskie-znaki-w-shapefile) (`kodowanie`) — Skąd program bierze kodowanie atrybutów i co zrobić, gdy po imporcie są „krzaczki”.
- [Domena, stare adresy (aliasy) i warianty ścieżek](#domena-stare-adresy-aliasy-i-warianty-ścieżek) (`aliasy`) — Jak opisać stare adresy, żeby po przełączeniu klienci działali bez zmian.
- [Konfiguracja proxy (nginx)](#konfiguracja-proxy-nginx) (`proxy-nginx`) — Wygenerowana konfiguracja, wdrożenie na serwerze proxy i proxyBaseUrl.
- [Przełączenie DNS i plan powrotu](#przełączenie-dns-i-plan-powrotu) (`przelaczenie`) — Kolejność kroków w dniu przełączenia i jak bezpiecznie wrócić.
- [Różnice w weryfikacji stary ↔ nowy](#różnice-w-weryfikacji-stary--nowy) (`weryfikacja`) — Co oznaczają wyniki i jak sprawdzić, czy różnica to problem.
- [Duże migracje — czas, miejsce, przerwanie i wznowienie](#duże-migracje--czas-miejsce-przerwanie-i-wznowienie) (`duze-dane`) — Jak planować migrację terabajtów danych i bezpiecznie ją przerywać.
- [Pliki projektu — gdzie co jest](#pliki-projektu--gdzie-co-jest) (`pliki-projektu`) — Katalog roboczy, project.yaml, baza stanu, raporty, logi.
- [Praca w zespole](#praca-w-zespole) (`zespol`) — Kilka osób przy jednej migracji: wspólny katalog, decyzje, notatki.
- [Aktualizacja programu](#aktualizacja-programu) (`aktualizacja`) — Sprawdzanie nowych wersji, instalacja i praca bez dostępu do internetu.
- [Diagnostyka — gdy coś nie działa](#diagnostyka--gdy-coś-nie-działa) (`diagnostyka`) — gsmm doctor, logi, komunikaty i co wysłać przy zgłoszeniu błędu.

### Klucz SSH — logowanie bez hasła

`gsmm guide klucz-ssh` — Utworzenie klucza, wgranie go na serwer (Windows i Linux) i sprawdzenie.

Program łączy się z serwerami przez `ssh` bez pytania o hasło — potrzebny jest klucz SSH. Klucz tworzysz
raz na swoim komputerze, a jego część publiczną dopisujesz na każdym serwerze (stare GeoServery i serwer
docelowy). Hasło do konta podajesz przy tym jeden, ostatni raz.

#### 1. Utwórz klucz (raz na komputer)

Windows (PowerShell) i Linux — to samo polecenie:

    ssh-keygen -t ed25519

Enter przyjmuje domyślne miejsce (`~/.ssh/id_ed25519`). Hasło klucza (passphrase) jest opcjonalne — gdy
je ustawisz, dodaj klucz do agenta (poradnik „Klucz z hasłem — agent SSH”). Jeśli plik już istnieje, nie
nadpisuj go — użyj istniejącego klucza.

#### 2. Wgraj klucz na serwer

Windows (PowerShell) — zamień UŻYTKOWNIK i SERWER:

    type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh UŻYTKOWNIK@SERWER "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

Linux:

    ssh-copy-id UŻYTKOWNIK@SERWER

Polecenie zapyta o hasło do konta na serwerze — to ostatni raz.

#### 3. Sprawdź

    ssh UŻYTKOWNIK@SERWER hostname

Musi wypisać nazwę serwera bez pytania o hasło. Potem w aplikacji: etap 1 → F5 (test źródeł).

#### Gdy nie działa

- „Permission denied (publickey)” — klucz nie jest na serwerze albo serwer nie akceptuje kluczy dla tego konta
  (zapytaj administratora o `PubkeyAuthentication` i prawa do `~/.ssh`: katalog 700, plik 600).
- Klucz w innym pliku niż domyślny: w polu „Opcje ssh” źródła wpisz `-i ~/.ssh/klucz` albo dodaj wpis w `~/.ssh/config`
  (poradnik „Alias w ~/.ssh/config”).
- „Host key verification failed” — pierwsze połączenie z serwerem (poradnik „Klucz serwera”).
- Na serwerze nie wolno dodać klucza: awaryjnie pole „Hasło SSH” (niezalecane — wolniej, błędne hasła mogą
  zablokować adres).

### Alias w ~/.ssh/config

`gsmm guide ssh-config` — Jeden wpis z adresem, użytkownikiem, portem, kluczem i serwerem pośrednim — w aplikacji tylko alias.

Plik `~/.ssh/config` (Windows: `%USERPROFILE%\.ssh\config`, bez rozszerzenia) pozwala nadać serwerowi
krótką nazwę i zapisać wszystkie parametry połączenia w jednym miejscu. Program używa zwykłego `ssh`, więc
wpisy działają w nim tak samo jak w terminalu.

#### Przykład

    Host gs-stary
        HostName 10.0.0.21
        User gisadmin
        Port 2222
        IdentityFile ~/.ssh/id_ed25519

    Host gs-docker
        HostName gis-docker.urzad.local
        User admin
        ProxyJump bastion

    Host bastion
        HostName bastion.urzad.pl
        User jkowalski

W formularzu źródła wpisz wtedy tylko „Host SSH”: `gs-stary`; pola „Port” (22) i „Użytkownik” (puste)
zostaw domyślne — obowiązuje wpis z pliku.

#### Sprawdzenie

    ssh gs-stary hostname

#### Wskazówki

- `ProxyJump` — serwer dostępny tylko przez serwer pośredni (bastion); klucz musi być na obu.
- Wiele kluczy: `IdentityFile` per serwer i `IdentitiesOnly yes`, gdy serwer odrzuca po kilku próbach
  („Too many authentication failures”).
- Plik musi mieć prawa tylko dla Ciebie (Linux: `chmod 600 ~/.ssh/config`).

### Klucz serwera — pierwsze połączenie i „Host key verification failed”

`gsmm guide pierwsze-polaczenie` — Potwierdzenie klucza nowego serwera, zmiana klucza po reinstalacji, opcja accept-new.

Przy pierwszym połączeniu z serwerem ssh pyta, czy ufasz jego kluczowi (odcisk SHA256). Program nie odpowiada
na to pytanie sam — dlatego test kończy się „Host key verification failed”.

#### Nowy serwer

Połącz się raz ręcznie w terminalu i potwierdź `yes`:

    ssh UŻYTKOWNIK@SERWER

Odcisk klucza możesz porównać z tym, który poda administrator serwera. Klucz trafia do `~/.ssh/known_hosts`
i kolejne połączenia (także z programu) przechodzą bez pytania.

Zamiast tego: w polu „Opcje ssh” źródła dodaj `-o StrictHostKeyChecking=accept-new` — klucz zostanie
zaakceptowany przy pierwszym połączeniu, a później kontrolowany jak zwykle.

#### „REMOTE HOST IDENTIFICATION HAS CHANGED”

Klucz serwera jest inny niż zapamiętany. Bywa to spodziewane (reinstalacja systemu, nowy serwer pod tym
samym adresem) — upewnij się u administratora, potem usuń stary wpis i połącz się ponownie:

    ssh-keygen -R SERWER

Jeśli zmiany nikt nie zapowiadał, nie łącz się — to może być podszywanie się pod serwer.

### Klucz z hasłem — agent SSH

`gsmm guide agent-ssh` — Jak używać klucza chronionego hasłem (passphrase), żeby program nie pytał o nie przy każdym połączeniu.

Program łączy się w trybie bez pytań (`BatchMode`), więc nie poda hasła klucza. Klucz z hasłem trzeba raz
odblokować w agencie SSH — agent trzyma go w pamięci do wylogowania.

#### Windows

Usługa „OpenSSH Authentication Agent” musi działać. PowerShell jako administrator (jednorazowo):

    Get-Service ssh-agent | Set-Service -StartupType Automatic
    Start-Service ssh-agent

Potem jako zwykły użytkownik:

    ssh-add $env:USERPROFILE\.ssh\id_ed25519

#### Linux

    eval "$(ssh-agent)"
    ssh-add ~/.ssh/id_ed25519

Na pulpicie (GNOME, KDE) agent zwykle działa sam — wystarczy `ssh-add`.

#### Sprawdzenie

    ssh-add -l
    ssh SERWER hostname

### sudo — odczyt plików należących do roota

`gsmm guide sudo` — Kiedy potrzebne, jak sprawdzić, reguła sudo bez hasła albo hasło sudo w magazynie haseł.

Pliki GeoServera często należą do roota albo użytkownika Tomcata; wolumeny Dockera — zawsze do roota.
Wtedy w źródle ustaw „Uprawnienia: sudo”. Program używa uprawnień tylko do odczytu na źródłach.

#### Sprawdź, czy sudo działa bez hasła

    ssh SERWER sudo -n true && echo OK

„a password is required” — sudo wymaga hasła. Są dwie drogi.

#### A. Reguła sudo bez hasła (zalecane)

Administrator serwera dodaje plik (edycja przez `sudo visudo -f /etc/sudoers.d/gsmm`):

    gisadmin ALL=(root) NOPASSWD: ALL

Program uruchamia polecenia jako `sudo -n sh -c …`, więc reguła musi pozwalać na `sh` — zawężanie do
pojedynczych poleceń nie zadziała. Dodaj regułę na czas migracji i usuń ją po przełączeniu:

    sudo rm /etc/sudoers.d/gsmm

#### B. Hasło sudo w magazynie haseł

W formularzu źródła wpisz „Hasło sudo”. Trafia do systemowego magazynu haseł; do sudo jest przekazywane przez
standardowe wejście (`sudo -S`), nigdy w poleceniu.

#### Serwer docelowy

Na serwerze docelowym ustaw sudo bez hasła (reguła jak wyżej) — formularz celu nie ma pola hasła sudo.
Prościej: daj kontu SSH prawo zapisu do katalogu rastrów i archiwum, wtedy „Uprawnienia: none”:

    sudo chown -R gisadmin /data/geoserver/rasters

### GeoServer w Dockerze

`gsmm guide docker` — Nazwa kontenera, wolumeny, data_dir i uprawnienia dla źródła w kontenerze.

Gdy stary GeoServer działa w kontenerze, w źródle podaj nazwę kontenera — program sam odczyta wersję,
`GEOSERVER_DATA_DIR`, wolumeny i mapowanie ścieżek kontener → host.

#### Nazwa kontenera

    ssh SERWER docker ps --format '{{.Names}}  {{.Image}}'

Szukaj obrazu z `geoserver` w nazwie (np. `kartoza/geoserver`, `docker.osgeo.org/geoserver`). Nazwę z
pierwszej kolumny wpisz w pole „Kontener Dockera”.

#### Uprawnienia

Pliki wolumenów (`/var/lib/docker/volumes/…`) należą do roota — ustaw „Uprawnienia: sudo”. Konto musi móc
uruchomić `docker inspect` (grupa `docker` albo sudo).

#### Katalogi danych

Dane często są w osobnym wolumenie lub katalogu hosta zamontowanym w kontenerze. Test źródła pokazuje mapowanie;
w „Katalogi danych” wpisz ścieżki **na hoście** (np. `/data1/geodata`), nie w kontenerze.

#### Sprawdzenie

    ssh SERWER sudo docker inspect NAZWA --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}'

### Jak znaleźć data_dir i katalogi danych

`gsmm guide data-dir` — Gdzie GeoServer trzyma konfigurację, a gdzie dane — i jak to sprawdzić na serwerze.

**data_dir** to katalog konfiguracji GeoServera (workspaces, styles, gwc, security, `global.xml`).
**Katalogi danych** to miejsca z plikami warstw (Shapefile, GeoTIFF) — mogą być w data_dir albo osobno.

#### data_dir

Zwykle program znajduje go sam (pole „Katalog data_dir”: auto): wolumen Dockera, `GEOSERVER_DATA_DIR`
procesu Javy, `web.xml` aplikacji i konteksty Tomcata, a na końcu wyszukanie `global.xml` na dyskach. Gdy
katalogów jest kilka (częste: stare kopie konfiguracji), test źródła (F5 w formularzu) pokazuje listę:

- **prawdopodobieństwo** — wysokie: wskazany przez działający GeoServer; niskie: znaleziony tylko na dysku;
- **zmiana konfiguracji** i **log** — stara kopia ma daty sprzed lat;
- **rozmiar** (bez kafli gwc) i liczba workspace.

Enter wybiera katalog. Ręcznie:

    ssh SERWER "ps -ef | grep -o '[G]EOSERVER_DATA_DIR=[^ ]*'"
    ssh SERWER "sudo grep -A1 GEOSERVER_DATA_DIR /var/lib/tomcat*/webapps/*/WEB-INF/web.xml"
    ssh SERWER "sudo find / -xdev -name global.xml 2>/dev/null"

Typowe miejsca: `/opt/geoserver/data_dir`, `/var/lib/tomcat*/webapps/geoserver/data`,
`/usr/share/geoserver/data_dir`. W panelu GeoServera: „Stan serwera” → „Katalog danych”.

#### Katalogi danych

Warstwy często korzystają z plików poza data_dir — np. na osobnym dysku `/data`. Test źródła (F5) czyta
ścieżki ze store'ów i proponuje takie katalogi (z liczbą odwołań; „brak na serwerze” — warstwy wskazują
nieistniejące pliki). Zaznaczone trafiają do pola „Katalogi danych”. Ręcznie: panel GeoServera → Magazyny
danych → store → „Lokalizacja” (np. `file:/data/gis/drogi.shp`) — wpisz katalog nadrzędny, np. `/data/gis`.

#### Za dużo / za mało

- za mało: pliki używane przez warstwy poza skanem — program ich nie zmierzy i nie przeniesie do celu
  (inwentaryzacja ostrzega „odwołania poza skanem”);
- za dużo (np. `/`): skan trwa długo, a pliki niezwiązane z GeoServerem trafiają na listę sierot — pomiń je
  polem „Pomijane katalogi”.

### Porty i zapory — co musi być dostępne z Twojego komputera

`gsmm guide porty` — Lista połączeń wykonywanych przez program i jak je sprawdzić.

Program działa na Twoim komputerze i łączy się z:

- starymi serwerami — SSH (22 lub inny);
- serwerem docelowym — SSH (zapis COG, archiwum);
- bazą PostGIS — 5432 (import wektorów idzie bezpośrednio z Twojego komputera);
- nowym GeoServerem — HTTP(S), np. 8080 albo 443 (REST, weryfikacja);
- starymi GeoServerami — HTTP(S) (weryfikacja stary ↔ nowy);
- api.github.com — tylko sprawdzanie aktualizacji (można wyłączyć).

#### Sprawdzenie

Windows (PowerShell):

    Test-NetConnection 10.0.0.12 -Port 5432

Linux:

    nc -vz 10.0.0.12 5432

#### Baza niedostępna z zewnątrz

Tunel SSH przez serwer bazy (w osobnym terminalu, na czas importu):

    ssh -N -L 15432:localhost:5432 SERWER-BAZY

i w celu migracji: Host `127.0.0.1`, Port `15432`; w „Host widziany przez GeoServer” — adres, pod którym
bazę widzi GeoServer.

### PostGIS na serwerze docelowym

`gsmm guide postgis` — Baza, użytkownik, rozszerzenie, uprawnienia i dostęp sieciowy przed importem wektorów.

Program nie tworzy bazy — tworzy w niej schematy i tabele. Przygotuj bazę raz (jako administrator PostgreSQL):

    sudo -u postgres psql
    CREATE ROLE gis LOGIN PASSWORD 'silne-haslo';
    CREATE DATABASE gis OWNER gis;
    \c gis
    CREATE EXTENSION postgis;

#### Dostęp z Twojego komputera

- `postgresql.conf`: `listen_addresses = '*'` (albo adres serwera);
- `pg_hba.conf`: linia dla Twojego adresu, np. `host gis gis 10.0.0.0/24 scram-sha-256`;
- zapora: port 5432.

Sprawdzenie (z komputera z klientem psql albo w kontenerze):

    psql -h 10.0.0.12 -U gis -d gis -c "SELECT postgis_full_version();"

#### W celu migracji (zakładka PostGIS)

Host, Port, Baza, Użytkownik, Hasło. Strategia „schemat per workspace” tworzy schemat dla każdego workspace.
Ten sam użytkownik i hasło trafią do konfiguracji store'ów PostGIS w nowym GeoServerze.

#### Rozmiar

Ile miejsca zajmą tabele: szacunek miejsca (etap 3, s; z próbką — import kilku warstw do schematu tymczasowego).

### Host bazy widziany przez GeoServer (Docker Compose)

`gsmm guide postgis-docker` — Kiedy wypełnić „Host / Port widziany przez GeoServer” i co tam wpisać.

Ty i nowy GeoServer możecie widzieć bazę pod różnymi adresami. Program importuje dane łącząc się z bazą z
Twojego komputera („Host”, „Port”), a do konfiguracji store'ów w GeoServerze wpisuje adres widziany przez
GeoServer.

#### Typowy przykład — docker-compose

    services:
      postgis:
        image: postgis/postgis:16-3.4
        ports: ["15432:5432"]
      geoserver:
        image: docker.osgeo.org/geoserver:2.26.1

Ty: Host `10.0.0.12` (adres serwera), Port `15432`. GeoServer w tej samej sieci Dockera: host `postgis`
(nazwa usługi), port `5432`. W celu migracji:

- Host `10.0.0.12`, Port `15432`;
- Host widziany przez GeoServer `postgis`, Port widziany przez GeoServer `5432`.

Bez tych pól GeoServer dostałby adres `10.0.0.12:15432`, który z wnętrza kontenera zwykle nie działa.

#### Sprawdzenie

Po publikacji: panel GeoServera → Magazyny danych → store PostGIS → „Zapisz” bez zmian; błąd połączenia
oznacza zły host lub port.

### Katalog rastrów COG i blobstore GWC

`gsmm guide katalog-rastrow` — Gdzie leżą pliki COG, ścieżka na hoście a w kontenerze, miejsce na kafle.

Rastry po konwersji trafiają do „Katalogu rastrów COG” na serwerze docelowym, w podkatalogi
`workspace/store`. GeoServer musi widzieć te pliki.

#### GeoServer bez kontenera

Jedna ścieżka, np. `/data/geoserver/rasters`. Pole „Ten katalog w GeoServerze” zostaw puste.

#### GeoServer w kontenerze

Katalog hosta montujesz w kontenerze, np. w docker-compose:

    volumes:
      - /data/geoserver/rasters:/opt/rasters:ro

W celu migracji: „Katalog rastrów COG” = `/data/geoserver/rasters` (tu zapisuje program),
„Ten katalog w GeoServerze” = `/opt/rasters` (to trafia do konfiguracji store'ów).

#### Uprawnienia i miejsce

- konto SSH musi móc pisać do katalogu (albo sudo bez hasła);
- GeoServer musi móc czytać (użytkownik procesu / kontenera);
- miejsce: szacunek (etap 3, s) plus pliki robocze `.gsmm-staging` (zadania równolegle × największy plik).

#### Blobstore GWC

Kafle zajmują dużo miejsca — warto je trzymać na osobnym dysku. W celu migracji, linia: `id ścieżka domyślny`,
np. `kafle /data/gwc domyślny` (ścieżka widziana przez GeoServer).

### GDAL — lokalnie czy w Dockerze

`gsmm guide gdal` — Gdzie program uruchamia ogr2ogr i gdal_translate i jak sprawdzić, co jest dostępne.

GDAL jest potrzebny do importu wektorów (`ogr2ogr`, na Twoim komputerze) i konwersji rastrów
(`gdal_translate`, na serwerze docelowym albo lokalnie).

#### Tryby

- `auto` — lokalny GDAL ≥ 3.7, a gdy go nie ma (albo brak sterownika PostgreSQL) — kontener
  `ghcr.io/osgeo/gdal`;
- `local` — tylko GDAL zainstalowany w systemie;
- `docker` — zawsze kontener (pierwsze użycie pobiera obraz ok. 1 GB).

#### Sprawdzenie

    gsmm doctor

pokazuje GDAL i Docker na Twoim komputerze. Na serwerze docelowym:

    ssh SERWER "gdal_translate --version; docker --version"

#### Windows

Lokalny GDAL na Windows często nie ma sterownika PostgreSQL — najprościej Docker Desktop i tryb `auto`.

#### Serwer bez GDAL i bez Dockera

Ustaw konwersję rastrów „lokalnie” (każdy plik przejdzie przez Twoje łącze dwa razy) albo doinstaluj
na serwerze pakiet `gdal-bin` (Debian/Ubuntu).

### HTTPS i certyfikaty

`gsmm guide tls` — Adres https nowego GeoServera, certyfikat wewnętrzny i opcja „Weryfikuj certyfikat TLS”.

Program łączy się z nowym GeoServerem przez REST i przesyła hasło administratora — przy adresie https
sprawdza certyfikat.

#### Certyfikat publiczny (Let's Encrypt, komercyjny)

Nic nie trzeba robić.

#### Certyfikat wewnętrzny (urząd certyfikacji firmy) lub samopodpisany

Najlepiej: dodaj certyfikat urzędu do zaufanych w systemie (Windows: „Zarządzaj certyfikatami komputera” →
Zaufane główne urzędy certyfikacji; Linux: `/usr/local/share/ca-certificates/` i `sudo update-ca-certificates`).

Alternatywy:
- adres wewnętrzny http w zaufanej sieci (np. `http://10.0.0.10:8080/geoserver`) — tylko w sieci, której ufasz;
- wyłączenie „Weryfikuj certyfikat TLS” na czas migracji — ktoś w sieci mógłby przechwycić hasło, więc
  potem zmień hasło administratora.

#### Po przełączeniu

Certyfikat dla domeny docelowej i wszystkich aliasów jest na serwerze proxy (pozycja „tls” checklisty).

### Hasła — magazyn haseł, zmienne środowiskowe, skrypty

`gsmm guide hasla` — Gdzie program trzyma hasła, jak je ustawić w CLI i na serwerze bez pulpitu.

Hasła nigdy nie trafiają do `project.yaml`, bazy stanu, logów ani raportów. W konfiguracji jest tylko
referencja:

- `keyring:usluga/nazwa` — systemowy magazyn haseł (Windows Credential Manager, macOS Keychain, Linux
  Secret Service);
- `env:ZMIENNA` — zmienna środowiskowa ustawiana przed uruchomieniem programu.

#### W aplikacji

Pole hasła w formularzu: wpisz → zapis w magazynie haseł; puste — bez zmian; `-` — usuń z konfiguracji.

#### W wierszu poleceń

    gsmm secret set keyring:gsmm/target-admin
    gsmm secret status PROJEKT

W skrypcie — jeden wiersz ze standardowego wejścia, np. z menedżera haseł:

    pass show geoserver/admin | gsmm secret set keyring:gsmm/target-admin

#### Serwer bez pulpitu (praca przez SSH)

Zwykle nie ma tam magazynu haseł (`gsmm doctor`: „brak magazynu haseł systemu”). Użyj zmiennych:

    # w project.yaml:  admin: env:GSMM_GS_ADMIN
    read -s GSMM_GS_ADMIN && export GSMM_GS_ADMIN
    gsmm publish PROJEKT

Albo zainstaluj magazyn haseł (`sudo apt install gnome-keyring`) i pracuj w sesji graficznej.

### Decyzje w konfliktach

`gsmm guide konflikty` — Jak czytać konflikty, które opcje wybierać i kiedy odłożyć.

Konflikt powstaje, gdy kilka starych serwerów ma obiekt o tej samej nazwie (warstwa, styl, grupa), a nowy
serwer może mieć tylko jeden.

#### Kolejność pracy

1. Filtr „tylko do decyzji” (F7) — blokujące na górze.
2. Konflikt blokujący → F6 / Enter → opcja → uzasadnienie → Ctrl+S.
3. Ostrzeżenia mają propozycję: `a` przyjmuje zaznaczony, `A` — wszystkie tego typu.
4. F3 — różnice konfiguracji (XML/SLD) między źródłami, gdy nie wiesz, która wersja jest właściwa.

#### Najczęstsze decyzje

- ta sama warstwa, różne dane → zachowaj wersję z jednego źródła (najnowsze dane) albo zmień nazwę jednej z
  wersji; zmiana nazwy oznacza, że klienci tego źródła muszą zmienić parametr LAYERS — tylko gdy obie są
  potrzebne;
- ten sam styl, różna treść → osobny styl per źródło (sufiks) — klienci nie widzą nazw stylów w LAYERS;
- różna konfiguracja kafli → suma siatek i formatów.

#### Odłożenie

„Odłóż” wyklucza warstwę z planu, dopóki nie zdecydujesz. „Zbuduj z pominięciem” (etap 7) robi to samo dla
wszystkich nierozstrzygniętych.

#### Praca zespołowa

Decyzje są w `decisions.yaml` w katalogu projektu — można je przejrzeć z zespołem, zmienić i wczytać:
`gsmm conflicts PROJEKT --import decisions.yaml`.

### Zakres migracji — które warstwy przenieść

`gsmm guide zakres` — Wzorce „Tylko pasujące” i „Pomiń pasujące” z przykładami.

Menu Projekt → Zakres migracji (albo `z` w etapie 7). Pominięte warstwy zostają na starych serwerach bez
zmian i nie trafiają do archiwum sierot.

#### Wzorce

Jeden na linię; `*` — dowolny ciąg, `?` — jeden znak; wielkość liter bez znaczenia. Dopasowują:

- nazwę warstwy: `drogi:*`, `ortofoto:orto_2023`;
- nazwę ze źródłem: `gs-portal/*`, `gs-stary/mapy:*`;
- ścieżkę pliku danych na źródle: `*.tif`, `*/archiwum/*`; samo `.tif` = `*.tif`.

„Pomiń” wygrywa z „Tylko”.

#### Przykłady

| Chcę | Ustawienie |
|---|---|
| tylko wektory | odznacz „Warstwy rastrowe” |
| wszystko bez plików TIFF | Pomiń: `*.tif` |
| bez jednego workspace | Pomiń: `orto:*` |
| tylko jedno źródło | Tylko: `gs-portal/*` |

Formularz pokazuje skutek na ostatnim planie, a na czerwono — wzorce, które niczego nie dopasowały.

#### Uwaga przy przełączeniu

Po zmianie DNS stare adresy prowadzą na nową platformę — pominiętych warstw tam nie będzie. Poinformuj
użytkowników albo zostaw stary serwer pod innym adresem.

### Kompresja COG — rastry i ortofotomapy

`gsmm guide kompresja` — Którą kompresję wybrać i jak sprawdzić, ile miejsca da na Twoich danych.

#### Zasada

- Rastry z wartościami (DEM, klasyfikacje, skany) — bezstratnie: DEFLATE (domyślnie) lub ZSTD.
- Ortofotomapy (8-bit RGB bez nodata) — stratnie: JPEG albo WEBP; zwykle ok. 10× mniej miejsca przy
  niewidocznej na mapie różnicy.

W celu migracji → Konwersja: „Kompresja COG” dla wszystkich, „Kompresja ortofotomap” osobno.

#### Kto dostaje którą

| Raster | Kompresja |
|---|---|
| 8-bit RGB, bez nodata | ortofotomap (WEBP — także RGBA) |
| z wartością nodata | ogólna (stratna rozmyłaby granicę obszaru bez danych) |
| pasujący do „Bez kompresji stratnej” | ogólna |
| pozostałe (16/32-bit, 1 kanał, paleta) | ogólna |

#### Ile to da

Etap 3 → `s` (szacunek miejsca) → `s` w oknie: próbka z Twoich danych, każda kompresja policzona na
wycinku 2048×2048 px. Bez próbki — przedziały typowe.

#### Jakość

75 (domyślnie) — dobry kompromis; 85–90 dla ortofotomap oglądanych w dużym powiększeniu. Skany map z
napisami dodaj do „Bez kompresji stratnej” (np. `Mapy:skan_*`).

### Logi dostępowe — gdzie są i co dają

`gsmm guide logi` — Lokalizacja logów nginx, Apache, Tomcat i co program z nich odczytuje.

Analiza logów (etap 4) pokazuje, jak klienci naprawdę używają starych serwerów: którymi adresami i
ścieżkami, które warstwy są popularne, czy w adresach są hasła lub klucze.

#### Typowe miejsca (tryb auto)

- nginx: `/var/log/nginx/*access*.log*`
- Apache: `/var/log/apache2/*access*`, `/var/log/httpd/*access*`
- Tomcat: `logs/localhost_access_log*` (w `/opt/tomcat*`, `/var/lib/tomcat*`, `/usr/share/tomcat*`)

Logi spakowane (`.gz`) są czytane. Inne miejsce — pole „Logi dostępowe” źródła (wzorce glob).

#### Tomcat bez logu dostępowego

Sprawdź w `conf/server.xml` zaworę `AccessLogValve` — bez niej Tomcat nie zapisuje zapytań. Gdy przed
GeoServerem jest nginx lub Apache, wystarczą ich logi.

#### Okres

Im dłuższy okres w logach, tym pewniejsze wnioski (rotacja często trzyma 14–52 dni). Rzadko używane
warstwy mogą nie pojawić się w krótkim okresie.

#### Prywatność

Wartości `password=`, `authkey=` nie są zapisywane — tylko fakt ich użycia i liczba.

### Pliki-sieroty i archiwum

`gsmm guide sieroty` — Co to są sieroty, jak je przejrzeć i zarchiwizować, czego program nie robi.

Sierota to plik w katalogach danych, którego nie używa żadna warstwa żadnego GeoServera (porównanie skanu
z inwentaryzacją). Zwykle: stare wersje danych, kopie, pliki robocze.

#### Przegląd

- etap 3 (Inwentaryzacja): kolumna Sieroty, raport HTML (F3) — największe katalogi i pliki;
- etap 10: F3 — lista plików.

Jeśli na liście są dane, które są potrzebne (np. używane przez inny program), dodaj je do „Pomijane w
archiwum” w celu migracji.

#### Archiwum

1. W celu migracji → Sieroty: „archiwum”, miejsce (serwer docelowy lub lokalnie), katalog.
2. Etap 10 → F5: podsumowanie, zatwierdzenie listy, kopia z weryfikacją SHA-256 i `MANIFEST.csv`.

Po nowym skanie lista może się zmienić — wtedy trzeba ją zatwierdzić ponownie.

#### Czego program nie robi

Nie usuwa niczego ze starych serwerów. Usunięcie sierot ze źródeł to osobna decyzja administratora — po
migracji i sprawdzeniu archiwum.

### Polskie znaki w Shapefile

`gsmm guide kodowanie` — Skąd program bierze kodowanie atrybutów i co zrobić, gdy po imporcie są „krzaczki”.

Shapefile nie zapisuje kodowania w danych. Program ustala je kolejno:

1. ustawienie „charset” store'a w starym GeoServerze;
2. plik `.cpg` obok `.shp` (np. `UTF-8`, `1250`);
3. domyślnie ISO-8859-1 (jak GeoServer bez ustawienia).

W planie (etap 7) pozycje z kodowaniem wziętym z domyślnego mają uwagę „sprawdź polskie znaki”.

#### Sprawdzenie

Po imporcie (etap 8): w kolumnie Kodowanie widać użyte kodowanie. Obejrzyj kilka obiektów w QGIS lub
`psql` — „Å‚” zamiast „ł” oznacza złe kodowanie.

#### Poprawka

Dodaj obok pliku na starym serwerze plik `.cpg` z właściwym kodowaniem (np. `CP1250` albo `UTF-8`) — to
jedyna zmiana na źródle, którą warto rozważyć; albo ustaw charset store'a w starym GeoServerze. Potem:
skan, inwentaryzacja, plan i import tej warstwy ponownie (`--force`).

### Domena, stare adresy (aliasy) i warianty ścieżek

`gsmm guide aliasy` — Jak opisać stare adresy, żeby po przełączeniu klienci działali bez zmian.

Klienci (QGIS, aplikacje, inne serwisy) mają zapisane stare adresy, np. `https://mapy.gmina.pl/geoserver/wms`.
Po przełączeniu DNS te adresy mają prowadzić na nową platformę przez proxy.

#### Domena docelowa

Nowa, główna nazwa, np. `gis.gmina.pl` — sama nazwa hosta.

#### Aliasy

Każdy stary adres to linia: `host [źródło|auto] [ścieżki]`:

    mapy.gmina.pl gs-portal
    portal.gmina.pl auto /geoserver,/

- źródło — który stary serwer obsługiwał adres (`auto` — ustalane z DNS);
- ścieżki — pod jakimi prefiksami klienci wołają usługi; domyślnie `/geoserver` i `/`.

#### Skąd wziąć warianty ścieżek

Analiza logów (etap 4), kolumna „Warianty ścieżek”: np. `/geoserver ×9500`, `/ ×120` (klienci wołają `/wms`
bez prefiksu), `/geoserver/drogi ×40` (usługi wirtualne workspace — działają w ramach `/geoserver`).

#### Sprawdzenie

Etap 14: test aliasów (F5) przez proxy — każdy alias × ścieżka z nagłówkiem Host, przed zmianą DNS.

### Konfiguracja proxy (nginx)

`gsmm guide proxy-nginx` — Wygenerowana konfiguracja, wdrożenie na serwerze proxy i proxyBaseUrl.

Etap 14 → F3 zapisuje i pokazuje `reports/nginx-gsmm.conf` (CLI: `gsmm proxy PROJEKT`): domena docelowa i
aliasy, ścieżki `/geoserver/…` i bez prefiksu (`/wms`, `/wfs`, `/gwc`…), przekierowanie http → https,
nagłówki `X-Forwarded-*`.

#### Wdrożenie (serwer proxy, Debian/Ubuntu)

    scp reports/nginx-gsmm.conf PROXY:/tmp/
    ssh PROXY
    sudo cp /tmp/nginx-gsmm.conf /etc/nginx/conf.d/gsmm.conf
    sudo nginx -t && sudo systemctl reload nginx

Uzupełnij ścieżki certyfikatów (`ssl_certificate`) dla domeny i aliasów.

#### proxyBaseUrl

Przycisk „proxyBaseUrl” (CLI: `gsmm cutover PROJEKT --apply-proxy-settings`) ustawia w nowym GeoServerze
adresy z nagłówków — capabilities zawierają adres, przez który przyszedł klient (alias), a nie adres
wewnętrzny.

#### Test przed DNS

F5 w etapie 14 — podaj adres proxy; każdy alias × wariant ścieżki jest sprawdzany z nagłówkiem Host.

### Przełączenie DNS i plan powrotu

`gsmm guide przelaczenie` — Kolejność kroków w dniu przełączenia i jak bezpiecznie wrócić.

#### Przed dniem przełączenia

1. Weryfikacja (etap 12) bez błędów — różnice obrazów wyjaśnione.
2. Seed najważniejszych warstw (etap 13).
3. Proxy wdrożone, proxyBaseUrl ustawiony, test aliasów przez proxy OK (etap 14).
4. TTL rekordów DNS aliasów obniżony (np. do 300 s) dzień wcześniej — pozycja „dns_ttl”.
5. Zapisane obecne rekordy DNS — pozycja „rollback”.

#### Przełączenie

1. Zmiana rekordów DNS aliasów na adres proxy nowej platformy.
2. Po upływie TTL: test aliasów bez `--via` (przez prawdziwy DNS) i weryfikacja ponownie.
3. Odhacz „dns_switch” i „post_check”.

#### Plan powrotu

Stare serwery zostają nietknięte i włączone. Powrót = przywrócenie zapisanych rekordów DNS; po TTL klienci
wracają na stare serwery.

#### Raport

`reports/final.html` (etap 14, klawisz r; etap 12, F3) — checklista, plan, weryfikacja z obrazami różnic, aliasy, decyzje, archiwum.

### Różnice w weryfikacji stary ↔ nowy

`gsmm guide weryfikacja` — Co oznaczają wyniki i jak sprawdzić, czy różnica to problem.

Weryfikacja wysyła te same zapytania do starego i nowego serwera — anonimowo, jak klient.

#### Wyniki

- Capabilities: błąd — warstwy nie ma na nowym serwerze (sprawdź plan i publikację);
- GetMap: błąd — obrazy różnią się powyżej tolerancji; obrazy stary / nowy / różnica są w `reports/verify/`
  i raporcie końcowym;
- WFS: różna liczba obiektów — porównaj z wynikiem importu (etap 8).

#### Typowe przyczyny różnic obrazu

- inna wersja GeoServera rysuje etykiety lub wygładzanie nieco inaczej — zwykle niewielka różnica;
- brakujące czcionki na nowym serwerze (etykiety);
- kompresja stratna ortofotomap — drobna różnica na całym obrazie;
- inny styl po decyzji w konflikcie.

#### Tolerancja

CLI: `gsmm verify PROJEKT --tolerance 0.05` — dopuszcza większy udział zmienionych pikseli.

### Duże migracje — czas, miejsce, przerwanie i wznowienie

`gsmm guide duze-dane` — Jak planować migrację terabajtów danych i bezpiecznie ją przerywać.

#### Przed startem

- szacunek miejsca z próbką (etap 3, s) — miejsce na celu i pliki robocze;
- przepustowość łącza: przy konwersji „na celu” każdy plik przechodzi przez Twój komputer raz, „lokalnie” — dwa razy;
- zakres migracji — czy wszystko trzeba przenosić teraz.

#### Przerwanie

F8 (CLI: Ctrl+C) — kontrolowane zatrzymanie. Częściowe pliki (`*.gsmm-part`) są sprzątane lub nadpisywane.

#### Wznowienie

Uruchom ten sam etap ponownie — import i konwersja pomijają zadania ukończone, archiwum pomija pliki już
skopiowane, publikacja aktualizuje istniejące obiekty. Powtórka mimo to: `--force` (CLI).

#### Zmiana na źródle w trakcie

Ponów skan i inwentaryzację tego źródła, potem plan — zmienione pozycje zostaną wykonane ponownie,
niezmienione nie.

#### Długie operacje bez Twojego komputera

Uruchom gsmm na serwerze (dostęp `local` lub SSH z serwera) w `tmux` / `screen` — przerwanie sesji SSH nie
zatrzyma pracy.

### Pliki projektu — gdzie co jest

`gsmm guide pliki-projektu` — Katalog roboczy, project.yaml, baza stanu, raporty, logi.

Katalog roboczy: Windows `%LOCALAPPDATA%\gsmm`, Linux `~/.local/share/gsmm` (zmiana: `gsmm --home KATALOG`
albo zmienna `GSMM_HOME`). Projekt: `projects/<identyfikator>/`.

- `project.yaml` — konfiguracja (formularze zapisują tu; poprzednia wersja: `project.yaml.bak`);
- `state.db` — stan migracji (skany, decyzje, plan, zadania, historia);
- `decisions.yaml` — decyzje do przeglądu z zespołem;
- `reports/` — raporty: skan (CSV, JSON), `inventory.html`, `szacunek.html`, `plan.csv`, `final.html`,
  `nginx-gsmm.conf`, obrazy weryfikacji;
- `logs/gsmm.log` — log (hasła maskowane);
- `notes.md` — notatki projektu.

#### Kopia zapasowa

Skopiuj cały katalog projektu, gdy aplikacja jest zamknięta. Hasła są w magazynie haseł systemu, nie w
katalogu.

#### Kosz

Projekt usunięty z listy trafia do `trash/` w katalogu roboczym — przywrócenie: przenieś katalog z powrotem
do `projects/`.

### Praca w zespole

`gsmm guide zespol` — Kilka osób przy jednej migracji: wspólny katalog, decyzje, notatki.

#### Wspólny katalog roboczy

Katalog na dysku sieciowym (`gsmm --home \\serwer\gis\gsmm` albo `GSMM_HOME`). Gdy projekt jest otwarty
u innej osoby, aplikacja pokazuje ostrzeżenie (kto i od kiedy) — nie pracujcie w jednym projekcie naraz.

Hasła są w magazynie haseł każdej osoby — każdy ustawia je u siebie (pola haseł w formularzach albo
`gsmm secret set`).

#### Decyzje

`decisions.yaml` w katalogu projektu — można przeglądać i zmieniać (np. w repozytorium), a potem wczytać:
`gsmm conflicts PROJEKT --import decisions.yaml`.

#### Notatki i historia

Menu Projekt → Notatki (`notes.md`) — ustalenia, terminy, kontakty. Stan projektu (F2) — historia zdarzeń.

#### Kopia projektu

F6 na liście projektów (CLI: `gsmm copy`) — nowy projekt z tą samą konfiguracją, bez stanu migracji, np. do
próby na kopii serwerów.

### Aktualizacja programu

`gsmm guide aktualizacja` — Sprawdzanie nowych wersji, instalacja i praca bez dostępu do internetu.

Menu Pomoc → Aktualizacja programu albo `gsmm update`. Program pobiera plik dla swojego sposobu instalacji,
sprawdza sumę SHA-256 i przekazuje podmianę osobnemu procesowi. Projekty i stan migracji zostają bez zmian.

#### Automatyczne sprawdzanie

Przy starcie aplikacji — najwyżej raz na dobę, w tle. Wyłączenie: w oknie aktualizacji (W),
`gsmm update --auto off` albo zmienna `GSMM_NO_UPDATE_CHECK=1`.

#### Sieć bez internetu

Kopia wydań w sieci firmowej: zmienna `GSMM_UPDATE_URL` z adresem JSON w formacie GitHub API
(`releases/latest`). Albo ręcznie: zainstaluj nowszą wersję tak samo jak pierwszą (bez odinstalowywania).

#### Wersja

    gsmm --version

### Diagnostyka — gdy coś nie działa

`gsmm guide diagnostyka` — gsmm doctor, logi, komunikaty i co wysłać przy zgłoszeniu błędu.

#### Środowisko

    gsmm doctor

(menu Pomoc → Diagnostyka środowiska) — instalacja, katalog roboczy, ssh, GDAL / Docker, magazyn haseł,
terminal. Każda pozycja z uwagą ma podpowiedź, co zrobić.

#### Komunikaty

Ctrl+L — wszystkie komunikaty tej sesji (powiadomienia znikają po chwili). Stan projektu (F2) — historia.

#### Połączenie ze źródłem

Etap 1, F5 — każdy krok testu ma wynik i opis. W terminalu:

    ssh -v SERWER hostname

pokazuje szczegóły logowania.

#### Zgłoszenie błędu

Przy nieoczekiwanym błędzie program zapisuje szczegóły w `logs/gsmm.log` projektu (albo `logs/bledy.log` w
katalogu roboczym) i podaje ścieżkę. Dołącz ten plik — hasła są w nim maskowane.

## Formularze — opisy pól

### Źródło (etap 1: Dodaj źródło / F4)

#### Identyfikator

Krótka nazwa starego GeoServera w tym projekcie — pojawia się w tabelach, raportach, decyzjach i nazwach plików (np. katalog archiwum sierot).

Wybierz nazwę, która od razu mówi, który to serwer: `gs-portal`, `portal-stary`, `mapy-gmina`. Dozwolone: małe litery bez polskich znaków, cyfry, `-` i `_`; do 63 znaków; nie może to być nazwa zarezerwowana w Windows (`con`, `nul`, `aux`, `com1`…).

Identyfikatora nie da się zmienić po utworzeniu źródła — wyniki testów, skanów, inwentaryzacji i decyzje są do niego przypisane. Inną nazwę daje usunięcie źródła i dodanie nowego (historia zaczyna się od nowa).

Domyślnie: brak — wymagane.

#### Dostęp

Jak program dostaje się do plików i konfiguracji starego GeoServera: przez SSH z tego komputera albo bezpośrednio, gdy gsmm działa na tym samym serwerze.

`ssh` — typowy przypadek: gsmm na Twoim komputerze, stary serwer w sieci. Wymaga pola „Host SSH” i logowania kluczem (poradnik „Klucz SSH”).

`local` — gsmm uruchomiony na starym serwerze (np. przez SSH w terminalu). Pola SSH są wtedy ignorowane; data_dir trzeba podać ręcznie albo wskazać kontener Dockera (automatyczne wykrycie wymaga SSH lub Dockera).

Źródła są tylko czytane — program nie zmienia na nich niczego w żadnym trybie.

Domyślnie: ssh. Poradnik: [Klucz SSH — logowanie bez hasła](#klucz-ssh--logowanie-bez-hasła).

#### Host SSH

Adres starego serwera do połączenia SSH: nazwa DNS, adres IP albo alias z pliku `~/.ssh/config`.

Przykłady: `10.0.0.21`, `gis-stary.urzad.local`, `gs-stary` (alias). Alias z `~/.ssh/config` jest najwygodniejszy — użytkownik, port, klucz i serwer pośredni (ProxyJump) są wtedy w jednym miejscu, a te same ustawienia działają w zwykłym `ssh gs-stary`.

Sprawdzenie w terminalu: `ssh gs-stary hostname` musi zadziałać bez pytania o hasło (przy kluczu SSH). Wymagane przy dostępie `ssh`; przy `local` zostaw puste.

Domyślnie: brak — wymagane przy dostępie ssh. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Port SSH

Port serwera SSH na starym serwerze.

Zmieniaj tylko, gdy serwer nasłuchuje na innym porcie niż 22 (np. `2222`). Przy porcie 22 program nie przekazuje go do ssh — działa wtedy `Port` z wpisu w `~/.ssh/config` (alias hosta).

Domyślnie: 22. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Użytkownik SSH

Konto, na które program loguje się przez SSH.

Puste — użytkownik z `~/.ssh/config` (wpis `User`), a bez niego — Twoje konto na tym komputerze. Konto musi móc czytać data_dir i katalogi danych; gdy pliki należą do roota (np. wolumeny Dockera), ustaw „Uprawnienia: sudo”.

Domyślnie: z ~/.ssh/config albo Twój login. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Opcje ssh

Dodatkowe opcje polecenia ssh, dopisywane do każdego połączenia z tym serwerem.

Typowe:
- `-i ~/.ssh/klucz_geo` — klucz w innym pliku niż domyślny,
- `-o ProxyJump=bastion` — serwer dostępny tylko przez serwer pośredni,
- `-o StrictHostKeyChecking=accept-new` — zaufaj kluczowi serwera przy pierwszym połączeniu (potem kontrola jak zwykle).

Wartości ze spacjami ujmij w cudzysłów. Zamiast opcji tutaj można dodać wpis w `~/.ssh/config` — wtedy działają też w zwykłym terminalu.

Domyślnie: brak. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Hasło SSH

Hasło do konta SSH — NIEZALECANE: tylko gdy na serwerze nie da się dodać klucza SSH.

Hasło trafia do systemowego magazynu haseł (Windows Credential Manager, Keychain, Secret Service), a w `project.yaml` zostaje tylko referencja. Każda operacja loguje się osobno — jest wolniej, a kilka błędnych prób może zablokować Twój adres (fail2ban). Test połączenia pokazuje ostrzeżenie.

Wymaga klienta OpenSSH 8.4 lub nowszego (`gsmm doctor` pokazuje wersję). Puste pole — bez zmian; nowa wartość — zastępuje hasło; sam znak `-` — usuwa hasło z konfiguracji (np. po przejściu na klucz).

Domyślnie: brak — logowanie kluczem. Poradnik: [Klucz SSH — logowanie bez hasła](#klucz-ssh--logowanie-bez-hasła).

#### Uprawnienia

Jak program czyta pliki, do których zwykłe konto nie ma dostępu.

- `none` — wszystko czytane prawami konta SSH; wystarcza, gdy data_dir i dane są czytelne dla tego konta.
- `sudo` — odczyt przez `sudo` (bez hasła albo z hasłem z pola „Hasło sudo”); potrzebne, gdy pliki należą do roota lub Tomcata, i zawsze przy wolumenach Dockera.
- `docker-exec` — polecenia wykonywane wewnątrz kontenera (`docker exec`); wymaga nazwy kontenera.

Uprawnienia są używane tylko do odczytu. Test źródła (F5) sprawdza, czy działają.

Domyślnie: sudo (nowe źródło). Poradnik: [sudo — odczyt plików należących do roota](#sudo--odczyt-plików-należących-do-roota).

#### Hasło sudo

Hasło sudo na starym serwerze — tylko gdy `sudo` wymaga hasła, a nie da się skonfigurować sudo bez hasła.

Bez hasła program używa `sudo -n` (bez pytania). Gdy test kończy się „a password is required”: albo dodaj regułę sudo bez hasła (poradnik „sudo”), albo wpisz tu hasło — trafi do magazynu haseł systemu, a do sudo jest przekazywane przez standardowe wejście, nigdy w poleceniu.

Puste pole — bez zmian; sam znak `-` — usuwa hasło z konfiguracji.

Domyślnie: brak — sudo -n. Poradnik: [sudo — odczyt plików należących do roota](#sudo--odczyt-plików-należących-do-roota).

#### Kontener Dockera

Nazwa kontenera, w którym działa stary GeoServer — gdy GeoServer jest w Dockerze.

Nazwę pokazuje `docker ps` na serwerze (kolumna NAMES), np. `geoserver` albo `gis_geoserver_1`. Program odczyta z `docker inspect` wersję, zmienną `GEOSERVER_DATA_DIR`, wolumeny i mapowanie ścieżek kontener → host, więc data_dir i katalogi danych znajdzie sam.

Puste — GeoServer zainstalowany bezpośrednio (Tomcat, Jetty). Pliki wolumenów należą zwykle do roota: ustaw „Uprawnienia: sudo”.

Domyślnie: brak — bez Dockera. Poradnik: [GeoServer w Dockerze](#geoserver-w-dockerze).

#### Wersja GeoServera

Wersja starego GeoServera, jaką znasz z dokumentacji — do porównania z wersją wykrytą przez program.

Zwykle zostaw puste: test źródła wykrywa wersję z obrazu Dockera albo pliku `gs-main-*.jar` działającej aplikacji (Tomcat, Jetty), a gdy to się nie uda — z dysku. Wpisz, gdy wykrycie się nie udaje — wersja wpływa na odczyt formatów konfiguracji (obsługiwane 2.5–2.26). Różnica między wpisaną a wykrytą daje ostrzeżenie w teście.

Domyślnie: puste — wykrywana.

#### Katalog data_dir

Katalog konfiguracji GeoServera (data_dir) na starym serwerze: tam są workspace, store, warstwy, style.

`auto` (puste) — program szuka sam: wolumen Dockera, `GEOSERVER_DATA_DIR` procesu Javy (argumenty i środowisko), `web.xml` i konteksty Tomcata, wyszukanie `global.xml` na dyskach (też `/data`). Gdy znajdzie kilka katalogów (np. stare kopie), test (F5) pokazuje je z prawdopodobieństwem, datą zmiany konfiguracji i rozmiarem — wybrany trafia do tego pola. Ręcznie wpisz ścieżkę, gdy nic nie znajduje, np. `/opt/geoserver/data_dir` lub `/var/lib/tomcat9/webapps/geoserver/data`. Gdy wpisana ścieżka nie zawiera konfiguracji GeoServera, test i tak szuka i daje wybór spośród znalezionych.

Przy dostępie `local` bez Dockera ścieżka jest wymagana.

Domyślnie: auto. Poradnik: [Jak znaleźć data_dir i katalogi danych](#jak-znaleźć-data_dir-i-katalogi-danych).

#### Katalogi danych

Katalogi z danymi (Shapefile, GeoTIFF…) przeszukiwane w skanie plików — jeden katalog na linię.

Podaj katalogi, w których leżą pliki używane przez warstwy, np. `/data/gis` i `/srv/ortofoto`. Dane wewnątrz data_dir skanowane są zawsze. Puste — tylko data_dir.

Test źródła (F5) czyta ścieżki plików ze store'ów i proponuje katalogi z plikami warstw poza data_dir (np. `/data/FlyingInspector`) — zaznaczone trafiają do tego pola. Później to samo pokaże inwentaryzacja jako „odwołania poza skanem”. Za szeroko (np. `/`): skan trwa dłużej i liczy pliki niezwiązane z GeoServerem jako sieroty.

Domyślnie: puste — tylko data_dir. Poradnik: [Jak znaleźć data_dir i katalogi danych](#jak-znaleźć-data_dir-i-katalogi-danych).

#### Pomijane katalogi

Katalogi pomijane w skanie plików — nazwy lub wzorce glob, jeden na linię.

Nazwa bez `/` pomija katalog o tej nazwie na każdym poziomie (np. `cache`, `.snapshot`); wzorzec ze `/` jest liczony względem katalogu danych (np. `archiwum/2015`). Glob: `*` dowolny ciąg, `?` jeden znak.

Pomijaj kopie zapasowe, migawki i katalogi systemowe. Pliki w pominiętych katalogach nie trafią do statystyk ani listy sierot.

Domyślnie: lost+found, .Trash-*.

#### Dodatkowe katalogi cache GWC

Dodatkowe katalogi z kaflami GeoWebCache — tylko do pomiaru rozmiaru starego cache (etap 4).

Cache w data_dir (`gwc/`) i blobstore'y z konfiguracji GeoServera program znajduje sam. Dopisz katalogi spoza nich, np. `/data/cache` czy `/mnt/kafle`. Kafle nie są kopiowane — na nowym serwerze odbuduje je seed (etap 13); rozmiar starego cache ustala kolejność seedu.

Domyślnie: brak.

#### Adres starego GeoServera

Adres starego GeoServera w przeglądarce — do weryfikacji stary ↔ nowy (etap 12).

Np. `https://mapy.example.com/geoserver`. Weryfikacja wysyła te same zapytania (GetCapabilities, GetMap, WFS) do starego i nowego serwera i porównuje odpowiedzi — anonimowo, jak klient. Puste — stary serwer jest odpytywany przez alias przypisany do źródła (sekcja „Domena i aliasy” w celu migracji).

Domyślnie: brak.

#### Logi dostępowe

Logi dostępowe serwera WWW do analizy użycia: `auto`, `off` albo ścieżki (jedna na linię).

`auto` — program szuka logów nginx, Apache i Tomcata w typowych miejscach (`/var/log/nginx`, `/var/log/apache2`, `/var/log/httpd`, `logs/` Tomcata), także spakowanych `.gz`. Podaj ścieżki, gdy logi są gdzie indziej — wzorce glob działają, np. `/var/log/proxy/*access*`. `off` — bez analizy logów.

Analiza pokazuje, jakimi adresami klienci wołają serwer, najczęściej używane warstwy i parametry logowania w adresach. Hasła i klucze z adresów nie są zapisywane.

Domyślnie: auto. Poradnik: [Logi dostępowe — gdzie są i co dają](#logi-dostępowe--gdzie-są-i-co-dają).

#### Konwersja rastrów

Gdzie konwertować rastry tego źródła do COG — wyjątek od ustawienia w celu migracji.

„jak w celu” — obowiązuje ustawienie z Cel migracji → Konwersja. „na celu” — plik płynie źródło → Twój komputer → serwer docelowy i tam jest konwertowany (przez Twoje łącze raz). „lokalnie” — konwersja na Twoim komputerze, każdy plik przechodzi przez łącze dwa razy.

Wyjątek ma sens np. dla źródła w tej samej sieci co Twój komputer, gdy serwer docelowy nie ma GDAL.

Domyślnie: jak w celu. Poradnik: [GDAL — lokalnie czy w Dockerze](#gdal--lokalnie-czy-w-dockerze).

### Cel migracji — GeoServer (etap 6: F4)

#### Adres GeoServera

Adres nowego GeoServera — tu program publikuje warstwy przez REST i wykonuje weryfikację.

Pełny adres aplikacji, bez `/rest` na końcu, np. `http://10.0.0.10:8080/geoserver` albo `https://gis-nowy.example.pl/geoserver`. Może to być adres wewnętrzny — klienci po przełączeniu będą korzystać z domeny i aliasów przez proxy.

Sprawdzenie w przeglądarce: adres + `/web` otwiera panel GeoServera.

Domyślnie: brak — wymagany do publikacji. Poradnik: [HTTPS i certyfikaty](#https-i-certyfikaty).

#### Adres techniczny

Zapasowy adres techniczny nowego GeoServera — używany, gdy „Adres GeoServera” jest pusty.

Zwykle zostaw puste i wypełnij „Adres GeoServera”. Pole przydaje się w projektach przenoszonych z plików `project.yaml`, gdzie adres podano w tej sekcji.

Domyślnie: brak.

#### Wersja docelowa

Wersja nowego GeoServera — informacyjnie: w podsumowaniu celu migracji i w raportach.

Wpisz wersję serwera docelowego, np. `2.26` lub `3.1`. Wersję pokazuje panel GeoServera (strona „O GeoServerze”) albo adres `…/geoserver/rest/about/version`. Pole nie zmienia sposobu publikacji.

Domyślnie: 3.1.

#### Administrator

Konto administratora nowego GeoServera używane przez REST.

Konto musi mieć rolę ADMIN — publikacja tworzy workspace, store, style, warstwy, grupy i blobstore'y. Na czas migracji można założyć osobne konto i usunąć je po przełączeniu.

Domyślnie: admin.

#### Hasło administratora

Hasło administratora nowego GeoServera (z pola „Administrator”).

Trafia do systemowego magazynu haseł; w `project.yaml` zostaje referencja `keyring:…`. Domyślne hasło świeżej instalacji GeoServera (`geoserver`) zmień przed udostępnieniem serwera.

Puste pole — bez zmian; sam znak `-` — usuwa hasło z konfiguracji.

Domyślnie: brak — wymagane do publikacji. Poradnik: [Hasła — magazyn haseł, zmienne środowiskowe, skrypty](#hasła--magazyn-haseł-zmienne-środowiskowe-skrypty).

#### Weryfikuj certyfikat TLS

Czy sprawdzać certyfikat HTTPS nowego GeoServera.

Zostaw włączone. Wyłącz tylko dla adresu https z certyfikatem, którego system nie zna (certyfikat wewnętrzny, samopodpisany) i tylko na czas migracji — bez sprawdzania ktoś w sieci mógłby podsłuchać hasło administratora. Lepiej: dodaj certyfikat urzędu do zaufanych w systemie albo użyj adresu wewnętrznego http w zaufanej sieci.

Domyślnie: włączone. Poradnik: [HTTPS i certyfikaty](#https-i-certyfikaty).

#### Limit czasu zapytań [s]

Ile sekund czekać na odpowiedź nowego GeoServera na jedno zapytanie.

Domyślne 120 s wystarcza w większości przypadków. Zwiększ (np. do 600), gdy publikacja dużych mozaik albo grup kończy się przekroczeniem czasu — GeoServer przy pierwszym dostępie buduje indeksy.

Domyślnie: 120.

### Cel migracji — PostGIS (etap 6: F4)

#### Host

Serwer bazy PostGIS, do której trafią warstwy wektorowe (Shapefile → tabele).

Adres widziany z Twojego komputera — import wektorów łączy się z bazą stąd. Np. `10.0.0.12` albo `db.gis.local`. Gdy GeoServer widzi bazę pod innym adresem (np. nazwa usługi w Docker Compose), wpisz go w „Host widziany przez GeoServer”.

Port 5432 musi być dostępny z Twojego komputera (zapora, `pg_hba.conf`).

Domyślnie: brak — wymagany do planu. Poradnik: [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym).

#### Port

Port PostgreSQL na serwerze bazy.

Zmieniaj tylko przy niestandardowym porcie lub tunelu SSH (np. `15432`).

Domyślnie: 5432. Poradnik: [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym).

#### Baza

Nazwa bazy danych z rozszerzeniem PostGIS.

Baza musi istnieć i mieć `CREATE EXTENSION postgis`. Program tworzy w niej schematy i tabele, nie tworzy samej bazy.

Domyślnie: brak — wymagana do planu. Poradnik: [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym).

#### Użytkownik

Użytkownik bazy, którym program importuje dane i którym będzie się łączył GeoServer.

Potrzebuje prawa tworzenia schematów i tabel w bazie (np. właściciel bazy). Ten sam użytkownik trafia do konfiguracji store'a PostGIS w nowym GeoServerze.

Domyślnie: brak. Poradnik: [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym).

#### Hasło

Hasło użytkownika bazy PostGIS.

Trafia do magazynu haseł systemu; do `ogr2ogr` jest przekazywane przez zmienną `PGPASSWORD`, nigdy w poleceniu. Przy publikacji trafia też do konfiguracji store'a w nowym GeoServerze (tam przechowuje je GeoServer).

Puste pole — bez zmian; sam znak `-` — usuwa hasło z konfiguracji.

Domyślnie: brak. Poradnik: [Hasła — magazyn haseł, zmienne środowiskowe, skrypty](#hasła--magazyn-haseł-zmienne-środowiskowe-skrypty).

#### Schematy

Jak rozłożyć tabele w bazie: osobny schemat na każdy workspace GeoServera albo wszystko w jednym.

„schemat per workspace” (zalecane) — warstwy workspace `drogi` trafią do schematu `drogi`; nazwy tabel z różnych workspace się nie zderzają, a uprawnienia można nadawać per schemat. „jeden schemat” — wszystkie tabele w schemacie z pola niżej; kolizje nazw dostają sufiks `_2`.

Domyślnie: schemat per workspace. Poradnik: [PostGIS na serwerze docelowym](#postgis-na-serwerze-docelowym).

#### Nazwa schematu (jeden schemat)

Schemat dla wszystkich tabel — tylko przy strategii „jeden schemat”.

Np. `gis` albo `public`. Przy „schemat per workspace” pole nie ma znaczenia.

Domyślnie: public.

#### Host widziany przez GeoServer

Adres bazy widziany przez nowy GeoServer — gdy różni się od adresu z pola „Host”.

Typowe przy Docker Compose: Ty łączysz się z bazą przez `10.0.0.12`, a GeoServer w tej samej sieci Dockera przez nazwę usługi `postgis` lub `db`. Ten adres trafi do konfiguracji store'ów PostGIS w GeoServerze. Puste — jak „Host”.

Domyślnie: puste — jak Host. Poradnik: [Host bazy widziany przez GeoServer (Docker Compose)](#host-bazy-widziany-przez-geoserver-docker-compose).

#### Port widziany przez GeoServer

Port bazy widziany przez nowy GeoServer — gdy różni się od portu z pola „Port”.

Np. baza wystawiona na zewnątrz jako 15432, a w sieci Dockera dostępna na 5432. Puste — jak „Port”.

Domyślnie: puste — jak Port. Poradnik: [Host bazy widziany przez GeoServer (Docker Compose)](#host-bazy-widziany-przez-geoserver-docker-compose).

### Cel migracji — Serwer, magazyn (etap 6: F4)

#### Dostęp do serwera docelowego

Jak program dostaje się do serwera docelowego: przez SSH albo lokalnie (gsmm uruchomiony na nim).

Serwer docelowy jest potrzebny do zapisu plików: rastrów COG, archiwum sierot i plików roboczych konwersji. `ssh` — typowo; `local` — gsmm działa na serwerze docelowym.

Domyślnie: ssh. Poradnik: [Klucz SSH — logowanie bez hasła](#klucz-ssh--logowanie-bez-hasła).

#### Host SSH

Adres serwera docelowego do połączenia SSH: nazwa, IP albo alias z `~/.ssh/config`.

Serwer, na którym będą leżeć pliki rastrów COG (zwykle ten, na którym działa nowy GeoServer, albo serwer plików, który GeoServer montuje). Sprawdzenie: `ssh <adres> hostname` bez pytania o hasło.

Domyślnie: brak. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Port SSH

Port SSH serwera docelowego.

Zmieniaj tylko, gdy SSH nie nasłuchuje na 22. Przy 22 działa `Port` z `~/.ssh/config`.

Domyślnie: 22. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Użytkownik SSH

Konto SSH na serwerze docelowym.

Konto musi móc pisać do katalogu rastrów COG i archiwum sierot (albo mieć sudo bez hasła — zob. „Uprawnienia”). Puste — z `~/.ssh/config` albo Twój login.

Domyślnie: z ~/.ssh/config albo Twój login. Poradnik: [Alias w ~/.ssh/config](#alias-w-sshconfig).

#### Hasło SSH

Hasło SSH do serwera docelowego — NIEZALECANE, tylko gdy nie da się dodać klucza SSH.

Jak hasło SSH źródła: zapis w magazynie haseł systemu, każda operacja loguje się osobno, błędne hasła mogą zablokować adres. Wymaga OpenSSH 8.4+. Sam znak `-` — usuwa hasło z konfiguracji.

Domyślnie: brak — logowanie kluczem. Poradnik: [Klucz SSH — logowanie bez hasła](#klucz-ssh--logowanie-bez-hasła).

#### Uprawnienia

Jak program zapisuje pliki na serwerze docelowym, gdy konto nie ma prawa zapisu.

- `none` — zapis prawami konta SSH (najprościej: daj kontu prawo zapisu do katalogu rastrów).
- `sudo` — zapis przez `sudo -n`: wymaga sudo bez hasła dla tego konta (formularz nie ma pola hasła sudo serwera docelowego).
- `docker-exec` — polecenia w kontenerze.

Domyślnie: none. Poradnik: [sudo — odczyt plików należących do roota](#sudo--odczyt-plików-należących-do-roota).

#### GDAL na celu

Skąd wziąć GDAL do konwersji COG na serwerze docelowym.

`auto` — GDAL zainstalowany na serwerze, a gdy go nie ma — kontener Dockera z obrazem GDAL. `local` — tylko GDAL na serwerze (`gdal_translate` w PATH). `docker` — zawsze kontener (wymaga Dockera i dostępu do rejestru obrazów przy pierwszym użyciu).

Domyślnie: auto. Poradnik: [GDAL — lokalnie czy w Dockerze](#gdal--lokalnie-czy-w-dockerze).

#### Katalog rastrów COG

Katalog na serwerze docelowym, do którego trafią rastry po konwersji do COG.

Np. `/data/geoserver/rasters`. Program tworzy w nim podkatalogi per workspace i store. Potrzeba miejsca: zobacz szacunek (etap 3, s). Pliki robocze konwersji trafiają do `.gsmm-staging` w tym katalogu.

Wymagany do budowy planu.

Domyślnie: brak — wymagany do planu. Poradnik: [Katalog rastrów COG i blobstore GWC](#katalog-rastrów-cog-i-blobstore-gwc).

#### Ten katalog w GeoServerze

Ten sam katalog rastrów, ale tak, jak widzi go nowy GeoServer — gdy GeoServer działa w kontenerze.

Przykład: na hoście `/data/geoserver/rasters`, a w kontenerze zamontowany jako `/opt/rasters`. Wtedy tu wpisz `/opt/rasters` — ta ścieżka trafi do konfiguracji store'ów rastrowych. Puste — ścieżka jak na hoście.

Domyślnie: puste — jak katalog rastrów. Poradnik: [Katalog rastrów COG i blobstore GWC](#katalog-rastrów-cog-i-blobstore-gwc).

#### Blobstore GWC

Blobstore'y GeoWebCache (miejsca na kafle) do utworzenia na nowym serwerze — jeden na linię.

Format linii: `id ścieżka [domyślny]`, np. `kafle /data/gwc domyślny`. Ścieżka jak widzi ją GeoServer. Warstwom przypisywany jest blobstore oznaczony `domyślny`. Puste — kafle w domyślnym miejscu GeoServera (`data_dir/gwc`).

Kafle zajmują dużo miejsca — warto je trzymać na osobnym dysku.

Domyślnie: brak — domyślne miejsce GeoServera. Poradnik: [Katalog rastrów COG i blobstore GWC](#katalog-rastrów-cog-i-blobstore-gwc).

### Cel migracji — Konwersja (etap 6: F4)

#### Konwersja rastrów

Gdzie wykonywać konwersję rastrów do COG: na serwerze docelowym czy na Twoim komputerze.

„na serwerze docelowym” (zalecane) — plik płynie źródło → Twój komputer → serwer docelowy i tam jest konwertowany; przez Twoje łącze przechodzi raz. Wymaga GDAL na serwerze albo Dockera.

„lokalnie” — pobranie, konwersja u Ciebie, wysłanie; każdy plik przechodzi przez łącze dwa razy i potrzebne jest lokalne miejsce (pliki równolegle × 2 × największy plik). Przed startem program pokazuje szacunek i prosi o potwierdzenie.

Domyślnie: na serwerze docelowym. Poradnik: [GDAL — lokalnie czy w Dockerze](#gdal--lokalnie-czy-w-dockerze).

#### Katalog roboczy konwersji lokalnej

Katalog na Twoim komputerze na pliki robocze konwersji lokalnej.

Wymagany tylko dla konwersji „lokalnie”. Wybierz dysk z dużą ilością miejsca, np. `D:\gsmm-staging`. Pliki są usuwane po wysłaniu i weryfikacji.

Domyślnie: brak — wymagany przy konwersji lokalnej.

#### Plików równolegle

Ile plików rastrowych konwertować jednocześnie.

Więcej = szybciej, ale większe obciążenie serwera i łącza oraz więcej miejsca roboczego. Zwiększaj ostrożnie (3–4) na mocnym serwerze z szybkimi dyskami.

Domyślnie: 2.

#### Kompresja COG

Kompresja plików COG dla rastrów (wszystkich, z wyjątkiem ortofotomap, gdy niżej wybrano osobną).

- DEFLATE (zalecane) — bezstratna, działa wszędzie.
- ZSTD — bezstratna, zwykle szybsza i nieco mniejsza; przed wyborem sprawdź, czy nowy GeoServer ją czyta (weryfikacja GetMap w etapie 12 to pokaże).
- LZW — bezstratna, starsza, większe pliki.
- JPEG / WEBP — stratne, tylko dla 8-bit RGB; dla ortofotomap lepiej ustawić „Kompresja ortofotomap”.

Ile która da na Twoich danych: szacunek miejsca z próbką (etap 3, s).

Domyślnie: DEFLATE. Poradnik: [Kompresja COG — rastry i ortofotomapy](#kompresja-cog--rastry-i-ortofotomapy).

#### Kompresja ortofotomap

Osobna, stratna kompresja dla ortofotomap (8-bit RGB bez wartości nodata).

JPEG — zwykle ok. 10× mniej miejsca niż DEFLATE przy niewidocznej różnicy na mapie. WEBP — podobnie, obsługuje też kanał przezroczystości (RGBA). DEM, mapy klasyfikacji i rastry z nodata zostają z kompresją bezstratną z pola wyżej.

„jak pozostałe rastry” — ortofotomapy dostają tę samą kompresję co reszta.

Domyślnie: jak pozostałe rastry. Poradnik: [Kompresja COG — rastry i ortofotomapy](#kompresja-cog--rastry-i-ortofotomapy).

#### Jakość JPEG / WEBP (1–100)

Jakość kompresji JPEG / WEBP ortofotomap: 1 (najmniejsze pliki) – 100 (najlepsza jakość).

75 to wartość domyślna GDAL — dobry kompromis. 85–90 dla ortofotomap oglądanych w dużym powiększeniu; poniżej 60 widać artefakty na krawędziach budynków i dróg.

Domyślnie: 75. Poradnik: [Kompresja COG — rastry i ortofotomapy](#kompresja-cog--rastry-i-ortofotomapy).

#### Bez kompresji stratnej

Warstwy 8-bit RGB, które mają zostać bezstratne mimo kompresji ortofotomap — wzorce, jeden na linię.

Np. skany map papierowych, gdzie JPEG rozmywa napisy i cienkie linie: `Mapy:skan_*`, `archiwum:*`. Wzorzec glob dopasowuje nazwę `workspace:warstwa`.

Domyślnie: brak. Poradnik: [Kompresja COG — rastry i ortofotomapy](#kompresja-cog--rastry-i-ortofotomapy).

#### GDAL do importu wektorów

Skąd wziąć `ogr2ogr` (GDAL) do importu Shapefile do PostGIS na Twoim komputerze.

`auto` — GDAL zainstalowany lokalnie, a gdy go nie ma — kontener Dockera. `local` — tylko lokalny (`ogr2ogr` w PATH). `docker` — zawsze kontener (Docker Desktop na Windows). `gsmm doctor` pokazuje, co jest dostępne.

Domyślnie: auto. Poradnik: [GDAL — lokalnie czy w Dockerze](#gdal--lokalnie-czy-w-dockerze).

#### Zmieniaj nazwy kolumn (LAUNDER)

Czy zamieniać nazwy kolumn na „bezpieczne” dla PostgreSQL (małe litery, bez znaków specjalnych).

Wyłączone (zalecane) — nazwy kolumn jak w Shapefile, z wielkością liter. Style SLD, filtry CQL i zapytania WFS klientów odwołujące się do kolumn działają dalej bez zmian.

Włącz tylko, gdy po migracji będziesz pisać zapytania SQL ręcznie i chcesz uniknąć cudzysłowów — style i filtry trzeba wtedy poprawić.

Domyślnie: wyłączone.

#### Zachowaj pliki tymczasowe

Czy zostawić pobrane pliki Shapefile po imporcie (katalog roboczy na Twoim komputerze).

Wyłączone — pliki są usuwane po udanym imporcie i porównaniu. Włącz do diagnozy problemów z kodowaniem znaków czy geometrią.

Domyślnie: wyłączone.

### Cel migracji — Domena i aliasy (etap 6: F4)

#### Domena docelowa

Docelowa nazwa nowej platformy, np. `gis.example.pl` — sama nazwa hosta, bez `https://` i ścieżki.

Używana w konfiguracji proxy nginx i w checkliście przełączenia. Wymagana dopiero w ostatnim etapie (przełączenie) — wcześniej można ją zostawić pustą.

Domyślnie: brak — wymagana do przełączenia. Poradnik: [Domena, stare adresy (aliasy) i warianty ścieżek](#domena-stare-adresy-aliasy-i-warianty-ścieżek).

#### Stare adresy (aliasy)

Stare adresy, pod którymi klienci łączą się ze starymi GeoServerami — po przełączeniu mają działać dalej.

Linia: `host [źródło|auto] [ścieżki po przecinku]`, np.

    mapy.example.com gs-portal
    portal.gmina.pl auto /geoserver,/

„źródło” — które stare źródło obsługiwał ten adres (`auto` — ustalane z DNS). Ścieżki — pod jakimi prefiksami klienci wołają usługi (domyślnie `/geoserver` i `/`); analiza logów (etap 4) pokazuje, jakie warianty występują.

Domyślnie: brak — wymagane do przełączenia. Poradnik: [Domena, stare adresy (aliasy) i warianty ścieżek](#domena-stare-adresy-aliasy-i-warianty-ścieżek).

### Cel migracji — Sieroty, bezpieczeństwo (etap 6: F4)

#### Pliki-sieroty

Co zrobić z plikami-sierotami — danymi w katalogach, których nie używa żadna warstwa.

„archiwum” — kopia do archiwum z manifestem i sumami kontrolnymi (etap 10). „tylko raport” — lista w raportach, bez kopiowania. Źródła w obu przypadkach zostają nietknięte — usunięcie plików ze starego serwera to osobna decyzja administratora.

Domyślnie: archiwum. Poradnik: [Pliki-sieroty i archiwum](#pliki-sieroty-i-archiwum).

#### Archiwum

Gdzie zapisać archiwum sierot: na serwerze docelowym czy na Twoim komputerze.

„na serwerze docelowym” — przez SSH do katalogu z pola niżej. „lokalnie” — na dysk Twojego komputera (sprawdź miejsce: rozmiar sierot pokazuje inwentaryzacja).

Domyślnie: na serwerze docelowym. Poradnik: [Pliki-sieroty i archiwum](#pliki-sieroty-i-archiwum).

#### Katalog archiwum

Katalog archiwum sierot (na serwerze docelowym albo lokalnie, zależnie od pola wyżej).

Np. `/data/archiwum-gis` albo `E:\archiwum`. Układ w środku: `źródło/ścieżka względna`, plus `MANIFEST.csv` z sumami SHA-256. Wymagany przy akcji „archiwum”.

Domyślnie: brak. Poradnik: [Pliki-sieroty i archiwum](#pliki-sieroty-i-archiwum).

#### Pomijane w archiwum

Pliki pomijane w archiwum sierot — wzorce glob ścieżek, jeden na linię.

Np. `*.bak`, `*/tmp/*`, `*/stare_kopie/*`. Pominięte pliki zostają tylko na liście w raporcie.

Domyślnie: brak. Poradnik: [Pliki-sieroty i archiwum](#pliki-sieroty-i-archiwum).

#### Migruj użytkowników i role

Czy użytkownicy, role i reguły dostępu starych GeoServerów mają być przeniesione na nowy serwer.

Audyt bezpieczeństwa (konta, schematy haseł, reguły, parametry authkey w adresach) jest wykonywany zawsze. Włączenie zmienia wagę konfliktów bezpieczeństwa w etapie 5: ten sam użytkownik w kilku źródłach staje się ostrzeżeniem, a sprzeczne reguły dostępu — konfliktem blokującym, który trzeba rozstrzygnąć przed planem. Wyłączone — te różnice są tylko informacją.

Publikacja nie zakłada kont na nowym serwerze — konta i reguły przenosisz według decyzji z etapu 5 (panel GeoServera albo REST). Hasła i ich skróty nie są odczytywane ani zapisywane.

Domyślnie: wyłączone (tylko audyt).

### Zakres migracji (menu Projekt → Zakres migracji, etap 7: z)

#### Warstwy wektorowe (Shapefile → PostGIS)

Czy przenosić warstwy wektorowe (Shapefile → tabele PostGIS).

Odznacz, gdy wektory zostają na starych serwerach albo migrujesz je innym sposobem. Pominięte warstwy zostają na źródłach bez zmian i są widoczne w planie jako „poza zakresem”.

Domyślnie: zaznaczone. Poradnik: [Zakres migracji — które warstwy przenieść](#zakres-migracji--które-warstwy-przenieść).

#### Warstwy rastrowe (GeoTIFF, ortofotomapy, mozaiki → COG)

Czy przenosić warstwy rastrowe (GeoTIFF, ortofotomapy, mozaiki → COG).

Odznacz np. gdy ortofotomapy zostają na starym serwerze albo będą wgrane później. Uwaga: po zmianie DNS stare adresy prowadzą na nową platformę — pominięte warstwy nie będą tam dostępne.

Domyślnie: zaznaczone. Poradnik: [Zakres migracji — które warstwy przenieść](#zakres-migracji--które-warstwy-przenieść).

#### Tylko pasujące

Przenieś tylko warstwy pasujące do któregoś wzorca — jeden wzorzec na linię; puste = wszystkie.

Wzorzec dopasowuje nazwę warstwy (`drogi:*`, `ws:warstwa`), nazwę ze źródłem (`gs-portal/*`) albo ścieżkę pliku danych na źródle (`*.shp`, `*/2024/*`). Wielkość liter bez znaczenia; samo `.tif` oznacza `*.tif`.

Formularz od razu pokazuje skutek na ostatnim planie i na czerwono wzorce, które nic nie dopasowały (zwykle literówka).

Domyślnie: puste — wszystkie warstwy. Poradnik: [Zakres migracji — które warstwy przenieść](#zakres-migracji--które-warstwy-przenieść).

#### Pomiń pasujące

Pomiń warstwy pasujące do któregoś wzorca — wygrywa z „Tylko pasujące”.

Np. `*.tif` (wszystkie pliki TIFF), `orto:*` (cały workspace), `*/archiwum/*` (katalog). Pominięte warstwy zostają na źródłach i nie trafiają do archiwum sierot.

Domyślnie: brak. Poradnik: [Zakres migracji — które warstwy przenieść](#zakres-migracji--które-warstwy-przenieść).

### Projekt (menu Projekt → Ustawienia projektu)

#### Nazwa projektu

Nazwa projektu migracji — w nagłówku aplikacji, na liście projektów i w raportach.

Dowolny tekst, np. „Migracja serwisu mapowego powiatu 2026”. Zmiana nazwy nie zmienia identyfikatora ani katalogu projektu.

Domyślnie: brak — wymagana.

#### Opis

Opis projektu — dla zespołu: zakres, terminy, osoby kontaktowe.

Widoczny w stanie projektu (F2). Notatki robocze w trakcie migracji lepiej prowadzić w notatkach projektu (menu Projekt → Notatki).

Domyślnie: pusty.

### Nowy projekt (lista projektów: F7)

#### Nazwa

Nazwa nowego projektu migracji — dowolny tekst, np. „Migracja GIS produkcja 2026”.

Jeden projekt = jedna migracja: kilka starych GeoServerów scalanych w jedną nową platformę. Nazwę można później zmienić (Projekt → Ustawienia projektu).

Domyślnie: brak — wymagana.

#### Identyfikator (katalog)

Identyfikator projektu — nazwa katalogu w katalogu roboczym i argument poleceń `gsmm`.

Puste — generowany z nazwy (bez polskich znaków i spacji), np. „Migracja GIS 2026” → `migracja-gis-2026`. Dozwolone: małe litery, cyfry, `-`, `_`. Nie zmienia się po utworzeniu.

Domyślnie: generowany z nazwy.

## Etapy — tabele i liczby

### 1. Źródła

Lista starych GeoServerów i wynik ostatniego testu połączenia. Pod tabelą — kroki testu zaznaczonego źródła: połączenie, uprawnienia, narzędzia, Docker, data_dir, wersja, katalogi danych.

#### Źródła

- **ID** — identyfikator źródła (stały — przypisane są do niego wyniki i decyzje)
- **Dostęp** — `ssh` — przez SSH z tego komputera; `local` — gsmm działa na tym serwerze
- **Host** — adres lub alias SSH; „—” przy dostępie local
- **Uprawnienia** — `none`, `sudo` albo `docker-exec` — jak czytane są pliki niedostępne dla konta
- **Test** — wynik ostatniego testu połączenia (OK / BŁĄD) i jego data; szczegóły kroków pod tabelą
- **GeoServer** — wersja wykryta w teście (obraz Dockera, gs-main-*.jar) albo wpisana w źródle; „?” — nieznana
- **data_dir** — katalog konfiguracji GeoServera — wykryty w teście albo wpisany; „?” — jeszcze nieznany
- **Układ** — gdzie leżą dane względem konfiguracji: osobno, razem z danymi (w data_dir) albo wolumen Dockera
- **Dane** — katalogi danych z pola „Katalogi danych” (przeszukiwane w skanie); „—” — tylko data_dir

#### Liczby i oznaczenia

- **OK / BŁĄD** — wynik testu — każdy krok testu ma własny wynik (ok, uwaga, błąd) z opisem
- **uwaga przy kroku** — działa, ale coś wymaga uwagi, np. „kilka data_dir” — wskaż właściwy w źródle

#### Co dalej

Dodaj wszystkie źródła (Ins), przetestuj (F5) i popraw błędy. Gdy wszystkie mają OK — skan plików.

#### Poradniki

- Klucz SSH — logowanie bez hasła — menu Pomoc → Poradniki albo `gsmm guide klucz-ssh`
- Alias w ~/.ssh/config — menu Pomoc → Poradniki albo `gsmm guide ssh-config`
- sudo — odczyt plików należących do roota — menu Pomoc → Poradniki albo `gsmm guide sudo`
- GeoServer w Dockerze — menu Pomoc → Poradniki albo `gsmm guide docker`
- Jak znaleźć data_dir i katalogi danych — menu Pomoc → Poradniki albo `gsmm guide data-dir`
- Klucz serwera — pierwsze połączenie i „Host key verification failed” — menu Pomoc → Poradniki albo `gsmm guide pierwsze-polaczenie`

### 2. Skan plików

Ile plików i jakich danych jest na starych serwerach. Skan tylko czyta — nic nie zmienia na źródłach.

#### Skan plików — podsumowanie źródeł

- **Źródło** — identyfikator źródła; wiersz RAZEM sumuje wszystkie źródła
- **Pliki** — liczba plików w skanowanych katalogach (bez pominiętych i bez kafli GWC w data_dir)
- **Razem** — łączny rozmiar tych plików
- **Rastry** — rozmiar plików rastrowych (tif, ecw, jp2, img, asc, vrt…)
- **Wektory** — rozmiar danych wektorowych razem z plikami towarzyszącymi Shapefile (dbf, shx, prj, cpg, qix…)
- **Archiwa** — rozmiar archiwów (zip, gz, 7z, rar, tar…) — zwykle kopie, nieużywane przez GeoServer
- **Śmieci** — rozmiar kopii zapasowych i plików tymczasowych (bak, tmp, old, swp, Thumbs.db…)
- **Uwagi** — niedostępne ścieżki (brak uprawnień — zwykle potrzebne sudo), nazwy spoza UTF-8, niekompletne Shapefile (brak .shx lub .dbf); wszystkie pliki z problemami — klawisz p
- **Skan** — data zakończenia ostatniego skanu; „brak skanu” — uruchom F5

#### Rozszerzenia (zaznaczone źródło)

- **Rozszerzenie** — rozszerzenie pliku; „(brak)” — pliki bez rozszerzenia
- **Klasa** — rodzaj danych: raster, wektor, plik towarzyszący, obraz, CAD, QGIS, tabela, dokument, archiwum, śmieci, konfiguracja, cache, inne
- **Ilość** — liczba plików z tym rozszerzeniem
- **Rozmiar (GB)** — łączny rozmiar w gigabajtach

#### Liczby i oznaczenia

- **niedostępne** — ścieżki bez prawa odczytu — zwykle trzeba ustawić „Uprawnienia: sudo” w źródle
- **nie-UTF-8** — nazwy plików w starym kodowaniu (np. latin2) — zapisywane w surowej postaci, przenoszone
- **niekompletne shp** — Shapefile bez .shx lub .dbf — warstwa może nie działać już na starym serwerze

#### Co dalej

Sprawdź uwagi i rozszerzenia; potem inwentaryzacja. Raporty CSV (Excel) w katalogu reports projektu.

#### Poradniki

- Jak znaleźć data_dir i katalogi danych — menu Pomoc → Poradniki albo `gsmm guide data-dir`
- sudo — odczyt plików należących do roota — menu Pomoc → Poradniki albo `gsmm guide sudo`

### 3. Inwentaryzacja

Co jest skonfigurowane w każdym GeoServerze: warstwy, store, style, grupy, kafle, bezpieczeństwo — oraz które pliki są używane, a które to sieroty. Pod tabelą ustalenia zaznaczonego źródła.

#### Inwentaryzacja — podsumowanie źródeł

- **Źródło** — identyfikator źródła
- **Wersja** — wersja GeoServera odczytana z konfiguracji
- **Warstwy** — liczba warstw (opublikowanych zasobów)
- **Store** — liczba magazynów danych (pliki, katalogi, bazy, mozaiki)
- **Style** — liczba stylów SLD
- **Grupy** — liczba grup warstw
- **GWC** — liczba warstw z konfiguracją kafli GeoWebCache
- **Używane** — rozmiar plików danych używanych przez warstwy (z grafu warstwa → store → plik)
- **Sieroty** — rozmiar plików w katalogach danych, których nie używa żadna warstwa; wymaga skanu plików
- **Brak plików** — liczba plików wskazanych w konfiguracji, których nie ma na dysku — warstwa nie działa już na starym serwerze
- **Cache GWC** — rozmiar starego cache kafli (pomiar w etapie 4); „—” — nie mierzono
- **Ustalenia B/O/I** — liczba ustaleń: blokujące / ostrzeżenia / informacje — lista pod tabelą

#### Ustalenia (zaznaczone źródło)

- **Waga** — blokujące — trzeba usunąć przyczynę przed migracją; uwaga — sprawdź; info — do wiadomości
- **Obszar** — catalog — konfiguracja GeoServera; files — pliki danych; security — bezpieczeństwo
- **Dotyczy** — obiekt: warstwa, store, styl, plik, użytkownik
- **Opis** — co znaleziono i co z tym zrobić

#### Liczby i oznaczenia

- **sieroty** — pliki w katalogach danych nieużywane przez żadną warstwę — kandydaci do archiwum
- **brak plików** — konfiguracja wskazuje plik, którego nie ma — warstwa nie działa już na starym serwerze
- **odwołania poza skanem** — plik warstwy leży poza „Katalogami danych” źródła — dopisz katalog i powtórz skan
- **ustalenia B/O/I** — blokujące / ostrzeżenia / informacje

#### Co dalej

Przejrzyj ustalenia blokujące, raport HTML (F3) i szacunek miejsca (s). Potem konflikty.

#### Poradniki

- Pliki-sieroty i archiwum — menu Pomoc → Poradniki albo `gsmm guide sieroty`
- Kompresja COG — rastry i ortofotomapy — menu Pomoc → Poradniki albo `gsmm guide kompresja`

### 4. Analiza użycia

Opcjonalnie: jak klienci naprawdę korzystają ze starych serwerów (z logów serwera WWW) i ile zajmuje stary cache kafli. Wyniki ustalają warianty ścieżek aliasów i kolejność seedu.

#### Analiza użycia

- **Źródło** — identyfikator źródła
- **Zapytania** — liczba zapytań do GeoServera w przeanalizowanych logach
- **Okres** — daty pierwszego i ostatniego zapytania w logach — im dłuższy, tym pewniejszy obraz
- **Warianty ścieżek** — prefiksy adresów, którymi klienci wołają usługi, z liczbą zapytań, np. `/geoserver ×9500`, `/ ×120` — każdy musi działać po przełączeniu (warianty ścieżek aliasów)
- **Logowanie w URL** — parametry uwierzytelniania w adresach (username, authkey, password) z liczbą; wartości nie są zapisywane; password w adresie to ustalenie blokujące
- **Cache GWC** — rozmiar starego cache kafli (etap 4, „Zmierz cache GWC”)

#### Liczby i oznaczenia

- **warianty ścieżek** — prefiksy adresów używane przez klientów — każdy musi działać po przełączeniu
- **logowanie w URL** — username / authkey / password w adresach — kogo uprzedzić o zmianach

#### Co dalej

Dopisz warianty ścieżek do aliasów (Cel migracji → Domena i aliasy).

#### Poradniki

- Logi dostępowe — gdzie są i co dają — menu Pomoc → Poradniki albo `gsmm guide logi`
- Domena, stare adresy (aliasy) i warianty ścieżek — menu Pomoc → Poradniki albo `gsmm guide aliasy`

### 5. Konflikty i decyzje

Kolizje przy scalaniu kilku starych serwerów w jeden: te same nazwy warstw, stylów, grup z różną treścią. Pod tabelą — opis i opcje zaznaczonego konfliktu.

#### Konflikty

- **Waga** — blokujące — wymaga decyzji przed planem; uwaga — ma propozycję do przyjęcia; info — rozstrzygnięte automatycznie
- **Stan** — do decyzji; zdecydowane; odłożone; automatycznie; nieaktualne — dane się zmieniły po decyzji (sprawdź ponownie)
- **Typ** — rodzaj kolizji, np. ta sama nazwa warstwy z różnymi danymi, ta sama nazwa stylu z różną treścią
- **Dotyczy** — obiekt, którego dotyczy kolizja (np. `workspace:warstwa`)
- **Źródła** — źródła, w których obiekt występuje
- **Decyzja / propozycja** — wybrana opcja albo (wyszarzona) propozycja programu

#### Liczby i oznaczenia

- **blokujące bez decyzji** — plan nie powstanie, dopóki ich nie rozstrzygniesz (albo „Zbuduj z pominięciem”)
- **ostrzeżenia bez decyzji** — mają propozycję — przyjmij (a) albo wybierz inną opcję
- **zdecydowane / odłożone** — decyzje zapisane w decisions.yaml w katalogu projektu
- **nieaktualne** — dane zmieniły się po decyzji (nowa inwentaryzacja) — sprawdź ponownie

#### Co dalej

Rozstrzygnij blokujące (F6), przyjmij propozycje dla ostrzeżeń (a / A). F3 — różnice konfiguracji.

#### Poradniki

- Decyzje w konfliktach — menu Pomoc → Poradniki albo `gsmm guide konflikty`

### 6. Cel migracji

Podsumowanie konfiguracji nowej platformy i lista braków — każdy brak blokuje któryś z dalszych etapów (nawias mówi który). Edycja: F4.

#### Liczby i oznaczenia

- **brakuje: N** — liczba brakujących ustawień — lista „Braki konfiguracji” pod podsumowaniem
- **nie ustawiono (hasło)** — hasło nie jest zapisane — wpisz je w formularzu celu

#### Co dalej

Uzupełnij braki w formularzu (F4). Plan wymaga PostGIS i katalogu rastrów; publikacja — adresu i hasła GeoServera; przełączenie — domeny i aliasów.

#### Poradniki

- PostGIS na serwerze docelowym — menu Pomoc → Poradniki albo `gsmm guide postgis`
- Host bazy widziany przez GeoServer (Docker Compose) — menu Pomoc → Poradniki albo `gsmm guide postgis-docker`
- Katalog rastrów COG i blobstore GWC — menu Pomoc → Poradniki albo `gsmm guide katalog-rastrow`
- GDAL — lokalnie czy w Dockerze — menu Pomoc → Poradniki albo `gsmm guide gdal`
- HTTPS i certyfikaty — menu Pomoc → Poradniki albo `gsmm guide tls`
- Domena, stare adresy (aliasy) i warianty ścieżek — menu Pomoc → Poradniki albo `gsmm guide aliasy`

### 7. Plan docelowy

Wszystko, co powstanie na nowym serwerze: workspace, store, tabele PostGIS, pliki COG, style, warstwy, grupy, siatki i konfiguracja kafli. Pod tabelą — szczegóły zaznaczonej pozycji.

#### Plan docelowy

- **Rodzaj** — layer, style, layergroup, workspace, store, gridset (siatka kafli), gwc_layer (konfiguracja kafli)
- **Nazwa docelowa** — nazwa na nowym serwerze — dla klientów taka sama jak na starym (chyba że decyzja zmieniła)
- **Stan** — zaplanowane — czeka na wykonanie; wykonane; błąd — opis w kolumnie Wynik; pominięte — poza zakresem migracji lub bez danych; brak decyzji — warstwa z nierozstrzygniętym konfliktem; przerwane (F8); w toku
- **Publikacja** — opublikowane / błąd / pominięte na nowym GeoServerze (etap 11); „—” — jeszcze nie
- **Źródło** — stare źródło, z którego pochodzi pozycja
- **Cel** — gdzie trafią dane: tabela PostGIS, plik COG, schemat, liczba elementów grupy, siatka kafli
- **Uwagi** — ostrzeżenia planu, np. kodowanie do sprawdzenia, brak .prj, nietypowy store; szczegóły pod tabelą

#### Liczby i oznaczenia

- **pozycji** — liczba obiektów w planie
- **wektory → PostGIS / rastry → COG** — liczba warstw i rozmiar danych do przeniesienia
- **poza zakresem** — warstwy wyłączone zakresem migracji (z) — zostaną na źródłach

#### Co dalej

Przejrzyj uwagi (kodowanie, SRS), zakres (z), potem import wektorów i konwersja rastrów.

#### Poradniki

- Zakres migracji — które warstwy przenieść — menu Pomoc → Poradniki albo `gsmm guide zakres`
- Decyzje w konfliktach — menu Pomoc → Poradniki albo `gsmm guide konflikty`

### 8. Wektory → PostGIS

Import Shapefile do PostGIS (ogr2ogr) z kontrolą: liczba obiektów, typ geometrii, zasięg, kolumny.

#### Wektory → PostGIS

- **Warstwa** — nazwa warstwy `workspace:warstwa`
- **Stan** — zaplanowane — czeka na wykonanie; wykonane; błąd — opis w kolumnie Wynik; pominięte — poza zakresem migracji lub bez danych; brak decyzji — warstwa z nierozstrzygniętym konfliktem; przerwane (F8); w toku
- **Tabela** — docelowa tabela PostGIS `schemat.tabela`
- **Kodowanie** — kodowanie znaków Shapefile: z ustawień store'a, z pliku .cpg albo domyślne ISO-8859-1
- **Wynik** — liczba obiektów i czas importu albo opis rozbieżności (liczba obiektów, typ geometrii, zasięg, kolumny)

#### Liczby i oznaczenia

- **zaimportowane** — warstwy z udanym importem i zgodnym porównaniem

#### Co dalej

F5 importuje; przerwanie (F8) i ponowne uruchomienie wznawia od niezaimportowanych. F3 — polecenia ogr2ogr.

#### Poradniki

- PostGIS na serwerze docelowym — menu Pomoc → Poradniki albo `gsmm guide postgis`
- GDAL — lokalnie czy w Dockerze — menu Pomoc → Poradniki albo `gsmm guide gdal`

### 9. Rastry → COG

Konwersja rastrów do COG z weryfikacją sum kontrolnych i georeferencji.

#### Rastry → COG

- **Warstwa** — nazwa warstwy `workspace:warstwa`
- **Stan** — zaplanowane — czeka na wykonanie; wykonane; błąd — opis w kolumnie Wynik; pominięte — poza zakresem migracji lub bez danych; brak decyzji — warstwa z nierozstrzygniętym konfliktem; przerwane (F8); w toku
- **Konwersja** — cog — plik GeoTIFF do COG; cog_from_… — inny format (np. ECW) do COG; mosaic — mozaika, każda granula osobno
- **Cel** — ścieżka pliku lub katalogu na serwerze docelowym
- **Wynik** — liczba plików COG, użyta kompresja i rozmiar źródłowy albo opis błędu

#### Liczby i oznaczenia

- **gotowe** — warstwy z plikami COG zweryfikowanymi na celu
- **konwersja** — na serwerze docelowym albo lokalnie (każdy plik 2× przez łącze)

#### Co dalej

F3 — szacunek czasu i miejsca; F5 — konwersja (z potwierdzeniem). Zmiana kompresji działa dla warstw jeszcze nieprzekonwertowanych.

#### Poradniki

- GDAL — lokalnie czy w Dockerze — menu Pomoc → Poradniki albo `gsmm guide gdal`
- Kompresja COG — rastry i ortofotomapy — menu Pomoc → Poradniki albo `gsmm guide kompresja`
- Katalog rastrów COG i blobstore GWC — menu Pomoc → Poradniki albo `gsmm guide katalog-rastrow`
- Duże migracje — czas, miejsce, przerwanie i wznowienie — menu Pomoc → Poradniki albo `gsmm guide duze-dane`

### 10. Archiwum sierot

Opcjonalnie: kopia plików nieużywanych przez GeoServer do archiwum, z manifestem i sumami kontrolnymi. Źródła zostają nietknięte.

#### Archiwum sierot

- **Źródło** — identyfikator źródła
- **Pliki** — liczba plików-sierot (bez pominiętych wzorcami)
- **Rozmiar** — łączny rozmiar sierot
- **Lista** — zatwierdzona — można archiwizować; zmieniona — nowy skan zmienił listę, zatwierdź ponownie; „—” — jeszcze nie zatwierdzono
- **W archiwum** — ile plików (i jaki rozmiar) jest już skopiowanych i zweryfikowanych w archiwum

#### Liczby i oznaczenia

- **archiwum** — miejsce i układ archiwum z celu migracji

#### Co dalej

F3 — lista plików; F5 — zatwierdzenie listy i kopia.

#### Poradniki

- Pliki-sieroty i archiwum — menu Pomoc → Poradniki albo `gsmm guide sieroty`

### 11. Publikacja

Utworzenie wszystkiego na nowym GeoServerze przez REST — idempotentnie (ponowne uruchomienie aktualizuje). Po każdej warstwie test GetMap.

#### Publikacja

- **Rodzaj** — rodzaj obiektu z planu (layer, style, layergroup, workspace, store…)
- **Opublikowane** — utworzone lub zaktualizowane na nowym GeoServerze
- **Błędy** — nieudane — opis w planie (etap 7, szczegóły pozycji)
- **Pominięte** — bez gotowych danych lub poza zakresem — powód w planie
- **Czeka** — jeszcze nie publikowane

#### Liczby i oznaczenia

- **GeoServer docelowy** — adres z celu migracji; nie ustawiono — uzupełnij (F4)

#### Co dalej

Najpierw F3 — podgląd zapytań bez zapisu; potem F5.

#### Poradniki

- HTTPS i certyfikaty — menu Pomoc → Poradniki albo `gsmm guide tls`

### 12. Weryfikacja

Porównanie stary ↔ nowy tak, jak widzi to klient: obecność w capabilities, obrazy GetMap, liczba obiektów WFS. Zapytania anonimowe.

#### Weryfikacja

- **Warstwa** — nazwa warstwy
- **Capabilities** — czy warstwa jest w GetCapabilities nowego serwera (OK / uwaga / błąd)
- **GetMap** — porównanie obrazów stary ↔ nowy piksel po pikselu; błąd — różnica powyżej tolerancji
- **WFS (liczba obiektów)** — liczba obiektów na starym → nowym serwerze (tylko warstwy wektorowe)
- **Szczegóły** — udział zmienionych pikseli w każdej próbce (pełny zasięg, środek) albo opis błędu; obrazy różnic w reports/verify/

#### Liczby i oznaczenia

- **OK / uwagi / błędy** — liczba sprawdzeń z każdym wynikiem

#### Co dalej

Przy błędach obejrzyj obrazy różnic (reports/verify/, raport końcowy F3).

#### Poradniki

- Przełączenie DNS i plan powrotu — menu Pomoc → Poradniki albo `gsmm guide przelaczenie`

### 13. Seed cache GWC

Opcjonalnie: generowanie kafli najważniejszych warstw przed przełączeniem, żeby pierwsze mapy u klientów ładowały się szybko.

#### Seed cache GWC

- **Warstwa** — warstwa, dla której zostaną wygenerowane kafle
- **Siatka** — siatka kafli (gridset), np. EPSG:900913, EPSG:2180
- **Zoom** — zakres poziomów powiększenia (z konfiguracji GWC źródła)
- **Format** — format kafli, np. image/png, image/jpeg
- **Priorytet** — liczba zapytań w logach albo rozmiar starego cache — według tego ustalana jest kolejność

#### Liczby i oznaczenia

- **plan seedu** — zadania w kolejności: najpierw warstwy najczęściej używane (logi), potem z największym starym cache

#### Co dalej

F5 uruchamia (okno z listą), F3 — stan zadań na serwerze, z — zatrzymanie.

#### Poradniki

- Logi dostępowe — gdzie są i co dają — menu Pomoc → Poradniki albo `gsmm guide logi`

### 14. Przełączenie

Ostatni etap: konfiguracja proxy dla starych adresów, test aliasów, checklista i zmiana DNS.

#### Checklista przełączenia

- **(znacznik)** — ✔ spełnione, ✘ niespełnione, – nie dotyczy
- **Pozycja** — warunek przełączenia DNS
- **Rodzaj** — auto — wynika ze stanu migracji; ręczna — odhaczasz spacją (zapisuje autora i datę)
- **Szczegóły** — dlaczego niespełnione albo kto i kiedy odhaczył

#### Aliasy (ostatni test)

- **Host** — stary adres (alias)
- **Ścieżka** — wariant ścieżki, np. /geoserver/wms, /wms
- **Wynik** — OK — odpowiedź jak z GeoServera; błąd — opis w Uwagach
- **Uwagi** — błąd albo kontrola adresu w capabilities (powinien być alias, przez który przyszło zapytanie)

#### Liczby i oznaczenia

- **GOTOWE / Niegotowe** — czy wszystkie pozycje checklisty są spełnione

#### Co dalej

Kolejność: konfiguracja nginx (F3) → wdrożenie na proxy → proxyBaseUrl → test aliasów (F5) → DNS → ponowny test i weryfikacja.

#### Poradniki

- Przełączenie DNS i plan powrotu — menu Pomoc → Poradniki albo `gsmm guide przelaczenie`
- Konfiguracja proxy (nginx) — menu Pomoc → Poradniki albo `gsmm guide proxy-nginx`
- Domena, stare adresy (aliasy) i warianty ścieżek — menu Pomoc → Poradniki albo `gsmm guide aliasy`
- HTTPS i certyfikaty — menu Pomoc → Poradniki albo `gsmm guide tls`
