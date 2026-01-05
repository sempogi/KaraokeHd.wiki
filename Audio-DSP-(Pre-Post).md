# Audio DSP (Pre/Post)

## Goal
Enhance the perceived audio quality via **pre-processing** and **post-processing** stages while keeping healing frequency integrity.

## Pre-Processing Ideas
- Input **normalization** and **DC offset removal**.
- **Transient smoothing** for percussive tracks.
- **Anti-alias filters** before mixing overlays.

## Post-Processing Ideas
- **EQ**: Gentle corrective EQ per channel or master.
- **Reverb**: Light ambience for space without masking lyrics.
- **Compression/Limiter**: Control peaks, add cohesion.
- **Stereo Tools**: Subtle width; keep mono compatibility.

## Implementation Notes (Web Audio API)
- Node graph: `Oscillator/BufferSource → Gain → (Optional) BiquadFilter → DynamicsCompressor → Destination`.
- Keep DSP **optional**; default off to match current stable behavior.
- Provide **presets** (Clean | Warm | Space | Balanced).
