# 🧩 Anleitung: `robustrestore()` – Wiederherstellung der Robust-Datenbank

Diese Anleitung beschreibt, wie du mithilfe der `robustrestore()`-Funktion eine vollständige oder partielle Wiederherstellung deiner `robust`-Datenbank durchführst. Voraussetzung ist ein vorher durch `robustbackup()` erstelltes Backup.

---

## 📁 Verzeichnisstruktur des Backups

Nach `robustbackup()` sollte das Backup-Verzeichnis etwa wie folgt aussehen:

```
backup/robust/
├── tables/
│   ├── Auth.sql.gz
│   ├── GridUser.sql.gz
│   └── ...
├── assettypen/
│   ├── assets_Texture.sql.gz
│   ├── assets_Object.sql.gz
│   └── ...
├── configs/
│   ├── Robust.ini
│   └── MoneyServer.ini
└── robustbackup_YYYY-MM-DD_HH-MM.tgz (optional)
```

---

## ⚙️ Funktionsaufruf

```bash
robustrestore <DB_USER> <DB_PASS> [modi]
```

### 🔹 Parameter

| Parameter   | Beschreibung                                       |
| ----------- | -------------------------------------------------- |
| `<DB_USER>` | MySQL-Benutzername                                 |
| `<DB_PASS>` | Passwort für MySQL-Benutzer                        |
| `[modi]`    | (Optional) `tables`, `assets`, `all` oder `config` |

---

## 🔄 Wiederherstellungsmodi

| Modus    | Beschreibung                                                               |
| -------- | -------------------------------------------------------------------------- |
| `tables` | Stellt alle Tabellen außer `assets` wieder her                             |
| `assets` | Stellt nur die `assets`-Daten wieder her, gruppiert nach `assetType`       |
| `all`    | Vollständige Wiederherstellung: Tabellen, Assets und Konfigurationsdateien |
| `config` | Kopiert nur `.ini`-Konfigurationsdateien zurück ins Zielverzeichnis        |

---

## 💡 Beispiele

### Nur Tabellen wiederherstellen:

```bash
robustrestore root geheim tables
```

### Nur Assets wiederherstellen:

```bash
robustrestore root geheim assets
```

### Alles wiederherstellen:

```bash
robustrestore root geheim all
```

---

## ⚠️ Hinweise

* Die Funktion geht davon aus, dass das Backup im Verzeichnis `backup/robust/` liegt – relativ zum Skriptverzeichnis.
* Vor der Wiederherstellung sollte die Datenbank ggf. mit `robustrepair()` vorbereitet oder geleert werden.
* Bei bestehenden Tabellen/Daten können Konflikte auftreten – sichere Daten ggf. vorher separat!

---

## 🛠️ Nützliche Zusatzbefehle

**Datenbankstruktur bereinigen vor Restore (optional):**

```bash
robustrepair root geheim truncate
```

**Nur `assets`-Tabelle leeren:**

```bash
robustrepair root geheim dropassets
```
