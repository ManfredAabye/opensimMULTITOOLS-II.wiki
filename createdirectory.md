# Anleitung zur Funktion createdirectory

## Beschreibung

Die Funktion `createdirectory` erstellt die notwendige Verzeichnisstruktur für einen OpenSimulator-Server. Sie unterstützt die Erstellung von Gridserver- und Regionsserver-Verzeichnissen.

## Funktionsweise

### Benutzerinteraktion

1.Abfrage des Servertyps:

```bash
Möchten Sie einen Gridserver oder einen Regionsserver erstellen? ([grid]/region)
```

2.Abfrage der Anzahl der Regionsserver (wenn zutreffend):

```bash
Wie viele Regionsserver benötigen Sie?
```

### Verzeichniserstellung

#### Für Gridserver

- Erstellt Verzeichnis: `robust/bin`

#### Für Regionsserver

- Erstellt Verzeichnisse: `sim1/bin` bis `sim[nummer]/bin`
- Maximale Anzahl: 999 Regionsserver

## Parameter

| Eingabe | Standardwert | Beschreibung |
|---------|--------------|--------------|
| server_type | grid | Gridserver oder Regionsserver |
| num_regions | - | Anzahl der benötigten Regionsserver (1-999) |

## Fehlerbehandlung

- Ungültige Servertyp-Eingabe wird abgefangen
- Prüfung auf numerische Regionsanzahl (1-999)
- Überspringt bereits existierende Verzeichnisse

## Systemvoraussetzungen

- Bash-Umgebung
- Schreibberechtigung im aktuellen Verzeichnis
- Definierte Variablen:
  - Farbvariablen (`COLOR_HEADING`, `COLOR_LABEL`, etc.)
  - Symbolvariablen (`SYM_OK`, `SYM_BAD`)
- Funktion `blankline` muss verfügbar sein

## Verwendung

Einfacher Aufruf:

```bash
createdirectory
```

## Ausgabemeldungen

### Erfolgsmeldungen

- `✓ Robust Verzeichnis wurde erstellt.`
- `✓ simX wurde erstellt.`
- `✓ simX existiert bereits und wird übersprungen.`

### Fehlermeldungen

- `✗ Ungültige Eingabe. Bitte geben Sie 'grid' oder 'region' ein.`
- `✗ Ungültige Anzahl an Regionsserver.`

## Empfehlungen

1. **Typische Verwendung für Gridserver**:

   ```bash
   createdirectory
   ```

   (Eingabe: grid + Anzahl Regionsserver)

2. **Nur Regionsserver erstellen**:

   ```bash
   createdirectory
   ```

   (Eingabe: region + Anzahl)

3. **Verzeichnisstruktur prüfen**:

   ```bash
   tree -L 2
   ```

## Wichtige Hinweise

- Die Funktion erstellt nur Verzeichnisse - keine Konfigurationsdateien
- Existierende Verzeichnisse werden nicht überschrieben
- Maximale Regionsanzahl ist 999
- Gridserver-Verzeichnis wird nur bei Wahl 'grid' erstellt

## Typische Verzeichnisstruktur

Nach Ausführung mit Gridserver und 2 Regionsservern:

```bash
./
├── robust/
│   └── bin/
├── sim1/
│   └── bin/
└── sim2/
    └── bin/
```
