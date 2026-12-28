# Jellyfin — filmy i seriale zdalnie

Rola `ansible/roles/jellyfin`, włączana przez `jellyfin_install: true` (prod: `group_vars/all.yml`).

## Dostęp: publicznie, ale DNS-only (szara chmurka)

Jellyfin ma działać też na TV bez Tailscale, więc jest wystawiony publicznie przez NPM.
Rekord w Cloudflare **musi być DNS-only (szara chmurka)**: streaming wideo przez proxy CF
(pomarańczowa chmurka) łamie ich ToS i bywa dławiony. Ruch idzie wtedy prosto na
`212.127.93.27` → NPM (443) → `jellyfin:8096`.

Konsekwencje i zabezpieczenia:
- Widać domowe IP w DNS dla `cinema.sowa.ch` (inne hosty nadal za proxy CF).
- Logowanie Jellyfin jest dostępne z internetu → **silne hasła**, bez kont bez hasła,
  wyłączone „Show on login screen”/szybkie logowanie dla kont.
- **fail2ban** (jail `jellyfin`): 5 nieudanych logowań w 10 min → ban na 6h. Ban idzie do
  łańcucha `DOCKER-USER`, bo ruch do NPM (port Dockera) omija `INPUT`, gdzie działa `ufw`.
  Jail używa `action = iptables-allports[...]` — `banaction` z parametrem w nawiasie
  dokleja się do szablonu z `[DEFAULT]` i fail2ban odrzuca taką definicję.
  Jellyfin otwiera nowy plik `log_RRRRMMDD.log` o północy; fail2ban nie podłapuje go sam.
  Po północy: `sudo fail2ban-client reload jellyfin`.
- Jellyfin dostaje `KnownProxies` = podsieć sieci NPM, żeby w logach widział prawdziwy IP
  klienta (z `X-Forwarded-For`), a nie IP kontenera NPM.
- Z LAN/Tailscale dalej działa ta sama nazwa (Split DNS → `100.111.250.35`).

## Co robi rola

- Kontener `jellyfin` (obraz przypięty w `defaults/main.yml`) w sieci `nginx_proxy_manager_network`,
  port 8096 tylko na `127.0.0.1` (awaryjnie: `ssh -L 8096:127.0.0.1:8096 pawel@HOST`).
- Działa jako użytkownik `pawel` (UID/GID z hosta), więc pliki wrzucone przez `pawel` są od razu widoczne.
- Katalogi na dysku 2TB:
  - `/mnt/data2tb/jellyfin/config` — konfiguracja, baza, metadane
  - `/mnt/data2tb/jellyfin/cache` — cache transkodowania
  - `/mnt/data2tb/media/{filmy,seriale}` — biblioteka, w kontenerze `/media` (zapis włączony, bo Jellyfin zapisuje tam napisy)
- Jeśli istnieje `/dev/dri/renderD128` (Intel iGPU), podłącza go + grupy `render`/`video`
  pod sprzętowe transkodowanie.

## Kroki ręczne po deployu

1. **Cloudflare → DNS**: `A cinema → 212.127.93.27`, **Proxy status: DNS only** (szara chmurka).
2. **NPM → Proxy Hosts → Add**: `cinema.sowa.ch` → `http` / `jellyfin` / `8096`,
   *Websockets Support* ON, *Block Common Exploits* ON, **bez Access List**.
   SSL: *Request a new SSL Certificate* (Let's Encrypt, HTTP challenge przejdzie, bo rekord jest publiczny),
   *Force SSL* ON, *HTTP/2* ON. Advanced (opcjonalnie, duże pliki/seek): `proxy_buffering off;`
3. Otwórz `https://cinema.sowa.ch` → kreator: konto admina (silne hasło), biblioteki
   `Filmy` → `/media/filmy`, `Seriale` → `/media/seriale`.
4. KnownProxies ląduje w `/mnt/data2tb/jellyfin/config/config/network.xml` (katalog
   konfiguracji obrazu to `/config/config`; sam Jellyfin nie tworzy tego pliku przy pierwszym starcie).
   Jail fail2ban wchodzi, gdy jest już plik logu. Sprawdzenie: `sudo fail2ban-client status jellyfin`.
5. Dashboard → Playback → Transcoding: *Intel QuickSync (QSV)* (albo VAAPI), urządzenie `/dev/dri/renderD128`.
6. Wrzucanie plików: przez **File Browser** (niżej) albo
   `rsync -avP film.mkv pawel@daktylowy:/mnt/data2tb/media/filmy/` (po Tailscale).
   Jellyfin sam wykrywa nowe pliki (albo *Scan library*).

## Wrzucanie filmów przez przeglądarkę (File Browser)

Rola `ansible/roles/filebrowser` (`filebrowser_install: true`). Strona www z przeciąganiem plików,
której katalogiem głównym jest `/mnt/data2tb/media`, czyli wrzucasz prosto do `filmy/` albo `seriale/`.
Działa jako `pawel`, więc Jellyfin od razu widzi pliki.

**Dlaczego nie MinIO:** MinIO zapisuje obiekty we własnym formacie (`xl.meta` + części),
a nie jako zwykłe pliki, więc Jellyfin nie przeczyta tego, co wrzucisz do bucketu.

Kroki ręczne:
1. **Cloudflare**: `pliki` jak inne panele (proxy może zostać, potrzebne tylko do certyfikatu).
2. **NPM → Proxy Hosts → Add**: `pliki.sowa.ch` → `http` / `filebrowser` / `80`,
   Access List **`internal-panels`** (LAN/Tailscale + hasło), SSL Let's Encrypt.
   **Advanced** (inaczej duże filmy się nie wgrają):
   ```
   client_max_body_size 0;
   proxy_request_buffering off;
   ```
   Wgrywaj z Tailscale. Split DNS (`sowa.ch` → `100.111.250.35`) omija limit 100 MB w Cloudflare.
   Z LAN bez Tailscale NPM widzi adresy Cloudflare, a Access List je odcina (`Deny all`).
3. Hasło admina: przy pierwszym starcie File Browser generuje losowe. Odczytasz je przez
   `docker logs filebrowser 2>&1 | grep -i password`. Po zalogowaniu zmień je w *Settings → User Management*.

## Napisy

Folder biblioteki jest montowany z prawem zapisu, więc napisy można dodawać, zmieniać i usuwać
z poziomu Jellyfin (*Edytuj napisy* / *Szukaj napisów*). Żeby zapisywały się obok filmu
(i przetrwały przebudowę biblioteki): *Dashboard → Biblioteki → Filmy → Zarządzaj →*
zaznacz **Zapisuj napisy w folderach z mediami** (to samo dla Seriali).

Ręcznie: wrzuć plik obok filmu z tą samą nazwą + kod języka, np. `Film (2020).pl.srt`,
`Film (2020).pl.forced.srt`, potem *Odśwież metadane* filmu. Pliki `.txt`/`.sub` z polskich stron
bywają w kodowaniu CP1250, a Jellyfin wtedy pokazuje krzaki, więc przekonwertuj je do UTF-8.

## Klienci

Aplikacja Jellyfin (Android/iOS/Android TV/webOS/Tizen) lub przeglądarka, serwer:
`https://cinema.sowa.ch` — działa z dowolnej sieci, także na TV bez Tailscale.

## Kopia zapasowa

Warto backupować `/mnt/data2tb/jellyfin/config` (użytkownicy, postęp oglądania, metadane).
Biblioteka mediów nie jest backupowana przez tę rolę.
