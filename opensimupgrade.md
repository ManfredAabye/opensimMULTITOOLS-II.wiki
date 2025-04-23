# Anleitung zur OpenSimulator-Aktualisierung

## Überblick

Die Funktion `opensimupgrade()` ermöglicht die Aktualisierung des OpenSimulators, sofern er korrekt im Verzeichnis `opensim` vorliegt. Dabei werden wichtige Dateien überprüft und der Simulator bei Bedarf neu gestartet.

## Voraussetzungen

- Der OpenSimulator muss im Verzeichnis `opensim` vorhanden sein.
- Die Dateien `OpenSim.dll` und `Robust.dll` müssen sich im Verzeichnis `opensim/bin` befinden.
- Der Nutzer wird aufgefordert, die Aktualisierung zu bestätigen.

## Ablauf der Aktualisierung

### Überprüfung des Verzeichnisses

Falls das Verzeichnis `opensim` nicht existiert, wird die Funktion mit einer Fehlermeldung abgebrochen.

### Überprüfung der erforderlichen Dateien

Falls die erforderlichen Dateien `OpenSim.dll` und `Robust.dll` fehlen, wird die Aktualisierung gestoppt und ein Hinweis auf eine mögliche fehlende Kompilierung ausgegeben.

### Nutzerentscheidung zur Aktualisierung

Der Nutzer wird gefragt, ob die Aktualisierung durchgeführt werden soll. Falls der Nutzer `yes` wählt:

- Der OpenSimulator wird gestoppt.
- Die neue Version wird kopiert.
- Der OpenSimulator wird erneut gestartet.

Falls der Nutzer `no` wählt, wird die Aktualisierung abgebrochen.

## Konsolenausgabe

Während des Vorgangs werden verschiedene Statusmeldungen ausgegeben:

- **Warnung**: Falls das `opensim`-Verzeichnis nicht existiert.
- **Fehlermeldung**: Falls notwendige Dateien fehlen.
- **Bestätigung**: Nach erfolgreichem Abschluss der Aktualisierung oder Abbruch durch den Nutzer.
