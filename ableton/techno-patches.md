# Techno Patch Recipes & Rack Templates

Reference for building techno-specific sounds in Ableton Live via Claude.
Use these as prompts or starting points — Claude can build any of these on demand.

---

## Kick Drums

### Classic Techno Kick (Operator)
```
Instrument: Operator
- Osc A: Sine, Coarse -24 semitones, Env: Attack 0ms, Decay 350ms, Sustain 0, Release 50ms
- Osc B: Sine (click transient), Coarse 0, Env: Attack 0ms, Decay 30ms, Sustain 0
- Pitch Env: +24st → 0st over 50ms (pitch drop)
- Filter: Off
- Volume Env: Attack 0ms, Decay 500ms, Sustain 0, Release 80ms

Audio Effect Chain:
- Saturator: Soft Sine, Drive +8dB
- Compressor: Ratio 8:1, Attack 1ms, Release Auto, Makeup +4dB
- EQ Eight: Shelf boost +4dB at 60Hz, cut at 300Hz
- Limiter: Ceiling -0.3dB
```

### Industrial Kick (Drum Rack + Simpler)
```
Sample: any short noise burst or sine sweep
Simpler:
- Transpose down to taste
- Attack 0, Decay 400ms
- Filter: LP 24, Cutoff 200Hz

Chain: same as above + Redux (bit depth 12) before Saturator
```

---

## Bass

### 303 Acid Bass (Analog)
```
Instrument: Analog
- Osc 1: Sawtooth, Oct -1
- Osc 2: Off
- Filter 1: LP 24dB, Cutoff 600Hz, Res 70%, Env Amount +60%
- Filter Env: Attack 2ms, Decay 200ms, Sustain 20%, Release 100ms
- Amp Env: Attack 2ms, Decay 300ms, Sustain 80%, Release 50ms
- Voices: 1 (mono), Glide 60ms

Audio Effects:
- Overdrive (Simple Delay): Drive 40%
- Redux: Bit 14
- EQ: Cut below 40Hz, shelf +3dB at 80Hz
- Compressor: Glue, Ratio 4:1

MIDI Effect:
- Arpeggiator: Up, 16ths, or manual sequences
```

### Sub Bass (Operator)
```
Instrument: Operator
- Osc A: Sine only, Oct -2
- Filter: Off
- Pitch LFO: subtle +/- 2st, Rate 0.05Hz (slow drift)
- Amp Env: Attack 5ms, Sustain 100%, Release 100ms

Audio Effects:
- Corpus (to add subtle harmonics)
- Compressor: Ratio 6:1, Attack 5ms, Release 80ms
- EQ: Shelf +3dB at 55Hz, cut above 200Hz
```

---

## Synths & Leads

### Dark Stab (Wavetable)
```
Instrument: Wavetable
- Osc 1: Basic Shapes, Saw, position 20%
- Osc 2: Basic Shapes, Square, detune +7 cents, Volume -6dB
- Filter: LP Ladder, Cutoff 1.2kHz, Res 30%
- Filter Env: Attack 5ms, Decay 150ms, Amount -40% (closing)
- Amp Env: Attack 5ms, Decay 200ms, Sustain 0%, Release 80ms (punchy stab)
- LFO 1: Sine → Filter Cutoff, Rate 1/4, Amount 10%

Audio Effects:
- Saturator: Waveshaper, Drive 20%
- Reverb: Small room, Decay 0.8s, Wet 15%
```

### Hypnotic Lead (Operator)
```
Instrument: Operator
- Osc A: Sine
- Osc B: Sine, 4x ratio (FM into A), Amount 30%
- Filter: LP, Cutoff 3kHz, Env +40%
- LFO 1: → FM Amount, Rate 1/8, ramp up
- Voices: 2, Unison detune 12 cents

Audio Effects:
- Chorus: 0.5ms, Feedback 30%
- Echo: 3/16 time, 35% feedback, Reverb in echo 20%
- EQ: Notch at 800Hz, presence boost +2dB at 4kHz
```

### Reese Bass (Operator, detuned saws)
```
Instrument: Operator
- Osc A: Sawtooth, Detune +8 cents
- Osc B: Sawtooth, Detune -8 cents, Oct -1
- Filter: LP 24, Cutoff 250Hz, Res 15%
- Amp Env: Slow attack 20ms, full sustain
- Mono, Glide 80ms

Audio Effects:
- Saturator: Soft Clip, Drive 12dB
- EQ: Boost 80Hz +4dB, cut 500Hz -3dB
```

---

## Pads & Atmosphere

### Dark Techno Pad (Wavetable)
```
Instrument: Wavetable
- Osc 1: Voices × 4, Spread 40%, Complex Pro wavetable
- Osc 2: Noise, LP filter, Volume -18dB (add breath)
- Filter: LP Ladder, Cutoff 800Hz, Res 20%
- LFO 1: → Cutoff, Rate 0.08Hz, Amount 30% (slow breathe)
- LFO 2: → Osc position, Rate 0.03Hz, Amount 15%
- Amp Env: Attack 2s, Decay 0, Sustain 100%, Release 3s

Audio Effects:
- Chorus: Rate 0.3Hz, Width 80%
- Reverb: Large hall, Decay 8s, Pre-delay 30ms, Wet 60%
- EQ: High cut at 6kHz, sub cut at 80Hz
```

### Industrial Texture (Analog + Corpus)
```
Instrument: Analog
- Osc 1: Noise
- Filter: HP 12dB, Cutoff 300Hz
- LFO: Square → Filter Cutoff for rhythmic chop

Audio Effects:
- Corpus: Resonator, Decay 1.5s, tune to key
- Reverb: Large, 6s decay
- Auto Filter: LFO sync'd to 1/4 note
```

---

## Percussion & FX

### Hi-Hats (Drum Rack)
```
Closed HH:
- Simpler with short metallic noise
- Amp Env: Attack 0, Decay 40ms
- HP filter at 5kHz

Open HH:
- Same sample, Decay 250ms
- Add subtle reverb 0.3s

Ride/Cymbal:
- Longer decay 600ms
- Transient Shaper to enhance attack
```

### Clap / Snare
```
- Analog: White noise burst, HP 800Hz, short env
- Layer with short reverb (spring, 0.4s)
- Saturate lightly
- Comp: Fast attack, fast release (tighten)
```

---

## Audio Effect Racks (Rack Templates)

### Techno Drum Bus Rack
```
Macro 1: Compression Amount (Glue Compressor Ratio 2:1 → 10:1)
Macro 2: Saturation Drive (Saturator 0 → 30dB)
Macro 3: Transient Attack (Transient Shaper, sharpen attack)
Macro 4: Air (EQ high shelf, 10kHz, 0 → +6dB)
Macro 5: Sub Tighten (Multiband Dynamics, low band compression)
Macro 6: Room (Reverb Send, 0 → 30%)
Macro 7: Stereo Width (Utility Width, 80% → 130%)
Macro 8: Output Level
```

### Master Bus Rack
```
Macro 1: Glue Compression (Ratio)
Macro 2: Warmth (Saturator soft sine, Drive)
Macro 3: Low End Tighten (Multiband low)
Macro 4: Loudness (Limiter Ceiling -6dB → -0.1dB)
```

### Reverb Send Rack (Return Track)
```
Chain 1: Small room (0.6s) — for percussion
Chain 2: Large hall (4s) — for pads, atmosphere
Chain 3: Plate (1.2s) — for leads, stabs
Macro 1: Room Size (controls all decay times)
Macro 2: Pre-delay
Macro 3: Diffusion
Macro 4: Wet (each chain's volume)
```

---

## Hardware Integration

### Common Hardware Setups

**Drum Machine (e.g. Roland TR-8S, Digitakt):**
```
- Create MIDI track "HW Drums"
- MIDI To: your interface, Channel 10
- Tell Claude: "Send a 4/4 kick pattern at 138 BPM to track 'HW Drums'"
```

**Analog Synth (e.g. Moog, Juno, SH-101):**
```
- Create MIDI track named after the synth
- MIDI To: interface channel matching synth
- Create Audio track for return signal
- Tell Claude: "Play a Reese bass sequence on the Juno track, notes Bb1 and Eb2 alternating in triplets"
```

**Modular (via CV/Gate or MIDI-CV):**
```
- Route MIDI out to your MIDI-CV interface (Expert Sleepers, Befaco MIDI Thing, etc.)
- Claude can write pitch sequences and gate patterns
- Gate velocity = note velocity in MIDI
```

**Program Changes:**
```
Tell Claude: "Send program change 34 on channel 1 to the JX-3P before clip 3 plays"
```

---

## Prompt Templates for Claude

Copy-paste these to quickly build things:

```
Build a [kick/bass/pad/lead/stab] on track [N] using [Operator/Analog/Wavetable/Simpler].
Style: [dark/industrial/hypnotic/acid/minimal] techno.
Key: [key]. BPM: [bpm].
Add appropriate effects for the genre.
```

```
Create a full techno drum rack on track 1:
- Kick, snare, closed HH, open HH, clap, ride
- All channels through a drum bus with compression and saturation
- 4-bar pattern at [bpm] BPM
```

```
Build a modular-style audio effect rack on track [N] with macros for:
filter cutoff, resonance, reverb size, delay time, drive, and stereo width.
```

```
Route MIDI from track "[name]" to my [hardware device] on channel [N].
Send a [bars]-bar sequence: [describe pattern or notes].
```
