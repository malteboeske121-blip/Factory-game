# Nikolauspuppe in PLC-Lab 3D Studio

Dieser Ordner enthält alles, was du für die Szene brauchst:

| Datei | Inhalt |
|---|---|
| `nikolauspuppe.glb` | 3D-Modell (glTF, Meter, Y nach oben) mit einzeln benannten Objekten |
| `nikolauspuppe.obj` + `material.mtl` | dasselbe Modell als OBJ, falls glTF nicht importiert wird |
| `Nikolauspuppe.scl` | SPS-Programm für S7-1200/1500 (TIA Portal) |
| `Nikolauspuppe.awl` | dasselbe als AWL für STEP 7 classic |
| `PLC-Variablen.csv` | Variablentabelle (Namen, Adressen) |

Die eigentliche Szenendatei von PLC-Lab 3D Studio kann ich nicht direkt erzeugen,
weil ihr Format nicht öffentlich beschrieben ist. Du importierst deshalb das Modell
und weist die Funktionen (Skills) in PLC-Lab 3D Studio selbst zu. Die Menünamen
können je nach Version etwas abweichen.

## 1. Modell importieren

Importiere `nikolauspuppe.glb` (sonst die OBJ-Datei). Wichtige Objekte:

| Objekt | Aufgabe |
|---|---|
| `Nikolaus` (Gruppe mit allen `N_…`-Teilen) | bewegt sich senkrecht (Y-Achse) |
| `Endtaster_B1_oben` | Sensor oben, Höhe 7,4 m |
| `Endtaster_B2_unten` | Sensor unten, Höhe 1,6 m |
| `Seilwinde_Trommel` | dreht sich, solange der Motor läuft (optional) |
| `Seilwinde_Motor`, `Fassade`, `Fenster_…`, `Dach`, `Boden` | Kulisse, ohne Funktion |

Der Nikolaus steht am Anfang unten auf Höhe von B2. Sein Ursprung liegt an den Füßen.
Weg nach oben: ca. 4,6 m (Füße von Y = 1,6 m bis 6,2 m; die Puppe ist 1,8 m hoch, so bleibt die Mütze unter dem Dach bei 8,0 m). Oben überdeckt die Puppe dann B1 (7,4 m), unten B2 (1,6 m).

## 2. Skills zuweisen

1. **Nikolaus → Linearbewegung** entlang Y, Grenzen 0 m und ca. 4,6 m, Geschwindigkeit z. B. 1 m/s.
   - Signal „positiv/vorwärts“ (nach oben) = `Q1_hoch` (%Q0.0)
   - Signal „negativ/rückwärts“ (nach unten) = `Q2_runter` (%Q0.1)
2. **Endtaster_B1_oben → Sensor** (Näherungs-/Kollisionssensor auf das Objekt `Nikolaus`)
   - Ausgang = `B1_oben` (%I0.1), **invertiert** (Öffner: 0, wenn die Puppe da ist)
3. **Endtaster_B2_unten → Sensor** auf `Nikolaus`
   - Ausgang = `B2_unten` (%I0.2), **invertiert**
4. **Schalter S1** als Bedienelement (Schalter/Rastend, kein Taster) → `S1_Automatik` (%I0.0)
5. Optional: **Seilwinde_Trommel → Rotation** um die X-Achse, Drehrichtung über Q1/Q2.

Falls ein Sensor die Puppe an der Endlage nicht sicher erkennt, mach seinen Erfassungsbereich etwas größer
oder setze die Grenze der Linearbewegung ein paar Zentimeter weiter.

## 3. SPS verbinden

- **TIA Portal + PLCSIM / PLCSIM Advanced:** Variablen aus `PLC-Variablen.csv` anlegen, `Nikolauspuppe.scl`
  als Quelle importieren und übersetzen, `"FC_Nikolaus"();` im OB1 aufrufen, laden.
- In PLC-Lab 3D Studio die Verbindung zur simulierten SPS wählen und die Adressen wie oben zuordnen.

## 4. Testen

| Schritt | Erwartung |
|---|---|
| S1 ein, Puppe unten | Q1 = 1, Puppe fährt hoch |
| Puppe erreicht B1 | Q1 = 0, sofort Q2 = 1, Puppe fährt runter |
| Puppe erreicht B2 | Q2 = 0, Q1 = 1 – der Zyklus wiederholt sich |
| S1 aus | Motor stoppt sofort |
| S1 wieder ein, Puppe in der Mitte | Motor bleibt stehen (keine Endlage, keine Selbsthaltung) – Puppe von Hand in eine Endlage bringen |

## Logik

```
Q1 := S1 AND B1 AND NOT Q2 AND (NOT B2 OR Q1);   // hoch
Q2 := S1 AND B2 AND NOT Q1 AND (NOT B1 OR Q2);   // runter
```

Hinweis zum Seil: Das Objekt `Seil` ist nur ein kurzes Stück an der Trommel. Wenn PLC-Lab
eine Skalierung koppeln kann, skaliere es in Y mit der Position der Puppe; sonst kannst du es ausblenden.
