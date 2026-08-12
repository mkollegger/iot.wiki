# Deployment and Debugging on a Raspberry Pi
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample-de)*

This tutorial explains how deployment to a Raspberry Pi works. Afterwards, the Visual Studio debugger is started on the Pi via SSH and then the application is started with the debugger. This tutorial shows how this works in Visual Studio 2026 and Visual Studio Code. It works analogously in Visual Studio 2022 and Visual Studio 2019.
## What is needed
- Raspberry Pi - Prepared according to the [Raspberry Pi](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi) and [Linux/macOS](https://github.com/mkollegger/iot/wiki/Installation-linux-macos) installation guides
- LED connected to PIN 21
- Local version of [hellopi](https://github.com/mkollegger/iot/tree/main/samples/hellopi)
- Visual Studio 2026 AND/OR
- Visual Studio Code

**Detecting your own Pi:**
```bash
cat /proc/device-tree/model
```
Returns:
```
Raspberry Pi 5 Model B Rev 1.0
```
**Detecting your OS:**
```bash
. /etc/os-release && echo "$PRETTY_NAME"
uname -r
uname -m
```
Returns:
```
Debian GNU/Linux 13 (trixie)
6.12.47+rpt-rpi-2712
aarch64
```
## What was used
The following hardware and settings were used to create the tutorial:
- Raspberry Pi 5 Model B Rev 1.0 with Debian GNU/Linux 13 (trixie) (64bit)
- user on Pi **mike**
- IP of the Pi: **192.168.178.69**
- Samba Share: **\\192.168.178.69\share** mapped to **/home/mike/shared** on the Pi
- Yellow LED (with integrated resistor) on Pin 21
## Remote Deployment
If the Samba server is working, you can deploy directly to the Pi. The only important thing is that the correct path in the csproj and the correct target architecture are specified:

Excerpt from [hellopi.csproj](https://github.com/mkollegger/iot/blob/main/samples/hellopi/hellopi.csproj?plain=1):
```xml
<PropertyGroup>
    <RuntimeIdentifier>linux-arm64</RuntimeIdentifier>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
    <BaseOutputPath>\\192.168.178.69\share\debug\hellopi\bin</BaseOutputPath>
    ...
</PropertyGroup>
```
Simply update your Pi IP address and that's it for deployment. This then already works in Visual Studio Code and in Visual Studio 2026.
It also works on the machine via CLI with ```dotnet build``` from the project folder.
On the Pi you will then find the following files:
![Deployment on Pi](_assets/filesonpi.png)
# Remote Debugging in Visual Studio 2026
Unfortunately, there is still no fully integrated way in Visual Studio 2026. But it is well prepared. The author uses the following approach:

1. **Once** connect Visual Studio to the Pi (Debug->Attach to Process) **CTRL+ALT+P** (then automatically installs ```vsdbg```). After that, the Visual Studio debugger should be installed on the Pi. In my case, it is in the folder ```~/.vs-debugger/vs2022```
1. Adjust the [attach_vs202x.json](https://github.com/mkollegger/iot/blob/main/samples/hellopi/attach_vs202x.json?plain=1)
1. Start the (remote) application in the debugger with ```DebugAdapterHost.Launch /LaunchJson:attach_vs202x.json``` in the **Command Window**

**DONE**

![Debugging Visual Studio 2026](_assets/dbgvs2026.png)

Remote Debugging in Visual Studio Code
The author uses the following approach:
- Adjust the [launch.json](https://github.com/mkollegger/iot/blob/main/samples/hellopi/.vscode/launch.json) in the ```.vscode``` folder
- Start the application:

    ![alt text](_assets/runvscode.png)

**DONE**

![alt text](_assets/dbgvscode.png)