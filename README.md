# DAW — Browser Piano Roll Synthesizer

A fully browser-based multi-track piano roll and synthesizer. No build step, no server, no dependencies — open `index.html` and play.

## Running

```
start index.html   # Windows
open index.html    # macOS
```

Or just double-click `index.html`. Everything runs in the browser via the Web Audio API.

---

## What It Is

A DAW-style sequencer with up to 3 independent tracks, each with its own waveform, ADSR envelope, sub-oscillator, modulation, and a full signal-chain FX strip. You draw notes on a piano roll canvas, set BPM and loop length, and press Play.

---

## Interface Overview

### Transport Bar (top)
| Control | Function |
|---------|----------|
| Play / Stop | Start and stop playback |
| BPM slider | Sets tempo (40–220 BPM) |
| Bars selector | Pattern length (1–8 bars) |
| Loop button | Toggles loop mode |
| Resolution | Grid cell size (1/4 → 1/32 note) |
| Zoom | Horizontal zoom of the piano roll |
| + Track | Adds a new track (max 3) |
| Export WAV | Renders the full mix offline and downloads a `.wav` |

### Track Head (left panel per track)
Click anywhere in the track head to open/close the FX panel for that track.

| Control | Function |
|---------|----------|
| Track name | Display only |
| × | Remove track |
| Waveform grid | Choose instrument type (see Instruments) |
| **FX** (gold) | Toggle the FX + Preset panel |
| M | Mute track |
| S | Solo track |
| Dupe | Clone the track (settings + notes) |
| Copy | Copy notes to clipboard |
| Paste | Paste notes from clipboard |
| Vol slider | Per-track output volume |

### Piano Roll (canvas area)
- **Click** an empty cell to place a note
- **Click** an existing note to remove it
- **Click + drag right** to extend note duration
- **Click + drag down** on a note to reduce velocity (fill level shows intensity)
- Pitch increases upward; rows are labeled on the piano keyboard on the left
- The ruler at the top shows beat/bar positions and scrolls in sync

---

## Instruments

Each track independently selects one of 8 instrument types:

| Button | Type | Character |
|--------|------|-----------|
| Sin | Sine oscillator | Pure, smooth |
| Sqr | Square oscillator | Hollow, buzzy |
| Tri | Triangle oscillator | Soft, flute-like |
| Saw | Sawtooth oscillator | Bright, aggressive |
| Pad | 5 detuned sawtooths with stereo spread | Lush, wide chords |
| Wht | White noise (ADSR gated) | Full-spectrum hiss |
| Pnk | Pink noise (ADSR gated) | Warmer, natural hiss |
| Brn | Brown noise (ADSR gated) | Deep, rumbling hiss |

---

## FX Panel

Click the gold **FX** button (or anywhere in the track head) to open the FX panel. It has two rows:

### Row 1 — Synthesis
Controls for the sound source itself.

| Block | Parameters |
|-------|-----------|
| **Synth** | Attack, Decay, Sustain, Release (ADSR envelope); Sub Bass amount + octave (−1/−2) |
| **Vibrato** | Rate (Hz), Depth — LFO on pitch |
| **Tremolo** | Rate (Hz), Depth — LFO on amplitude |

### Row 2 — FX Chain
Effects applied in signal-chain order, left to right.

| Block | Parameters | Character |
|-------|-----------|-----------|
| **EQ** | Bass (±12 dB), Treble (±12 dB) | Tone shaping |
| **Grit** | Amount — waveshaper distortion | Crunch and harmonics |
| **Telephone** | Mix — bandpass 400–3000 Hz + subtle saturation | Phone / walkie-talkie |
| **Ring Mod** | Freq (0–2000 Hz), Mix — carrier × signal multiplication | Metallic / robotic |
| **Bitcrusher** | Bits (4–16), Mix — stepped WaveShaper quantisation | Lo-fi digital crunch |
| **Delay** | Mix, Time (20–800 ms), Feedback | Echo / tape delay |
| **Chorus** | Mix, Rate (Hz), Depth — LFO-modulated delay | Width and shimmer |
| **Reverb** | Mix, Room size, Decay — Schroeder convolution | Space and tail |

The FX panel wraps to additional rows on smaller screens — no horizontal scrollbar.

---

## Preset System

When the FX panel is open, a **Preset** bar appears below the FX button. Five named preset chips load a complete instrument + FX configuration into the track.

| Preset | Waveform | Character |
|--------|----------|-----------|
| Clean Sine | Sine | Pure, no effects |
| Warm Pad | Pad | Slow attack, chorus + reverb |
| Punchy Sub | Sawtooth | Heavy sub bass, slight grit |
| Lo-Fi Noise | Brown noise | Bitcrusher + telephone, quiet |
| Tape Bell | Sine | Long decay, vibrato + reverb |

**Click** a chip to load it instantly. **Hold (~600 ms)** to overwrite that slot with the current track's settings. Presets persist across browser sessions via `localStorage`.

---

## Audio Architecture

### Scheduler
Uses the Web Audio API lookahead pattern: a `setInterval` at 25 ms fires `tick()`, which schedules any note whose start time falls within the next 120 ms (`AHEAD`). Notes are never re-scheduled — a `Set` tracks scheduled note keys.

### Per-note Audio Graph
```
OscillatorNode (or NoiseBufferSource)
  → GainNode (ADSR envelope)
  → [Sub OscillatorNode → GainNode → LowpassFilter]
  → trackFxIn
```

### FX Chain (per track)
```
fxIn
  → BassEQ → TrebleEQ          (EQ — peaking filters)
  → GritWaveShaper              (Grit — soft-clip distortion)
  → [Telephone dry/wet]         (bandpass + saturation)
  → [Ring Mod dry/wet]          (carrier oscillator × signal)
  → [Bitcrusher dry/wet]        (stepped WaveShaper)
  → [Delay dry/wet + feedback]  (DelayNode)
  → [Chorus dry/wet]            (LFO-modulated DelayNode)
  → [Reverb dry/wet]            (ConvolverNode)
  → trackGain
  → masterGain → DynamicsCompressor → destination
```

### Modulation
- **Vibrato:** Per-note `OscillatorNode` LFO connected to the main oscillator's `detune` AudioParam
- **Tremolo:** DC-biased amplitude LFO — `OscillatorNode` + offset `ConstantSourceNode` into a `GainNode`
- **Sub Bass:** Second sine oscillator at −1 or −2 octaves, routed through a 130 Hz lowpass filter

---

## Note Data Model

```js
{ pitch: 60, start: 0.25, duration: 0.5, velocity: 0.8 }
// pitch:    MIDI number (36 = C2 … 83 = B5)
// start:    beat position (1 beat = 1 quarter note; 0.25 = one 16th note cell)
// duration: length in beats
// velocity: 0.0–1.0, shown as fill level on the note rectangle
```

`CELL_BEATS = 0.25` — one grid column = one 16th note.

---

## File Structure

Everything lives in a single file:

```
index.html
├── <style>      CSS design system (variables, layout, transport, canvas, FX strip)
├── <body>       Transport bar → track rows (head + canvas + fx-header + presets + fx-strip)
└── <script>
    ├── Constants   KEYS_W, RULER_H, ROW_H, COL_W, PITCH_HI/LO, CELL_BEATS, TRACK_COLORS
    ├── Presets     BUILT_IN_PRESETS, getPresets(), savePresets(), applyPreset()
    ├── State       notes[], bpm, bars, playing, looping — per track in state.tracks[]
    ├── Helpers     totalBeats(), numCols(), secPerBeat(), isBlackKey(), midiToHz()
    ├── Canvas      resizeCanvas(), drawGrid(), drawNotes(), drawCursor(), drawAll()
    ├── AnimLoop    animLoop() — requestAnimationFrame, active only during playback
    ├── Audio       ensureAudio(), buildTrackChain(), fireNote(), tick(), startPlay(), stopPlay()
    ├── UI          buildSingleTrackDOM(), rebuildTracksUI(), addTrackEvents()
    ├── Transport   playBtn, stopBtn, bpmSlider, barsSelect, loopBtn, clearBtn, exportBtn
    └── Boot        resizeCanvas(), drawAll()
```

---

## Related Projects

| Project | Path | Reusable components |
|---------|------|---------------------|
| Vocoder | `../Vocoder/index.html` | `encodeWAV`, `buildFilterBank`, `decodeAndResample`, reverb IR |
| Voice-Mod | `../voice-mod/index.html` | `applyStatic` (bitcrusher source), `formantShift`, `applyChorus` |
| Noise | `../Noise/app.js` | `NoiseProcessor` AudioWorklet, grit curve, LFO patterns |

---

## Roadmap Status

See `plan.md` for the full roadmap. Summary of remaining planned work:

| Phase | Feature | Status |
|-------|---------|--------|
| v7.2 | Session save & load (localStorage, 3 slots) | Planned |
| v8.0 | Track transpose (±12 semitones) | Planned |
| v8.1 | Vocoder instrument | Planned |
| v8.2 | Second oscillator layer | Planned |
| v8.3 | Formant shift | Planned |
| v9.0 | Audio sample instrument (drag & drop) | Planned |
| v9.1 | Microphone recording | Planned |
| v10.0 | URL-shareable patterns | Planned |
| v10.1 | Ambient track mode | Planned |
