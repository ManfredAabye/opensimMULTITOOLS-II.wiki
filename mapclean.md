# Anleitung zur Map-Tile-Bereinigung

## Überblick

Die Funktion `mapclean()` dient der Bereinigung von Map-Tile-Verzeichnissen im `RobustServer` sowie in allen `simX`-Servern. Sie entfernt alle Dateien innerhalb der jeweiligen `maptiles`-Ordner.

## Ablauf der Bereinigung

### Bereinigung des RobustServer-MapTiles

Falls das Verzeichnis `robust/bin/maptiles` existiert, werden alle darin enthaltenen Dateien gelöscht.

### Bereinigung aller simX-Server

Die Funktion durchsucht alle `simX`-Server von `sim1` bis `sim999`. Falls ein `simX/bin/maptiles`-Verzeichnis existiert, werden sämtliche Dateien in diesem Verzeichnis gelöscht.

## Konsolenausgabe

Während der Bereinigung gibt die Funktion verschiedene Statusmeldungen aus:

- **Start der Bereinigung**: Es wird angezeigt, dass der Vorgang beginnt.
- **Löschung von Map-Tiles**: Jeder bereinigte Server gibt eine Bestätigung aus.
- **Abschluss der Bereinigung**: Nach vollständiger Löschung aller Map-Tiles erfolgt eine Abschlussmeldung.

## Fazit

Die Funktion `mapclean()` sorgt für eine regelmäßige Bereinigung der Map-Tile-Dateien, um Speicherplatz effizient zu verwalten und eine geordnete Serverstruktur zu erhalten.
