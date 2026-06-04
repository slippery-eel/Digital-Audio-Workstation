# DAW — Roadmap

A browser-based experimental synthesizer piano roll. No build step, no dependencies — open `index.html` and play.

**Design principles:** Every version ships playable and complete. Effects are per-track. The FX strip is the sound-shaping surface. The transport bar is playback-only.

---

## Completed

### Foundation (v1–v3)
- **v1.0** Piano roll MVP — canvas grid, click to place/remove notes, Web Audio lookahead scheduler, BPM/bars/loop/zoom controls ✅
- **v1.1** Waveform selector (Sine/Square/Triangle/Saw) ✅
- **v1.2** ADSR envelope ✅
- **v1.3** Grid resolution (1/4–1/32) + horizontal zoom ✅
- **v2.0** 3-track layout — independent canvases, mute/solo/volume per track ✅
- **v2.1** Note velocity — drag vertically to set, fill-level visualization ✅
- **v3.x** Per-track FX strip — EQ (bass/treble), Grit (distortion), Delay, Reverb; collapsible FX panel ✅

### Synthesis Expansion (v4–v6)
- **v4.0** WAV export (OfflineAudioContext render) ✅
- **v4.0** Track management — dynamic add/remove (1–3 tracks), per-track waveform + ADSR, clean transport bar ✅
- **v4.1** Noise instruments — White, Pink, Brown (gated per note via ADSR) ✅
- **v4.2** Pad instrument — 5 detuned saws, stereo spread, lush chords ✅
- **v5.0** Sub Bass — per-track sine sub-oscillator, −1/−2 octave, lowpass @ 130Hz ✅
- **v5.1** Vibrato — per-note LFO on oscillator detune ✅
- **v5.2** Tremolo — DC-biased LFO on amplitude ✅
- **v6.0** Chorus — continuous LFO-modulated delay in the FX chain ✅

### Workflow & UX Polish
- **v7.1** Track clipboard — Dupe (clone track), Copy/Paste notes, toast feedback ✅
- **UX Polish** Spelled-out labels, CSS row tooltips, track head hover, note cursor, piano key highlight, pinned ruler (scroll-synced per track), system font, BPM slider widened ✅
- **UX Polish (session 2)** FX bar responsive redesign — two-section flex-wrap layout (Synthesis row + FX Chain row), no horizontal scrollbar, scales to any screen width ✅
- **UX Polish (session 2)** FX button gold color, first in M/S/FX row, track-head click anywhere to toggle FX panel ✅
- **UX Polish (session 2)** Preset bar hidden until FX panel is opened; appears/disappears in sync with FX strip ✅
- **UX Polish (session 2)** Default text and border colors brightened ~20% for improved legibility ✅
- **UX Polish (session 2)** FX row bottom padding for breathing room ✅

---

## Phase 6 — Character Effects
*Theme: Complete the FX strip with three "colour" effects that define sonic personality. These sit after Grit in the chain and give each track a distinct tonal identity.*

### v6.1 — Telephone Filter ✅
A tight bandpass (300–3400 Hz) that makes anything sound like it's coming through a phone, walkie-talkie, or old radio. Two cascaded `BiquadFilterNode`s (highpass 300 Hz + lowpass 3400 Hz) with dry/wet mix.
- **Controls:** Mix (0–100%)
- **Chain position:** After Grit, before Delay

### v6.2 — Ring Modulator ✅
Multiplies the signal by a sine wave, creating metallic sidebands, robotic tones, or dissonant harmonic textures depending on the carrier frequency. A `GainNode` with an `OscillatorNode` driving its gain parameter.
- **Controls:** Frequency (0–2000 Hz), Mix (0–100%)
- **Chain position:** After Telephone
- **Complexity:** Low

### v6.3 — Bitcrusher ✅
Quantises to a lower bit depth for retro digital crunch. Implemented as a `WaveShaperNode` with a stepped curve. Port `applyStatic()` bit-depth quantiser from `../voice-mod/index.html`.
- **Controls:** Bits (4–16), Mix (0–100%)
- **Chain position:** After Ring Mod
- **Complexity:** Low–Medium

---

## Phase 7 — Workflow & Session
*Theme: Make sessions persistent. Casual users lose work because nothing is saved — fix that before adding more features.*

### v7.0 — Instrument Presets ✅
Per-track save/load of the full Synth + FX settings into named presets stored in `localStorage`. Ships with 5 built-ins: **Clean Sine**, **Warm Pad**, **Punchy Sub**, **Lo-Fi Noise**, **Tape Bell**.
- **UI:** A row of preset chips above the FX strip; click to load, save over with long-press
- **Complexity:** Medium

### v7.2 — Session Save & Load
Auto-saves the full session (all tracks, notes, settings) to `localStorage` on every note edit. A **Load** button in the transport opens a 3-slot picker. Restores the complete state.
- **Format:** JSON — `state.tracks` serialised verbatim
- **Complexity:** Low–Medium

---

## Phase 8 — Extended Synthesis
*Theme: Expand the tonal palette with a new instrument class, harmonic layering, and timbral shaping.*

### v8.0 — Track Transpose
A ±12 semitone pitch offset per track applied at note-fire time (`midiToHz(note.pitch + track.transpose)`). Instantly enables harmony — duplicate Track 1 to Track 2, transpose +3 for thirds or +7 for fifths.
- **UI:** Compact `±0` control in the track header (click +/− or scroll)
- **Complexity:** Very Low

### v8.1 — Vocoder Instrument
A new instrument type **Voc** in the wave-button grid. The user supplies a modulator audio file (speech, voice, percussion). The track's synthesized signal is used as the carrier. Port `runVocoder()`, `buildFilterBank()`, `hilbertEnvelope()`, and `extractEnvelope()` from `../Vocoder/index.html`. Rendered offline per note and cached as an `AudioBuffer`.
- **Controls:** Bands (4–32), Contrast, Carrier waveform
- **Reuse:** `encodeWAV`, `decodeAndResample`, `buildFilterBank` from `../Vocoder/index.html`
- **Complexity:** High

### v8.2 — Second Oscillator Layer
A second oscillator per note, independently tunable (±24 semitones) and blendable with the main oscillator. Turns any single waveform into a two-voice synth — octave doublings, parallel fifths, or dissonant intervals baked into each note.
- **Controls:** Waveform (Sin/Sqr/Tri/Saw), Tuning (±24 semitones), Mix (0–100%)
- **State:** `track.osc2 = { waveform: 'sine', semitones: 0, amount: 0 }`
- **Complexity:** Medium

### v8.3 — Formant Shift
Changes the resonant character of tones without altering pitch — makes a sine sound giant and bassy (0.5×) or thin and bright (2.0×). Port `formantShift()` from `../voice-mod/index.html`.
- **Controls:** Factor (0.5×–2.0×), Mix
- **Complexity:** Medium

---

## Phase 9 — Audio Integration
*Theme: Bring the outside world in. These versions turn the DAW from a pure synth into a sampler/recorder.*

### v9.0 — Audio Sample Instrument
A new instrument type **Smp**. Drop a `.wav` or `.mp3` onto the track header (or use a file picker). The file is decoded into an `AudioBuffer`. Notes play back the sample pitched to the MIDI note via `AudioBufferSourceNode.playbackRate`. Middle C = original pitch.
- **UI:** Drag-and-drop onto track head; filename chip appears in place of waveform grid
- **Reuse:** `decodeAndResample()` from `../Vocoder/index.html`; `AudioBufferSourceNode` loop pattern from noise instruments
- **Complexity:** Medium

### v9.1 — Microphone Recording
A **Rec** button in the transport. Records from the microphone for one full loop pass. The captured clip becomes a Sample instrument on the active track. Subsequent notes play it pitched.
- **UI:** Rec arms/triggers; countdown shows pattern length; waveform thumbnail in track head
- **Reuse:** `getUserMedia` pattern from `../Vocoder/index.html`
- **Complexity:** Medium–High

---

## Phase 10 — Experimental & Sharing

### v10.0 — URL-Shareable Patterns
Encodes the session as base64 JSON in the URL fragment (`#state=…`). Visiting the URL restores the session. Share a patch or short piece with a link.
- **Complexity:** Low

### v10.1 — Ambient Track Mode
A special track type **Amb** whose output runs for the full pattern duration regardless of note placement. Surfaces the Noise & Drone synthesis engine (texture, darkness, movement, grit, space, drift, age) as a persistent background layer.
- **Reuse:** All DSP from `../Noise/app.js`
- **Complexity:** High

---

## Future Ideas
- MIDI file import/export
- Multiple patterns + linear arrangement view
- Per-track EQ spectrum visualiser
- Stereo panning per track
- Master bus controls (output level, soft limiter)
