# Visual Studio Tutorial: SSH Remote Debugging with the SSH Remote Attach Extension
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs-de)*

This tutorial shows step by step how to use the **SSH Remote Attach** extension to build a .NET application directly from Visual Studio, deploy it to a target device, and remote-debug it over SSH – with a single click instead of the manual approach via `DebugAdapterHost.Launch` described in the [HelloPi Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample). The example used is the purpose-built [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) project.

## What is needed

- SSH Remote Attach extension installed and target device prepared (dotnet, passwordless SSH login, `vsdbg`) – see [Setup: SSH Remote Attach Extension for Visual Studio](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg)
- Local copy of the [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) sample
- Visual Studio 2026

## What was used

The following targets were used for this tutorial (already set up as profiles in the sample project):
- **Remote Pi**: Raspberry Pi 5, Debian GNU/Linux 13 (trixie), user **mike**, IP **192.168.178.69**
- **Remote MAC**: macOS (Apple Silicon), host **mbpmike**, user **mike**

Both profiles live in [Properties/launchSettings.json](https://github.com/mkollegger/iot/blob/main/samples/hellodebugger/Properties/launchSettings.json?plain=1) of the sample project and need to be adjusted for your own environment (see [Step 2](#step-2-adjust-the-ssh-profile)).

## Step 1: Open the project

Check out the [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) sample locally and open it in Visual Studio (`hellodebugger.slnx`).

Files relevant to this tutorial:
- `Program.cs` – with `--debug`, waits for an attached debugger and then calls `Debugger.Break()`
- `Properties/launchSettings.json` – contains the `SshRemoteAttach` profiles
- `hellodebugger.csproj` – target architectures (`osx-arm64`, `win-x64`, `linux-arm64`, `win-arm64`)

![Placeholder: Solution Explorer with hellodebugger](_assets/vsext-solution-explorer.png)
<!-- TODO Screenshot: Solution Explorer with the hellodebugger project open, Properties/launchSettings.json visible -->

## Step 2: Adjust the SSH profile

Open `Properties/launchSettings.json` and adjust an existing `SshRemoteAttach` profile (e.g. "Remote Pi") for your own environment: `sshHost`, `sshUser`, `remoteVsDbgPath`, `remoteDotnetPath`, `remoteWorkingDirectory`, `remoteAppDll`. Details on each property are in the table in [the setup guide, Step 5](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg#step-5-create-an-sshremoteattach-profile-in-launchsettingsjson).

![Placeholder: launchSettings.json in the editor](_assets/vsext-launchsettings.png)
<!-- TODO Screenshot: launchSettings.json in the Visual Studio editor with an adjusted SshRemoteAttach profile -->

## Step 3: Select the profile

Use the **SSH Remote Attach → SSH Profiles → Select SSH Profile...** toolbar (or the same command in the Extensions menu) to pick the profile to use, e.g. "Remote Pi" or "Remote MAC". If only one `SshRemoteAttach` profile exists, it is used automatically.

![Placeholder: profile selection dialog](_assets/vsext-select-profile.png)
<!-- TODO Screenshot: "Select SSH Profile..." dialog listing "Remote Pi" and "Remote MAC" -->

## Step 4: Start SSH Remote Debug

1. Set `hellodebugger` as the startup project (right-click → **Set as Startup Project**)
2. Run **Extensions menu → Start SSH Remote Debug** (or the run button in the "SSH Remote Attach" toolbar)

Visual Studio builds the project, deploys the output (if `deployLocalShare` is set), and connects to the target device over SSH to start `vsdbg`.

![Placeholder: Start SSH Remote Debug in toolbar/menu](_assets/vsext-start-debug.png)
<!-- TODO Screenshot: "SSH Remote Attach" toolbar / Extensions menu with the "Start SSH Remote Debug" command, currently selected profile visible -->

## Step 5: Debug

After launch (with the `--debug` argument, already set as `remoteAppArgs` in the profiles), `hellodebugger` waits for the attached debugger and then breaks via `Debugger.Break()`. Once Visual Studio stops, Locals, Call Stack, and breakpoints work as usual.

![Placeholder: debugger stopped in Visual Studio](_assets/vsext-debugging.png)
<!-- TODO Screenshot: Visual Studio in debug mode, stopped at Debugger.Break() in Program.cs, with Locals/Call Stack windows visible -->

**DONE**

## Troubleshooting

| Message | Cause / Fix |
|---|---|
| "No startup project is set." | Right-click `hellodebugger` and set it as the startup project |
| "No SshRemoteAttach profile found in launchSettings.json." | Check the profile's `commandName`, must be exactly `"SshRemoteAttach"` |
| "Build failed. Fix build errors and try again." | Fix build errors in the project first |
| SSH prompts for a password | Passwordless login not set up correctly, see [the setup guide, Step 2](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg#step-2-set-up-passwordless-ssh-login) |

## See also

- [Setup: SSH Remote Attach Extension for Visual Studio](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg)
- [HelloPi LED/Deployment/Remote Debugging Tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-HelloPiExample) (manual approach without the extension, and Visual Studio Code)
- [hellodebugger sample project](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger)
