# Frigate — kamera przy drzwiach

Frigate (rola `frigate`) nagrywa obraz z kamery, wykrywa osoby (OpenVINO na
Intel iGPU) i pokazuje podgląd na żywo, nagrania i alerty w przeglądarce/telefonie.

## 1. Kamera: YI Home 720p (YHS-113-IR) → RTSP

Fabryczny firmware YI nie daje RTSP (tylko chmura YI), więc trzeba wgrać
nieoficjalny firmware z karty microSD. Który — zależy od **numeru seryjnego**
z naklejki pod kamerą (pierwsze znaki):

| Seria | Chip | Co wgrać |
|-------|------|----------|
| 17CN / 27US / 47US | Hi3518EV200 | yi-hack-v5 (`alienatedsec/yi-hack-v5`, następca yi-hack-v4) |
| 22US / 22EU | Hi3518EV100 | `SteveAnthonyFM/yi-home-720p-22us-rtsp` (downgrade + RTSP) |

Ryzyko: kamerę da się zablokować (brick). Nie aktualizuj firmware z aplikacji YI.

Po wgraniu:
- adresy: `rtsp://IP/ch0_0.h264` (1280x720) i `rtsp://IP/ch0_1.h264` (640x360);
- w routerze daj kamerze stały IP (rezerwacja DHCP) i **zablokuj jej internet** —
  ta kamera ma lata bez łatek bezpieczeństwa, ma gadać tylko z serwerem;
- jeśli firmware pozwala, włącz hasło do RTSP.

Sprawdzenie z serwera: `ffprobe rtsp://IP/ch0_0.h264` (albo VLC na laptopie).

## 2. Serwer

1. `secrets.yml`: dopisz `frigate_camera_urls` (wzór w `secrets.yml.example`).
2. `all.yml`: `frigate_install: true`.
3. `ansible-playbook -i inventories/prod/hosts.ini playbooks/frigate-only.yml`
4. Hasło admina z pierwszego startu:
   `docker logs frigate 2>&1 | grep -A3 -i password`

Dane: `/mnt/data2tb/frigate/{config,media}`. Zapis **tylko przy ruchu** (bez
nagrywania ciągłego): ruch 14 dni, alerty (osoba) 30 dni, detekcje 14 dni —
zmienne `frigate_record_*`.

## 3. Dostęp (NPM)

- Cloudflare: `kamera` → 212.127.93.27, **DNS-only** (szara chmurka — wideo na żywo przez CF proxy łamie ich ToS, jak przy Jellyfin).
- NPM: `kamera.sowa.ch` → `frigate:8971`, **Websockets ON**, Access List
  `internal-panels` (LAN/Tailscale + hasło), Let's Encrypt, Force SSL.
- Z telefonu poza domem: przez Tailscale.

Powiadomienia push: Frigate → Settings → Notifications (działa tylko po HTTPS,
czyli przez `kamera.sowa.ch`). Alert = osoba w kadrze.

## Uwagi

- `config.yml` generuje Ansible — zmiany w UI zostaną nadpisane przy następnym apply.
  Po pierwszym starcie przepisz `version:` z pliku do `frigate_config_version`.
- Strefa przy drzwiach (żeby nie alarmowało od ulicy): narysuj ją w UI
  (Settings → Masks/Zones), skopiuj współrzędne do szablonu roli.
