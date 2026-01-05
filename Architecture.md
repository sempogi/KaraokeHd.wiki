# Architecture

## Overview
KaraokeHD is built with **HTML5** + **inline JavaScript** leveraging the **Web Audio API** and **Canvas**.

### Core Modules
- **MIDI Parser**: Reads MIDI/KAR events directly (no `midi.js`), extracts timing, tracks, lyrics.
- **Renderer (Canvas)**: Smooth karaoke lyrics, active-word highlighting, scrolling.
- **Mixer (16 Channels)**: Channel routing, gain, pan; optional overlays per channel.
- **Video Layer (Optional)**: User-provided video as background.
- **Recorder**: Captures mixed output (acts like MIDI-to-audio converter).
- **Solfeggio Overlay**: Standalone track mix per channel for healing frequencies.

### Data Flow
MIDI/KAR → Parser → Event Scheduler → Synth/Mixer → (Optional) DSP → Recorder → Output

### Design Choices
- **Serverless**: Runs fully in the browser, no backend.
- **No SoundFonts Included**: User provides instruments/media.
- **Pure & Raw Code**: No commercial plugins.
