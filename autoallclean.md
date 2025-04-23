# Funktion autoallclean - Anleitung

## Beschreibung

Die Funktion `autoallclean` führt eine vollständige Bereinigung aller Daten-, Verzeichnis-, Cache-, Log- und Map-Daten durch. Diese Operation ist irreversibel und erfordert eine Neuinstallation des OpenSimulators.

## Warnhinweise

Die Funktion zeigt folgende Warnungen an:

- Alle Daten werden gelöscht
- Die Operation kann nicht rückgängig gemacht werden
- OpenSimulator muss anschließend neu installiert werden

## Bestätigungsprozess

Die Funktion fordert eine Bestätigung mit einem Timeout von 30 Sekunden:

- Bei keiner Eingabe wird automatisch abgebrochen
- Nur spezifische Bestätigungswörter werden akzeptiert

## Akzeptierte Bestätigungen

Folgende Eingaben bestätigen die Bereinigung:

- ja
- j
- y
- yes

## Ausführungsablauf

1. Anzeige der Warnung (gelb)
2. Bestätigungsaufforderung
3. Bei Bestätigung:
   - Aufruf der Clean-Funktionen (in Reihenfolge):
     1. dataclean
     2. pathclean
     3. cacheclean
     4. logclean
     5. mapclean
   - Erfolgsmeldung (grün)
4. Bei Abbruch:
   - Fehlermeldung (rot oder gelb)

## Fehlerbehandlung

- Bei ungültigen Funktionen wird abgebrochen
- Bei Fehlern in Unterfunktionen wird abgebrochen
- Timeout nach 30 Sekunden inaktiver Bestätigung

## Farbcodierung

- Gelb: Warnungen und Hinweise
- Rot: Fehler und Abbruchmeldungen
- Grün: Erfolgsmeldungen

## Rückgabewerte

- 0: Erfolgreiche Ausführung
- 1: Abbruch oder Fehler
