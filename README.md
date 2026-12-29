# 3P Sequencer

Step-Sequencer als Web-App für das Pixel 5, steuert die Nord Drum 3P per MIDI.

- **Läuft in:** Chrome auf Android (Web MIDI)
- **Verbindung:** Pixel 5 → USB-C-Adapter → USB-MIDI-Interface → MIDI IN der Nord Drum 3P
- **Projektplan, Entscheidungen, Ideen:** Notion-Projektseite „3P Sequencer“

## Stand (V1.1)
- `index.html`: der Sequencer
  - 6 Spuren, Länge 2–64 Steps (2-Finger-Pinch = ×2 / ÷2, auch beim Spielen; die 1 bleibt auf dem Takt; Kürzen löscht nichts)
  - Ansichten: Alle / Seiten (16 pro Seite, „Folgen“) / Fokus (eine Spur groß, Spur per Wischen wechseln) / Live (Mute-Pads, Stutter 1/4–1/32 + Triolen, Fader)
  - 8 Pattern-Speicherplätze (tippen = wechseln am Ende des Durchlaufs, halten = kopieren)
  - Ratchets: Step 2×/3×/4× schnell antippen = 2/3/4 Schläge pro Step (oder „Teilen“-Modus)
  - Kopieren per Halten: Pattern-, Seiten- und Fokus-Spur-Knöpfe
  - Velocity per Halten/Ziehen, Swing, Mute, Spurfarben, Master-Velocity-Fader, BPM
  - ?-Menü: MIDI-Status und -Ausgang, „Gut zu wissen“
  - ohne MIDI-Interface: eingebaute Handy-Sounds (Kick, Snare, Hi-Hat, Tom, Clap, Ride)
- `test.html`: Debug-Seite (MIDI-Pads, Timing-Test)
- `proto.html`: alter Prototyp, inzwischen in `index.html` aufgegangen

MIDI (seit 14.12.26): Standard = Kanäle 1–6, je eine Drum, Note 60 = Originaltonhöhe, ±Halbtöne = Pitch.
Alternativ im ?-Menü: globaler Kanal 10, Noten 60, 62, 64, 65, 67, 69 = Drum 1–6 (kein Pitch).
Pitch pro Step („Edit: Pitch“), Master-Pitch-Fader (blau, ±24), Master-Velocity-Fader bis 500 %.
Testseite: Kanal und Note pro Pad einstellbar (Debug).

## Vor jedem Upload
`BUILD` in index.html anpassen (wird im ?-Menü angezeigt). Seiten in Pixel-5- und Pixel-8-Größe rendern (quer, quer mit Chrome-Leiste, hoch) und prüfen, dass nichts abgeschnitten ist.

## Versionen
Jede Änderung ist ein Commit auf `main`. GitHub Pages veröffentlicht `main` automatisch. Auf dem Pixel einfach die Seite neu laden.

## CC-Regler (Fokus)

- Level 7, Decay 50, Filter 52 (Tone Freq), Bend 54, Click 56, Delay 47, Reverb 48, absolut gesendet.
- Kanäle 1–6: CC auf dem Kanal der Drum. Global: erst CC 70 (Drum-Auswahl), dann CC auf Kanal 10.
- Mitlernen: Die 3P schickt beim Drehen CCs auf Kanal 10 (MIDI-Menü CC = Sr), CC 70 = Drum-Auswahl (0/26/51/77/102/127 = Drum 1–6). Fokus folgt der Auswahl an der 3P und umgekehrt.
