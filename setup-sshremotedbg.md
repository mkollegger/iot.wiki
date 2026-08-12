# Setup: SSH Remote Attach Extension for Visual Studio
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg-de)*

The **SSH Remote Attach** extension adds a **"Start SSH Remote Debug"** command to Visual Studio. It reads `SshRemoteAttach` profiles from `launchSettings.json`, optionally deploys the build output to an SMB share, and then starts `vsdbg` on the target device over SSH – without the previously required manual detour through `DebugAdapterHost.Launch` and a hand-maintained `attach_vs202x.json`.

## Prerequisites

- Target device (Raspberry Pi, Linux, or macOS) set up, see [General Useful Information for (embedded) Linux and macOS Development](https://github.com/mkollegger/iot/wiki/Installation-linux-macos) and [Installation Guide for Raspberry Pi](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi)
- .NET installed on the target device and globally callable
- Passwordless SSH login from the development machine to the target device
- Remote debugger (`vsdbg`) installed once on the target device
- Visual Studio 2022 (17.9 or newer) or Visual Studio 2026 (18.0 or newer)
- The SSH Remote Attach extension installed (see below)

The first three points are described in detail in the [Linux/macOS guide](https://github.com/mkollegger/iot/wiki/Installation-linux-macos). The key steps from there:

## Step 1: Install .NET on the target device

Full explanation: [.NET Installation (Global Access)](https://github.com/mkollegger/iot/wiki/Installation-linux-macos#net-installation-global-access)

Short version, on the target device (Linux and macOS alike):
```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel LTS
```
Then make `dotnet` globally available (Linux: `~/.bashrc`, macOS: `~/.zshrc`):
```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```
Verify with:
```bash
dotnet --version
```
Note the full path to `dotnet` (e.g. `/home/mike/.dotnet/dotnet`) for later use as `remoteDotnetPath` in the profile (see [Step 5](#step-5-create-an-sshremoteattach-profile-in-launchsettingsjson)).

## Step 2: Set up passwordless SSH login

Full explanation: [SSH (Foundation for Visual Studio Remote Debugging)](https://github.com/mkollegger/iot/wiki/Installation-linux-macos#ssh-foundation-for-visual-studio-remote-debugging)

Short version, on the development machine (Windows):
1. Generate a key pair:
   ```bash
   ssh-keygen -t ed25519
   ```
2. Transfer the public key to the target device:
   ```powershell
   cat $HOME\.ssh\id_ed25519.pub | ssh <username>@<ip-address-or-hostname> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
   ```
3. Test – `ssh <username>@<ip-address-or-hostname>` should now work without a password.

Without this step, the extension (or the underlying `ssh` process) would prompt interactively for a password on every debugger start, which `DebugAdapterHost.Launch` does not support.

## Step 3: Install the remote debugger (vsdbg) once

There is (still) no fully integrated way to install `vsdbg` – but Visual Studio does it automatically on the first manual connection:

1. In Visual Studio: **Debug → Attach to Process...** (**CTRL+ALT+P**)
2. Choose "SSH" as connection type and enter host/user of the target device
3. Visual Studio then automatically installs `vsdbg` on the target device, e.g. under `~/.vs-debugger/vs2022/vsdbg`

Use this path later for `remoteVsDbgPath` in the profile (see [Step 5](#step-5-create-an-sshremoteattach-profile-in-launchsettingsjson)).

> This step is only needed once per target device. Details and background in the [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample).

## Step 4: Install the extension

The extension is available for download in two ways:

- **GitHub Releases** (VSIX file for manual installation): [mkollegger/iot – Releases](https://github.com/mkollegger/iot/releases) <!-- TODO: once a release is published, link directly to the matching release/asset, e.g. https://github.com/mkollegger/iot/releases/tag/<TAG> -->
- **Visual Studio Marketplace** (install directly via "Manage Extensions" in Visual Studio): [SSH Remote Attach on the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=<PUBLISHER-ID>.MksSshRemoteAttachExtension) <!-- TODO: Placeholder link. After publishing to the Visual Studio Gallery/Marketplace, insert the real itemName (publisher-id.extension-id). -->

Installing via VSIX:
1. Download the VSIX file from the Releases page
2. Double-click the file → the VSIX Installer starts
3. Select the Visual Studio version(s) to install into
4. Restart Visual Studio

Installing via the Marketplace/Gallery:
1. In Visual Studio: **Extensions → Manage Extensions**
2. Search for "SSH Remote Attach"
3. Click **Download**, then restart Visual Studio

![Placeholder: VSIX installer dialog](_assets/vsext-vsix-install.png)
<!-- TODO Screenshot: VSIX installer dialog when double-clicking the downloaded .vsix file -->

## Step 5: Create an SshRemoteAttach profile in launchSettings.json

The extension reads profiles from `Properties/launchSettings.json` whose `commandName` is `"SshRemoteAttach"`. Example (from the [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) sample project):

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

Meaning of the properties:

| Property | Required | Description |
|---|---|---|
| `sshHost` | ✅ | Hostname or IP of the target device |
| `sshUser` | ✅ | SSH user on the target device |
| `remoteVsDbgPath` | ✅ | Absolute path to `vsdbg` on the target device (see [Step 3](#step-3-install-the-remote-debugger-vsdbg-once)) |
| `remoteDotnetPath` | ✅ | Absolute path to `dotnet` on the target device (see [Step 1](#step-1-install-net-on-the-target-device)) |
| `remoteWorkingDirectory` | ✅ | Working directory containing the application DLL on the target device |
| `remoteAppDll` | ✅ | Filename of the main DLL (not the full path) |
| `sshIdentityFile` | – | Path to an SSH identity file (`-i`); `null` uses the default key from [Step 2](#step-2-set-up-passwordless-ssh-login) |
| `sshExecutable` | – | Path to the SSH client on Windows (default: `C:\Windows\System32\OpenSSH\ssh.exe`) |
| `useSudo` | – | Start `vsdbg` with `sudo` (default: `false`) |
| `remoteAppArgs` | – | Extra command-line arguments for the application |
| `deployLocalShare` | – | UNC path of a locally mounted SMB share mirroring `remoteWorkingDirectory` (see [Setting up Samba Server](https://github.com/mkollegger/iot/wiki/Installation-linux-macos#setting-up-samba-server)) |
| `deployBeforeLaunch` | – | Automatically deploy to `deployLocalShare` before launch (default: `true`) |

If `deployLocalShare` is set, the extension automatically copies the build output to the share before every launch – a separate `dotnet build` with a UNC path in the `.csproj` (as described in the [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample)) is then no longer necessary.

## Step 6: Usage in Visual Studio

After installation, two commands are available:

- **Extensions menu → Start SSH Remote Debug** (or via the "SSH Remote Attach" toolbar): builds the startup project, optionally deploys, and starts the remote debugger with the currently selected profile
- **SSH Profiles → Select SSH Profile...**: choose which profile to use if multiple `SshRemoteAttach` profiles exist in `launchSettings.json`

Workflow:
1. Set the startup project (right-click → **Set as Startup Project**)
2. Choose the desired profile via **SSH Profiles → Select SSH Profile...**
3. Run **Start SSH Remote Debug**

**DONE** – Visual Studio builds, deploys (if configured), and attaches the debugger over SSH to the application on the target device.

A step-by-step walkthrough with screenshots using the [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) sample is available in the [Visual Studio Tutorial: SSH Remote Debugging](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs).

## See also

- [Visual Studio Tutorial: SSH Remote Debugging](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs)
- [HelloPi LED/Deployment/Remote Debugging Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample) (manual approach without the extension, and Visual Studio Code)
- [General Useful Information for (embedded) Linux and macOS Development](https://github.com/mkollegger/iot/wiki/Installation-linux-macos)
