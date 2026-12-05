# Arranging Gizmo

A live **arranger** for MIDI keyboard players: play chords with your left hand and a full backing band follows you in real time. Switch Intro / Main A–D / Fill / Break / Ending on the fly, and let the generative layer keep the grooves from looping identically.

**Play live at  https://droogia.github.io/arranging-gizmo/**

Current version: **v0.1** (HTML/JS prototype). The final target is a VST3 plugin and a standalone app with a VST3 host. See [DESIGN.md](DESIGN.md).

## Features (v0.1)

- a) 4 styles: 8-Beat Pop, Bossa Nova, Swing, Disco
- b) Sections: Intro, Main A–D, Auto Fill, Break, Ending (with ritardando)
- c) Real-time chord recognition (about 20 chord types, slash chords with bass inversion), chord memory, adjustable split point
- d) Sync Start / Sync Stop, tap tempo, transpose
- e) Generative layer: **Variety** amount and **GEN PHRASE** (Euclidean motif that evolves)
- f) Parts: Drums, Bass, Chord, Pad, Phrase, Upper voice, each with mute and volume
- g) Web MIDI in and out (per-part channels, GM drums), MIDI clock out, MIDI learn for every button
- h) Built-in Web Audio synth, so it works with no external gear

## Usage

1. Play live at https://droogia.github.io/arranging-gizmo/ (Chrome or Edge, for Web MIDI), or open `index.html` locally.
2. Click once to enable audio, then choose your MIDI input (and optionally a MIDI output).
3. Arm **SYNC START** and play a chord left of the red split line.
4. No keyboard at hand? Use the on-screen keyboard or the computer keys: `Z S X D C V G B H N J M` for chords, `Q 2 W 3 E R …` for melody, `Space` for start/stop.

MIDI out channels: Upper 1 · Bass 2 · Chord 3 · Pad 4 · Phrase 5 · Drums 10.

## Version history

- **v0.1** — first prototype.
