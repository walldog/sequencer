# 3P Sequencer

Step-Sequencer als Web-App für das Pixel 5, steuert die Nord Drum 3P per MIDI.

- **Läuft in:** Chrome auf Android (Web MIDI)
- **Verbindung:** Pixel 5 → USB-C-Adapter → USB-MIDI-Interface → MIDI IN der Nord Drum 3P
- **Projektplan, Entscheidungen, Ideen:** Notion-Projektseite „3P Sequencer“

## Stand
- `index.html`: der Sequencer (Raster 6 × 16, Tippen/Wischen, Halten + hoch/runter ziehen = Velocity (dabei seitlich fahren = Nachbar-Steps mitziehen, Skala passt sich an den Platz bis zum Rand an), Swing 50–75 %, Spurnummer tippen = Mute, halten = vorhören, eigene Farbe pro Spur, Master-Velocity-Fader rechts (0–200 %, Doppeltippen = 100 %), Play/Stop, BPM, Pattern wird im Browser gemerkt)
- `proto.html`: Prototyp für V1.1 (Länge 2–64 Steps, 2-Finger-Pinch = ×2/÷2 live, 1 bleibt auf dem Takt, drei Ansichten: Alle / Seiten / Fokus)
- `test.html`: Debug-Seite aus Phase 1 (MIDI verbinden, 6 Pads mit einstellbaren Noten, Timing-Test)

Ohne MIDI-Interface spielt der Sequencer eingebaute, synthetisierte Sounds übers Handy (1 Kick, 2 Snare, 3 Hi-Hat, 4 Tom, 5 Clap, 6 Ride).

MIDI: Kanal 10, Noten 60, 62, 64, 65, 67, 69 = Drum 1–6 (an der 3P bestätigt).

## Vor jedem Upload
Seiten in Pixel-5- und Pixel-8-Größe rendern (quer, quer mit Chrome-Leiste, hoch) und prüfen, dass nichts abgeschnitten ist.

## Versionen
Jede Änderung ist ein Commit auf `main`. GitHub Pages veröffentlicht `main` automatisch. Auf dem Pixel einfach die Seite neu laden.
