# Allgemeines Nützliches für (embedded) Linux-Entwicklung
*Dieses Dokument ist auch in anderen Sprachen verfügbar: [English](https://github.com/mkollegger/iot/wiki/Installation-linux)*

## Paketmanager und nützliche Tools

### Paketmanager und Pakete aktualisieren
    
```bash
sudo apt update
sudo apt upgrade -y
```
### Midnight Commander installieren
```bash
sudo apt install mc
```
### Infos zur Hardware und OS
```bash
cat /proc/device-tree/model
. /etc/os-release && echo "$PRETTY_NAME"
uname -r
uname -m
```

