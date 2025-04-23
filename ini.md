# INI-Datei Verwaltungsfunktionen

## Übersicht

Diese Funktionen bieten eine komplette Suite zur Verwaltung von INI-Dateien in Bash-Skripten. Sie ermöglichen das Verifizieren, Hinzufügen, Ändern und Löschen von Sektionen und Schlüsseln in INI-Dateien.

## Funktionen

### verify_ini_section

Überprüft das Vorhandensein einer Sektion in einer INI-Datei.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `section`: Name der zu prüfenden Sektion (ohne eckige Klammern)

**Rückgabewerte:**

- 0: Sektion existiert
- 1: Sektion existiert nicht
- 2: Datei existiert nicht

**Beispiel:**

```bash
verify_ini_section "config.ini" "database"
```

### verify_ini_key

Überprüft das Vorhandensein eines Schlüssels in einer bestimmten Sektion.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `section`: Name der Sektion
- `key`: Name des Schlüssels

**Rückgabewerte:**

- 0: Schlüssel existiert
- 1: Schlüssel existiert nicht
- 2: Datei existiert nicht

**Beispiel:**

```bash
verify_ini_key "config.ini" "database" "host"
```

### add_ini_section

Fügt eine neue Sektion zur INI-Datei hinzu, falls sie nicht bereits existiert.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `section`: Name der hinzuzufügenden Sektion

**Rückgabewerte:**

- 0: Erfolg
- 1: Fehler

**Beispiel:**

```bash
add_ini_section "config.ini" "new_section"
```

### set_ini_key

Setzt oder aktualisiert einen Schlüsselwert in einer Sektion.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `section`: Name der Sektion
- `key`: Name des Schlüssels
- `value`: Wert des Schlüssels

**Rückgabewerte:**

- 0: Erfolg
- 1: Fehler

**Beispiel:**

```bash
set_ini_key "config.ini" "database" "port" "3306"
```

### del_ini_section

Löscht eine Sektion aus der INI-Datei.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `section`: Name der zu löschenden Sektion

**Rückgabewerte:**

- 0: Erfolg
- 1: Fehler

**Beispiel:**

```bash
del_ini_section "config.ini" "obsolete_section"
```

### uncomment_ini_line

Entfernt Kommentarzeichen von einer bestimmten Zeile.

**Parameter:**

- `file`: Pfad zur INI-Datei
- `search_key`: Schlüsselname der zu entkommentierenden Zeile

**Rückgabewerte:**

- 0: Erfolg
- 1: Fehler

**Beispiel:**

```bash
uncomment_ini_line "config.ini" "debug_mode"
```

## Farb- und Symbolsystem

Die Funktionen verwenden ein konsistentes Farbschema für die Ausgabe:

- **✓**: Erfolg (grün)
- **✗**: Fehler (rot)
- **☛**: Information (cyan)
- **📋**: Log-bezogene Aktionen

Farben werden für verschiedene Elemente verwendet:

- Sektionen: magenta
- Dateipfade: gelb
- Schlüssel: cyan
- Werte: cyan
- Warnungen: gelb

## Beispielimplementierung

Die Funktion `configure_example_ini` zeigt eine typische Verwendung:

1. Erstellt eine Datenbank-Sektion
2. Setzt mehrere Konfigurationswerte
3. Verifiziert die gesetzten Werte

```bash
configure_example_ini
```

## Fehlerbehandlung

Alle Funktionen:

- Prüfen auf existierende Dateien
- Geben klare Fehlermeldungen aus
- Verwenden temporäre Dateien für sichere Updates
- Liefern spezifische Rückgabewerte

## Sicherheitsmerkmale

- Atomare Operationen mit temporären Dateien
- Prüfung von Eingabeparametern
- Klare Statusrückmeldungen
- Farbliche Hervorhebung wichtiger Informationen
