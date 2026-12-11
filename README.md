# AETHERIUM WT-8

[![WebSynth Live](https://img.shields.io/badge/WebSynth-Live-00f0ff?style=for-the-badge&logo=googlechrome&logoColor=05070a)](https://aetherium-wt-8.pages.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-f7df1e?style=for-the-badge&logo=javascript&logoColor=05070a)](#)
[![AudioWorklet](https://img.shields.io/badge/AudioWorklet-Native%20DSP-b84dff?style=for-the-badge)](#)
[![Polyphony](https://img.shields.io/badge/Polyphony-8%20Voices-ff3b30?style=for-the-badge)](#)
[![FX Rack](https://img.shields.io/badge/FX%20Rack-10%20Modules-ffaa00?style=for-the-badge)](#)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-10b981?style=for-the-badge)](#)

**Polyphonic Wavetable Synthesizer** created by **slitex3K**. A high-performance native wavetable synthesizer running on a dedicated `AudioWorkletProcessor` thread in pure ES6+ JavaScript and **Web Audio API**, contained within a single `index.html` file with no external libraries or dependencies.

> **Try the official WebSynth right now:** <https://aetherium-wt-8.pages.dev>

## Key Features

- **Dedicated `AudioWorklet` Polyphonic Engine:** Up to **8 voices** with **POLY**, **MONO**, and **LEGATO** voicing modes, *Glide*, **4-point Cubic Hermite** wavetable interpolation, DC-offset filtering, and real-time stereo `.WAV` recording (`REC`).
- **Oscillators A & B (64 frames × 1024 samples):**
  - Procedural wavetables: *Basic Shapes*, *Digital Growl*, *Acid / PWM*, *FM Harmonics*, *Vocal Formant*, and *Metallic Chaos*.
  - **Custom `.WAV` Drag & Drop** (supports multi-frame 1024/2048-sample tables) and **RESAMPLE** to capture master output cycles directly into a new wavetable.
  - **Warp** modes: *Off*, *Hard Sync*, *Bend +*, *Bend -*, *PWM Squeeze*, *Asym Fold*, *FM (from Osc B)*, and *RM (from Osc B)*.
  - Controls for *WT Pos*, *Warp*, *Unison* (up to 7 voices), *Detune*, *Blend* (center/side balance), *RND* (random vs. aligned phase), *Oct*, *Semi*, *Pan*, *Level*, and filter routing (`FLT`).
- **Sub & Noise Generator:**
  - **Sub Osc** (*Sine*, *Triangle*, *Square*, *-1 / -2 OCT*, *Level*, `FLT` routing).
  - **Noise** (*White*, *Pink*, *Crackle*, *Color/Cutoff* and *Level* controls, `FLT` routing).
- **Multimode Filter Engine:** *Lowpass 12/24dB*, *Highpass 12/24dB*, *Bandpass 12/24dB*, *Notch*, *Resonant Comb*, and *Vowel Formant (A-E-I-O-U)* modes with *Cutoff*, *Resonance*, *Pre Drive*, *Fat Boost*, *Keytrack*, and *Dry/Wet*.
- **Macros, Envelopes & LFOs (MSEG & 1-Shot):**
  - **4 Universal Macros (`M1–M4`)** in the top header bar.
  - **3 Envelopes (ENV 1–3)** with interactive visualization and *Attack*, *Decay*, *Sustain*, and *Release* controls.
  - **2 LFOs (LFO 1–2)** with *Sine*, *Triangle*, *Saw*, *Square*, *S&H*, and interactive **MSEG** custom curve editing (click to add, drag to shape, double-click to remove), **1-SHOT** single-cycle mode, *HZ* or *SYNC* (BPM) mode, and *Phase*.
  - **8-slot Modulation Matrix** supporting envelopes, LFOs, macros (`M1–M4`), *Pitch Bend*, *Mod Wheel*, and *Velocity* across bipolar destinations.
- **Polyphonic Arpeggiator & Chord Memory:**
  - Arpeggiator with *Up*, *Down*, *Up / Down*, *Poly Chord Pulse*, and *Random Poly* modes, rhythmic rates (*1/4* up to *1/32*), *Octaves*, *Gate Len*, *Swing*, *Accent*, and *Hold / Latch*.
  - *Chord Memory* with presets (*Minor 7th*, *Major 9th*, *Dark Trap 5th+Oct*, *Ethereal Sus2/9*, *Diminished Tension*, *Octave Power*), **Learn Chord** function, *Strum Delay*, and *Vel Humanize*.
- **Reorderable Master FX Rack (10 Drag & Drop Modules):**
  - Drag and drop any FX module card to reorder the serial signal chain in real time:
    1. *Hyper / Dim*
    2. *Phaser*
    3. *Tape Flanger*
    4. *Bitcrusher* (*Bits*, *SR*, *Jitter*, *Mix*)
    5. *Distortion* (*Tube Warm*, *Hard Clip*, *Diode Fuzz*, *Wavefold*)
    6. *3-Band EQ* (*Low*, *Mid*, *Air*)
    7. *Widener* (*Width*, *Haas*)
    8. *Oct Shimmer*
    9. *PP Delay*
    10. *Reverb*
- **Presets & JSON Patches:** Built-in factory patches, **INIT** function, and **Export / Import (`EXP` / `IMP`)** in `.json` format.
- **Performance, Safety & Customization:**
  - **Oversampling (`1x` / `2x` / `4x`)** with anti-aliasing filtering and **ECO** mode to optimize CPU usage.
  - **Master Safety Limiter** with real-time *Gain Reduction* meter and **PANIC** button.
  - **8 Visual Themes** (*Cyber Cyan*, *Crimson Static*, *Acid Volt*, *Solar Amber*, *Ultraviolet*, *Arctic Ice*, *Toxic Mint*, *Gold Luxe*) and reactive *Scope / FFT* visualizer.

## Controls & Playability

- **Web MIDI & MIDI Learn:** Automatic MIDI input detection with *Note On/Off*, *Pitch Bend*, *Mod Wheel (CC 1)*, and **right-click MIDI Learn** on any knob.
- **QWERTY Keyboard:**
  - Notes: `[A W S E D F T G Y H U J K O L P]`
  - Octave shift: `[Z]` (down) / `[X]` (up)
- **Mouse / Touch:** On-screen 3-octave keyboard, direct scrubbing and `.wav` drop on wavetable canvases, interactive LFO MSEG node editing, and knob control (vertical drag, `Shift` for fine adjustment, double-click to reset to default).

## Local Startup

No build process or package installation is required:

1. Clone or download the repository.
2. Open `index.html` in a modern browser that supports the **Web Audio API** and **AudioWorklet** (or visit the live version directly at <https://aetherium-wt-8.pages.dev>).

## Credits

- **Author:** `slitex3K`