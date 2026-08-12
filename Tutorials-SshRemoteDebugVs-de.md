# Visual Studio Tutorial: SSH Remote Debugging mit der SSH Remote Attach Erweiterung
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs)*

Dieses Tutorial zeigt Schritt für Schritt, wie mit der **SSH Remote Attach** Erweiterung eine .NET-Anwendung direkt aus Visual Studio gebaut, auf ein Zielgerät deployed und per SSH remote gedebuggt wird – mit einem Klick statt dem manuellen Weg über `DebugAdapterHost.Launch`, der im [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de) beschrieben ist. Als Beispiel dient das dafür vorbereitete Projekt [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger).

## Was wird benötigt

- SSH Remote Attach Erweiterung installiert und Zielgerät vorbereitet (dotnet, passwortlose SSH-Anmeldung, `vsdbg`) – siehe [Setup: SSH Remote Attach Erweiterung für Visual Studio](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg-de)
- Lokale Version des [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) Beispiels
- Visual Studio 2026

## Verwendet wurde

Für dieses Tutorial wurden folgende Ziele verwendet (im Beispielprojekt bereits als Profile hinterlegt):
- **Remote Pi**: Raspberry Pi 5, Debian GNU/Linux 13 (trixie), user **mike**, IP **192.168.178.69**
- **Remote MAC**: macOS (Apple Silicon), Host **mbpmike**, user **mike**

Beide Profile liegen in [Properties/launchSettings.json](https://github.com/mkollegger/iot/blob/main/samples/hellodebugger/Properties/launchSettings.json?plain=1) des Beispielprojekts und müssen für die eigene Umgebung angepasst werden (siehe [Schritt 2](#schritt-2-ssh-profil-anpassen)).

## Schritt 1: Projekt öffnen

Das Beispielprojekt [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) lokal auschecken und in Visual Studio öffnen (`hellodebugger.slnx`).

Die für dieses Tutorial relevanten Dateien:
- `Program.cs` – wartet bei `--debug` auf einen angehängten Debugger und ruft dann `Debugger.Break()`
- `Properties/launchSettings.json` – enthält die `SshRemoteAttach`-Profile
- `hellodebugger.csproj` – Zielarchitekturen (`osx-arm64`, `win-x64`, `linux-arm64`, `win-arm64`)

![Platzhalter: Solution Explorer mit hellodebugger](_assets/vsext-solution-explorer.png)
<!-- TODO Screenshot: Solution Explorer mit geöffnetem hellodebugger-Projekt, Properties/launchSettings.json sichtbar -->

## Schritt 2: SSH-Profil anpassen

`Properties/launchSettings.json` öffnen und ein bestehendes `SshRemoteAttach`-Profil (z.B. "Remote Pi") an die eigene Umgebung anpassen: `sshHost`, `sshUser`, `remoteVsDbgPath`, `remoteDotnetPath`, `remoteWorkingDirectory`, `remoteAppDll`. Details zu jeder Eigenschaft stehen in der Tabelle im [Setup-Guide, Schritt 5](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg-de#schritt-5-sshremoteattach-profil-in-launchsettingsjson-anlegen).

![Platzhalter: launchSettings.json im Editor](_assets/vsext-launchsettings.png)
<!-- TODO Screenshot: launchSettings.json im Visual Studio Editor mit einem angepassten SshRemoteAttach-Profil -->

## Schritt 3: Profil auswählen

Über die Toolbar **SSH Remote Attach → SSH Profiles → Select SSH Profile...** (oder das gleichnamige Kommando im Extensions-Menü) das gewünschte Profil auswählen, z.B. "Remote Pi" oder "Remote MAC". Ist nur ein `SshRemoteAttach`-Profil vorhanden, wird es automatisch verwendet.

![Platzhalter: Profilauswahl-Dialog](_assets/vsext-select-profile.png)
<!-- TODO Screenshot: "Select SSH Profile..."-Dialog mit den Profilen "Remote Pi" und "Remote MAC" -->

## Schritt 4: Start SSH Remote Debug

1. `hellodebugger` als Startprojekt setzen (Rechtsklick → **Set as Startup Project**)
2. **Extensions-Menü → Start SSH Remote Debug** ausführen (oder den Play-Button in der Toolbar "SSH Remote Attach")

Visual Studio baut das Projekt, deployed den Output (falls `deployLocalShare` gesetzt ist) und verbindet sich per SSH mit dem Zielgerät, um `vsdbg` zu starten.

![Platzhalter: Start SSH Remote Debug in Toolbar/Menü](_assets/vsext-start-debug.png)
<!-- TODO Screenshot: Toolbar "SSH Remote Attach" bzw. Extensions-Menü mit dem Befehl "Start SSH Remote Debug", aktuell ausgewähltes Profil sichtbar -->

## Schritt 5: Debuggen

`hellodebugger` wartet nach dem Start (Parameter `--debug`, bereits in den Profilen als `remoteAppArgs` hinterlegt) auf den angehängten Debugger und bricht danach mit `Debugger.Break()`. Sobald Visual Studio anhält, stehen Locals, Call Stack und Breakpoints wie gewohnt zur Verfügung.

![Platzhalter: Debugger angehalten in Visual Studio](_assets/vsext-debugging.png)
<!-- TODO Screenshot: Visual Studio im Debug-Modus, angehalten bei Debugger.Break() in Program.cs, mit Locals/Call Stack Fenster -->

**FERTIG**

## Troubleshooting

| Meldung | Ursache / Lösung |
|---|---|
| "No startup project is set." | `hellodebugger` per Rechtsklick als Startprojekt setzen |
| "No SshRemoteAttach profile found in launchSettings.json." | `commandName` im Profil prüfen, muss exakt `"SshRemoteAttach"` sein |
| "Build failed. Fix build errors and try again." | Build-Fehler im Projekt zuerst beheben |
| SSH fragt nach einem Passwort | Passwortlose Anmeldung nicht korrekt eingerichtet, siehe [Setup-Guide, Schritt 2](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg-de#schritt-2-passwortlose-ssh-anmeldung-einrichten) |

## Siehe auch

- [Setup: SSH Remote Attach Erweiterung für Visual Studio](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg-de)
- [HelloPi LED/Deployment/Remote Debugging Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de) (manueller Weg ohne Erweiterung, sowie Visual Studio Code)
- [hellodebugger Beispielprojekt](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger)
