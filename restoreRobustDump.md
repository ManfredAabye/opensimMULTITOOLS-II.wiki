# 📦 Anleitung: `restoreRobustDump()` – Wiederherstellung einer robust-Datenbank aus einem SQL-Dump

Diese Funktion automatisiert die Wiederherstellung einer MySQL-Datenbank aus einer einzelnen Dump-Datei und überprüft zusätzlich spezielle Datenintegrität für die Tabelle `asset`.

---

## 🔧 Voraussetzungen

* Bash-Shell
* `mysql`-Client (Zugriff mit Benutzer/Passwort)
* `csplit` (Standard in GNU coreutils, benötigt zum Aufteilen der SQL-Datei)
* Eine vollständige `.sql`-Dump-Datei mit mehreren `DROP TABLE IF EXISTS`-Anweisungen

---

## 📥 Parameter

| Parameter         | Beschreibung                                      |
| ----------------- | ------------------------------------------------- |
| `$1` (DB\_USER)   | MySQL-Benutzername                                |
| `$2` (DB\_PASS)   | MySQL-Passwort                                    |
| `$3` (DUMP\_FILE) | Pfad zur Dump-Datei (`.sql`)                      |
| `$4` (TARGET\_DB) | Ziel-Datenbank, die wiederhergestellt werden soll |

---

## ▶️ Verwendung

```bash
restoreRobustDump myuser mypass /pfad/zum/dump.sql robust
```

---

## 🧠 Was passiert im Detail?

1. **Logausgabe** zur Wiederherstellung und Pfadprüfung
2. **Zieldatenbank löschen und neu erstellen**
3. **Dump-Datei aufteilen**:

   * Mittels `csplit` wird die Datei an jedem `DROP TABLE IF EXISTS` in einzelne Dateien gesplittet.
4. **Import der Tabellen**:

   * Jede Datei wird einzeln importiert.
   * Tabellenname wird aus der `CREATE TABLE`-Zeile extrahiert.
5. **Validierung von `asset.assetType`**:

   * Prüft auf ungültige Werte (nicht zwischen 0 und 49)
   * Repariert ungültige Einträge → setzt auf `0`
6. **Datenbankwartung via `mysqlcheck`**

---

## 🧹 Temporäre Dateien

* Die gesplitteten SQL-Dateien werden in einem temporären Verzeichnis (`mktemp -d`) gespeichert und beim nächsten Reboot automatisch entfernt.

---

## 📌 Beispielausgabe (gekürzt)

```text
📦 Starte Wiederherstellung von Dump-Datei dump.sql in Datenbank robust
🛠️ Entferne vorhandene Datenbank (falls vorhanden) und erstelle neu: robust
📜 Zerlege Dump-Datei in einzelne Tabellen im Temp-Verzeichnis: /tmp/tmp.abcd1234
📄 Importiere Tabelle: users
📄 Importiere Tabelle: assets
✅ Import abgeschlossen: 15 Tabellen importiert
🧩 Prüfe asset.assetType auf ungültige Werte...
⚠️ Ungültige assetType-Werte gefunden: 3 — korrigiere auf 0
🛠️ Führe mysqlcheck mit Reparatur durch...
✅ Wiederherstellung erfolgreich abgeschlossen für: robust
```

---

## 🧪 Hinweis

Die Dump-Datei muss korrekt formatiert sein, d. h. **jede Tabelle beginnt mit `DROP TABLE IF EXISTS`**, damit das Splitten zuverlässig funktioniert.

---
