# Setup: SSH Remote Attach Erweiterung für Visual Studio
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg)*

Die **SSH Remote Attach** Erweiterung fügt Visual Studio einen Befehl **"Start SSH Remote Debug"** hinzu. Sie liest `SshRemoteAttach`-Profile aus `launchSettings.json`, deployed optional den Build-Output auf eine SMB-Freigabe und startet anschließend `vsdbg` auf dem Zielgerät über SSH – ohne den bisher nötigen manuellen Umweg über `DebugAdapterHost.Launch` und eine handgepflegte `attach_vs202x.json`.

## Voraussetzungen

- Zielgerät (Raspberry Pi, Linux oder macOS) grundlegend eingerichtet, siehe [Allgemeines Nützliches für (embedded) Linux- und macOS-Entwicklung](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de) bzw. [Installationsanleitung für Raspberry Pi](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi-de)
- .NET auf dem Zielgerät installiert und global aufrufbar
- Passwortlose SSH-Anmeldung vom Entwicklungsrechner zum Zielgerät
- Remote Debugger (`vsdbg`) einmalig auf dem Zielgerät installiert
- Visual Studio 2022 (17.9 oder neuer) oder Visual Studio 2026 (18.0 oder neuer)
- Die SSH Remote Attach Erweiterung installiert (siehe unten)

Die ersten drei Punkte sind in der [Linux/macOS-Anleitung](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de) ausführlich beschrieben. Die wichtigsten Schritte daraus:

## Schritt 1: .NET auf dem Zielgerät installieren

Ausführliche Erklärung: [.NET Installation (Globaler Zugriff)](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de#net-installation-globaler-zugriff)

Kurzfassung, auf dem Zielgerät (Linux und macOS gleich):
```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel LTS
```
Danach `dotnet` global verfügbar machen (Linux: `~/.bashrc`, macOS: `~/.zshrc`):
```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```
Prüfen mit:
```bash
dotnet --version
```
Den vollständigen Pfad zu `dotnet` (z.B. `/home/mike/.dotnet/dotnet`) später für `remoteDotnetPath` im Profil merken (siehe [Schritt 5](#schritt-5-sshremoteattach-profil-in-launchsettingsjson-anlegen)).

## Schritt 2: Passwortlose SSH-Anmeldung einrichten

Ausführliche Erklärung: [SSH (Grundlage für Visual Studio Remote Debugging)](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de#ssh-grundlage-für-visual-studio-remote-debugging)

Kurzfassung, am Entwicklungsrechner (Windows):
1. Schlüsselpaar erzeugen:
   ```bash
   ssh-keygen -t ed25519
   ```
2. Öffentlichen Schlüssel auf das Zielgerät übertragen:
   ```powershell
   cat $HOME\.ssh\id_ed25519.pub | ssh <username>@<ip-adresse-oder-hostname> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
   ```
3. Testen – `ssh <username>@<ip-adresse-oder-hostname>` sollte jetzt ohne Passwort funktionieren.

Ohne diesen Schritt fragt die Erweiterung (bzw. der zugrunde liegende `ssh`-Prozess) bei jedem Start des Debuggers interaktiv nach einem Passwort, was `DebugAdapterHost.Launch` nicht unterstützt.

## Schritt 3: Remote Debugger (vsdbg) einmalig installieren

Es gibt (noch) keinen vollständig integrierten Weg, `vsdbg` zu installieren – Visual Studio erledigt das aber automatisch beim ersten manuellen Verbindungsaufbau:

1. In Visual Studio: **Debug → Attach to Process...** (**CTRL+ALT+P**)
2. Als Verbindungstyp "SSH" wählen und Host/User des Zielgeräts angeben
3. Visual Studio installiert daraufhin automatisch `vsdbg` auf dem Zielgerät, z.B. nach `~/.vs-debugger/vs2022/vsdbg`

Diesen Pfad später für `remoteVsDbgPath` im Profil verwenden (siehe [Schritt 5](#schritt-5-sshremoteattach-profil-in-launchsettingsjson-anlegen)).

> Dieser Schritt ist nur einmal pro Zielgerät nötig. Details und Hintergrund dazu im [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de).

## Schritt 4: Erweiterung installieren

Die Erweiterung steht in zwei Varianten zum Download bereit:

- **GitHub Releases** (VSIX-Datei zum manuellen Installieren): [mkollegger/iot – Releases](https://github.com/mkollegger/iot/releases) <!-- TODO: Sobald ein Release veröffentlicht ist, direkt auf das passende Release/Asset verlinken, z.B. https://github.com/mkollegger/iot/releases/tag/<TAG> -->
- **Visual Studio Marketplace** (Installation direkt über "Erweiterungen verwalten" in Visual Studio): [SSH Remote Attach auf der Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=<PUBLISHER-ID>.MksSshRemoteAttachExtension) <!-- TODO: Platzhalter-Link. Nach Veröffentlichung im Visual Studio Gallery/Marketplace echten itemName (Publisher-Id.Erweiterungs-Id) einsetzen. -->

Installation per VSIX:
1. VSIX-Datei von der Releases-Seite herunterladen
2. Datei doppelklicken → VSIX Installer startet
3. Visual Studio-Version(en) auswählen, in denen installiert werden soll
4. Visual Studio neu starten

Installation über die Marketplace/Gallery:
1. In Visual Studio: **Extensions → Manage Extensions**
2. Nach "SSH Remote Attach" suchen
3. **Download** klicken, Visual Studio neu starten

![Platzhalter: VSIX Installer Dialog](_assets/vsext-vsix-install.png)
<!-- TODO Screenshot: VSIX-Installer-Dialog beim Doppelklick auf die heruntergeladene .vsix-Datei -->

## Schritt 5: SshRemoteAttach-Profil in launchSettings.json anlegen

Die Erweiterung liest Profile aus `Properties/launchSettings.json`, deren `commandName` auf `"SshRemoteAttach"` steht. Beispiel (aus dem [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) Beispielprojekt):

```json
{
  "profiles": {
    "Remote Pi": {
      "commandName": "SshRemoteAttach",
      "sshHost": "192.168.178.69",
      "sshUser": "mike",
      "sshIdentityFile": null,
      "sshExecutable": "C:\\Windows\\System32\\OpenSSH\\ssh.exe",
      "useSudo": true,
      "remoteVsDbgPath": "/home/mike/.vs-debugger/vs2022/vsdbg",
      "remoteDotnetPath": "/home/mike/.dotnet/dotnet",
      "remoteWorkingDirectory": "/home/mike/shared/debug/hellopi/bin/Debug/net10.0/linux-arm64",
      "remoteAppDll": "hellopi.dll",
      "remoteAppArgs": "--debug",
      "deployLocalShare": "\\\\192.168.178.69\\share\\debug\\hellopi",
      "deployBeforeLaunch": true
    }
  }
}
```

Bedeutung der Eigenschaften:

| Eigenschaft | Pflicht | Beschreibung |
|---|---|---|
| `sshHost` | ✅ | Hostname oder IP des Zielgeräts |
| `sshUser` | ✅ | SSH-Benutzer auf dem Zielgerät |
| `remoteVsDbgPath` | ✅ | Absoluter Pfad zu `vsdbg` auf dem Zielgerät (siehe [Schritt 3](#schritt-3-remote-debugger-vsdbg-einmalig-installieren)) |
| `remoteDotnetPath` | ✅ | Absoluter Pfad zu `dotnet` auf dem Zielgerät (siehe [Schritt 1](#schritt-1-net-auf-dem-zielgerät-installieren)) |
| `remoteWorkingDirectory` | ✅ | Arbeitsverzeichnis mit der Anwendungs-DLL auf dem Zielgerät |
| `remoteAppDll` | ✅ | Dateiname der Haupt-DLL (nicht der volle Pfad) |
| `sshIdentityFile` | – | Pfad zu einem SSH-Identity-File (`-i`); `null` verwendet den Standard-Key aus [Schritt 2](#schritt-2-passwortlose-ssh-anmeldung-einrichten) |
| `sshExecutable` | – | Pfad zum SSH-Client unter Windows (Standard: `C:\Windows\System32\OpenSSH\ssh.exe`) |
| `useSudo` | – | `vsdbg` mit `sudo` starten (Standard: `false`) |
| `remoteAppArgs` | – | Zusätzliche Kommandozeilenargumente für die Anwendung |
| `deployLocalShare` | – | UNC-Pfad einer lokal gemounteten SMB-Freigabe, die `remoteWorkingDirectory` spiegelt (siehe [Samba Server einrichten](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de#samba-server-einrichten)) |
| `deployBeforeLaunch` | – | Vor dem Start automatisch auf `deployLocalShare` deployen (Standard: `true`) |

Ist `deployLocalShare` gesetzt, kopiert die Erweiterung den Build-Output vor jedem Start automatisch auf die Freigabe – ein separates `dotnet build` mit UNC-Pfad in der `.csproj` (wie im [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de) beschrieben) ist dann nicht mehr nötig.

## Schritt 6: Verwendung in Visual Studio

Nach der Installation stehen zwei Befehle zur Verfügung:

- **Extensions-Menü → Start SSH Remote Debug** (oder über die Toolbar "SSH Remote Attach"): baut das Startprojekt, deployed optional und startet den Remote-Debugger mit dem aktuell ausgewählten Profil
- **SSH Profiles → Select SSH Profile...**: Auswahl des zu verwendenden Profils, falls mehrere `SshRemoteAttach`-Profile in `launchSettings.json` vorhanden sind

Ablauf:
1. Startprojekt setzen (Rechtsklick → **Set as Startup Project**)
2. Über **SSH Profiles → Select SSH Profile...** das gewünschte Profil wählen
3. **Start SSH Remote Debug** ausführen

**FERTIG** – Visual Studio baut, deployed (falls konfiguriert) und hängt den Debugger über SSH an die Anwendung auf dem Zielgerät an.

Eine bebilderte Schritt-für-Schritt-Anleitung mit dem [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) Beispiel gibt es im [Visual Studio Tutorial: SSH Remote Debugging](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs-de).

## Siehe auch

- [Visual Studio Tutorial: SSH Remote Debugging](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs-de)
- [HelloPi LED/Deployment/Remote Debugging Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de) (manueller Weg ohne Erweiterung, sowie Visual Studio Code)
- [Allgemeines Nützliches für (embedded) Linux- und macOS-Entwicklung](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de)
