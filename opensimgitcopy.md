# Anleitung zur Funktion opensimgitcopy

## Beschreibung

Die Funktion `opensimgitcopy` ermöglicht die Verwaltung von OpenSimulator-Installationen direkt vom GitHub-Repository. Sie bietet Optionen für Neuinstallationen und Aktualisierungen sowie die Auswahl der .NET-Version.

## Funktionsübersicht

1. Abfrage der Benutzeraktion (Upgrade oder Neuinstallation)
2. Durchführung der gewählten Aktion
3. Auswahl der .NET-Version (6 oder 8)
4. Durchführung der entsprechenden Git-Operationen

## Optionen und Ablauf

### Benutzerabfragen

1. **Installationsart:**

    ``` Bash
    Möchten Sie den OpenSimulator vom GitHub verwenden oder aktualisieren? ([upgrade]/new)
    ```

2. **.NET-Version:**

   ``` Bash
   Möchten Sie diese Version mit .NET 6 oder .NET 8 betreiben? ([8]/6)
   ```

### Aktionen bei Auswahl

#### Neuinstallation ("new")

- Löscht vorhandene Installation (falls existiert)
- Klont das Repository neu:

  ```bash
  git clone git://opensimulator.org/git/opensim opensim
  ```

#### Update ("upgrade")

- Führt `git pull` im bestehenden Repository durch
- Falls kein Repository existiert, wird neu geklont

#### .NET-Version

- Bei Wahl von .NET 6:

  ```bash
  git checkout dotnet6
  ```

- Standard ist .NET 8 (keine Aktion nötig)

## Fehlerbehandlung

- Verzeichniswechsel-Fehler werden abgefangen
- Ungültige Eingaben führen zum Abbruch
- Fehlermeldungen werden farblich hervorgehoben

## Ausgabemeldungen

### Erfolgsmeldungen

- `✅ OpenSimulator erfolgreich aktualisiert!`
- `OpenSimulator wurde für .NET 6 umgebaut.`

### Fehlermeldungen

- `Fehler: Kann nicht ins Verzeichnis wechseln!`
- `Abbruch: Keine Aktion durchgeführt.`

## Voraussetzungen

- Installiertes Git
- Netzwerkverbindung zu GitHub
- Bash-Umgebung mit folgenden definierten Variablen:
  - Farbvariablen: `COLOR_HEADING`, `COLOR_LABEL`, `COLOR_OK`, etc.
  - Symbolvariablen: `SYM_OK`, `SYM_BAD`
- Funktion `blankline` muss verfügbar sein

## Verwendung

Einfach die Funktion aufrufen:

```bash
opensimgitcopy
```

## Empfehlungen

1. **Backup** vor größeren Änderungen anlegen
2. **Rechte** prüfen (Schreibrechte im Zielverzeichnis)
3. **Internetverbindung** sicherstellen für Git-Operationen
4. Bei Problemen mit .NET:

   ```bash
   dotnet --list-sdks
   ```

   zur Überprüfung der installierten Versionen

## Typischer Workflow

1. Funktion aufrufen
2. "upgrade" wählen für normale Updates
3. .NET 8 bestätigen (oder 6 wählen falls benötigt)
4. Bei Problemen "new" versuchen

## Hinweise

- Die Funktion arbeitet nicht destruktiv ohne Bestätigung
- Alle Aktionen werden klar kommuniziert
- Bei Abbruch wird kein System verändert
