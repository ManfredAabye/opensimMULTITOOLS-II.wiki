# Anleitung zur Funktion setcrontab

## Beschreibung

Die Funktion `setcrontab` konfiguriert automatisiert Cron-Jobs für die Verwaltung eines OpenSimulator-Grids. Sie ersetzt alle bestehenden Cron-Jobs durch eine vordefinierte Setzung von Wartungs- und Überwachungsaufgaben.

## Sicherheitsmerkmale

### Strikte Fehlerbehandlung

```bash
set -euo pipefail
```

### Root-Rechte Prüfung

Erfordert sudo/root-Rechte für die Ausführung:

```bash
if [ "$(id -u)" -ne 0 ]; then
    echo "FEHLER: Dieses Skript benötigt root-Rechte!"
    return 1
fi
```

## Funktionsweise

### Konfigurierte Cron-Jobs

```bash
| Zeitplan       | Befehl                          | Beschreibung                     |
|----------------|---------------------------------|----------------------------------|
| 40 4 1 * *     | `osmtool.sh cacheclean`         | Monatliche Cache-Bereinigung     |
| 45 4 1 * *     | `osmtool.sh reboot`             | Monatlicher Server-Neustart      |
| 55 4 * * *     | `osmtool.sh logclean`           | Tägliche Logbereinigung          |
| 0 5 * * *      | `osmtool.sh autorestart`        | Täglicher Auto-Restart           |
| */30 * * * *   | `osmtool.sh check_screens`      | 30-minütige Prozessüberwachung   |
```

## Voraussetzungen

- Root-Zugriff erforderlich
- `SCRIPT_DIR` muss gesetzt sein und auf gültiges Verzeichnis verweisen
- `osmtool.sh` muss im angegebenen Verzeichnis vorhanden sein
- Bash-Umgebung mit definierten Farbvariablen

## Verwendung

Aufruf mit sudo:

```bash
sudo bash -c "source /pfad/zum/skript.sh; setcrontab"
```

## Fehlerbehandlung

- Prüft Root-Rechte
- Validiert `SCRIPT_DIR`
- Erstellt sichere temporäre Datei
- Gibt klare Statusmeldungen aus

## Ausgabemeldungen

### Erfolgsmeldung

```bash
✓ Cron-Jobs wurden ERFOLGREICH ersetzt:
[Auflistung der aktiven Cron-Jobs]
```

### Fehlermeldungen

```bash
✗ FEHLER: Dieses Skript benötigt root-Rechte!
✗ FEHLER: 'SCRIPT_DIR' muss gesetzt sein!
✗ FEHLER: Installation fehlgeschlagen
```

## Wichtige Hinweise

1. **Achtung**: Ersetzt ALLE bestehenden Cron-Jobs des Benutzers

2. **Backup** vorhandener Cron-Jobs empfohlen:

   ```bash
   crontab -l > cron_backup.txt
   ```

3. **Manuelle Bearbeitung** möglich:

   ```bash
   crontab -e
   ```

4. **Logging**: Cron-Ausgaben werden standardmäßig per Mail verschickt

## Empfohlene Vorgehensweise

1. Vorhandene Cron-Jobs sichern
2. Funktion ausführen
3. Ergebnis prüfen:

   ```bash
   crontab -l
   ```

4. Bei Bedarf anpassen:

   ```bash
   EDITOR=nano crontab -e
   ```

## Technische Details

- Verwendet `mktemp` für sichere temporäre Dateien
- Setzt strikte Fehlerbehandlung (`set -euo pipefail`)
- Formatiert Ausgabe für bessere Lesbarkeit
