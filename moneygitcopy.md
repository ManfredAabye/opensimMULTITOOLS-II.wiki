# Anleitung zur Funktion moneygitcopy

## Beschreibung

Die Funktion `moneygitcopy` ermöglicht die Verwaltung des MoneyServers für OpenSimulator aus einem GitHub-Repository. Sie bietet Optionen für Neuinstallationen, Aktualisierungen und automatische Dateiübernahme.

## Funktionsübersicht

1. Abfrage der Benutzeraktion (Upgrade oder Neuinstallation)
2. Durchführung der Git-Operationen
3. Automatische Branch-Erkennung beim Update
4. Kopieren der erforderlichen Dateien in das OpenSimulator-Verzeichnis

## Installationsoptionen

### Benutzerabfrage

```bash
Möchten Sie den MoneyServer vom GitHub verwenden oder aktualisieren? ([upgrade]/new)
```

### Option "new" (Neuinstallation)

1. Löscht vorhandene Installation (falls existiert)
2. Klont das Repository neu:

   ```bash
   git clone https://github.com/ManfredAabye/opensimcurrencyserver-dotnet.git opensimcurrencyserver
   ```

### Option "upgrade" (Update)

1. Prüft vorhandenes Repository
2. Ermittelt automatisch den Hauptbranch
3. Führt `git pull` durch:

   ```bash
   branch_name=$(git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@')
   git pull origin "$branch_name"
   ```

## Dateikopierfunktion

Die Funktion kopiert automatisch folgende Verzeichnisse:

1. `addon-modules` nach `opensim/`
2. `bin` nach `opensim/`

## Fehlerbehandlung

- Verzeichniswechsel-Fehler werden abgefangen
- Fehlende Quellverzeichnisse werden gemeldet
- Ungültige Eingaben führen zum Abbruch

## Ausgabemeldungen

### Erfolgsmeldungen

- `✅ MoneyServer erfolgreich aktualisiert!`
- `MONEYSERVER: addon-modules wurde nach opensim kopiert`
- `MONEYSERVER: bin wurde nach opensim kopiert`

### Fehlermeldungen

- `Fehler: Kann nicht ins Verzeichnis wechseln!`
- `MONEYSERVER: addon-modules existiert nicht`
- `Abbruch: Keine Aktion durchgeführt.`

## Voraussetzungen

- Installiertes Git
- Netzwerkverbindung zu GitHub
- Bash-Umgebung mit definierten Variablen:
  - Farbvariablen: `COLOR_HEADING`, `COLOR_LABEL`, `COLOR_OK`, etc.
  - Symbolvariablen: `SYM_OK`, `SYM_BAD`
- Funktion `blankline` muss verfügbar sein
- Vorhandenes `opensim`-Verzeichnis für die Kopiervorgänge

## Verwendung

Einfach die Funktion aufrufen:

```bash
moneygitcopy
```

## Empfehlungen

1. **Backup** vor größeren Änderungen anlegen
2. **Rechte** prüfen (Schreibrechte in den Zielverzeichnissen)
3. **Internetverbindung** sicherstellen für Git-Operationen
4. Bei Problemen Repository manuell prüfen:

   ```bash
   cd opensimcurrencyserver && git status
   ```

## Typischer Workflow

1. Funktion aufrufen
2. "upgrade" wählen für normale Updates
3. Automatische Übernahme der Änderungen
4. Bei Problemen "new" versuchen

## Besonderheiten

- **Automatische Branch-Erkennung** für zuverlässigere Updates
- **Konsistente Benennung** aller Ausgaben mit "MONEYSERVER:"-Präfix
- **Detaillierte Fehlermeldungen** bei fehlenden Verzeichnissen

## Hinweise

- Die Funktion ändert nur das MoneyServer-Verzeichnis
- OpenSimulator muss separat verwaltet werden
- Bei Abbruch wird kein System verändert
