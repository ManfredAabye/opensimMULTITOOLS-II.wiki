# Anleitung zur Funktion pbrtexturesgit

## Beschreibung

Die Funktion `pbrtexturesgit` installiert und verwaltet PBR-Texturen (Physically Based Rendering) für OpenSimulator aus einem GitHub-Release.

## Funktionsablauf

### Hauptschritte

1. Herunterladen der Texturen als ZIP-Datei
2. Entpacken der Texturen
3. Kopieren in das OpenSimulator-Verzeichnis
4. Konfiguration der Asset-Sets und Libraries

## Technische Details

### Download-Prozess

```bash
wget -q --show-progress -O "OpenSim_PBR_Textures.zip" \
"https://github.com/ManfredAabye/OpenSim_PBR_Textures/releases/download/PBR/OpenSim_PBR_Textures.zip"
```

### Entpacken der Texturen

```bash
unzip -q "OpenSim_PBR_Textures.zip" -d .
```

### Dateistruktur

- Heruntergeladene ZIP: `OpenSim_PBR_Textures.zip`
- Entpacktes Verzeichnis: `OpenSim_PBR_Textures`
- Zielverzeichnis: `opensim/bin`

## Konfigurationsänderungen

### XML-Modifikationen

Die Funktion passt automatisch folgende Dateien an:

1. **AssetSets.xml**:
   - Fügt PBR Textures AssetSet hinzu

2. **Libraries.xml**:
   - Fügt PBRTextures Library Eintrag hinzu

### XML-Helferfunktion

```bash
add_xml_section() {
    local file="$1"
    local section_name="$2"
    local content="$3"
    
    if ! grep -q "<Section Name=\"$section_name\">" "$file"; then
        sed -i "s|</Nini>|  <Section Name=\"$section_name\">\n$content\n  </Section>\n</Nini>|" "$file"
    fi
}
```

## Fehlerbehandlung

- Überprüft erfolgreichen Download
- Verifiziert vorhandene Verzeichnisse
- Fängt Fehler beim Kopieren ab
- Überspringt bereits vorhandene Inhalte

## Systemvoraussetzungen

- `wget` für Downloads
- `unzip` zum Entpacken
- Schreibrechte in Zielverzeichnissen
- Bash-Umgebung mit definierten Variablen:
  - Farbvariablen (`COLOR_HEADING`, `COLOR_ACTION`, etc.)
  - Symbolvariablen (`SYM_OK`, `SYM_BAD`)

## Verwendung

Einfacher Aufruf:

```bash
pbrtexturesgit
```

## Empfehlungen

1. **Backup** der Konfigurationsdateien vor der ersten Installation
2. **Manuelle Überprüfung** nach der Installation:

   ```bash
   ls -l opensim/bin/PBRTextures*
   ```

3. **Bei Problemen**:
   - Download prüfen: `wget --spider $textures_zip_url`
   - ZIP-Integrität testen: `unzip -t OpenSim_PBR_Textures.zip`

## Wichtige Hinweise

- Die Funktion ist idempotent (kann mehrfach ausgeführt werden)
- Existierende Texturen werden nicht überschrieben
- Konfigurationsänderungen werden nur bei Bedarf vorgenommen
- Bei Fehlern wird der Prozess abgebrochen

## Typische Fehlerszenarien

1. **Download fehlgeschlagen**:

   - Internetverbindung prüfen
   - URL verifizieren

2. **Entpacken fehlgeschlagen**:

   - `unzip` installieren: `sudo apt install unzip`
   - ZIP-Datei auf Korruption prüfen

3. **Berechtigungsprobleme**:

   ```bash
   sudo chown -R $USER:$USER opensim/bin
   ```
