# Installation Guide for Raspberry Pi
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Installation-raspberrypi-de)*

This guide describes how to set up a Raspberry Pi as a development target for C# developers working with Visual Studio 2026. The goal is seamless integration for remote debugging and deployment.

For general Linux/macOS setup steps that follow after imaging (SSH, Samba, .NET), see [General Useful Information for (embedded) Linux and macOS Development](https://github.com/mkollegger/iot/wiki/Installation-linux-macos).

## Installation with Pi Imager

The Raspberry Pi Imager is the official tool for writing operating system images to SD cards or SSDs. It offers convenient options for pre-configuration (hostname, SSH, WLAN), which greatly simplifies headless installation.

**Download:** [Raspberry Pi Software (Imager)](https://www.raspberrypi.com/software/)

### Steps in Pi Imager

I recommend the following steps during installation:

- Raspberry Pi OS (64 bit) with Pi Desktop
- Configure WLAN immediately (if not hardwired and IP via DHCP)
- Enable SSH (with password, public key will be configured later)
- Enable Raspberry Pi Connect

### Testing with Raspberry Pi Connect

Raspberry Pi Connect allows secure remote access to your Raspberry Pi's desktop or terminal through a web browser, without the need to configure complex VPN or port forwarding.

**How it works:**
1. Ensure that "Raspberry Pi Connect" was enabled in the Imager or via `raspi-config`.
2. Sign in to the Connect website.
3. Link your Pi to your account.
4. Access the graphical interface or console from anywhere.

**Link:** [Raspberry Pi Connect](https://connect.raspberrypi.com/)
