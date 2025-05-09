# 🗺️ Automatische Regionserstellung mit `regionsiniconfig`

Die Funktion `regionsiniconfig()` erstellt automatisch `.ini`-Dateien für mehrere Simulatoren mit individuell benannten Regionen an eindeutigen Positionen. Sie unterstützt dabei verschiedene **Positionsalgorithmen** (Grid-Layouts), Portverwaltung, UUID-Generierung und Zufallsnamen.

---

## 📌 Funktionen im Überblick

### `regionsiniconfig()`

Diese Hauptfunktion:

* Fragt ab, wie viele Regionen pro Simulator erzeugt werden sollen.
* Iteriert über vorhandene Simulatoren (ab `sim2`).
* Berechnet die Position je nach gewähltem Grid-Stil.
* Sucht freie Ports (blockweise ab `9000`).
* Generiert einen einzigartigen Namen und UUID.
* Erstellt eine passende `.ini`-Datei unter `simX/bin/Regions`.

---

## 🔢 Unterstützte Grid-Stile

> Alle Algorithmen nutzen den `sim_offset` (z. B. `sim_num`) zur Positionsverschiebung, damit Simulatoren ihre Regionen nicht überlagern.

| Stil        | Beschreibung                                                            |
| ----------- | ----------------------------------------------------------------------- |
| `Random`    | Zufällige Position im Umkreis (±100 Einheiten), wiederholbar durch Seed |
| `Fibonacci` | Position basierend auf Fibonacci-Skala, zentriert                       |
| `Raute`     | Rauten-Layout, rotiert um 90° (0°, 90°, 180°, 270°)                     |
| `Square`    | Einfaches Grid mit festen Abständen (10×10 Spaltenraster)               |
| `Hexagon`   | Sechseckraster mit trigonometrischer Y-Verschiebung                     |
| `Spiral`    | Spiralförmiges Muster im Uhrzeigersinn                                  |

---

### 📦 Struktur der `.ini`-Dateien

Jede Region erhält:

* **UUID** (`RegionUUID`)
* **Name** (zufällig generiert)
* **Location** (`x,y`-Koordinaten)
* **Port** (aus eigenem Block)
* Standardwerte für `SizeX`, `MaxPrims`, uvm.

---

## 🔧 Beispielnutzung

```bash
regionsiniconfig
```

Eingabeaufforderung:

```
ℹ️  Wie viele Zufallsregionen sollen pro Simulator im Spiral style erstellt werden? [1]
> 3
```

Ausgabe:

```
Simulator 2: Erstelle 3 Region(en)
💾 MyRegion473 (3072,3071, Port 9104)
💾 OceanZone318 (3074,3071, Port 9105)
💾 ZenBay519 (3074,3070, Port 9106)
...
✅ Regionserstellung abgeschlossen!
```

---

### 🧠 Positionierungsfunktionen

Alle Positionierungsfunktionen haben die gleiche Signatur:

```bash
function <name>_position() {
    local center_x=$1
    local center_y=$2
    local n=$3           # Region-Index
    local sim_offset=$4  # Simulator-Index für Separation
    ...
    echo "$x,$y"
}
```

Beispiele:

```bash
random_position 3000 3000 1 2
# → 3094,3088

hex_grid_position 3000 3000 3 2
# → 2900,3000
```

---

## ✅ Vorteile

* Keine Überschneidungen durch Position- & Port-Kollisionserkennung
* Modular & erweiterbar
* Unterstützt visuelle Anordnungsmuster (ideal für Karten)
* Automatisierte `.ini`-Erstellung pro Simulator

---

## 🛠️ Anpassungen

* Positionsstil ändern:

  ```bash
  local position="Hexagon"
  ```
* Center-Position anpassen:

  ```bash
  local center_x=4000
  local center_y=4000
  ```

---

## 📁 Dateipfade

Die Regionseinträge werden gespeichert in:

```
simX/bin/Regions/RegionName.ini
```
⚠️ MaptileStaticFile: Bitte geben Sie einen externen Pfad zur statischen Maptile-Datei an. Verwenden Sie nicht den internen Pfad innerhalb des OpenSimulator-Verzeichnisses.