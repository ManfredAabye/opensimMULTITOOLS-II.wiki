# Funktion clean_linux_logs - Anleitung

## Beschreibung

Die Funktion `clean_linux_logs` sucht und löscht Log-Dateien im Verzeichnis `/var/log`, die älter als 7 Tage sind (*.log). Vor der Löschung werden die betroffenen Dateien aufgelistet und eine Bestätigung angefordert.

## Farb- und Symbolsystem

- **Magenta**: Sektionsüberschriften (${COLOR_SECTION})
- **Gelb**: Dateipfade (${COLOR_FILE})
- **Weiß**: Beschriftungen (${COLOR_LABEL})
- **Cyan**: Werte und Serverinformationen (${COLOR_VALUE})
- **Grün**: Erfolgsmeldungen (${COLOR_OK})
- **Rot**: Fehlermeldungen (${COLOR_BAD})
- **Gelb**: Warnungen (${COLOR_WARNING})

## Symbole

- ✓: Erfolg (${SYM_OK})
- ✗: Fehler/Abbruch (${SYM_BAD})
- ☛: Information (${SYM_INFO})
- ⏳: Wartestatus (${SYM_WAIT})
- 📋: Log-bezogene Aktionen (${SYM_LOG})

## Funktionsablauf

1. ${COLOR_SECTION}Suche nach alten Log-Dateien${COLOR_RESET}
2. Auflistung aller gefundenen Dateien mit ${SYM_INFO}-Symbol
3. Anzahl der zu löschenden Dateien anzeigen
4. Bestätigung anfordern (${COLOR_WARNING}gelb markiert${COLOR_RESET})
5. Bei Bestätigung: Löschung durchführen
6. Rückmeldung mit ${SYM_OK} oder ${SYM_BAD}

## Rückgabewerte

- 0: Erfolgreiche Ausführung (Dateien gelöscht oder keine gefunden)
- 1: Abbruch durch Benutzer

## Beispielausgabe

```bash
📋 Suche nach alten Log-Dateien...
☛ Gelöscht wird: /var/log/syslog.1
☛ Gelöscht wird: /var/log/auth.log.2.gz
3 Log-Dateien werden gelöscht. Fortfahren? (j/N) j
✓ 3 Log-Dateien wurden gelöscht.
```

## Sicherheitsmerkmale

- Null-terminierte Dateinamen (sicher für Sonderzeichen)
- Explizite Bestätigung vor Löschung
- Klare visuelle Kennzeichnung aller Aktionen
- Übersichtliche Farbkodierung und Symbole
