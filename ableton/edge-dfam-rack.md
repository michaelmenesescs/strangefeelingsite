# Edge/DFAM-Style Rack — Hypnotic Techno

Mirrors the Behringer Edge's signal architecture (dual VCO, FM, noise, 24dB ladder filter,
3 decay-only envelopes) as a software twin in Ableton Analog — plus MIDI routing back to
the physical Edge for hardware sequencing. Built for hypnotic, locked-groove techno.

---

## Signal Flow (mirrors Edge exactly)

```
OSC1 (Triangle) ─┐
                  ├─► FM ─► VCF (LP 24dB Ladder) ─► VCA ─► OUTPUT
OSC2 (Triangle) ─┘
NOISE ────────────────────────────────────────────────────► blend pre-filter

PITCH ENV ─────► OSC1 + OSC2 frequency
VCF ENV ───────► Filter Cutoff
VCA ENV ───────► Amplitude
```

---

## Track Layout

| Track | Name | Type | Purpose |
|---|---|---|---|
| 1 | EDGE TWIN | MIDI | Analog softsynth, mirrors hardware architecture |
| 2 | EDGE HW | MIDI → USB | Routes clips to physical Behringer Edge |
| 3 | EDGE RETURN | Audio ← interface | Records/processes Edge audio output |

---

## Track 1: EDGE TWIN (Analog Instrument)

### Analog — Oscillator Section

**OSC 1**
- Waveform: Triangle
- Octave: -1
- Semi: 0
- Detune: 0 cents
- Volume: 100%
- Sub Osc: Off

**OSC 2 (FM source → OSC 1)**
- Waveform: Triangle
- Octave: -1
- Semi: 0
- Detune: +7 cents (subtle spread)
- FM to OSC1: start at 15% (Macro 1 controls this)
- Volume: 80% (slightly under OSC1)

**Noise**
- Type: White
- Volume: 8% (texture only — Macro 5 controls this)

**Note:** In Analog, use OSC2's FM output routed to OSC1's frequency modulation input.
Set FM type to Linear (matches Edge's linear FM architecture).

---

### Analog — Filter Section

**Filter 1 (LP — mirroring Edge's 24dB ladder)**
- Type: LP 24 (4-pole)
- Cutoff: 480 Hz (Macro 2 controls 80–4000 Hz range)
- Resonance: 55% (Macro 3 controls 0–90%)
- Drive: 15% (adds mild analog saturation before filter, like Edge's input gain)
- Envelope Amount: +65% (VCF ENV drives cutoff open on each hit)
- Velocity → Cutoff: +25% (harder hits open filter more)

**Filter 2: Off**

---

### Analog — Envelope Section

> Edge has three DECAY-ONLY envelopes. No attack. No sustain. Match this exactly.

**OSC Envelope (Pitch ENV)**
- Attack: 0 ms
- Decay: 180 ms (Macro 6 controls 20–800 ms)
- Sustain: 0%
- Release: 20 ms
- Amount to OSC1 Pitch: +24 st (pitch sweeps down from +2 octaves)
- Amount to OSC2 Pitch: +12 st (less pitch drop on OSC2 = FM character shifts)

**Filter Envelope (VCF ENV)**
- Attack: 0 ms
- Decay: 350 ms (Macro 7 controls 50 ms–3 s — critical for hypnotic sweep length)
- Sustain: 0%
- Release: 30 ms
- Amount: drives Filter 1 cutoff (set above in filter section)

**Amp Envelope (VCA ENV)**
- Attack: 0 ms
- Decay: 500 ms (Macro 8 controls 80 ms–4 s)
- Sustain: 0%
- Release: 60 ms
- VCA Mode: matches Edge "SLOW" mode — linear decay curve

---

### Analog — Global

- Voices: 1 (mono, like Edge)
- Glide: 0 ms (optional: Macro can add 0–120 ms for glide between steps)
- Volume: -6 dB (leave headroom for effects chain)

---

## MIDI Effects Chain (before Analog)

### 1. Scale
- Root: A
- Scale: Aeolian / Phrygian (choose per session)
- Fold: On
- Ensures all incoming notes stay in key, even with randomization

### 2. Random
- Chance: 20%
- Choices: 3 semitones
- Sign: Both (up and down)
- Adds controlled pitch drift — the "hypnotic" drift of an analog sequencer drifting slightly

### 3. Velocity
- Mode: Random
- Range: 55–115
- Creates per-step velocity variation that drives VCF and VCA ENV differently each cycle

---

## Audio Effects Chain (after Analog)

### 1. Saturator
- Shape: Soft Sine
- Drive: +8 dB
- Effect Wet: 85%
- Mimics Edge's analog output stage warmth

### 2. EQ Eight
- High-pass: 42 Hz (clean sub)
- Peak +3 dB at 90 Hz (sub body)
- Notch -2 dB at 400 Hz (remove boxy mid)
- Shelf +1.5 dB at 8 kHz (air, open up top end)

### 3. Redux (subtle — tape-style grit)
- Bit Depth: 15
- Sample Rate: Dry (don't downsample, just bitcrunch lightly)
- Wet: 35%

### 4. Reverb (small, tight — techno, not ambient)
- Size: 12%
- Decay: 0.4 s
- Pre-delay: 8 ms
- Wet: 12%
- High-pass input filter: 300 Hz (keep reverb out of bass)

### 5. Echo (sync'd to tempo)
- Time L: 3/16 (offset — not straight repeat, creates hypnotic offset)
- Time R: 1/4
- Feedback: 22%
- Filter: LP 3kHz + HP 500Hz (keeps echoes mid-band)
- Reverb inside echo: 20%
- Wet: 18%

---

## Instrument Rack — 8 Macro Controls

Map these after building the Analog + effects chain into an Instrument Rack:

| Macro | Name | Parameter | Range |
|---|---|---|---|
| 1 | FM DEPTH | Analog OSC2→OSC1 FM Amount | 0 – 60% |
| 2 | CUTOFF | Filter 1 Cutoff | 80 Hz – 4 kHz |
| 3 | RESONANCE | Filter 1 Resonance | 0 – 88% |
| 4 | OSC DECAY | Pitch Env Decay | 20 ms – 800 ms |
| 5 | NOISE | Analog Noise Volume | 0 – 35% |
| 6 | VCF DECAY | Filter Env Decay | 50 ms – 3 s |
| 7 | VCA DECAY | Amp Env Decay | 80 ms – 4 s |
| 8 | DRIVE | Saturator Drive | 0 – 20 dB |

> **Performance tip:** During a hypnotic techno set, slowly sweep Macro 2 (CUTOFF)
> and Macro 6 (VCF DECAY) simultaneously over 8–32 bars. The filter opens and the
> decay extends — the sound breathes and builds without changing the pattern.

---

## Track 2: EDGE HW (Hardware Routing)

### Setup
1. Create MIDI track named `EDGE HW`
2. MIDI To: `Behringer Edge` (appears as USB MIDI device) or DIN port if using interface
3. Channel: 1 (Edge defaults to ch 1, changeable in its MIDI settings)
4. Monitor: Off (Edge sequences itself internally)

### Playing the hardware from Ableton
- Drop clips into EDGE HW track with MIDI notes
- Edge receives notes via MIDI, converts to CV pitch + trigger internally
- Each MIDI note triggers one step on the Edge's VCA and envelopes
- Velocity in Ableton clip = Edge velocity input (drives VCA + VCF opening)

### Clock Sync
- Ableton MIDI clock → Edge MIDI In (DIN) for tempo lock
  - Preferences → Link/MIDI → MIDI Ports → Edge Out → Sync: ON
- Edge's internal sequencer then follows Ableton's transport

---

## Track 3: EDGE RETURN (Audio)

1. Create Audio track `EDGE RETURN`
2. Audio From: your audio interface input (where Edge 3.5mm output is connected)
3. Monitor: In (always)
4. Add same EQ + Saturator chain as EDGE TWIN for consistent processing

---

## 8-Step Pattern Library

See `ableton/edge-patterns.md` for full pattern bank.

Quick reference — patterns are written as `[pitch] / [velocity]` per step (8 steps):

### Pattern: "Locked Drone" (anchor pattern, classic DFAM hypnotic)
```
Pitch:    A1 / A1 / A1 / A1 / A1 / A1 / A1 / A1
Velocity: 90 / 65 / 90 / 45 / 90 / 65 / 80 / 30
```
Same pitch, varying velocity → VCF + VCA breathe rhythmically. Hypnotic.

### Pattern: "Step Down" (industrial descent)
```
Pitch:    A1 / A1 / G1 / A1 / F1 / A1 / G1 / E1
Velocity: 95 / 50 / 85 / 40 / 95 / 55 / 75 / 90
```
Two pitch-row notes active per cycle — adds melodic movement without leaving the groove.

### Pattern: "Acid Touch" (303 nod)
```
Pitch:    A2 / A2 / Bb2 / A2 / G2 / A2 / Bb2 / C3
Velocity: 100/  70 / 85  / 40 / 95 /  55 / 90  / 80
```
Chromatic half-step neighbors + occasional third up. With high resonance + short decay =
classic acid sequence.

### Pattern: "Ghost Steps" (poly-rhythmic feel)
```
Pitch:    A1 / — / A1 / G1 / — / A1 / — / F1
Velocity: 100/ 0 / 75 / 90 / 0 / 85 / 0 / 95
```
Steps 2, 5, 7 are rests (vel=0). Creates implied syncopation across 3 active beats in 8.

---

## Prompt Templates — Tell Claude to Build This

With MCP server running (`uvx ableton-mcp`), paste these prompts directly:

```
Build the EDGE TWIN synth on track 1:
- Ableton Analog, mono, 1 voice
- OSC1: Triangle, Oct -1
- OSC2: Triangle, Oct -1, +7 cents detune, FM to OSC1 at 15%
- Noise: White, 8%
- Filter 1: LP 24, Cutoff 480Hz, Resonance 55%, Drive 15%, Env Amount +65%
- Pitch Env: Attack 0, Decay 180ms, Sustain 0, to OSC pitch +24st
- Filter Env: Attack 0, Decay 350ms, Sustain 0
- Amp Env: Attack 0, Decay 500ms, Sustain 0
- Add Saturator (soft sine, +8dB), EQ Eight, Redux 15-bit, Reverb 12%, Echo 3/16
- Wrap in Instrument Rack with 8 macros: FM Depth, Cutoff, Resonance, OSC Decay,
  Noise, VCF Decay, VCA Decay, Drive
```

```
Create MIDI track "EDGE HW":
- MIDI output: Behringer Edge, channel 1
- Enable MIDI clock sync to Edge
- Create 4 clips with the Ghost Steps and Locked Drone patterns at 135 BPM
```

```
Create audio track "EDGE RETURN":
- Input from interface channel [N]
- Monitor: In
- Add EQ Eight and Saturator matching the EDGE TWIN chain
```

```
On EDGE TWIN track, sweep Macro 2 (Cutoff) from 200Hz to 2kHz over 32 bars
and Macro 6 (VCF Decay) from 100ms to 2s over the same 32 bars.
Automate in clip automation view.
```

---

## Hypnotic Techno Performance Notes

**Building tension:**
1. Start with CUTOFF macro low (~200 Hz) — only sub and attack transient audible
2. Every 8 bars, nudge CUTOFF up 200–300 Hz
3. At bar 32–48, open fully — the full harmonic content hits as a drop
4. Pull RESONANCE high (70%+) at peak for screaming filter edge
5. Slowly bring VCF DECAY up from 150ms → 1.5s — the filter sweep elongates as intensity builds

**FM for grit:**
- FM DEPTH macro at 0 = clean oscillator tone
- Push FM DEPTH to 30–40% = metallic inharmonics, industrial edge
- Full FM (60%) = aggressive, distorted bell-like clangs — use briefly for texture

**Matching Edge hardware + software:**
- Run EDGE TWIN and EDGE HW simultaneously
- EDGE TWIN on the off-beat (vel pattern shifted 1 step)
- EDGE HW on the main hit
- They share cutoff/decay sonic character — blend them on the mixer for width
