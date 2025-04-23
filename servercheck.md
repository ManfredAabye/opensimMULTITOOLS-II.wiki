# Anleitung: servercheck() Funktion

## Beschreibung

Diese Funktion überprüft die Server-Kompatibilität für .NET-Anwendungen und installiert fehlende Abhängigkeiten.

## Unterstützte Distributionen

### Direkt kompatible Distributionen

- Debian 11+ (Bullseye, Bookworm)
- Ubuntu 18.04, 20.04, 22.04
- Linux Mint (basierend auf Ubuntu 20.04 oder 22.04)
- Pop!_OS (basierend auf Ubuntu)
- MX Linux (Debian-basiert)
- Arch Linux
- Manjaro

### Mögliche kompatible Distributionen (mit Anpassungen)

- Kali Linux
- Zorin OS
- elementary OS
- Raspberry Pi OS

## Funktionsweise

### 1. Systemerkennung

```bash
os_id=$(grep '^ID=' /etc/os-release | cut -d= -f2 | tr -d '"')
os_version=$(grep '^VERSION_ID=' /etc/os-release | cut -d= -f2 | tr -d '"')
```

### 2. .NET-Version Bestimmung

Die Funktion wählt die passende .NET-Version basierend auf der erkannten Distribution:

| Distribution       | Version   | .NET Version |
|--------------------|-----------|--------------|
| Ubuntu/Linux Mint  | 22.04     | dotnet-sdk-8.0 |
| Ubuntu/Linux Mint  | 20.04     | dotnet-sdk-8.0 |
| Ubuntu/Linux Mint  | 18.04     | dotnet-sdk-6.0 |
| Debian             | ≥11       | dotnet-sdk-8.0 |
| Arch/Manjaro       | -         | dotnet-sdk-8.0 |

### 3. .NET Installation

Je nach Paketmanager wird .NET installiert:

- Für Arch/Manjaro: `pacman -S --noconfirm dotnet-sdk-8.0`
- Für Debian-basierte Systeme: `apt-get install -y dotnet-sdk-8.0`

### 4. Abhängigkeiten Installation

Die folgenden Pakete werden überprüft und ggf. installiert:

```bash
libc6 libgcc-s1 libgssapi-krb5-2 libicu70 liblttng-ust1 
libssl3 libstdc++6 libunwind8 zlib1g libgdiplus zip screen
```

## Ausgabe

Die Funktion gibt farbige Statusmeldungen aus:

- 🔍 Server-Kompatibilitätscheck wird durchgeführt...
- 🔄 .NET Runtime-Überprüfung:
- 📦 Überprüfe fehlende Pakete...
- Erfolgsmeldungen bei Installationen

## Rückgabewerte

- Erfolg: Kein Rückgabewert
- Fehler: Gibt 1 zurück wenn keine unterstützte Distribution gefunden wurde

## Verwendung

Einfach die Funktion im Terminal aufrufen:

```bash
servercheck
```

## Voraussetzungen

- Das Skript muss mit Root-Rechten oder sudo ausgeführt werden
- Farbvariablen müssen definiert sein (COLOR_HEADING, COLOR_RESET etc.)
- Symbole (SYM_OK, SYM_BAD) müssen definiert sein
- Die Funktion `blankline` muss verfügbar sein

## Hinweise

- Für nicht direkt unterstützte Distributionen kann eine manuelle Installation erforderlich sein
- Bei Problemen mit libicu70 kann eine neuere Version benötigt werden
- Auf älteren Systemen (Ubuntu 18.04) wird nur .NET 6 unterstützt
