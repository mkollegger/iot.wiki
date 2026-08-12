# General Useful Information for (embedded) Linux and macOS Development
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Installation-linux-macos-de)*

## Package Manager and Useful Tools

### Update Package Manager and Packages

On Debian-based Linux (e.g. Raspberry Pi OS, Ubuntu):
```bash
sudo apt update
sudo apt upgrade -y
```

On macOS with [Homebrew](https://brew.sh/):
```bash
brew update
brew upgrade
```

Install Midnight Commander

Linux:
```bash
sudo apt install mc
```
macOS:
```bash
brew install mc
```

### Infos about Hardware and OS

Linux:
```bash
cat /proc/device-tree/model
. /etc/os-release && echo "$PRETTY_NAME"
uname -r
uname -m
```
macOS:
```bash
sw_vers
uname -r
uname -m
```

## SSH (Foundation for Visual Studio Remote Debugging)

SSH (Secure Shell) is the standard method for remote access and the essential basis for remote debugging in Visual Studio 2026.

### Establishing Connection
Open a terminal (PowerShell or CMD) on Windows and enter the following:
```bash
ssh <username>@<ip-address-or-hostname>
```

### Creating SSH Key-Pair on Windows
To log in without a password (important for automated deployments), we create a key pair:
1. Open terminal and execute:
   ```bash
   ssh-keygen -t ed25519
   ```
   (Confirm the path with Enter and optionally set a passphrase).

2. Transfer the key to the target device.

   Since `ssh-copy-id` is not available by default on Windows, we use the following command in PowerShell to transfer the public key:

   ```powershell
   cat $HOME\.ssh\id_ed25519.pub | ssh <username>@<ip-address-or-hostname>'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
   ```
   After this, no password should be required with **ssh**.

3. Test with Visual Studio's Connection Manager
   In Visual Studio 2026 (also in 2022), SSH connections are managed in the "Cross-Platform" settings menu. This uses the [ConnectionManager](https://learn.microsoft.com/en-us/cpp/linux/connectionmanager-reference?view=msvc-180) tool.

   VisualStudio 2022
   ```powershell
   C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\VC\Linux\bin\ConnectionManagerExe"
   ```
   VisualStudio 2026
   ```powershell
   cd "C:\Program Files\Microsoft Visual Studio\18\Enterprise\Common7\IDE\VC\Linux\bin\ConnectionManagerExe"
   ```
   Establish connection for Visual Studio with:
   ```powershell
   .\ConnectionManager.exe add <username>@<ip-address-or-hostname>
   ```
   Or directly in Visual Studio in the settings menu!

### Optional: Modify SSH Server Config on the Target Device
Linux:
```bash
sudo nano /etc/ssh/sshd_config
```
Don't forget to restart ssh afterwards:
```bash
sudo systemctl restart ssh
```
macOS: SSH (Remote Login) is enabled via System Settings → General → Sharing → Remote Login, or on the command line:
```bash
sudo systemsetup -setremotelogin on
```

## Setting up Samba Server

To share files on the network, Samba is used. Follow the official Raspberry Pi documentation for installation and configuration (the steps apply to any Debian-based Linux system, not only Raspberry Pi):

**Official Documentation:** [Raspberry Pi Documentation - Samba](https://www.raspberrypi.com/documentation/computers/remote-access.html#sharing-a-folder-from-your-raspberry-pi)

### Summary of Steps
1. Update package lists:
   ```bash
   sudo apt update
   ```
2. Install Samba:
   ```bash
   sudo apt install samba samba-common-bin smbclient cifs-utils
   ```
3. Set Samba password for the user:
   ```bash
   sudo smbpasswd -a <username>
   ```
4. Create shared folder and adjust permissions.
   ```bash
   cd ~
   mkdir shared
   chmod 0740 shared
   ```
5. Edit the configuration file `/etc/samba/smb.conf`. 
   ```bash
   sudo nano /etc/samba/smb.conf
   ```
   Add the following at the end:
   ```
   [share]
      path = /home/[USERNAME]/shared
      browseable = yes
      writeable = yes
      create mask = 0775
      directory mask = 0775
      public = no
   ```
6. Restart Samba server
   ```bash
   sudo systemctl restart smbd
   ```

macOS has native file sharing built in (System Settings → General → Sharing → File Sharing), which can be used instead of installing Samba.

### Test on (Windows) Computer

Simply access the shared folder in Windows Explorer's address bar with:
```
\\<IP-OR-HOSTNAME>\share
```
Then enter username and password when prompted.

## .NET Installation (Global Access)

To install the latest .NET version and make it available system-wide, follow these steps. This is necessary for Visual Studio 2026 to find the runtime on the target device.

### Download and Run Installation Script
Use the official Microsoft installation script to install the latest LTS version (Long Term Support). It works on both Linux and macOS:

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel LTS
```
### Configure Global Access
By default, .NET is installed in the `~/.dotnet` directory. To be able to call `dotnet` from anywhere, we create a symbolic link in a directory that is included in the global system path:

```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```
On macOS with the default zsh shell, use `~/.zshrc` instead of `~/.bashrc`.

### Verify Installation
Restart the terminal or reload the environment variables. Then verify the installation with:

```bash
dotnet --version
```
You should now see the installed version number.
