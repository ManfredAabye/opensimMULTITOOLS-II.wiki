# Anleitung zur Log-Bereinigung

## Überblick

Die Funktion `logclean()` dient der Bereinigung von Log-Dateien im `RobustServer` sowie in allen `simX`-Servern. Sie entfernt alle `.log`-Dateien aus den jeweiligen Verzeichnissen.

## Ablauf der Bereinigung

### Bereinigung des RobustServer-Logs

Falls das Verzeichnis `robust/bin` existiert, werden dort alle Log-Dateien gelöscht.

### Bereinigung aller simX-Server

Die Funktion durchsucht alle `simX`-Server von `sim1` bis `sim999`. Falls ein `simX/bin`-Verzeichnis existiert, werden sämtliche Log-Dateien in diesem Verzeichnis gelöscht.

## Konsolenausgabe

Während der Bereinigung gibt die Funktion verschiedene Statusmeldungen aus:

- **Start der Bereinigung**: Es wird angezeigt, dass der Vorgang beginnt.
- **Löschung von Log-Dateien**: Jeder bereinigte Server gibt eine Bestätigung aus.
- **Abschluss der Bereinigung**: Nach vollständiger Löschung aller Log-Dateien erfolgt eine Abschlussmeldung.

## Fazit

Die Funktion `logclean()` sorgt für eine regelmäßige Bereinigung der Log-Dateien, um Speicherplatz effizient zu verwalten und eine übersichtliche Serverstruktur zu erhalten.
