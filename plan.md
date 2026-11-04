# DAW — Roadmap

A browser-based experimental synthesizer piano roll. No build step, no dependencies — open `index.html` and play.

**Design principles:** Every version ships playable and complete. Effects are per-track. The FX strip is the sound-shaping surface. The transport bar is playback-only.

---

## Completed

### Phases 1–3 — Foundation
- **v1.0** Piano roll MVP — canvas grid, click to place/remove notes, Web Audio lookahead scheduler, BPM/bars/loop/zoom controls ✅
- **v1.1** Waveform selector (Sine/Square/Triangle/Saw) ✅
- **v1.2** ADSR envelope ✅
- **v1.3** Grid resolution (1/4–1/32) + horizontal zoom ✅
- **v2.0** 3-track layout — independent canvases, mute/solo/volume per track ✅
- **v2.1** Note velocity — drag vertically to set, fill-level visualization ✅
- **v2.x** Per-track vertical zoom — custom drag handle on right edge of each piano roll ✅
- **v3.x** Per-track FX strip — EQ (bass/treble), Grit (distortion), Delay, Reverb; collapsible FX panel ✅

### Phases 4–6 — Synthesis Expansion & Character FX
- **v4.0** WAV export (OfflineAudioContext render) ✅
- **v4.0** Track management — dynamic add/remove (1–3 tracks), per-track waveform + ADSR, clean transport bar ✅
- **v4.1** Noise instruments — White, Pink, Brown (gated per note via ADSR) ✅
- **v4.2** Pad instrument — 5 detuned saws, stereo spread, lush chords ✅
- **v5.0** Sub Bass — per-track sine sub-oscillator, −1/−2 octave, lowpass @ 130 Hz ✅
- **v5.1** Vibrato — per-note LFO on oscillator detune ✅
- **v5.2** Tremolo — DC-biased LFO on amplitude ✅
- **v6.0** Chorus — continuous LFO-modulated delay in the FX chain ✅
- **v6.1** Telephone Filter — tight bandpass 300–3400 Hz (2× cascaded BiquadFilterNode); dry/wet Mix control ✅
- **v6.2** Ring Modulator — OscillatorNode driving a GainNode's gain; Frequency (0–2000 Hz) + Mix controls ✅
- **v6.3** Bitcrusher — WaveShaperNode stepped curve for bit-depth quantisation; Bits (4–16) + Mix controls ✅

### Phase 7 — Workflow & Session
- **v7.0** Instrument Presets — 5 built-ins (Clean Sine, Warm Pad, Punchy Sub, Lo-Fi Noise, Tape Bell); localStorage save/load; preset bar shown only when FX panel is open ✅
- **v7.1** Track clipboard — Dupe (clone track), Copy/Paste notes, toast feedback ✅
- **v7.2** Session Save & Load — 500 ms debounced autosave to `daw-autosave`; 3 named manual slots with timestamps; picker closes on outside-click or Escape ✅
- **UX Polish** Spelled-out labels, CSS row tooltips, track head hover, note cursor, piano key highlight, pinned ruler (scroll-synced per track), system font, BPM slider widened ✅
- **UX Polish** FX bar responsive redesign — two-section flex-wrap layout (Synthesis row + FX Chain row), no horizontal scrollbar, FX button gold colour, track-head click anywhere to toggle FX panel, preset bar visibility tied to FX panel, text and border colours brightened ~20% ✅

### Phase 8 (partial) — Extended Synthesis
- **v8.0** Track Transpose — ±12 semitone pitch offset in track header; click +/− or scroll wheel; applied at note-fire time for all pitched instruments; Vocoder cache-aware ✅
- **v8.1** Vocoder Instrument — "Voc" type in 3×3 wave grid; drag modulator file onto Vocoder FX block; piano roll notes set carrier pitch + timing; pre-renders unique pitches before playback; Bands (4–32) / Contrast / Carrier waveform controls; DSP ported from `../Vocoder/index.html` ✅

---

## Phase 8 (remaining) — Extended Synthesis
*Theme: Expand the tonal palette with a new instrument class, harmonic layering, and timbral shaping.*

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

## Phase 8c — Sound Designer
*Theme: A dedicated per-track synthesis editor panel that gives full control over the missing pillars of subtractive synthesis — VCF, LFO routing, and oscillator unison — plus an expandable named sound library. Accessed via a "DS" button in the track header; replaces the piano roll canvas while open so the transport stays live.*

### v8.4 — DSP Core ✅
All new synthesis nodes added to the audio graph at neutral defaults (filter fully open, LFO depth 0, unison voices 1). No audible change to existing sessions; WAV export updated to match.
- **New state fields:** `filter {type, cutoff, resonance}`, `filterEnv {amount, attack, decay, sustain}`, `lfo {shape, rate, depth, target}`, `unison {voices, detune, spread}`
- **Per-note VCF:** `BiquadFilterNode` inserted between oscillator output and envelope gain; filter envelope schedules `frequency` ramps mirroring the ADSR pattern
- **Persistent LFO:** `OscillatorNode` + `GainNode` per track, started in `buildTrackChain()`; tail chain rewired to `→ lfoAmpGain → lfoPan → tGain`. LFO connects to amp/pan persistently; connects to filter/pitch per-note inside `fireNoteWith()`
- **Unison:** basic oscillator branch in `fireNoteWith()` replaced with voice loop; voices=1 is identical to current mono path
- **`reconnectLFO(chain, track)`:** new function called from `applyFxParams()` whenever `lfo.*` changes
- **`fireNoteWith()` gets optional `chain` param;** export path updated to pass its off-chain; live path passes `trackFxChains[ti]`
- **Bug B2 fixed** here: `previewNote()` guard for noise waveforms
- **Complexity:** Medium–High

### v8.5 — Sound Designer UI
Per-track "DS" panel that replaces the piano roll area when activated. FX strip still opens independently below.
- **Toggle:** "DS" button in track header (purple tint); hides `.track-content` + `.zoom-col`, shows `.sd-panel`
- **Sections:** Oscillator (waveform grid + unison/detune), Amplitude Envelope (ADSR sliders + SVG curve viz), Filter (type/cutoff/resonance), Filter Envelope, LFO (shape/rate/depth/target)
- **SVG ADSR viz:** `drawADSRSVG(svgEl, track)` redraws on every slider `input` event; no canvas loop
- **Mini keyboard:** C3–B4 (MIDI 48–71); `mousedown` fires `designerPreviewNote(pitch, ti)` through the full FX chain
- **Designer ADSR sliders share state with FX strip sliders** — moving either updates both UIs
- **Complexity:** Medium

### v8.6 — Sound Library
Expanded named preset browser replacing the 5-slot system for deep sound design. Original 5-slot preset-bar on the FX strip is unchanged.
- **New localStorage key:** `daw-library-v1` (separate from `daw-presets`)
- **Preset schema adds:** `category`, `id`, `savedAt`, plus the four new state field groups
- **~28 built-in presets** covering 7 categories: Synth / Lead / Bass / Pad / Keys / FX / Noise — including `Filter Sweep`, `Wobble Bass`, `Sidechain Pump`, `Unison Lead`, `Resonant Sub`, `Pluck`, `Stereo Tremolo`
- **UI in designer's library section:** search input, category `<select>`, chip row, "+ Save" inline form, Export/Import JSON buttons
- **Complexity:** Low–Medium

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

### v9.2 — Drum Track Mode
A special track mode **Drm** where piano roll rows map to individual samples (kick, snare, hi-hat, etc.) instead of pitches. Each row has a drop zone for a one-shot audio file; placing a note on that row triggers that sample at its natural pitch. The existing scheduler and ADSR/FX chain work unchanged — the only new concept is "row = sample assignment" rather than "row = MIDI pitch."
- **UI:** When Drm is selected, the track head shows a sample-map panel (one row label + drop zone per active drum slot); unused rows are dimmed
- **State:** `track.drumMap = [{ label, buffer }, ...]` (one entry per MIDI row); rows without an assigned sample are silent
- **Reuse:** Same `AudioBufferSourceNode` pattern as v9.0; `decodeAndResample()` from `../Vocoder/index.html`
- **Note:** Pairs naturally with v9.0 — single-sample handles melodic use; drum mode handles percussion without awkward pitch-stretching
- **Complexity:** Medium–High

### v9.3 — Multi-Sample Instrument
Extends v9.0 from one sample to a *zone map*: multiple samples assigned to pitch ranges, with `playbackRate` interpolation within each zone. Enables realistic instruments — one piano recording per octave gives 8 zones; the notes between use rate scaling. Also powers a proper sample-based drum kit if combined with v9.2.
- **State:** `track.sampleZones = [{ rootPitch, buffer, loStart, loEnd }, ...]`; zone lookup at note-fire time selects the nearest root and adjusts `playbackRate`
- **UI:** Zone editor in the FX panel — list of zones, each with a drop zone, root pitch selector, and pitch range handles
- **Complexity:** High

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

## Bug Fixes & Polish Backlog
*Identified by code audit. Ordered by impact — bugs first, then state sync, then UX, then audio quality, then minor polish.*

### Bugs

- **B1** Volume slider missing `autoSave()` — volume changes lost on every page reload
- **B2** `previewNote()` crashes on noise tracks — sets `osc.type = 'noise-white'` which is invalid; needs the same early-return guard already in place for `'voc'`
- **B3** Vocoder transpose cache not invalidated — `setTranspose()` doesn't clear `vocState[ti].cache`, so changing transpose plays stale vocoder output
- **B4** Vocoder decode has no error handling — corrupt/unsupported file leaves Play button permanently disabled with no message
- **B5** FX slider HTML `value` attributes hardcoded — delay, reverb, and EQ sliders use literal defaults instead of `${track.*}` expressions; show wrong positions on session restore until FX panel is opened

### State Sync

- **S1** Mute/solo don't immediately cut audio — button toggles but gain only changes on next note fire; should set `trackGains[ti].gain.value` immediately
- **S2** Duplicating a vocoder track loses the loaded modulator — `duplicateTrack` pushes `makeVocEntry()` instead of copying `{ ...vocState[ti], cache: null, cacheKey: null }`

### UX

- **U1** Vocoder drop zone too small (~24px tall) — nearly impossible to drag onto; needs `min-height`; also needs a toast when a non-audio file is dropped
- **U2** "Preparing…" gives no progress info — vocoder pre-render can take 5–30s; play button should show e.g. `Rendering… pitch 2/5 (band 8/16)`
- **U3** Piano key preview silent on noise/vocoder tracks with no feedback — should show a toast or play a short noise burst so users know the track is working
- **U4** Copy/Paste/Dupe fail silently during playback — should show `showToast('Stop playback first')`; also Paste when clipboard is empty should say "Nothing to paste"
- **U5** Transpose scroll wheel undiscoverable — update the `±0` span's `title` to mention scroll
- **U6** FX strip clips off-screen with no indicator — add a right-edge gradient fade to signal hidden content

### Audio Quality

- **A1** Noise buffers only 2s — audible loop seam on long sustain notes; increase to 10s (`sr * 10`)
- **A2** `previewNote()` volume inconsistent — hardcoded `0.4` gain vs actual playback `PEAK_GAIN * waveformGain * track.volume ≈ 0.22`; preview should use the same formula
- **A3** Vocoder attack/release/blur are hardcoded — expose as sliders in the Vocoder FX block (`Atk` 1–200ms, `Rel` 10–500ms, `Blur` 0–4 bands); all three invalidate the cache

### Minor Polish

- **P1** Ring mod min frequency should be 1 Hz, not 0 — a 0 Hz carrier produces DC offset
- **P2** Piano key rows only label C notes — add note names (D E F G A B) in `drawGrid()` so users can identify rows without counting
- **P3** Vibrato depth 100 cents at max is extreme — change `track.vibrato.depth * 100` to `* 50` (half-semitone max)

---

## Optional Fork — External Library / SoundFont Integration
*These ideas are explicitly out of scope for the main `index.html` build because they require third-party dependencies or large binary assets, which breaks the no-dependency principle. They are documented here as a possible separate fork or companion app.*

### SoundFont Playback (fork candidate)
`.sf2` files are pre-built multi-sample instruments covering the full GM palette (128 instruments + drums). Browser libraries such as **MIDI.js** and **WebAudioFont** handle decoding and playback but introduce significant trade-offs:
- **Pro:** Instant access to realistic piano, strings, brass, and a full GM drum kit with no recording work
- **Con:** CDN dependency (breaks offline use); library output is hard to route into the existing per-track FX chain; SoundFont data files are 30–300 MB; library maintenance and licensing uncertainty
- **Alternative path:** Parse `.sf2` natively — eliminates the library but is very high complexity
- **Recommended approach if pursued:** New file `daw-sf.html` (a fork) that imports WebAudioFont from a CDN, uses the existing scheduler logic, but replaces `fireNoteWith` with a SF2 lookup. Keep `index.html` clean.

---

## Future Ideas
- MIDI file import/export
- Multiple patterns + linear arrangement view
- Per-track EQ spectrum visualiser
- Stereo panning per track
- Master bus controls (output level, soft limiter)
