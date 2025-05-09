# 🛠️ Funktion `regionbackup()`

## 📌 Zweck

Die Funktion `regionbackup()` erstellt automatisierte Backups aller aktiven OpenSimulator-Regionen aus den Unterverzeichnissen `sim1`, `sim2`, ..., `sim999`. Jede Region wird vollständig gesichert: OAR, XML2, Terrain (PNG/RAW) und die Konfigurationsdatei.

---

## 📁 Backupstruktur

Backups werden unter folgendem Pfad abgelegt:

```

backup/simX/
│
├── 2025-05-09\_13-00-Region1.oar
├── 2025-05-09\_13-00-Region1.xml2
├── 2025-05-09\_13-00-Region1.png
├── 2025-05-09\_13-00-Region1.raw
└── 2025-05-09\_13-00-Region1.ini

````

---

## ⚙️ Voraussetzungen

- Regionsverzeichnisse liegen in `sim1/bin/Regions/`, `sim2/bin/Regions/` usw.
- Jede Region besitzt eine `.ini`-Datei im entsprechenden Verzeichnis.
- Jede Sim läuft in einer `screen`-Sitzung namens `simX` (z. B. `sim1`).
- Das Skript wird im Hauptverzeichnis mit allen `simX`-Ordnern ausgeführt.
- Die `log`-Funktion ist verfügbar und für Ausgaben zuständig.

---

## 🧾 Ablauf

1. **Initialisierung**
   - Aktuelles Datum/Zeit wird als Präfix für alle Dateien verwendet.
   - Haupt-Backupverzeichnis wird erstellt: `backup/`.

2. **Durchlauf aller Sims (sim1 bis sim999)**
   - Es wird geprüft, ob `bin/Regions/` existiert.
   - Falls ja, wird ein Backup-Unterverzeichnis erstellt: `backup/simX/`.

3. **Regionen iterieren**
   - Alle `.ini`-Dateien werden gelesen (ohne `.offline`-Dateien).
   - Für jede Region:
     - `change region` wird per `screen` ausgeführt.
     - `save oar`, `save xml2`, `terrain save` (PNG und RAW).
     - `.ini`-Konfiguration wird gesichert.

4. **Logging**
   - Jeder Schritt wird sauber und farbig über die `log`-Funktion ausgegeben.

---

## ✅ Hinweise

- `.offline`-Dateien werden automatisch ignoriert.
- Sicherstellung, dass `screen` korrekt installiert und verbunden ist.
- Bei großen Regionen empfiehlt sich, zwischen den Speicherbefehlen längere `sleep`-Wartezeiten einzubauen.
- Für geplante Ausführung kann ein `cronjob` oder Systemd-Timer verwendet werden.

---

## 📦 Beispiel für manuellen Aufruf

```bash
source ./dein_script.sh
regionbackup
````

---

## 🧪 Beispielausgabe (gekürzt)

```
🛠️  Starte automatisches Backup aller Regionen...
🖥️  Backup für sim1 wird vorbereitet (/pfad/zur/sim1/bin)...
📂  Sichere Region: RegionA
📄  OAR gespeichert: 2025-05-09_13-00-RegionA.oar
📄  XML2 gespeichert: 2025-05-09_13-00-RegionA.xml2
📄  Terrain (PNG & RAW) gespeichert: 2025-05-09_13-00-RegionA.{png,raw}
⚙️  Konfig gesichert: 2025-05-09_13-00-RegionA.ini
✓  Automatisches Regionen-Backup abgeschlossen.
```

---

## 🧰 Erweiterungen möglich

* Automatische `tar.gz`-Archivierung nach Backup
* Upload zu externem Speicher (z. B. Nextcloud, S3)
* Rotation älterer Backups (z. B. nur die letzten 7 behalten)
