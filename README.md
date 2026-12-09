# AWC-ancillary-stress-test-backend-connection
## Raspberry Pi 5 Python Development Setup
 
Dieses Projekt dient zur Entwicklung und Ausführung von Python-Anwendungen direkt auf einem **Raspberry Pi 5** mit **Ubuntu Desktop** und **PyCharm** (inklusive SSH- & Remote-Desktop-Zugriff via Windows 11).
 
---
 
## 🛠 Hardware & Systemumgebung
 
* **Hardware:** Raspberry Pi 5
* **Speicher:** 1 TB NVMe/USB SSD (Boot- & Arbeitslaufwerk)
* **Betriebssystem:** Ubuntu Desktop 24.04.5 LTS (64-Bit ARM)
* **Hostname:** `<HOSTNAME>` (im lokalen Netzwerk erreichbar als `<HOSTNAME>.local`)
* **Benutzer:** `<BENUTZERNAME>`
* **IDE:** JetBrains PyCharm (ARM64)
* **Programmiersprache:** Python 3
 
> **Hinweis:** `<NAME>`, `<HOSTNAME>` und `<BENUTZERNAME>` sind Platzhalter. Ersetze sie überall in dieser Anleitung durch deine eigenen Werte.
 
---
 
## 💿 1. Betriebssystem flashen (Raspberry Pi Imager)
 
1. Öffne den **Raspberry Pi Imager** auf deinem PC.
2. **Raspberry Pi Modell:** `Raspberry Pi 5`
3. **Betriebssystem:** `Other general-purpose OS` ➔ `Ubuntu` ➔ **`Ubuntu Desktop 24.04.5 LTS (64-bit)`**
4. **Speicher:** Deine **1 TB NVMe/USB SSD** auswählen.
5. **OS-Anpassungen (OS Customisation):**
   * *Hinweis:* Ubuntu Desktop unterstützt keine Vorab-Konfiguration im Imager. Klicke bei der Abfrage einfach auf **Nein** und schreibe das Image direkt auf die SSD.
 
---
 
## 🖥️ 2. Ersteinrichtung am Raspberry Pi 5 (Erster Boot)
 
Schließe beim ersten Start **Monitor, Tastatur und Maus** an den Raspberry Pi 5 an und boote von der SSD. Durchlaufe den grafischen Ubuntu-Einrichtungsassistenten mit folgenden Daten:
 
* **Language (Sprache):** `English`
* **Keyboard Layout (Tastaturlayout):** `German` (Standard: *German*)
* **Netzwerk:** LAN verbinden oder WLAN einrichten
* **Benutzerkonto anlegen:**
  * **Your name:** `<NAME>` *(frei wählbar)*
  * **Your computer's name (Hostname):** `<HOSTNAME>` *(frei wählbar)*
  * **Pick a username:** `<BENUTZERNAME>` *(frei wählbar)*
  * **Choose a password:** Passwort festlegen *(Hinweis: „Log in automatically“ **nicht** aktivieren, da dies sonst den Remote Desktop blockiert)*
 
### Tastaturlayout (`German`) nachträglich hinzufügen oder wechseln
Falls nach der Installation noch das US-Layout aktiv ist (z. B. `Y` und `Z` vertauscht), lässt sich **German** wie folgt ergänzen:
 
1. **Über die Ubuntu-Einstellungen (GUI):**
   * Öffne **Settings** ➔ **Keyboard** ➔ **Input Sources**.
   * Klicke auf **+ Add Input Source...** ➔ wähle **German** ➔ **German** und klicke auf **Add**.
   * Schiebe **German** über das Drei-Punkte-Menü (`⋮`) ganz nach oben (oder entferne `English (US)`).
2. **Schnell per Terminal (Systemweit):**
   ```bash
   sudo localectl set-x11-keymap de
   setxkbmap de
   ```
 
---
 
## 🔐 3. System aktualisieren & SSH-Zugriff einrichten
 
Ubuntu Desktop bringt keinen vorinstallierten SSH-Server mit. Öffne nach der Anmeldung auf dem Pi das Terminal (`Strg + Alt + T`) und richte SSH ein:
 
### A. System aktualisieren & OpenSSH-Server installieren
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openssh-server
```
 
### B. SSH-Dienst aktivieren & Status prüfen
Stelle sicher, dass SSH automatisch bei jedem Bootvorgang startet und läuft:
```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
```
*(Falls `ufw` als Firewall aktiv sein sollte: `sudo ufw allow ssh`)*
 
### C. IP-Adresse ermitteln & von Windows 11 verbinden
Ermittle die lokale IP-Adresse (falls mDNS/`.local` im Router nicht aufgelöst wird):
```bash
hostname -I
```
Öffne unter **Windows 11** das **Windows Terminal** (PowerShell / Eingabeaufforderung) und verbinde dich:
```powershell
ssh <BENUTZERNAME>@<HOSTNAME>.local
# Alternativ über die ermittelte IP-Adresse:
# ssh <BENUTZERNAME>@<IP-ADRESSE>
```
 
### D. *(Optional)* Passwortlosen SSH-Login per SSH-Key einrichten
Unter **Windows 11** (PowerShell) deinen öffentlichen SSH-Schlüssel auf den Pi kopieren:
```powershell
# Falls noch kein SSH-Key unter Windows existiert:
# ssh-keygen -t ed25519
 
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <BENUTZERNAME>@<HOSTNAME>.local "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```
 
---
 
## 🖥 4. Remote Desktop Zugriff einrichten (Windows 11 ➔ Raspberry Pi)
 
Um von einem Windows-11-PC über die vorinstallierte **Remotedesktopverbindung** zuzugreifen, wird `xrdp` mit dem schlanken **XFCE-Desktop** eingerichtet (der standardmäßige GNOME-Desktop stürzt auf dem Pi unter Ubuntu 24.04 bei Remote-Sitzungen häufig ab).
 
### A. Pakete installieren (`xrdp` & XFCE)
```bash
sudo apt install -y xrdp xfce4 xfce4-goodies dbus-x11
```
 
> **Hinweis:** Fragt der Installer während der Installation nach dem Standard-Display-Manager, wähle **`gdm3`**.
> Dies lässt sich nachträglich ändern mit: `sudo dpkg-reconfigure gdm3`
 
### B. Berechtigungen & Grafik-Gruppen korrigieren
`xrdp` benötigt Zugriff auf die SSL-Zertifikate. Gleichzeitig muss der Benutzer `<BENUTZERNAME>` auf dem Raspberry Pi aus den Hardware-Grafikgruppen (`video`, `render`) entfernt werden, um einen schwarzen Bildschirm bzw. sofortigen Verbindungsabbruch zu verhindern:
```bash
sudo adduser xrdp ssl-cert
sudo gpasswd -d <BENUTZERNAME> video
sudo gpasswd -d <BENUTZERNAME> render
```
 
### C. Desktop-Sitzung & Startskript konfigurieren
Lege XFCE als Remote-Desktop für `<BENUTZERNAME>` fest und bereinige die Sitzungsvariablen in `/etc/xrdp/startwm.sh`:
```bash
echo "xfce4-session" > ~/.xsession
sudo sed -i '/test -x \/etc\/X11\/Xsession/i unset DBUS_SESSION_BUS_ADDRESS\nunset XDG_RUNTIME_DIR\n' /etc/xrdp/startwm.sh
```
 
### D. Dienst aktivieren & Pi neu starten
Damit die Gruppenänderungen wirksam werden, ist ein Neustart zwingend erforderlich:
```bash
sudo systemctl enable xrdp
sudo reboot
```
 
### E. Verbindung unter Windows 11 herstellen
*(Stelle sicher, dass `<BENUTZERNAME>` lokal am HDMI-Monitor **abgemeldet** ist – der Sperrbildschirm reicht nicht!)*
1. Öffne die **Remotedesktopverbindung** über das Windows-Startmenü.
2. Gib **`<HOSTNAME>.local`** (oder die IP-Adresse via `hostname -I`) ein.
3. Klicke auf **Optionen einblenden** ➔ Reiter **Anzeige** und stelle die Farbtiefe auf **True Color (24 Bit)**.
4. Klicke auf **Verbinden** und bestätige die Zertifikatswarnung mit **Ja**.
5. Wähle im xrdp-Fenster als Session **`Xorg`** und melde dich mit **`<BENUTZERNAME>`** und deinem Passwort an.
6. *(Falls im Remote Desktop das US-Tastaturlayout aktiv ist: unter **Applications ➔ Settings ➔ Keyboard ➔ Layout** den Haken bei „Use system defaults“ entfernen und **German** hinzufügen.)*
 
### F. Firefox im Remote Desktop nutzen (statt Snap)
Unter Ubuntu 24.04 ist Firefox als Snap vorinstalliert. In einer xrdp-Sitzung startet dieser nicht und meldet:
```
/user.slice/user-1000.slice/session-cX.scope is not a snap cgroup for tag snap.firefox.firefox
```
Lösung: Snap entfernen und Firefox als `.deb`-Paket aus dem offiziellen Mozilla-Repository installieren (ARM64 wird unterstützt):
```bash
sudo snap remove firefox
 
sudo install -d -m 0755 /etc/apt/keyrings
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee /etc/apt/sources.list.d/mozilla.list
printf 'Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000\n' | sudo tee /etc/apt/preferences.d/mozilla
 
sudo apt update && sudo apt install -y --allow-downgrades firefox
```
> **Hinweis:** Die Ubuntu-Version von `firefox` ist nur ein Snap-Wrapper mit höherer Versionsnummer. Ohne `--allow-downgrades` bricht `apt` mit der Meldung `E: Packages were downgraded and -y was used without --allow-downgrades.` ab.
 
Die Pin-Datei sorgt dafür, dass `apt` das Mozilla-Paket statt des Ubuntu-Snap-Wrappers verwendet. Mit `apt policy firefox` lässt sich prüfen, dass die installierte Version von `packages.mozilla.org` stammt. Danach lässt sich Firefox per `firefox` oder über das XFCE-Menü starten.
 
---
 
## 🐍 5. Python, Git & PyCharm installieren
 
### 1. Python & Git installieren
```bash
sudo apt install -y python3 python3-pip python3-venv git
```
 
### 2. PyCharm installieren (ARM64)
```bash
# Kostenlose Community Edition:
sudo snap install pycharm-community --classic
 
# Alternativ Professional Edition:
# sudo snap install pycharm-professional --classic
```
 
---
 
## 💻 6. Projekt lokal einrichten
 
### 1. Repository klonen
Das Repository ist öffentlich. Zum Klonen ist keine Anmeldung nötig. Für späteres Pushen brauchst du einen SSH-Key oder die GitHub CLI (`gh auth login`):
```bash
# Via HTTPS (ohne Anmeldung):
git clone https://github.com/InTheCar/AWC-ancillary-stress-test-backend-connection.git
 
# Via SSH:
git clone git@github.com:InTheCar/AWC-ancillary-stress-test-backend-connection.git
 
# Oder via GitHub CLI:
gh repo clone InTheCar/AWC-ancillary-stress-test-backend-connection
 
cd AWC-ancillary-stress-test-backend-connection
```
 
### 2. Virtuelle Umgebung (`venv`) erstellen & Abhängigkeiten installieren
```bash
python3 -m venv .venv
source .venv/bin/activate
 
# Sobald eine requirements.txt existiert:
pip install -r requirements.txt
```
 
### 3. Projekt in PyCharm öffnen & ausführen
1. Starte **PyCharm** über das Anwendungsmenü (`Applications` ➔ `Development`).
2. Klicke auf **Open** und wähle `/home/<BENUTZERNAME>/AWC-ancillary-stress-test-backend-connection` aus.
3. PyCharm erkennt die `.venv` in der Regel automatisch als Python-Interpreter (andernfalls unter *Settings > Project > Python Interpreter* auswählen).
4. Starte das Skript über den **Run-Button** in PyCharm oder im Terminal:
   ```bash
   python3 main.py
   ```
 
---
 
## 🔍 7. Fehlersuche (Remote Desktop)
Falls die Verbindung abbrechen sollte, zeigen diese Logs den genauen Grund an:
```bash
cat ~/.xsession-errors
sudo tail -n 30 /var/log/xrdp-sesman.log
```
 
