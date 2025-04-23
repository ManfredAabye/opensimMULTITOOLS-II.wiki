# Anleitung zur Funktion check_screens

## Beschreibung

Die Funktion `check_screens` überwacht die Laufzeitstatus aller OpenSimulator-Komponenten in einem Grid-Setup und initiiert bei Bedarf Neustarts. Sie ist speziell für Grid-Installationen konzipiert und funktioniert nicht im Standalone-Modus.

## Funktionsprinzip

### Überwachungslogik

1. Prüft kritische Systemkomponenten (RobustServer, MoneyServer, sim1)
2. Startet das gesamte System neu, falls eine dieser Komponenten ausgefallen ist
3. Prüft nicht-kritische Regionen (sim2 bis sim999) und startet sie bei Bedarf einzeln neu

## Kritische Komponenten

Die folgenden Komponenten lösen einen Komplettneustart aus, wenn sie nicht laufen:

- RobustServer
- MoneyServer  
- sim1 (erste Region)

## Implementierungsdetails

### RobustServer-Überprüfung

```bash
if [[ -d "robust/bin" && -f "robust/bin/Robust.dll" ]]; then
    screenRO=$(screen -ls | grep -w "robustserver")
    if [[ -z "$screenRO" ]]; then
        echo "$(date) - RobustServer läuft nicht..." >> ProblemRestarts.log
        restart_all=true
    fi
fi
```

### MoneyServer-Überprüfung

```bash
if [[ -d "robust/bin" && -f "robust/bin/MoneyServer.dll" ]]; then
    screenMoney=$(screen -ls | grep -w "moneyserver")
    if [[ -z "$screenMoney" ]]; then
        echo "$(date) - MoneyServer läuft nicht..." >> ProblemRestarts.log
        restart_all=true
    fi
fi
```

### Einzelne Regionen-Überprüfung

```bash
for ((i=2; i<=999; i++)); do
    if [[ -d "sim$i/bin" && -f "sim$i/bin/OpenSim.dll" ]]; then
        screenSim=$(screen -ls | grep -w "sim$i")
        if [[ -z "$screenSim" ]]; then
            # Einzelne Region neu starten
        fi
    fi
done
```

## Logdatei

Alle Ereignisse werden in `ProblemRestarts.log` protokolliert mit Zeitstempel:

```Bash
YYYY-MM-DD HH:MM:SS - [Fehlermeldung]
```

## Neustartverhalten

| Komponententyp       | Neustartverhalten          |
|----------------------|----------------------------|
| Kritische Komponente | Komplettneustart des Grids |
| Einzelne Region      | Einzelner Neustart         |

## Voraussetzungen

- Vorhandensein der Verzeichnisstruktur:
  - `robust/bin/` mit Robust.dll und MoneyServer.dll
  - `sim[1-999]/bin/` mit OpenSim.dll
- Installiertes `screen`-Tool
- Funktionen `opensimrestart` und `blankline` müssen verfügbar sein
- Schreibberechtigung für `ProblemRestarts.log`

## Verwendung

Einfach die Funktion aufrufen:

```bash
check_screens
```

## Empfohlene Einbindung

Für kontinuierliche Überwachung kann die Funktion regelmäßig per cron-Job ausgeführt werden:

```bash
*/5 * * * * /pfad/zum/script/check_screens
```

## Fehlerbehandlung

- Fehlende Komponenten werden im Log protokolliert
- Bei Verzeichniswechselproblemen wird mit `continue` fortgefahren
- Kritische Fehler lösen Komplettneustart aus

## Tipps

1. Logdatei regelmäßig überwachen:

   ```bash
   tail -f ProblemRestarts.log
   ```

2. Bei häufigen Neustarts Wartezeiten anpassen:

   ```bash
   Simulator_Start_wait=20
   ```

3. Für Debugging die Screen-Sessions manuell prüfen:

   ```bash
   screen -list
   ```

4. Bei Performance-Problemen die Check-Intervalle vergrößern
