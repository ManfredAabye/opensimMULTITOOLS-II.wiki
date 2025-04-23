# Anleitung zur Funktion opensimbuild

## Beschreibung

Die Funktion `opensimbuild` führt den Build-Prozess für OpenSimulator aus. Sie ermöglicht das Kompilieren der Software nach Bestätigung durch den Benutzer.

## Funktionsweise

### Hauptschritte

1. Benutzerabfrage zur Build-Bestätigung
2. Ausführung des Prebuild-Skripts
3. Kompilierung mit dotnet
4. Rückmeldung über Erfolg/Misserfolg

## Benutzerinteraktion

### Bestätigungsabfrage

```bash
Möchten Sie den OpenSimulator jetzt erstellen? ([ja]/nein)
```

- Standardwert: "ja" (wird bei leerer Eingabe verwendet)

## Build-Prozess

### Ablauf bei Bestätigung

1. Wechsel ins OpenSim-Verzeichnis
2. Ausführung von `runprebuild.sh`
3. Kompilierung mit:

   ```bash
   dotnet build --configuration Release OpenSim.sln
   ```

## Fehlerbehandlung

- Prüft Existenz des OpenSim-Verzeichnisses
- Fängt Verzeichniswechsel-Fehler ab
- Gibt klare Statusmeldungen aus

## Systemvoraussetzungen

- Installiertes .NET SDK
- Bash-Umgebung mit definierten Variablen:
  - Farbvariablen (`COLOR_HEADING`, `COLOR_LABEL`, etc.)
  - Symbolvariablen (`SYM_OK`, `SYM_BAD`)
- Vorhandenes OpenSimulator-Quellverzeichnis
- Funktion `blankline` muss verfügbar sein

## Verwendung

Einfacher Aufruf:

```bash
opensimbuild
```

## Ausgabemeldungen

### Erfolgsmeldungen

- `Starte Prebuild-Skript...`
- `Baue OpenSimulator...`
- `✓ OpenSimulator wurde erfolgreich erstellt.`

### Fehlermeldungen

- `✗ Fehler: Verzeichnis 'opensim' nicht gefunden.`
- `✗ Abbruch: OpenSimulator wird nicht erstellt.`

## Empfehlungen

1. **Vor dem Build**:

   ```bash
   ./opensim/runprebuild.sh
   ```

2. **Bei Fehlern**:

   - .NET-Version prüfen: `dotnet --version`
   - Abhängigkeiten prüfen: `dotnet restore`

3. **Für Debugging**:

   ```bash
   dotnet build --configuration Debug OpenSim.sln
   ```

## Typische Build-Zeit

- Erster Build: 5-15 Minuten (abhängig von Hardware)
- Folgebuilds: 1-3 Minuten (bei kleinen Änderungen)

## Wichtige Hinweise

- Die Funktion kompiliert nur die Release-Version
- Bei Abbruch werden keine Änderungen vorgenommen
- Erfordert vorherige erfolgreiche Installation aller Abhängigkeiten

## Nach dem Build

Die kompilierten Binärdateien befinden sich in:

```bash
opensim/bin/
```
