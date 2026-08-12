# Deployment und Debugging auf einen Raspberry Pi
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample)*

In diesem Tutorial wird erklärt, wie ein Deployment auf einen Raspberry Pi funktioniert. Danach wird der Visual Studio Debugger auf dem Pi via SSH gestartet und dann die Applikation mit Debugger gestartet. Dieses Tutorial zeigt, wie das in Visual Studio 2026 und Visual Studio Code funktioniert. Es funktioniert analog in Visual Studio 2022 und Visual Studio 2019.
## Was wird benötigt
- Raspberry Pi - Vorbereitet laut den Anleitungen [Raspberry Pi](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi) und [Linux/macOS](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de)
- LED angeschlossen an PIN 21
- Lokale Version des [hellopi](https://github.com/mkollegger/iot/tree/main/samples/hellopi)
- Visual Studio 2026 UND/ODER
- Visual Studio Code

**Feststellen des eigenen Pi:**
```bash
cat /proc/device-tree/model
```
Liefert:
```
Raspberry Pi 5 Model B Rev 1.0
```
**Feststellen des eigenen des OS:**
```bash
. /etc/os-release && echo "$PRETTY_NAME"
uname -r
uname -m
```
Liefert:
```
Debian GNU/Linux 13 (trixie)
6.12.47+rpt-rpi-2712
aarch64
```
## Verwendet wurde
Für die Erstellung des Tutorials wurde folgende Hardware und Einstellungen verwendet:
- Raspberry Pi 5 Model B Rev 1.0 mit Debian GNU/Linux 13 (trixie) (64bit)
- user am Pi **mike**
- IP des Pi: **192.168.178.69**
- Samba Share: **\\192.168.178.69\share** gemappt auf **/home/mike/shared** auf dem Pi
- Gelbe LED (mit integrierten Vorwiderstand) auf Pin 21
## Remote Deployment
Funktioniert der Samba Server, kann direkt auf den Pi deployed werden. Wichtig dabei ist nur, dass der richtige Pfad in der csproj und die richtige Zielarchitektur angegeben wird:

Auszug aus [hellopi.csproj](https://github.com/mkollegger/iot/blob/main/samples/hellopi/hellopi.csproj?plain=1):
```xml
<PropertyGroup>
    <RuntimeIdentifier>linux-arm64</RuntimeIdentifier>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
    <BaseOutputPath>\\192.168.178.69\share\debug\hellopi\bin</BaseOutputPath>
    ...
</PropertyGroup>
```
Einfach die eigene Pi IP-Adresse aktualisieren und dann war es das mit dem Deployment. Das funktioniert dann bereits in Visual Studio Code und in Visual Studio 2026.
Auch über die CLI funktioniert es am Rechner mit ```dotnet build``` aus dem Projektordner aus.
Am Pi findet man dann folgende Dateien:
![Deployment auf Pi](_assets/filesonpi.png)
# Remote Debugging in Visual Studio 2026
Leider gibt es nach wie vor keinen komplett integrierten Weg in Visual Studio 2026. Aber es ist gut vorbereitet. Folgenden Weg verwendet der Autor:

1. **Einmalig** Visual Studio mit dem Pi (Debug->Attach to Process) verbinden **CTRL+ALT+P** (installiert dann automatisch den ```vsdbg```). Danach sollte am Pi der Visual Studio Debugger installiert sein. In meinem Fall ist er im Ordner ```~/.vs-debugger/vs2022```
1. Anpassen der [attach_vs202x.json](https://github.com/mkollegger/iot/blob/main/samples/hellopi/attach_vs202x.json?plain=1)
1. Starten der (Remote)Anwendung im Debugger mit ```DebugAdapterHost.Launch /LaunchJson:attach_vs202x.json``` im **Command Window**

**FERTIG**

![Debugging Visual Studio 2026](_assets/dbgvs2026.png)

# Remote Debugging in Visual Studio Code
Folgenden Weg verwendet der Autor:
- Anpassen der [launch.json](https://github.com/mkollegger/iot/blob/main/samples/hellopi/.vscode/launch.json) im Ordner ```.vscode```
- Starten der Anwendung:

    ![alt text](_assets/runvscode.png)

**FERTIG**

![alt text](_assets/dbgvscode.png)
