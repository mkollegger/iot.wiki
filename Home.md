# Welcome to the mkollegger/iot Wiki
*This document is also available in other languages: [Deutsch](https://github.com/mkollegger/iot/wiki/Home-de)*

Welcome to the **mkollegger/iot** project documentation – a collection of C# libraries for embedded systems with a focus on modern .NET development.

## 🎯 About the Project

This project provides C# libraries for embedded systems, including chip support and hardware abstractions. It contains installation guides for various platforms such as Raspberry Pi, Arduino Meadow, and other embedded devices, with a strong focus on modern C# development with .NET 10.

## 📚 Main Areas

### 🔧 Libraries & Components

The project contains several specialized NuGet packages in the `src/Nuget` directory:

- **Mks.Iot.Ftdi** - FTDI chip support for USB-to-Serial/GPIO communication
- **Mks.Iot.I2c** - I2C bus communication for sensors and peripheral devices

### 💡 Examples & Tutorials

In the `samples` directory, you'll find practical implementations: 

#### **[HelloPi](https://github.com/mkollegger/iot/tree/main/samples/hellopi)** - Your Entry Point into Raspberry Pi Development

A simple yet meaningful example that demonstrates how to develop, deploy, and remote debug .NET 10 applications for the Raspberry Pi.

**Features:**
- 🔴 Control of 2 LEDs via GPIO
- 💻 Support for Visual Studio Code and Visual Studio 2026
- 🔍 Remote deployment and debugging
- 📖 Simple project structure for getting started

**What You'll Learn:**
- GPIO access with .NET 10
- Hardware control on the Raspberry Pi
- Cross-platform deployment
- Remote debugging from Visual Studio/VS Code

#### **[hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger)** - One-Click Remote Debugging with the SSH Remote Attach Extension

A minimal sample built to showcase the **SSH Remote Attach** extension for Visual Studio: build, deploy, and remote-debug a .NET application on a target device (Raspberry Pi, Linux, or macOS) over SSH with a single click – no manual `DebugAdapterHost.Launch` setup required.

**Features:**
- 🔌 One-click **"Start SSH Remote Debug"** command in Visual Studio
- 📦 Optional automatic deployment to an SMB share before launch
- 🎯 Ready-made `SshRemoteAttach` profiles for Raspberry Pi and macOS targets
- 🧵 Simple `Debugger.Break()` entry point for testing breakpoints, locals, and the call stack

**What You'll Learn:**
- Installing and configuring the SSH Remote Attach extension
- Defining `SshRemoteAttach` profiles in `launchSettings.json`
- One-click remote debugging from Visual Studio 2022/2026

See the [extension setup guide](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg) and the [Visual Studio tutorial](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs) for the full walkthrough.

## 🚀 Supported Platforms

The project is designed to be cross-platform and supports: 

### **IoT Devices**
- Raspberry Pi (recommended: Pi 4 or newer)
- Arduino
- ESP32
- Other embedded systems

### **Desktop**
- Windows PCs
- macOS
- Linux

### **Mobile**
- Tablets (Android, iOS)
- Smartphones

### **Cloud & Edge**
- Containers
- Cloud infrastructure

## 📖 Documentation Structure

The documentation is divided into the following areas:

| Area | Description |
|------|-------------|
| **Installation Guides** | Step-by-step guides for various platforms |
| **Configuration Notes** | Setup and configuration of the development environment |
| **Usage Examples** | Practical code examples and best practices |
| **Troubleshooting** | Solutions for common problems |

## 🎓 Getting Started

### Prerequisites

**For IoT Devices (e.g., Raspberry Pi):**
- IoT hardware (Raspberry Pi 4 or newer recommended)
- .NET 10 SDK installed
- GPIO access and appropriate peripherals (LEDs, sensors, etc.)

**For Desktop & Mobile:**
- Windows, macOS, or Linux
- .NET 10 SDK
- Visual Studio Code or Visual Studio 2026

**General:**
- Basic knowledge of C# and .NET
- Git for version control

### Quick Start

1. **Clone repository:**
   ```bash
   git clone https://github.com/mkollegger/iot.git
   cd iot
   ```

2. **Open sample project:**
   ```bash
   cd samples/hellopi
   ```

3. **Build and run:**
   - See detailed instructions in the Wiki pages (coming soon)

## 📋 Important Wiki Pages

- **[Installation Guide - Raspberry Pi]** *(coming soon)* - Detailed guide for Raspberry Pi setup
- **[Installation Guide - Linux]** *(coming soon)* - Linux-specific installation steps
- **[HelloPi Tutorial](https://github.com/mkollegger/iot/tree/main/samples/hellopi)** - Your first entry into IoT development
- **[SSH Remote Attach Extension Setup](https://github.com/mkollegger/iot/wiki/setup-sshremotedbg)** - Install and configure the Visual Studio extension for one-click SSH remote debugging
- **[Visual Studio Tutorial: SSH Remote Debugging](https://github.com/mkollegger/iot/wiki/Tutorials-SshRemoteDebugVs)** - Step-by-step walkthrough using the [hellodebugger](https://github.com/mkollegger/iot/tree/main/samples/hellodebugger) sample

## 🛠️ Development

### Project Structure

```
mkollegger/iot/
├── src/              # Source code and NuGet packages
│   ├── Nuget/        # NuGet libraries
│   └── Tests/        # Unit tests
├── samples/          # Sample projects
│   ├── hellopi/        # Raspberry Pi LED example
│   └── hellodebugger/  # SSH Remote Attach extension sample
└── doc/              # Additional documentation
```

### Technology Stack

- **Language:** C# 100%
- **Framework:** .NET 10
- **License:** MIT License
- **Platforms:** Windows, Linux, macOS, Embedded Systems

## 🤝 Contributing

Suggestions for new examples and improvements are welcome!  

## 📞 Support & Community

- **Issues:** [GitHub Issues](https://github.com/mkollegger/iot/issues)
- **Discussions:** Use GitHub Issues for questions and discussions
- **Source Code:** [GitHub Repository](https://github.com/mkollegger/iot)

## 📄 License

This project is licensed under the MIT License. For details, see the [LICENSE](https://github.com/mkollegger/iot/blob/main/LICENSE) file.

---

**Last updated:** August 2026  
