# sound-processing-study

Sound synthesis and audio processing experiments with plugdata (Pure Data).

## How to open

Open a `.pd` file in plugdata or Pure Data. Turn DSP on and keep the volume low.

## Patches

| File | Content |
| --- | --- |
| `first_tone.pd` | sine tone, mute / volume / pitch control, hot and cold inlets, `random`, `select`, `mtof`, `metro`, random melody, pentatonic melody |
| `tartini_park.pd` | Lab 2 — Tartini difference tone: fixed 660 Hz + 440→660 Hz glide (`line~`), `+~` mix at a fixed level (`*~ 0.1`, no clipping), `spectrograph~ -log 1` on the digital mix |
| `pitch_park.pd` | Lab 2 — level vs pitch: 168 Hz left / 318 Hz right, levels A/B through one `line~` (50 ms ramp, click-free), mute, 336 Hz octave reference |
| `SoundProc Lab Session 2 – Lab Note.pdf` | Lab 2 note: Tartini prediction and sketches, listening vs spectrum, three pitch judgements, design choice |
