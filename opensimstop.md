# Anleitung zur Funktion opensimstop

## Beschreibung

Die Funktion `opensimstop` ermöglicht das geordnete Herunterfahren eines OpenSimulator-Grids. Die Komponenten werden in umgekehrter Reihenfolge ihres Starts gestoppt, um Datenkonsistenz zu gewährleisten.

## Funktionsablauf

### Stoppreihenfolge

1. Simulator-Instanzen (von sim999 bis sim1)
2. MoneyServer
3. RobustServer

### Technische Umsetzung

Jede Komponente wird durch Senden eines `shutdown`-Befehls an die entsprechende Screen-Session gestoppt.

## Parameter

Die Funktion verwendet folgende konfigurierbare Wartezeiten:

| Variable                   | Standardwert | Beschreibung                     |
|----------------------------|--------------|-----------------------------------|
| `Simulator_Stop_wait`      | Nicht definiert | Wartezeit nach Stopp eines Simulators |
| `MoneyServer_Stop_wait`    | Nicht definiert | Wartezeit nach Stopp des MoneyServers |
| `RobustServer_Stop_wait`   | Nicht definiert | Wartezeit nach Stopp des RobustServers |

## Detaillierte Implementierung

### Simulator-Instanzen stoppen

```bash
for ((i=999; i>=1; i--)); do
    if screen -list | grep -q "sim$i"; then
        screen -S "sim$i" -p 0 -X stuff "shutdown^M"
        sleep $Simulator_Stop_wait
    fi
done
```

### MoneyServer stoppen

```bash
if screen -list | grep -q "moneyserver"; then
    screen -S moneyserver -p 0 -X stuff "shutdown^M"
    sleep $MoneyServer_Stop_wait
fi
```

### RobustServer stoppen

```bash
if screen -list | grep -q "robustserver"; then
    screen -S robustserver -p 0 -X stuff "shutdown^M"
    sleep $RobustServer_Stop_wait
fi
```

## Ausgabemeldungen

### Erfolgsmeldungen

- `✓ Stoppe simX...`
- `✓ Stoppe MoneyServer...`
- `✓ Stoppe RobustServer...`

### Fehlermeldungen

- `✗ MoneyServer: Läuft nicht. Überspringe Stopp.`
- `✗ RobustServer: Läuft nicht. Überspringe Stopp.`

## Voraussetzungen

- Installiertes `screen`-Tool
- Laufende Screen-Sessions der OpenSim-Komponenten
- Definierte Umgebungsvariablen:
  - `SYM_WAIT`, `SYM_OK`, `SYM_BAD`
  - `COLOR_STOP`, `COLOR_SERVER`, `COLOR_BAD`, `COLOR_RESET`
- Verfügbare Funktion `blankline`

## Verwendung

```bash
# Optional: Wartezeiten konfigurieren
Simulator_Stop_wait=15
MoneyServer_Stop_wait=30
RobustServer_Stop_wait=30

# Funktion aufrufen
opensimstop
```

## Fehlerbehandlung

Die Funktion überprüft vor jedem Stoppversuch, ob die Komponente tatsächlich läuft. Falls nicht, wird dies gemeldet und der Schritt übersprungen.

## Tipps und Hinweise

1. **Session-Status prüfen:**

   ```bash
   screen -list
   ```

2. **Manuelle Interaktion:**

   ```bash
   screen -r sessionname
   ```

3. **Bei Problemen:**

   ```bash
   screen -S sessionname -X quit
   ```

4. **Für Produktivumgebungen** sollten angemessene Wartezeiten konfiguriert werden, um einen sauberen Shutdown zu gewährleisten.
