# Installation Guide for Raspberry Pi
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi-de)*

This guide describes how to set up a Raspberry Pi as a development target for C# developers working with Visual Studio 2026. The goal is seamless integration for remote debugging and deployment.

## 1. Installation with Pi Imager

The Raspberry Pi Imager is the official tool for writing operating system images to SD cards or SSDs. It offers convenient options for pre-configuration (hostname, SSH, WLAN), which greatly simplifies headless installation.

**Download:** [Raspberry Pi Software (Imager)](https://www.raspberrypi.com/software/)

### 1.1. Steps in Pi Imager

I recommend the following steps during installation:

- Raspberry Pi OS (64 bit) with Pi Desktop
- Configure WLAN immediately (if not hardwired and IP via DHCP)
- Enable SSH (with password, public key will be configured later)
- Enable Raspberry Pi Connect

### 1.2. Testing with Raspberry Pi Connect

Raspberry Pi Connect allows secure remote access to your Raspberry Pi's desktop or terminal through a web browser, without the need to configure complex VPN or port forwarding.

**How it works:**
1. Ensure that "Raspberry Pi Connect" was enabled in the Imager or via `raspi-config`.
2. Sign in to the Connect website.
3. Link your Pi to your account.
4. Access the graphical interface or console from anywhere.

**Link:** [Raspberry Pi Connect](https://connect.raspberrypi.com/)

## 2. SSH (Foundation for Visual Studio Remote Debugging)

SSH (Secure Shell) is the standard method for remote access and the essential basis for remote debugging in Visual Studio 2026.

### 2.1. Establishing Connection
Open a terminal (PowerShell or CMD) on Windows and enter the following:
```bash
ssh <username>@<ip-address-or-hostname>
```

### 2.2. Creating SSH Key-Pair on Windows
To log in without a password (important for automated deployments), we create a key pair:
1. Open terminal and execute:
   ```bash
   ssh-keygen -t ed25519
   ```
   (Confirm the path with Enter and optionally set a passphrase).

2. Transfer the key to the Pi.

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

### 2.3. Optional: Modify Local Config on the Pi
```bash
sudo nano /etc/ssh/sshd_config
```
Don't forget to restart ssh afterwards:
```bash
sudo systemctl restart ssh
```
## 3. Setting up Samba Server

To share files on the network, Samba is used. Follow the official Raspberry Pi documentation for installation and configuration:

**Official Documentation:** [Raspberry Pi Documentation - Samba](https://www.raspberrypi.com/documentation/computers/remote-access.html#sharing-a-folder-from-your-raspberry-pi)

### 3.1. Summary of Steps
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

### 3.2. Test on (Windows) Computer

Simply access the Raspberry Pi in Windows Explorer's address bar with:
```
\\<IP-OR-HOSTNAME-PI>\shared
```
Then enter username and password when prompted.

## 4. .NET Installation (Global Access)

To install the latest .NET version and make it available system-wide, follow these steps. This is necessary for Visual Studio 2026 to find the runtime on the target device.

### 4.1. Download and Run Installation Script
Use the official Microsoft installation script to install the latest LTS version (Long Term Support):

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel LTS
```
### 4.2. Configure Global Access
By default, .NET is installed in the `~/.dotnet` directory. To be able to call `dotnet` from anywhere, we create a symbolic link in a directory that is included in the global system path:

```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```

### 4.3. Verify Installation
Restart the terminal or reload the environment variables. Then verify the installation with:

```bash
dotnet --version
```
You should now see the installed version number.
