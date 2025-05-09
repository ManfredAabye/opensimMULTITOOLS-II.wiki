# 🛠️ Anleitung: `robustrepair()` – Reparatur und Reset der Robust-Datenbank

Die Funktion `robustrepair()` dient zur Reparatur und Bereinigung der OpenSim-„robust“-Datenbank. Sie bietet verschiedene Modi zur Wiederherstellung der Funktionalität oder Vorbereitung auf eine Wiederherstellung durch `robustrestore()`.

---

## ⚙️ Aufruf

```bash
robustrepair <DB_USER> <DB_PASS> <modus>
```

### 🔹 Parameter

| Parameter   | Beschreibung                    |
| ----------- | ------------------------------- |
| `<DB_USER>` | MySQL-Benutzername              |
| `<DB_PASS>` | Passwort für den Benutzer       |
| `<modus>`   | Gewünschter Modus zur Reparatur |

---

## 🧰 Verfügbare Modi

| Modus        | Beschreibung                                                                 |
| ------------ | ---------------------------------------------------------------------------- |
| `check`      | Führt eine Prüfung aller Tabellen durch und zeigt mögliche Fehler an         |
| `repair`     | Führt `mysqlcheck --auto-repair` aus, um beschädigte Tabellen zu reparieren  |
| `truncate`   | Leert alle Tabellen außer `assets` vollständig (vorsichtig!)                 |
| `dropassets` | Löscht *nur* den Inhalt der Tabelle `assets` (aber nicht die Tabelle selbst) |
| `dropall`    | Löscht *alle* Tabelleninhalte in der `robust`-Datenbank (vorsichtig!)        |
| `optimize`   | Führt eine Optimierung (`OPTIMIZE TABLE`) auf alle Tabellen durch            |

---

## 🔄 Beispiele

### Datenbank nur auf Fehler prüfen:

```bash
robustrepair root geheim check
```

### Beschädigte Tabellen automatisch reparieren:

```bash
robustrepair root geheim repair
```

### Alle Inhalte (außer `assets`) löschen:

```bash
robustrepair root geheim truncate
```

### Nur die `assets`-Tabelle leeren:

```bash
robustrepair root geheim dropassets
```

### Ganze Datenbankinhalte löschen (harte Bereinigung!):

```bash
robustrepair root geheim dropall
```

### Tabellen optimieren:

```bash
robustrepair root geheim optimize
```

---

## ⚠️ Hinweise & Sicherheit

* **Datenverlustgefahr:** Einige Modi (`truncate`, `dropassets`, `dropall`) löschen Inhalte dauerhaft – **nur verwenden, wenn du ein Backup hast**!
* Vor einem Restore mit `robustrestore()` ist ein `truncate` oder `dropassets` sinnvoll.
* Du benötigst entsprechende MySQL-Rechte (SELECT, DROP, TRUNCATE, etc.).

---

## 💬 Empfehlung

Nach einem Restore solltest du zur Performancepflege regelmäßig `optimize` aufrufen:

```bash
robustrepair root geheim optimize
```
