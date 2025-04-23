# Anleitung zur Funktion dataclean

## Beschreibung

Die Funktion `dataclean` führt eine Bereinigung von temporären und nicht benötigten Dateien in OpenSimulator-Serververzeichnissen durch. Sie entfernt spezifische Dateitypen aus den Robust- und Regionsserver-Verzeichnissen.

## Funktionsweise

### Bereinigungsprozess

1. **RobustServer-Bereinigung**:
   - Durchsucht `robust/bin` nach bestimmten Dateitypen
   - Löscht gefundene Dateien

2. **Regionsserver-Bereinigung** (sim1 bis sim999):
   - Durchsucht jedes `simX/bin` Verzeichnis
   - Löscht identifizierte Dateien

### Gelöschte Dateitypen

Die Funktion entfernt folgende Dateitypen:

- Logdateien (`.log`)
- Bibliotheken (`.dll`, `.so`, `.dylib`)
- Konfigurationen (`.xml`, `.config`, `.example`, `.sample`)
- Temporäre Dateien (`.txt`, `.old`, `.pdb`)
- Skriptdateien (`.py`)
- Ausführbare Dateien (`.exe`)

## Sicherheitsmerkmale

- Beschränkt sich auf Dateien in `/bin`-Verzeichnissen
- Löscht nur bestimmte Dateitypen
- Arbeitet mit maximaler Verzeichnistiefe 1 (`-maxdepth 1`)

## Verwendung

Einfacher Aufruf:

```bash
dataclean
```

## Ausgabemeldungen

### Fortschrittsmeldungen

- `🧹 Datenbereinigung wird durchgeführt...`
- `✓ Lösche Dateien im RobustServer...`
- `✓ Lösche Dateien in simX/bin...`
- `✅ Datenbereinigung abgeschlossen`

## Voraussetzungen

- Bash-Umgebung
- Schreibrechte in den Serververzeichnissen
- Installiertes `find`-Kommando
- Definierte Farbvariablen (`COLOR_HEADING`, `COLOR_ACTION`, etc.)
- Funktion `blankline` muss verfügbar sein

## Empfehlungen

1. **Vor der Ausführung**:

   ```bash
   find robust/bin -name "*.log"  # Zur Vorschau der zu löschenden Dateien
   ```

2. **Nach der Ausführung**:

   ```bash
   du -sh robust/bin sim*/bin  # Überprüfen der verbleibenden Dateigrößen
   ```

3. **Bei Bedenken**:

   - Erst testen mit:

     ```bash
     find robust/bin -name "*.log" -exec echo "Würde löschen: {}" \;
     ```

## Wichtige Hinweise

1. **Kein Backup**: Die Funktion erstellt keine Sicherungen
2. **Selektiv**: Löscht nur bestimmte Dateitypen
3. **Nicht rückgängig**: Gelöschte Dateien können nicht wiederhergestellt werden
4. **Auswirkungen**:
   - Logdateien gehen verloren
   - Temporäre Konfigurationen werden entfernt
   - Entwicklungsdateien werden bereinigt

## Typische Anwendungsfälle

- Vor Server-Updates
- Nach längeren Betriebsperioden
- Bei Speicherplatzproblemen
- Als Teil von Wartungsroutinen

## Erweiterungsmöglichkeiten

1. **Sicherung wichtiger Dateien**:

   ```bash
   cp robust/bin/OpenSim.ini OpenSim.ini.backup
   ```

2. **Erweiterte Filterung**:

   ```bash
   -name "*.tmp" -o -name "*.bak"
   ```

3. **Logging der gelöschten Dateien**:

   ```bash
   -delete -print > cleaned_files.log
   ```
