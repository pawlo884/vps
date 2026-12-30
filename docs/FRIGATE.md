# Frigate — kamera przy drzwiach

Frigate (rola `frigate`) zapisuje obraz z kamery tylko przy ruchu i pokazuje podgląd
na żywo oraz nagrania w przeglądarce/telefonie. Wykrywanie osób (OpenVINO na Intel iGPU)
jest wyłączone (`frigate_detect_enabled: false`); po włączeniu dochodzą alerty i push.

## 1. Kamera: Logitech C310 HD przez USB

C310 to zwykła kamera USB (UVC, 1280x720), Linux obsługuje ją bez sterowników.
Podłącz ją kablem USB do serwera (kabel ma ok. 1,5 m; aktywny przedłużacz USB
do ~5 m na jeden odcinek). Jeśli serwer stoi za daleko od drzwi, potrzebny jest
mały komputer przy drzwiach (np. Raspberry Pi), który wyśle obraz po sieci jako RTSP.

Sprawdzenie na serwerze:

```bash
sudo apt install v4l-utils
v4l2-ctl --list-devices            # powinno pokazać "C310"
ls -l /dev/v4l/by-id/              # stała ścieżka, np. usb-046d_0817_...-video-index0
v4l2-ctl -d /dev/video0 --list-formats-ext   # MJPG 1280x720 @30
```

Wpisz stałą ścieżkę z `/dev/v4l/by-id/` w `frigate_cameras[].usb_device` (all.yml),
bo `/dev/videoN` potrafi się zmienić po restarcie. Obraz z USB koduje do H.264
go2rtc w kontenerze (na iGPU Intela, gdy jest `/dev/dri`).

Kamera sieciowa RTSP też działa: wpis z `record_url_key`/`detect_url_key`
(przykład w `defaults/main.yml`) i adresy w `secrets.yml` (`frigate_camera_urls`).

## 2. Serwer

1. Kamera RTSP: dopisz `frigate_camera_urls` do `secrets.yml`. Kamera USB: nic.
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
czyli przez `kamera.sowa.ch`). Wymaga `frigate_detect_enabled: true` (alert = osoba w kadrze).

## Uwagi

- `config.yml` generuje Ansible — zmiany w UI zostaną nadpisane przy następnym apply.
  Po pierwszym starcie przepisz `version:` z pliku do `frigate_config_version`.
- Strefa przy drzwiach (żeby nie alarmowało od ulicy): narysuj ją w UI
  (Settings → Masks/Zones), skopiuj współrzędne do szablonu roli.
