# Anleitung: opensimstart() Funktion

## Beschreibung

Startet die OpenSimulator-Serverkomponenten (Robust, MoneyServer und bis zu 999 Simulator-Instanzen) in separaten Screen-Sessions.

## Funktionsablauf

### 1. RobustServer starten

```bash
if [[ -d "robust/bin" && -f "robust/bin/Robust.dll" ]]; then
    screen -fa -S robustserver -d -U -m dotnet Robust.dll
else
    # Fehlermeldung wenn nicht gefunden
fi
```

**Parameter:**

- `-fa`: Force-attach Mode
- `-S`: Session-Name
- `-d -U -m`: Detached Mode mit UTF8-Unterstützung

### 2. MoneyServer starten

```bash
if [[ -f "robust/bin/MoneyServer.dll" ]]; then
    screen -fa -S moneyserver -d -U -m dotnet MoneyServer.dll
else
    # Fehlermeldung wenn nicht gefunden
fi
```

### 3. Simulator-Instanzen starten

```bash
for ((i=1; i<=999; i++)); do
    if [[ -d "sim$i/bin" && -f "sim$i/bin/OpenSim.dll" ]]; then
        screen -fa -S "sim$i" -d -U -m dotnet OpenSim.dll
    fi
done
```

## Verzeichnisstruktur

Die Funktion erwartet folgende Struktur:

```Bash
./
├── robust/
│   └── bin/
│       ├── Robust.dll
│       └── MoneyServer.dll
└── sim[1-999]/
    └── bin/
        └── OpenSim.dll
```

## Ausgabemeldungen

- Erfolgreicher Start:  
  `✓ Starte RobustServer aus robust/bin...`  
  (mit farbiger Hervorhebung)
  
- Fehlermeldungen:  
  `✗ RobustServer: Robust.dll nicht gefunden. Überspringe Start.`

## Wartezeiten

- Nach RobustServer: 30 Sekunden
- Nach MoneyServer: 30 Sekunden
- Nach jeder Sim-Instanz: 20 Sekunden

## Screen-Sessions

Jede Komponente läuft in eigener Screen-Session:

- `robustserver`
- `moneyserver`
- `sim1` bis `sim999`

## Voraussetzungen

- .NET Runtime muss installiert sein
- `screen` muss verfügbar sein
- Farbvariablen müssen definiert sein:
  - `COLOR_START`, `COLOR_SERVER`, `COLOR_DIR`
  - `SYM_OK`, `SYM_BAD`, `SYM_WAIT`
- Funktion `blankline` muss verfügbar sein

## Fehlerbehandlung

- Bei fehlenden Dateien wird die Komponente übersprungen
- Bei Verzeichniswechsel-Fehlern wird abgebrochen (`exit 1` bzw. `continue`)

## Verwendung

Einfach die Funktion aufrufen:

```bash
opensimstart
```
