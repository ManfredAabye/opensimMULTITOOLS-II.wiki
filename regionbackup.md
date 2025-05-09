# 🛠️ Funktion `regionbackup()`

## 📌 Zweck

Die Funktion `regionbackup()` erstellt automatisierte Backups aller aktiven OpenSimulator-Regionen aus den Unterverzeichnissen `sim1`, `sim2`, ..., `sim999`. Jede Region wird vollständig gesichert: OAR, XML2, Terrain (PNG/RAW) sowie die zugehörige `.ini`-Konfiguration – basierend auf den **Sektionsnamen** (nicht Dateinamen!).

Zusätzlich werden pro Simulator auch wichtige zentrale Konfigurationsdateien (`OpenSim.ini`, `GridCommon.ini`) gesichert.

---

## 📁 Backupstruktur

Backups werden unter folgendem Pfad abgelegt:

```
backup/simX/
│
├── 2025-05-09_13-00-Region1.oar
├── 2025-05-09_13-00-Region1.xml2
├── 2025-05-09_13-00-Region1.png
├── 2025-05-09_13-00-Region1.raw
├── 2025-05-09_13-00-Region1.ini
│
├── 2025-05-09_13-00-OpenSim.ini
└── 2025-05-09_13-00-GridCommon.ini
```

---

## ⚙️ Voraussetzungen

* `simX/bin/Regions/*.ini` enthält Regionsdefinitionen mit Sektionsnamen.
* Mehrere Regionen in einer `.ini`-Datei werden vollständig unterstützt.
* Die Regionen laufen in `screen`-Sessions mit den Namen `simX` (z. B. `sim1`).
* Das Skript liegt im Verzeichnis über allen `simX`-Ordnern.
* Eine `log`-Funktion für farbige/strukturierte Ausgaben ist eingebunden.
* `crudini` ist installiert (zum Einlesen der Sektionsnamen).

---

## 🧾 Ablauf

1. **Initialisierung**

   * Zeitstempel wird generiert.
   * Backupverzeichnis (`backup/`) wird erzeugt.

2. **Iteration über `sim1`–`sim999`**

   * Falls `simX/bin/Regions/` existiert:

     * Backup-Zielverzeichnis wird angelegt.

3. **Auslesen der Regionsnamen**

   * Alle Sektionsnamen aller `.ini`-Dateien im `Regions/`-Verzeichnis werden gesammelt.
   * Dateinamen werden **nicht** verwendet.
   * `.offline`-Dateien werden ignoriert.

4. **Pro Region (Sektionsname)**

   * Region wird aktiviert mit `change region`.
   * OAR-, XML2- und Terrain-Dateien (PNG & RAW) werden per `screen` gespeichert.
   * Konfiguration wird gesichert (aus der .ini-Datei, in der die Sektion gefunden wurde).

5. **Pro Simulation**

   * Die Dateien `OpenSim.ini` und `config-include/GridCommon.ini` werden kopiert, wenn vorhanden.

6. **Logging**

   * Alle Schritte werden mit Symbolen und Farben geloggt.

---

## ✅ Hinweise

* Nur aktive `.ini`-Dateien mit Sektionsnamen werden berücksichtigt.
* Das Backup berücksichtigt beliebig viele Regionen pro Datei.
* Funktioniert mit konsistenter `screen`-Nutzung.
* Sleep-Intervalle (z. B. `sleep 1`) zwischen Kommandos können bei Bedarf verlängert werden.
* Erweiterbar mit `cron`, `systemd` oder externer Triggerung.

---

## 📦 Beispiel für manuellen Aufruf

```bash
source ./dein_script.sh
regionbackup
```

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
⚙️  OpenSim.ini gesichert: 2025-05-09_13-00-OpenSim.ini
⚙️  GridCommon.ini gesichert: 2025-05-09_13-00-GridCommon.ini
✓  Automatisches Regionen-Backup abgeschlossen.
```

