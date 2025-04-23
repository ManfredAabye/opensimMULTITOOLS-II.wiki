# Anleitung zur Funktion versionrevision

## Beschreibung

Die Funktion `versionrevision` modifiziert die Versionsinformationen in der OpenSimulator-Entwicklungsdatei `VersionInfo.cs`. Sie führt zwei spezifische Änderungen an der Versionskennzeichnung durch.

## Funktionsweise

### Durchgeführte Änderungen

1. **Ändert den Flavour-Typ**:
   - Von: `Flavour.Dev`
   - Zu: `Flavour.Extended`

2. **Entfernt den "Nessie"-Bezeichner**:
   - Von: `OpenSim {versionNumber} Nessie {flavour}`
   - Zu: `OpenSim {versionNumber} {flavour}`

### Technische Umsetzung

```bash
sed -i 's/public const Flavour VERSION_FLAVOUR = Flavour\.Dev;/public const Flavour VERSION_FLAVOUR = Flavour.Extended;/' "$file"
sed -i 's/OpenSim {versionNumber} Nessie {flavour}/OpenSim {versionNumber} {flavour}/' "$file"
```

## Zieldatei

Die Funktion bearbeitet die Datei:

```bash
opensim/OpenSim/Framework/VersionInfo.cs
```

## Fehlerbehandlung

- Überprüft das Vorhandensein der Zieldatei
- Gibt klare Fehlermeldungen aus
- Beendet bei Fehlern mit Return-Code 1

## Voraussetzungen

- Vorhandene OpenSimulator-Installation
- Schreibberechtigung für die Zieldatei
- Bash-Umgebung mit definierten Variablen:
  - `SYM_OK`, `SYM_BAD`
  - `COLOR_ERROR`, `COLOR_ACTION`, `COLOR_DIR`, `COLOR_RESET`
- Funktion `blankline` muss verfügbar sein

## Verwendung

Einfacher Aufruf:

```bash
versionrevision
```

## Ausgabemeldungen

### Erfolgsmeldungen

- `✓ Bearbeite Datei: [Pfad]`
- `✓ Änderungen wurden erfolgreich vorgenommen.`

### Fehlermeldungen

- `✗ Datei nicht gefunden: [Pfad]`

## Sicherheitshinweise

1. **Backup empfehlenswert**:

   ```bash
   cp opensim/OpenSim/Framework/VersionInfo.cs VersionInfo.cs.backup
   ```

2. **Änderungen überprüfen**:

   ```bash
   git diff opensim/OpenSim/Framework/VersionInfo.cs
   ```

3. **Bei Problemen**:

   ```bash
   git checkout -- opensim/OpenSim/Framework/VersionInfo.cs
   ```

## Typische Anwendungsfälle

- Vorbereitung einer Extended-Version-Veröffentlichung
- Entfernen von Entwickler-spezifischen Bezeichnern
- Anpassung der Versionsinformation für Custom-Builds

## Hinweise

- Die Änderungen sind dauerhaft (in-place Modifikation)
- Keine Interaktivität - führt Änderungen sofort durch
- Beeinflusst die Build-Kennzeichnung von OpenSimulator
