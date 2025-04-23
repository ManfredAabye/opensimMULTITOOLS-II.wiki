# Anleitung zur Funktion opensimcopy

## Beschreibung

Die Funktion `opensimcopy` kopiert die kompilierten OpenSimulator-Binärdateien aus dem Hauptverzeichnis in alle Serververzeichnisse (Robust und Regionsserver).

## Funktionsweise

### Hauptschritte

1. Überprüft die Existenz der Quellverzeichnisse
2. Kopiert Dateien in das Robust-Server-Verzeichnis (falls vorhanden)
3. Kopiert Dateien in alle Regionsserver-Verzeichnisse (sim1 bis simX)

## Voraussetzungen

### Erforderliche Verzeichnisstruktur

```bash
./
├── opensim/
│   └── bin/          (Quellverzeichnis)
├── robust/
│   └── bin/          (Zielverzeichnis)
└── sim[1-9]+/
    └── bin/          (Zielverzeichnisse)
```

## Fehlerbehandlung

- Prüft Existenz von `opensim` und `opensim/bin`
- Überspringt nicht vorhandene Zielverzeichnisse
- Gibt klare Fehlermeldungen aus

## Ausgabemeldungen

### Erfolgsmeldungen

- `✓ Dateien aus opensim/bin wurden nach robust/bin kopiert.`
- `✓ Dateien aus opensim/bin wurden nach simX/bin kopiert.`

### Fehlermeldungen

- `✗ Fehler: Das Verzeichnis 'opensim' existiert nicht.`
- `✗ Fehler: Das Verzeichnis 'opensim/bin' existiert nicht.`

### Warnungen

- `⚠ Hinweis: 'robust' Verzeichnis nicht gefunden, keine Kopie durchgeführt.`

## Verwendung

Einfacher Aufruf:

```bash
opensimcopy
```

## Empfehlungen

1. **Vor der Ausführung**:
   - Sicherstellen, dass `opensim/bin` aktuelle Binärdateien enthält
   - Kompilierung mit `opensimbuild` durchführen

2. **Nach der Ausführung**:

   ```bash
   ls -l robust/bin/   # Überprüfen der kopierten Dateien
   ```

3. **Bei Problemen**:
   - Berechtigungen prüfen: `ls -ld opensim/bin`
   - Manuell kopieren: `cp -v opensim/bin/* sim1/bin/`

## Wichtige Hinweise

- Überschreibt vorhandene Dateien in den Zielverzeichnissen
- Kopiert nur Dateien, keine Verzeichnisstrukturen
- Benötigt Schreibrechte in allen Zielverzeichnissen
- Funktioniert nur nach erfolgreicher Kompilierung

## Typischer Workflow

1. Quellcode aktualisieren (`opensimgitcopy`)
2. Kompilieren (`opensimbuild`)
3. Binärdateien verteilen (`opensimcopy`)
4. Server starten (`opensimstart`)

## Sicherheitshinweis

- Vor dem Kopieren wichtige Konfigurationen sichern:

  ```bash
  cp robust/bin/OpenSim.ini OpenSim.ini.backup
  ```
