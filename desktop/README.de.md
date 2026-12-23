# Homedroid Desktop

Ein kleines Begleitprogramm (eine statische Binärdatei, etwa 1 MB, keine Laufzeitumgebung, kein Async-Framework), das
deinen Computer mit deinem Homedroid-Handy verbindet:

- **Webcam**: Die Kamera des Handys wird zur Webcam. Unter Linux speist sie ein `v4l2loopback`-Gerät,
  unter Windows 11 eine virtuelle Kamera (Beta), und überall wird sie als MJPEG-
  Netzwerkkamera unter `http://127.0.0.1:8891/stream` für OBS und Co. bereitgestellt.
- **MacroPads**: Tasten auf dem Handy lösen Hotkeys und Medientasten aus, tippen Text, öffnen Dateien und
  URLs, starten Programme und (wenn du es erlaubst) führen Befehle auf dem Computer aus.

Der Computer verbindet sich immer **mit dem Handy** (einfaches HTTP auf dem Dashboard-Port 8800), daher ist am Computer keine
Firewall-Abfrage nötig. Nutze Tailscale, wenn du es von unterwegs brauchst. Das Übertragungs-
format steht in [`docs/desktop-protocol.md`](../docs/desktop-protocol.md).

## Installieren

Lade `homedroid-desktop-<version>-<platform>` von der
[GitHub-Releases](https://github.com/sudiptacmd/homedroid/releases)-Seite herunter (Linux x86_64/aarch64
statisch, Windows x86_64, macOS universal) und entpacke es. Unter Linux/macOS:

```sh
tar xf homedroid-desktop-*-linux-x86_64.tar.gz
./homedroid-desktop
```

Ohne Argumente startet es die lokale Steuerseite unter <http://127.0.0.1:8891> (und öffnet sie in
deinem Browser), auf der du koppeln, die Webcam starten, Kamera/Größe/FPS wählen, Befehle erlauben,
eine Live-Vorschau sehen und die letzten MacroPads-Aktionen einsehen kannst.

## Koppeln

Öffne am Handy **Desktop** und tippe auf **Computer koppeln**; es zeigt einen 6-stelligen Code, der fünf
Minuten gültig ist. Nutze dann entweder die Seite oben oder:

```sh
homedroid-desktop pair 192.168.1.20 123456      # port 8800 is the default
homedroid-desktop run                           # MacroPads
homedroid-desktop webcam --camera back --size 1280x720 --fps 30 --quality 80 [--mirror]
homedroid-desktop status                        # connection, fps, latency, virtual camera
homedroid-desktop unpair                        # forget the pairing on this computer
```

`webcam` und `run --webcam` starten auch MacroPads und die lokale Seite. `--no-browser` verhindert, dass die Seite
einen Browser öffnet, `--dry-run` prüft und protokolliert MacroPads-Aktionen, ohne sie auszuführen.
Entferne den Computer am Handy, um sein Token zu widerrufen.

Die Konfiguration (Token, Adresse, „Befehle erlauben“) ist eine JSON-Datei mit Modus 0600:
`~/.config/homedroid-desktop/config.json` (`$XDG_CONFIG_HOME` wird beachtet) oder
`%APPDATA%\Homedroid\desktop.json` unter Windows. `"allowCommands": false` ist der Standard.

## Linux-Webcam (v4l2loopback)

Installiere das Kernelmodul und erstelle dann ein Gerät:

```sh
# Debian / Ubuntu            sudo apt install v4l2loopback-dkms
# Fedora (RPM Fusion)        sudo dnf install akmod-v4l2loopback
# Arch                       sudo pacman -S v4l2loopback-dkms linux-headers
sudo modprobe v4l2loopback exclusive_caps=1 card_label="Homedroid Camera"
```

Um es bei jedem Start zu laden: `echo v4l2loopback | sudo tee /etc/modules-load.d/v4l2loopback.conf`
und `echo 'options v4l2loopback exclusive_caps=1 card_label="Homedroid Camera"' | sudo tee
/etc/modprobe.d/v4l2loopback.conf`. Das erste gefundene Loopback-Gerät wird genutzt (`--device
/dev/videoN` wählt eines aus). Frames werden auf dem Computer aus JPEG dekodiert und als YUYV geschrieben; wenn
Frames schneller ankommen, als sie verbraucht werden, wird nur der neueste behalten (keine Warteschlange). Ohne das
Modul funktionieren Vorschau und `/stream` weiterhin, und `status` sagt, wie man es behebt.

## MacroPads-Eingabe-Backends

- **X11**: XTEST über einen reinen Rust-X11-Client. Unicode-Text funktioniert, indem kurz ein freier
  Keycode umbelegt wird.
- **Wayland / kein X**: `/dev/uinput` (eine virtuelle Tastatur und Maus). Dein Benutzer braucht Zugriff:

  ```sh
  sudo modprobe uinput
  echo 'KERNEL=="uinput", SUBSYSTEM=="misc", GROUP="input", MODE="0660"' | sudo tee /etc/udev/rules.d/70-homedroid-input.rules
  sudo udevadm control --reload-rules && sudo udevadm trigger
  sudo usermod -aG input $USER      # then log out and in
  ```

  uinput tippt ASCII direkt; andere Zeichen nutzen die GTK/IBus-Hex-Eingabe `Strg+Umschalt+U`.
  `mouse` `move` ist hier relativ (ein virtuelles Gerät kennt den Bildschirm nicht).
- **Windows**: `SendInput` (Unicode-Text mit `KEYEVENTF_UNICODE`, `VK_MEDIA_*`/`VK_VOLUME_*`).
  Es kann nicht in Fenster mit erhöhten Rechten tippen, es sei denn, Homedroid Desktop läuft ebenfalls mit erhöhten Rechten.
- **macOS**: CoreGraphics-Ereignisse (erteile *Bedienungshilfen* in den Systemeinstellungen, und erneut nach dem
  Ersetzen der Binärdatei). Medien- und Lautstärketasten drücken die Hardware-Medientasten, sodass alles, was
  gerade läuft, reagiert. Pads werden mit PC-Kürzeln geschrieben und auf dem Mac übersetzt: Strg+… wird zu
  Cmd+… (Strg+Tab bleibt, Strg+←/→/Rücktaste werden zu Option+…), Meta+L sperrt (Strg+Cmd+Q),
  Meta allein öffnet Spotlight, Druck ist Cmd+Umschalt+3, Alt+F4 ist Cmd+Q, Alt+Tab ist Cmd+Tab.
  Tastenkombinationen, die bereits Meta (Cmd) nutzen, werden wie geschrieben gesendet. Eine einzelne Zeichentaste wird getippt, daher
  funktioniert sie auf jedem Layout, auch mit den Tottasten von US International.

`mouse` `move` nimmt unter X11, Windows und macOS absolute Bildschirmpixel.

## Windows-Kamera (Windows 11, Beta)

`homedroid-desktop.exe` und `homedroid_vcam.dll` (eine COM-Media-Source für
`MFCreateVirtualCamera`) liegen im Windows-Zip. Lege sie in einen Ordner und führe **einmal in einer
Eingabeaufforderung mit Administratorrechten** aus:

```bat
homedroid-desktop.exe install-camera
homedroid-desktop.exe webcam
```

„Homedroid Camera (Windows Virtual Camera)“ erscheint dann für Windows-Apps, solange die Webcam läuft,
mit 1280x720 und 30 fps (skaliert und mit Letterbox). Sie bietet zuerst NV12 und Bottom-up-RGB32; Apps,
die DirectShow nutzen (wie OBS), sehen über die Windows-Brücke auch YUY2. Windows lädt die Kamera
in seinen Frame-Server-Dienst, daher teilt der Begleiter Frames über einen Speicherabschnitt, den nur
dein Konto und dieser Dienst lesen können. Getestet unter Windows 11 mit WinRT-, Media-Foundation- und
DirectShow-Clients; noch nicht in Teams oder Zoom selbst ausprobiert, bitte melde Probleme.
**Windows 10** hat keine Virtual-Camera-API: Nutze die Stream-URL in OBS und starte OBS' eigene
*virtuelle Kamera*.

## macOS

macOS erlaubt virtuelle Kameras nur als signierte Systemerweiterung, was dieses Projekt
nicht bietet. Nutze `http://127.0.0.1:8891/stream` als Browser-/Medienquelle in OBS und aktiviere dort
*Virtuelle Kamera starten*. MacroPads funktioniert (siehe oben).

## OBS / jeder MJPEG-Verbraucher

Starte die Webcam und füge dann eine **Medienquelle** (*Lokale Datei* abwählen) oder **Browser**-Quelle mit
`http://127.0.0.1:8891/stream` hinzu oder öffne sie in VLC/ffplay/einem Browser-`<img>`.

## Sicherheitshinweise

- Die lokale Seite und `/stream` binden **nur an 127.0.0.1**. Zustandsändernde Anfragen brauchen ein zufälliges
  Token pro Lauf (in die Seite eingebettet) und einen passenden `Origin`; die Seite hat eine strikte CSP, und
  der Host-Header wird geprüft.
- Das Handy-Token wird mit 0600 gespeichert, und auf dem Handy wird nur ein SHA-256-Hash behalten.
- Der Datenverkehr zum Handy ist einfaches HTTP, wie beim Dashboard. Koppeln und betreiben in einem vertrauenswürdigen Netzwerk oder
  über Tailscale.
- `command`-Aktionen werden abgelehnt, solange **Befehle erlauben** nicht lokal aktiviert ist; das Handy kann das nicht
  ändern. `launch` und `open` führen nur aus, was das gekoppelte Handy verlangt, also koppele nur dein Handy.
- Alles vom Handy wird vor der Nutzung validiert (Tastennamen, Längen, Größen, Verschachtelung, Verzögerungen);
  fehlerhafte Eingaben führen zu einer fehlgeschlagenen Bestätigung, nie zu einem Panic.

## Aus dem Quellcode bauen

```sh
cd desktop
cargo build --release              # needs a C linker for the host target, e.g. gcc
```

Auf einem Rechner ohne C-Compiler (statische Linux-Binärdatei):

```sh
rustup target add x86_64-unknown-linux-musl
RUSTFLAGS="-C linker=rust-lld -C link-self-contained=yes" \
  cargo build --release --target x86_64-unknown-linux-musl
```

Windows: `cargo build --release --workspace` (MSVC) erzeugt `homedroid-desktop.exe` und
`homedroid_vcam.dll`. Tests: `cargo test` (Parser, Tastennamen, JPEG zu YUYV, Konfiguration, Aktions-
validierung). `tests/mock_phone.py` ist ein Fake-Handy für manuelle Ende-zu-Ende-Läufe:

```sh
python3 tests/mock_phone.py &                         # pairing code 123456 on 127.0.0.1:18800
homedroid-desktop pair 127.0.0.1:18800 123456
homedroid-desktop webcam --no-browser --dry-run
```

## Lizenz

GPL-3.0-only, wie der Rest von Homedroid.
