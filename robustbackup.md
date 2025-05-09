# 🧰 RobustBackup: Anleitung für Sicherung & Wiederherstellung

## 📦 Inhalt

* [Funktion](#funktion)
* [Voraussetzungen](#voraussetzungen)
* [Verwendung](#verwendung)
* [Reparatur der Datenbank](#reparatur-der-datenbank)
* [Wiederherstellung aus Backup](#wiederherstellung-aus-backup)
* [Hinweise zur Archivierung](#hinweise-zur-archivierung)

---

## 🛠 Funktion

Das `robustbackup`-Skript erstellt automatisierte Backups der **MariaDB-Datenbank `robust`**, mit folgenden Merkmalen:

* Prüft und repariert die Datenbank (`mysqlcheck`)
* Sichert **alle Tabellen außer `assets`** einzeln und komprimiert
* Sichert die `assets`-Tabelle **nach `assetType` gruppiert** und filtert nur die letzten X Jahre (Standard: 15)
* Kopiert die wichtigsten Konfigurationsdateien aus `robust/bin`
* Optional: erstellt ein `.tgz`-Archiv des gesamten Backups

---

## ✅ Voraussetzungen

* Bash-Shell
* `mysqldump`, `mysql`, `mysqlcheck`, `gzip`, `tar` installiert
* Zugriff auf die MariaDB mit Benutzername und Passwort
* Schreibrechte im Verzeichnis des Skripts

---

## ▶️ Verwendung

```bash
./robustbackup.sh <DB_USER> <DB_PASS>
```

Beispiel:

```bash
./robustbackup.sh root geheim123
```

Das Backup wird standardmäßig im Unterordner:

```
./backup/robust/
```

abgelegt. Die `assets`-Einträge sind nach Typ unter `assettypen/`, andere Tabellen unter `tables/` gespeichert.

---

## 🛠 Reparatur der Datenbank

**Automatisch integriert:**
Beim Start des Skripts wird mit `mysqlcheck` jede Tabelle geprüft und wenn nötig repariert.

Manuell kannst du das auch separat ausführen:

```bash
mysqlcheck -u<DB_USER> -p<DB_PASS> --auto-repair robust
```

Beispiel:

```bash
mysqlcheck -uroot -pgeheim123 --auto-repair robust
```

---

## ♻️ Wiederherstellung aus Backup

### 🔁 1. Einzelne Tabelle wiederherstellen

```bash
gunzip -c backup/robust/tables/<tabelle>.sql.gz | mysql -u<DB_USER> -p<DB_PASS> robust
```

### 🧩 2. Wiederherstellung einer `assets`-Gruppe

```bash
gunzip -c backup/robust/assettypen/assets_<TypeName>.sql.gz | mysql -u<DB_USER> -p<DB_PASS> robust
```

Beispiel für "Texture":

```bash
gunzip -c backup/robust/assettypen/assets_Texture.sql.gz | mysql -uroot -pgeheim123 robust
```

### ⚙️ 3. Konfigurationsdateien wiederherstellen

Diese liegen in:

```
backup/robust/configs/
```

Einfach zurückkopieren nach:

```
robust/bin/
```

---

## 📚 Hinweise zur Archivierung

Wenn du die Archivierungsfunktion aktivierst (`ARCHIVIEREN="ja"` im Skript), wird am Ende des Backups ein `.tgz`-Archiv erstellt:

```bash
backup/robust/robustbackup_<Datum>.tgz
```

Zum Entpacken:

```bash
tar xzf robustbackup_<Datum>.tgz
```
