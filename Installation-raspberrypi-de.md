# Installationsanleitung für Raspberry Pi
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi)*

Diese Anleitung beschreibt die Einrichtung eines Raspberry Pi als Entwicklungs-Target für C#-Entwickler, die mit Visual Studio 2026 arbeiten. Ziel ist eine nahtlose Integration für Remote-Debugging und Deployment.

Für die allgemeinen Einrichtungsschritte nach dem Imaging (SSH, Samba, .NET) siehe [Allgemeines Nützliches für (embedded) Linux- und macOS-Entwicklung](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de).

## Installation mit Pi Imager

Der Raspberry Pi Imager ist das offizielle Tool, um Betriebssystem-Images auf SD-Karten oder SSDs zu schreiben. Er bietet komfortable Optionen zur Vorkonfiguration (Hostname, SSH, WLAN), was die Headless-Installation erheblich erleichtert.

**Download:** [Raspberry Pi Software (Imager)](https://www.raspberrypi.com/software/)

### Schritte im Pi Imager

Folgende Schritte bei der Installation empfehle ich:

- Raspberry Pi OS (64 bit) mit Pi Desktop
- WLAN gleich konfigurieren (falls nicht fest verkabelt und IP via DHCP)
- SSH aktivieren (mit Passwort, öffentlicher Schlüssel wird später konfiguriert)
- Raspberry Pi Connect aktivieren

### Testen mit Raspberry Pi Connect

Raspberry Pi Connect ermöglicht den sicheren Fernzugriff auf den Desktop oder das Terminal Ihres Raspberry Pi über einen Webbrowser, ohne dass eine komplexe VPN- oder Portweiterleitung konfiguriert werden muss.

**Funktionsweise:**
1. Stellen Sie sicher, dass "Raspberry Pi Connect" im Imager oder via `raspi-config` aktiviert wurde.
2. Melden Sie sich auf der Connect-Webseite an.
3. Verknüpfen Sie Ihren Pi mit Ihrem Account.
4. Greifen Sie von überall auf die grafische Oberfläche oder die Konsole zu.

**Link:** [Raspberry Pi Connect](https://connect.raspberrypi.com/)
