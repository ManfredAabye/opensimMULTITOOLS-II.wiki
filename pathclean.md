# Anleitung zur Funktion pathclean

## Beschreibung

Die Funktion `pathclean` führt eine tiefgreifende Bereinigung von temporären Verzeichnissen in OpenSimulator-Serverinstanzen durch. Sie entfernt spezifische Cache- und temporäre Verzeichnisse sowohl im RobustServer als auch in allen Regionsservern.

## Zielverzeichnisse

### Standardverzeichnisse

- `assetcache`
- `maptiles`
- `MeshCache`
- `j2kDecodeCache`
- `ScriptEngines`
- `bakes`
- `addon-modules`

### Wildcard-Verzeichnisse

- `addin-db-*` (alle Verzeichnisse die mit diesem Muster beginnen)

## Funktionsablauf

### 1. RobustServer-Bereinigung

1. Prüft Existenz von `robust/bin`
2. Löscht alle definierten Unterverzeichnisse
3. Behandelt Wildcard-Verzeichnisse separat

### 2. Regionsserver-Bereinigung (sim1 bis sim999)

1. Prüft jedes `simX/bin` Verzeichnis
2. Wiederholt den Bereinigungsprozess wie beim RobustServer

## Sicherheitsmerkmale

- Prüft Verzeichnisexistenz vor Löschung
- Separate Behandlung von Wildcard-Verzeichnissen
- Klare farbige Ausgabe aller Aktionen
- Beschränkt auf Serververzeichnisse

## Verwendung

Einfacher Aufruf:

```bash
pathclean
```

## Ausgabemeldungen

### Fortschrittsmeldungen

- `🗂️ Verzeichnisbereinigung wird durchgeführt...`
- `✓ Lösche komplette Verzeichnisse im RobustServer...`
- `✓ Lösche komplette Verzeichnisse in simX/bin...`
- `✅ Verzeichnisbereinigung abgeschlossen`

### Detailmeldungen

- `Verzeichnis gelöscht: [Pfad]` (Standardverzeichnisse)
- `Verzeichnis gelöscht: [Pfad]` (Wildcard-Verzeichnisse, hervorgehoben)

## Voraussetzungen

- Bash-Umgebung
- Schreibrechte in den Serververzeichnissen
- Installierte Basiskommandos (`rm`, `echo`)
- Definierte Farbvariablen und Symbole
- Funktion `blankline` muss verfügbar sein

## Empfehlungen

1. **Vor der Ausführung**:

   ```bash
   find robust/bin sim*/bin -type d \( -name "assetcache" -o -name "maptiles" \)
   ```

2. **Nach der Ausführung**:

   ```bash
   du -sh robust/bin sim*/bin  # Speicherplatzvergleich
   ```

3. **Bei Bedenken**:

   - Testlauf mit `echo` statt `rm -rf`:

     ```bash
     for dir in "${directories[@]}"; do echo "rm -rf $dir"; done
     ```

## Wichtige Hinweise

1. **Irreversibel**: Gelöschte Verzeichnisse können nicht wiederhergestellt werden
2. **Auswirkungen**:
   - Temporäre Caches werden neu aufgebaut
   - Bake-Daten müssen neu erstellt werden
   - Script-Engines werden neu initialisiert
3. **Performance**:
   - Erster Start nach Bereinigung kann langsamer sein
   - Reduziert Speicherverbrauch

## Typische Anwendungsfälle

- Vor wichtigen Updates
- Bei Speicherplatzproblemen
- Nach längeren Betriebsperioden
- Als Teil von Wartungsroutinen

## Erweiterungsmöglichkeiten

1. **Backup-Funktion**:

   ```bash
   tar -czf backup_preclean_$(date +%Y%m%d).tar.gz robust/bin/assetcache
   ```

2. **Erweiterte Verzeichnisliste**:

   ```bash
   directories+=("texturecache" "avatar_cache")
   ```

3. **Logging**:

   ```bash
   exec > >(tee cleanup.log) 2>&1
   ```
