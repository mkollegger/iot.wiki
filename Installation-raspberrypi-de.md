# Installationsanleitung für Raspberry Pi
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi)*

Diese Anleitung beschreibt die Einrichtung eines Raspberry Pi als Entwicklungs-Target für C#-Entwickler, die mit Visual Studio 2026 arbeiten. Ziel ist eine nahtlose Integration für Remote-Debugging und Deployment.

## 1. Installation mit Pi Imager

Der Raspberry Pi Imager ist das offizielle Tool, um Betriebssystem-Images auf SD-Karten oder SSDs zu schreiben. Er bietet komfortable Optionen zur Vorkonfiguration (Hostname, SSH, WLAN), was die Headless-Installation erheblich erleichtert.

**Download:** [Raspberry Pi Software (Imager)](https://www.raspberrypi.com/software/)

### 1.1. Schritte im Pi Imager

Folgende Schritte bei der Installation empfehle ich:

- Raspberry Pi OS (64 bit) mit Pi Desktop
- WLAN gleich konfigurieren (falls nicht fest verkabelt und IP via DHCP)
- SSH aktivieren (mit Passwort, öffentlicher Schlüssel wird später konfiguriert)
- Raspberry Pi Connect aktivieren

### 1.2. Testen mit Raspberry Pi Connect

Raspberry Pi Connect ermöglicht den sicheren Fernzugriff auf den Desktop oder das Terminal Ihres Raspberry Pi über einen Webbrowser, ohne dass eine komplexe VPN- oder Portweiterleitung konfiguriert werden muss.

**Funktionsweise:**
1. Stellen Sie sicher, dass "Raspberry Pi Connect" im Imager oder via `raspi-config` aktiviert wurde.
2. Melden Sie sich auf der Connect-Webseite an.
3. Verknüpfen Sie Ihren Pi mit Ihrem Account.
4. Greifen Sie von überall auf die grafische Oberfläche oder die Konsole zu.

**Link:** [Raspberry Pi Connect](https://connect.raspberrypi.com/)

## 2. SSH (Grundlage für Visual Studio Remote Debugging)

SSH (Secure Shell) ist die Standardmethode für den Fernzugriff und die essentielle Basis für das Remote-Debugging in Visual Studio 2026.

### 2.1. Verbindung herstellen
Öffnen Sie ein Terminal (PowerShell oder CMD) unter Windows und geben Sie folgendes ein:
```bash
ssh <username>@<ip-adresse-oder-hostname>
```

### 2.2. SSH Key-Pair unter Windows erstellen
Um sich ohne Passwort anzumelden (wichtig für automatisierte Deployments), erstellen wir ein Schlüsselpaar:
1. Terminal öffnen und ausführen:
   ```bash
   ssh-keygen -t ed25519
   ```
   (Bestätigen Sie den Pfad mit Enter und vergeben Sie optional eine Passphrase).

2. Schlüssel auf den Pi übertragen.

   Da `ssh-copy-id` unter Windows nicht standardmäßig verfügbar ist, nutzen wir folgenden Befehl in der PowerShell, um den öffentlichen Schlüssel zu übertragen:

   ```powershell
   cat $HOME\.ssh\id_ed25519.pub | ssh <username>@<ip-adresse-oder-hostname>'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
   ```
   Danach sollte kein Passwort mehr notwendig sein mit **ssh**.

3. Test mit dem Connection Manager von Visual Studio
   In Visual Studio 2026 (auch in 2022) werden SSH Verbindungen im Einstellungsmenü "Cross-Plattform" verwaltet. Dieses nutzt das Tool [ConnectionManager](https://learn.microsoft.com/en-us/cpp/linux/connectionmanager-reference?view=msvc-180).

   VisualStudio 2022
   ```powershell
   C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\VC\Linux\bin\ConnectionManagerExe"
   ```
   VisualStudio 2026
   ```powershell
   cd "C:\Program Files\Microsoft Visual Studio\18\Enterprise\Common7\IDE\VC\Linux\bin\ConnectionManagerExe"
   ```
   Verbindung herstellen für Visual Studio mit:
   ```powershell
   .\ConnectionManager.exe add <username>@<ip-adresse-oder-hostname>
   ```
   Oder direkt in Visual Studio im Einstellungsmenü!

### 2.3. Optional: Lokale Config am Pi modifizieren
```bash
sudo nano /etc/ssh/sshd_config
```
Danach ssh Neustart nicht vergessen:
```bash
sudo systemctl restart ssh
```
## 3. Samba Server einrichten

Um Dateien im Netzwerk freizugeben, wird Samba verwendet. Folgen Sie der offiziellen Dokumentation von Raspberry Pi für die Installation und Konfiguration:

**Offizielle Dokumentation:** [Raspberry Pi Documentation - Samba](https://www.raspberrypi.com/documentation/computers/remote-access.html#sharing-a-folder-from-your-raspberry-pi)

### 3.1. Zusammenfassung der Schritte
1. Paketlisten aktualisieren:
   ```bash
   sudo apt update
   ```
2. Samba installieren:
   ```bash
   sudo apt install samba samba-common-bin smbclient cifs-utils
   ```
3. Samba-Passwort für den Benutzer festlegen:
   ```bash
   sudo smbpasswd -a <username>
   ```
4. Freigabeordner erstellen und Berechtigungen anpassen.
   ```bash
   cd ~
   mkdir shared
   chmod 0740 shared
   ```
5. Die Konfigurationsdatei `/etc/samba/smb.conf` bearbeiten. 
   ```bash
   sudo nano /etc/samba/smb.conf
   ```
   Am Ende folgendes einfügen:
   ```
   [share]
      path = /home/[USERNAME]/shared
      browseable = yes
      writeable = yes
      create mask = 0775
      directory mask = 0775
      public = no
   ```
6. Samba Server neu starten
   ```bash
   sudo systemctl restart smbd
   ```

### 3.2. Test am (Windows) Rechner

Einfach im Windows Explorer in der Adresszeile auf den Raspberry Pi zugreifen mit:
```
\\<IP-ODER-HOSTNAME-PI>\share
```
Danach Benutzer und Passwort angeben nach Aufforderung.

## 4. .NET Installation (Globaler Zugriff)

Um die aktuellste .NET-Version zu installieren und systemweit verfügbar zu machen, führen Sie die folgenden Schritte aus. Dies ist notwendig, damit Visual Studio 2026 die Runtime auf dem Zielgerät findet.

### 4.1. Installations-Skript herunterladen und ausführen
Verwenden Sie das offizielle Microsoft-Installationsskript, um die aktuellste LTS-Version (Long Term Support) zu installieren:

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel LTS
```
### 4.2. Globalen Zugriff konfigurieren
Standardmäßig wird .NET im Verzeichnis `~/.dotnet` installiert. Um `dotnet` von überall aus aufrufen zu können, erstellen wir einen symbolischen Link in einem Verzeichnis, das im globalen Systempfad enthalten ist:

```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```

### 4.3. Installation überprüfen
Starten Sie das Terminal neu oder laden Sie die Umgebungsvariablen neu. Überprüfen Sie dann die Installation mit:

```bash
dotnet --version
```
Sie sollten nun die installierte Versionsnummer sehen.
