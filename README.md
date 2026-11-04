# Browser DAW

This repository contains a browser-based digital audio workstation (DAW). The DAW is a piano roll sequencer and synthesizer. The DAW runs in a web browser. The DAW does not need a server, a build step, or external libraries.

## How To Start The DAW

Do one of these steps:

- Open the file `index.html` in a web browser.
- On Windows, run this command in the project folder:

```
start index.html
```

- On macOS, run this command in the project folder:

```
open index.html
```

## What The DAW Does

The DAW gives you up to three tracks. Each track has its own waveform, envelope, sub-oscillator, modulation, and effects chain.

You add notes to a track with the piano roll. The piano roll is a grid. Each column in the grid is a time step. Each row in the grid is a pitch.

You set the tempo and the pattern length. You press Play to hear the pattern.

## Transport Bar

The transport bar is at the top of the screen. The transport bar has these controls.

| Control | Function |
|---|---|
| Play / Stop | Starts and stops playback. |
| BPM slider | Sets the tempo. The range is 40 to 220 beats per minute. |
| Bars selector | Sets the pattern length. The range is 1 to 8 bars. |
| Loop button | Turns loop mode on or off. |
| Resolution | Sets the grid step size. The range is a quarter note to a 32nd note. |
| Zoom | Sets the horizontal zoom level of the piano roll. |
| Clear | Removes all notes from the active track. |
| + Track | Adds a new track. The maximum is 3 tracks. |
| Export WAV | Renders the full mix and saves it as a WAV file. |
| Save / Load | Opens the manual save slots. See the section "Session Data" in this document. |

## Track Panel

Each track has a track panel on the left side of the track row. Click the track panel to open or close the effects panel for that track.

| Control | Function |
|---|---|
| Track name | Shows the track name. You cannot edit this field. |
| × | Removes the track. |
| Waveform grid | Selects the instrument type for the track. See the section "Instrument Types" in this document. |
| FX button | Opens or closes the effects and preset panel. |
| M | Mutes the track. |
| S | Solos the track. |
| Dupe | Copies the track. The copy includes all settings and notes. |
| Copy | Copies the notes in the track to the clipboard. |
| Paste | Pastes notes from the clipboard into the track. |
| Vol slider | Sets the output volume of the track. |

## Piano Roll Controls

Do these actions on the piano roll grid:

- Click an empty cell to add a note.
- Click a note to remove the note.
- Click a note and drag right to make the note longer.
- Click a note and drag down to lower the note velocity. The fill level of the note shows the velocity.

A higher row shows a higher pitch. The piano keyboard on the left side of the grid shows the pitch of each row. The ruler at the top of the grid shows the beat and bar positions.

## Instrument Types

Each track uses one of these instrument types.

| Button | Instrument Type | Sound |
|---|---|---|
| Sin | Sine oscillator | A pure, smooth tone. |
| Sqr | Square oscillator | A hollow, buzzy tone. |
| Tri | Triangle oscillator | A soft tone, similar to a flute. |
| Saw | Sawtooth oscillator | A bright, sharp tone. |
| Pad | Five detuned sawtooth oscillators with stereo spread | A wide, full chord sound. |
| Wht | White noise with an envelope | A full-spectrum hiss. |
| Pnk | Pink noise with an envelope | A warmer hiss. |
| Brn | Brown noise with an envelope | A deep, low hiss. |

## Effects Panel

Click the FX button to open the effects panel. The effects panel has two rows.

### Row 1: Synthesis Controls

These controls change the sound source.

| Control Group | Parameters |
|---|---|
| Synth | Attack, Decay, Sustain, Release. Also Sub Bass amount and octave, −1 or −2. |
| Vibrato | Rate in Hz, and Depth. Vibrato modulates pitch. |
| Tremolo | Rate in Hz, and Depth. Tremolo modulates amplitude. |

### Row 2: Effects Chain

The DAW applies these effects in order, from left to right.

| Effect | Parameters | Sound |
|---|---|---|
| EQ | Bass and Treble, each ±12 dB. | Changes the tone of the sound. |
| Grit | Amount. | Adds distortion. |
| Telephone | Mix. | Makes the sound similar to a telephone or a radio. |
| Ring Mod | Frequency, 0 to 2000 Hz, and Mix. | Adds a metallic, robotic sound. |
| Bitcrusher | Bits, 4 to 16, and Mix. | Adds a low-fidelity, digital sound. |
| Delay | Mix, Time in milliseconds, and Feedback. | Adds an echo. |
| Chorus | Mix, Rate in Hz, and Depth. | Adds width and shimmer to the sound. |
| Reverb | Mix, Room size, and Decay. | Adds space and a tail to the sound. |

On a small screen, the effects panel moves controls to new rows. The effects panel does not use a horizontal scroll bar.

## Preset System

When the effects panel is open, a preset bar appears below the FX button. The preset bar has five preset buttons. Each preset button loads an instrument type and an effects configuration into the track.

| Preset Name | Instrument Type | Description |
|---|---|---|
| Clean Sine | Sine | No effects. |
| Warm Pad | Pad | A slow attack. Chorus and reverb are active. |
| Punchy Sub | Sawtooth | A strong sub bass. A small amount of grit. |
| Lo-Fi Noise | Brown noise | Bitcrusher and telephone are active. The volume is low. |
| Tape Bell | Sine | A long decay. Vibrato and reverb are active. |

Do one of these actions on a preset button:

- Click the button to load the preset.
- Press and hold the button for 600 milliseconds to save the current track settings to that preset.

The browser stores presets in local storage. Presets remain after you close the browser.

## Session Data

The DAW saves your work in two ways.

### Automatic Save

The DAW saves the current session to local storage after each change. The DAW waits 500 milliseconds after a change before it saves. This delay prevents too many save operations. The DAW loads the last saved session automatically when you open the page. You do not need to do a manual action.

### Manual Save Slots

The DAW has three manual save slots. Do one of these actions:

- Click Save to open the slot list. Click a slot to save the current session to that slot.
- Click Load to open the slot list. Click a slot to load the session from that slot. The slot list shows the save date and time for each slot. An empty slot is disabled.

Press Escape, or click outside the slot list, to close the slot list.

The DAW stores session data as JSON data in local storage. The storage keys are `daw-session-0`, `daw-session-1`, and `daw-session-2`.

## Audio Processing

### Scheduler

The DAW uses a lookahead scheduler. A timer runs every 25 milliseconds. On each timer tick, the DAW schedules notes with a start time within the next 120 milliseconds. The DAW tracks scheduled notes in a list. This list prevents the DAW from scheduling the same note two times.

### Audio Signal Path For Each Note

```
Oscillator node or noise buffer source
  -> Gain node (envelope)
  -> Optional sub-oscillator path (oscillator -> gain -> lowpass filter)
  -> Track effects input
```

### Audio Signal Path For Each Track

```
Track effects input
  -> Bass EQ -> Treble EQ
  -> Grit (distortion)
  -> Telephone (optional)
  -> Ring Mod (optional)
  -> Bitcrusher (optional)
  -> Delay (optional)
  -> Chorus (optional)
  -> Reverb (optional)
  -> Track gain
  -> Master gain -> Compressor -> Output
```

### Modulation

- Vibrato: an oscillator node modulates the detune parameter of the main oscillator.
- Tremolo: an oscillator node and a constant source node modulate a gain node.
- Sub Bass: a second sine oscillator plays one or two octaves below the main note. A lowpass filter at 130 Hz processes this signal.

## Note Data Format

The DAW stores each note as an object with this format.

```js
{ pitch: 60, start: 0.25, duration: 0.5, velocity: 0.8 }
```

- `pitch`: a MIDI note number. The range is 36 to 83.
- `start`: the start time of the note, in beats. One beat is one quarter note.
- `duration`: the length of the note, in beats.
- `velocity`: a number from 0.0 to 1.0. The note rectangle shows this value as a fill level.

The grid step size is 0.25 beats. This value is a 16th note.

## File Structure

The DAW code is in one file, `index.html`. This file has three main parts.

```
index.html
├── <style>   CSS rules for layout, the transport bar, the canvas, and the effects panel
├── <body>    The transport bar and the track rows
└── <script>  Constants, state, helper functions, canvas drawing, audio, and UI code
```

## Project Status

See `plan.md` for the full development roadmap.

| Feature | Status |
|---|---|
| Session save and load | Complete |
| Track transpose | Complete |
| Vocoder instrument | Complete |
| Second oscillator layer | Planned |
| Formant shift | Planned |
| Audio sample instrument | Planned |
| Microphone recording | Planned |
| Shareable pattern links | Planned |
| Ambient track mode | Planned |

## License

This project has no license file. All rights are reserved by the project owner.
