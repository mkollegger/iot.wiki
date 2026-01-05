# Willkommen im mkollegger/iot Wiki
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Home)*

Willkommen zur Dokumentation des **mkollegger/iot** Projekts – einer Sammlung von C# Bibliotheken für eingebettete Systeme mit Fokus auf moderne . NET-Entwicklung.

## 🎯 Über das Projekt

Dieses Projekt bietet C# Libraries für Embedded Systems, einschließlich Chip-Support und Hardware-Abstraktionen. Es enthält Installationsanleitungen für verschiedene Plattformen wie Raspberry Pi, Arduino Meadow und andere eingebettete Geräte, mit einem starken Fokus auf moderne C# Entwicklung mit .NET 10.

## 📚 Hauptbereiche

### 🔧 Bibliotheken & Komponenten

Das Projekt enthält mehrere spezialisierte NuGet-Pakete im `src/Nuget` Verzeichnis:

- **Mks.Iot.Ftdi** - FTDI-Chip-Unterstützung für USB-zu-Serial/GPIO-Kommunikation
- **Mks.Iot.I2c** - I2C-Bus-Kommunikation für Sensoren und Peripheriegeräte

### 💡 Beispiele & Tutorials

Im `samples` Verzeichnis finden Sie praktische Implementierungen: 

#### **[HelloPi](https://github.com/mkollegger/iot/tree/main/samples/hellopi)** - Ihr Einstieg in die Raspberry Pi Entwicklung

Ein einfaches aber aussagekräftiges Beispiel, das demonstriert wie man .NET 10 Anwendungen für den Raspberry Pi entwickelt, deployed und remote debuggt.

**Features:**
- 🔴 Steuerung von 2 LEDs über GPIO
- 💻 Unterstützung für Visual Studio Code und Visual Studio 2026
- 🔍 Remote Deployment und Debugging
- 📖 Einfache Projektstruktur für erste Schritte

**Was Sie lernen:**
- GPIO-Zugriff unter .NET 10
- Hardware-Steuerung auf dem Raspberry Pi
- Cross-Platform Deployment
- Remote-Debugging von Visual Studio/VS Code

## 🚀 Unterstützte Plattformen

Das Projekt ist plattformübergreifend konzipiert und unterstützt: 

### **IoT-Geräte**
- Raspberry Pi (empfohlen: Pi 4 oder neuer)
- Arduino
- ESP32
- Andere Embedded-Systeme

### **Desktop**
- Windows PCs
- macOS
- Linux

### **Mobile**
- Tablets (Android, iOS)
- Smartphones

### **Cloud & Edge**
- Container
- Cloud-Infrastruktur

## 📖 Dokumentationsstruktur

Die Dokumentation ist in folgende Bereiche unterteilt:

| Bereich | Beschreibung |
|---------|--------------|
| **Installationsanleitungen** | Schritt-für-Schritt-Anleitungen für verschiedene Plattformen |
| **Konfigurationshinweise** | Setup und Konfiguration der Entwicklungsumgebung |
| **Verwendungsbeispiele** | Praktische Code-Beispiele und Best Practices |
| **Troubleshooting** | Lösungen für häufige Probleme |

## 🎓 Erste Schritte

### Voraussetzungen

**Für IoT-Geräte (z.B. Raspberry Pi):**
- IoT-Hardware (Raspberry Pi 4 oder neuer empfohlen)
- .NET 10 SDK installiert
- GPIO-Zugriff und entsprechende Peripherie (LEDs, Sensoren, etc.)

**Für Desktop & Mobile:**
- Windows, macOS oder Linux
- .NET 10 SDK
- Visual Studio Code oder Visual Studio 2026

**Allgemein:**
- Grundkenntnisse in C# und .NET
- Git für Versionskontrolle

### Quick Start

1. **Repository klonen:**
   ```bash
   git clone https://github.com/mkollegger/iot.git
   cd iot
   ```

2. **Beispielprojekt öffnen:**
   ```bash
   cd samples/hellopi
   ```

3. **Build und Ausführung:**
   - Siehe die detaillierten Anleitungen in den Wiki-Seiten (folgen in Kürze)

## 📋 Wichtige Wiki-Seiten

- **[Installation Guide - Raspberry Pi]** *(coming soon)* - Detaillierte Anleitung für die Raspberry Pi Einrichtung
- **[Installation Guide - Linux]** *(coming soon)* - Linux-spezifische Installationsschritte
- **[HelloPi Tutorial](https://github.com/mkollegger/iot/tree/main/samples/hellopi)** - Ihr erster Einstieg in die IoT-Entwicklung

## 🛠️ Entwicklung

### Projektstruktur

```
mkollegger/iot/
├── src/              # Quellcode und NuGet-Pakete
│   ├── Nuget/        # NuGet-Bibliotheken
│   └── Tests/        # Unit Tests
├── samples/          # Beispielprojekte
│   └── hellopi/      # Raspberry Pi LED-Beispiel
└── doc/              # Zusätzliche Dokumentation
```

### Technologie-Stack

- **Sprache:** C# 100%
- **Framework:** .NET 10
- **Lizenz:** MIT License
- **Plattformen:** Windows, Linux, macOS, Embedded Systems

## 🤝 Mitwirken

Vorschläge für neue Beispiele und Verbesserungen sind willkommen!  

## 📞 Support & Community

- **Issues:** [GitHub Issues](https://github.com/mkollegger/iot/issues)
- **Discussions:** Nutzen Sie GitHub Issues für Fragen und Diskussionen
- **Source Code:** [GitHub Repository](https://github.com/mkollegger/iot)

## 📄 Lizenz

Dieses Projekt ist unter der MIT-Lizenz lizenziert. Details finden Sie in der [LICENSE](https://github.com/mkollegger/iot/blob/main/LICENSE) Datei.

---

**Zuletzt aktualisiert:** Januar 2026  
**Version:** 1.0  
**Maintainer:** mkollegger

