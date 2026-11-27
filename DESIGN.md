# Arranging Gizmo — Design

A software **live arranger**: you play chords with the left hand on a MIDI keyboard, and it plays a full band (drums, bass, chord comping, pad, phrase) that follows your harmony in real time. You steer the arrangement live: intro, variations, fills, breaks and endings. This is the same idea as the style section of a Yamaha Genos or a Korg Pa arranger keyboard, built as software.

Target: **VST3 plugin + standalone app with a built-in VST3 host**. Prototype: **single-file HTML/JS page** (`index.html`), which is this repo's first release.

---

## 1. Concepts

a) **Style**: a self-contained "band". It has a default tempo, swing amounts, an instrument per part, and a set of sections.

b) **Sections**
- b.1) **Intro** (2 bars): plays a fixed progression in the key of the chord you are holding when it starts (I–vi–IV–V, or ii–V for jazzy styles, with minor-key variants).
- b.2) **Main A–D**: one-bar loops. They go from sparse (A) to full (D) by adding parts and density.
- b.3) **Fill A–D**: drum fills. Each one leads into its matching Main variation.
- b.4) **Break**: one bar with a single accented hit, then silence.
- b.5) **Ending** (2 bars): IV–V–I (or ii–V–I) with a ritardando and a final sustained hit, then stop.

c) **Parts / tracks**: Drums, Bass, Chord (rhythmic comp), Pad (sustained), Phrase (arpeggio/riff), plus the **Upper** voice that you play yourself with the right hand.

d) **Chord-relative patterns.** Bass and phrase events don't store pitches. They store a *chord tone* (0 = root, 1 = 3rd, 2 = 5th, 3 = 7th/6th/octave) plus an octave offset. So one pattern works for any chord type. Comp and pad events store only rhythm, and the chord is **voice-led**: the program picks the inversion closest to the previous voicing and pulls it gently toward the centre of the part's range. This is the simplified equivalent of Yamaha's NTR/NTT rules. The full design adds per-part rules: *root-transpose*, *root-fixed*, *guitar voicing* and *bypass* (drums).

e) **Generative layer.** This is how the classic patterns get variety, so they never loop identically.
- e.1) **Variety** (0–100 %) changes every bar of a Main section. It adds ghost snares, kick pushes, open-hat swaps, a turnaround fill every 4 bars, bass pickups into the next bar, and velocity and timing humanising.
- e.2) **GEN PHRASE** replaces the phrase part with a motif. Its rhythm is Euclidean (k hits spread over 16 steps, with k rising from Main A to D), and its melody is a random walk over chord tones. The motif repeats so it stays musical. Every 4 bars it may be replaced, and in between single notes mutate, at rates set by Variety. **NEW MOTIF** forces a new motif at the next bar.
- e.3) Planned: Markov drum variation trained on the style's own patterns; density that follows how hard you play (left-hand velocity → variation intensity); a "song form" generator that moves through A→B→C→D on its own over N bars.

---

## 2. Live-performance controls

a) **Split point** (select or LEARN by pressing a key). Lower zone = chord recognition, upper zone = melody voice.

b) **Chord recognition** (fingered mode). It tests every held pitch class as a candidate root against ~20 chord templates. An exact match beats a subset match, and a root equal to the lowest note wins a bonus. A single key = major chord. Chords are evaluated on **key-down only**, so lifting fingers never changes the chord.
- b.1) Planned modes: single-finger (Yamaha/Casio style), fingered-on-bass, full keyboard / "AI" (chord read from both hands).

c) **Chord memory** (on: the chord holds after release; off: tonal parts go silent when you release), **Bass inversion** (lowest note becomes the bass note, giving slash chords).

d) **Sync Start** (the band starts on the first chord), **Sync Stop** (it stops when you release all chord keys), **Start/Stop**, **Tap tempo**.

e) **Section switching**: changes are quantised to the bar line.
- e.1) With **Auto Fill** on, pressing a Main button plays a fill from the current step to the end of the bar. If less than one beat is left, the fill takes the next whole bar instead. Then it lands on the new variation with a crash.
- e.2) With Auto Fill off, the change happens at the next bar.
- e.3) Style changes while playing also wait for the next bar.

f) **Late-chord correction.** Tonal notes are decided only ~30 ms before they sound. If you play a chord up to 80 ms *after* the beat, the notes just struck are re-struck with the new chord. This is what makes playing chords exactly on the beat feel right.

g) **MIDI learn** for every section, transport, style, mute and generative button. You can map pads, footswitches or knobs (note or CC). Mapped messages are consumed and never reach the keyboard zones. Mappings are saved.

h) **Transpose** ±12, **sustain pedal** for the upper voice, part mutes and volumes.

---

## 3. Engine architecture

```
MIDI in ─► Router (learned maps → actions)
             │
             ├─► Upper zone ─► Upper voice ───────────────────────────┐
             └─► Lower zone ─► Chord recogniser ─► chord state        │
                                                     │                ▼
Clock (internal / host) ─► Section state machine ─► Pattern player ─► Note transformer ─► Outputs
                            (intro/main/fill/        (per part,        (chord tones,        ├ internal synth
                             break/ending,            16th grid,        voice leading,      ├ MIDI out (per-part channel)
                             bar quantise)            swing)            ranges, late fix)   └ plugin MIDI/audio buses
                                     ▲
                         Generative layer (per-bar mutations, motifs)
```

a) **Two-stage scheduling.** Drums are scheduled 100 ms ahead (look-ahead). Tonal parts are queued and rendered just in time (30 ms ahead), which makes the late-chord fix possible. In the plugin, both become sample-accurate events inside `process()`.

b) **Clock.** The prototype has an internal clock and can send MIDI clock out. The plugin follows the host transport (VST3 `ProcessContext` tempo and PPQ position). The standalone has its own clock and can send or follow MIDI clock.

c) **Outputs.** Default channels: Upper 1, Bass 2, Chord 3, Pad 4, Phrase 5, Drums 10 (GM drum map). Configurable in later versions.

---

## 4. Data format (style files)

Styles are plain data, so they can move to JSON files without code changes:

```json
{ "name": "8-Beat Pop", "tempo": 100, "swing8": 0, "swing16": 0, "jazzy": false,
  "inst": { "bass": "bass", "comp": "keys", "pad": "strings", "phrase": "pluck" },
  "main": { "A": { "drums": { "k": "x.......x.......", "s": "....x.......x...", "h": "x.x.x.x.x.x.x.x." },
                   "bass": [[0,0,0,7,100],[8,0,0,4,90],[12,2,-1,4,85]], "pad": true } },
  "fills": { "A": { "k": "x.......x.......", "s": "....x.....x.x.xx" } } }
```

- Drum strings: one character per 16th: `X` accent, `x` normal, `-` ghost, `.` rest.
- Bass/phrase: `[step, chordTone, octave, lengthSteps, velocity]`. Comp: `[step, lengthSteps, velocity]`.

Planned:
- a) Multi-bar Main patterns and ticks finer than 16ths (triplets).
- b) **Import from MIDI file**: write a pattern in your DAW or in Maschine over a Cmaj7 reference chord, and the importer converts pitches to chord tones.
- c) A style editor.
- d) Registrations / one-touch settings (style + tempo + voices + variation) and a set list.

---

## 5. Path to VST3 + standalone host

a) **Language.** Rust, consistent with loop-gizmo-app.
- a.1) `arranging-core`: a pure crate with chord recognition, section state machine, pattern player, transformer and generative layer. No allocation and no locks on the audio thread. The HTML version can later be aligned to it (or the core can be compiled to WASM).
- a.2) **Plugin**: nih-plug (VST3, plus a standalone wrapper). Note events in from the host and **note events out** on separate channels. An optional built-in synth on the audio out, so it also works where the host can't route plugin MIDI.
- a.3) **GUI**: egui (via nih-plug's egui integration), laid out like this prototype.

b) **Standalone with a VST3 host.** This is the "eventually" part. It is the arranger plus per-part instrument slots that load VST3 instruments (piano for Upper, a bass VSTi, a drum VSTi, and so on), a small mixer, audio device selection (ASIO), and a MIDI device selection.
- b.1) Hosting VST3 from Rust is the riskiest piece: the bindings exist but are less mature than JUCE's hosting. Evaluate it with a spike before committing. The fallback is a C++/JUCE host shell around the Rust core through a C ABI.

c) **Maschine 3.** Load the plugin as an instrument and check whether Maschine routes plugin MIDI out to other groups. If it doesn't, the built-in synth or the standalone + MIDI path covers it. Alternatively, use the MK3 in MIDI mode as the pad controller via MIDI learn.

---

## 6. Roadmap

- a) **v0.1** — HTML prototype (this): 4 styles, Intro / Main A–D / Fills / Break / Ending, chord recognition, generative Variety + GEN PHRASE, MIDI in/out/clock, MIDI learn, internal synth.
- b) **v0.2** — style JSON load/save, style editor, MIDI-file pattern import, more chord modes, configurable channels, registrations.
- c) **v0.3** — HTML stabilised as the reference behaviour, then the Rust core starts in **arranging-gizmo-app**.
- d) **v1.0 (app)** — VST3 MIDI-effect/instrument plugin.
- e) **v2.0 (app)** — standalone with VST3 instrument hosting.
