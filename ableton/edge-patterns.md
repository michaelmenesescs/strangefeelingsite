# Hypnotic Techno — 8-Step Pattern Bank

All patterns designed for EDGE TWIN / EDGE HW tracks.
Format: `[note][octave]` per step, `—` = rest (velocity 0), `~` = ghost (vel 20–35)

Default tempo: 130–140 BPM. All patterns are 1 bar at 4/4 (8 steps = 8th notes).

---

## Category 1: Locked Drones (minimal, hypnotic)

These patterns change *timbre* not melody — the groove comes from velocity + filter.

### D1: "Iron Loop"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    A1    A1    A1    A1    A1    A1
Vel:   100   55    90    40    100   65    85    30
```
Constant pitch, velocity shapes the groove. Works with CUTOFF macro sweep over 64 bars.

### D2: "Breath"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    A1    A1    A1    A1    A1    A1
Vel:   100   0     100   0     100   35    100   0
```
Hard 4-on-the-floor rhythm, three ghost steps on beat 3.5. Minimal, industrial.

### D3: "Offset Pulse"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    —     A1    —     A1    A1    —     A1
Vel:   95    0     80    0     95    60    0     90
```
Syncopated — hits on 1, 1.5, 2.5, 3, 3.5. Creates forward momentum without being busy.

### D4: "Polyrhythm 3-in-8"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    —     —     A1    —     —     A1    —
Vel:   100   0     0     95    0     0     90    0
```
Three evenly-spaced hits in 8 = triplet feel against 4/4. Hypnotic when looped.

---

## Category 2: Pitch Movement (melodic tension)

Single-note drones with occasional pitch neighbors. Stays locked but breathes harmonically.

### P1: "Dark Chromatic"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    Bb1   A1    A1    G1    A1    A1
Vel:   95    55    80    40    95    85    70    30
```
Bb (half-step up) on step 3 = dissonant bite. G (minor 2nd down) step 6 = resolution.
With high resonance, these pitch shifts become timbral events more than melodic ones.

### P2: "Fifth Drop"
```
Step:  1     2     3     4     5     6     7     8
Note:  A2    A2    A2    A2    D2    A2    A2    E2
Vel:   100   50    90    40    85    55    80    75
```
A stays as anchor. D (4th below) on beat 3 = subterranean drop. E (5th below) on beat 4.5.

### P3: "Minor Tension"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    C2    A1    G1    A1    F1    A1
Vel:   100   45    90    35    95    50    85    40
```
Minor triad scattered across 8 steps. Not a melody — a harmonic field.

### P4: "Phrygian Edge"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    Bb1   A1    A1    Bb1   G1    A1
Vel:   100   60    95    40    100   70    90    45
```
Phrygian feel: the Bb (b2) appears on steps 3 and 6 — Spanish/dark, tense.
Classic in industrial and dark techno.

### P5: "Drone + Octave Flash"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    A1    A2    A1    A1    A2    A1
Vel:   100   55    85    70    95    45    75    30
```
Same pitch class, octave jumps on steps 4 and 7. With short OSC DECAY = pitch transient
pops an octave up briefly before decaying back. Creates illusion of two layers.

---

## Category 3: Acid Sequences

Higher resonance + shorter VCF DECAY = 303 territory.

### A1: "303 Classic"
```
Step:  1     2     3     4     5     6     7     8
Note:  A2    A2    Bb2   A2    G2    A2    Bb2   C3
Vel:   100   65    90    40    95    55    85    80
Slide: off   off   ON    off   off   off   ON    off
```
Notes with slide ON = legato in clip (extend note to reach next). The glide between
Bb→A and Bb→C creates classic 303 slide. Set Analog glide to 60–80ms for this to work.

### A2: "Ascending Acid"
```
Step:  1     2     3     4     5     6     7     8
Note:  A2    B2    C3    A2    D3    A2    E3    A2
Vel:   100   70    85    45    90    50    80    35
```
Alternates anchor A2 with ascending line. Full octave span across the pattern.
With Filter ENV DECAY ~250ms: each high note = filter peak → snap back.

### A3: "Bassline Riff"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    —     A1    C2    A1    G1    A1    F1
Vel:   100   0     80    90    95    75    85    60
```
Walking acid line in Am. Strong downbeat, fills with chromatic passing tones.

---

## Category 4: Industrial / Noise-Forward

High noise mix (Macro 5 up), short decays, lo-fi.

### I1: "Machinery"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    A1    —     A1    A1    —     A1
Vel:   100   80    45    0     90    60    0     95
```
Settings: Noise 40%, FM Depth 50%, Cutoff 800Hz, Res 65%, VCA Decay 80ms.
Aggressive, clanging industrial hit. Atonal despite the pitch input.

### I2: "Rhythmic Grit"
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    D2    A1    D2    A1    F1    A1    G1
Vel:   100   40    95    35    100   75    90    55
```
Quick alternation between A and a 4th up (D). With high FM: FM interval = additional
harmonic content on each D. The velocity contrast keeps it rhythmically alive.

### I3: "Blank Stare" (ambient industrial, slow decay)
```
Step:  1     2     3     4     5     6     7     8
Note:  A1    —     —     A1    —     —     —     A1
Vel:   100   0     0     90    0     0     0     80
```
Three hits per bar, large gaps. Settings: VCA Decay 2s, VCF Decay 2.5s, Reverb up to 35%.
Notes bleed into each other. Dark and spacious — for intro/outro or tension sections.

---

## Category 5: 2-Bar Patterns (more complex evolution)

Run as 2-bar loops for variation within a section.

### L1: "32-Step Build"
```
Bar 1:
Step:  1     2     3     4     5     6     7     8
Note:  A1    A1    A1    A1    A1    A1    A1    A1
Vel:   100   55    90    40    100   65    85    30

Bar 2:
Step:  1     2     3     4     5     6     7     8
Note:  A1    Bb1   A1    G1    A1    A1    F1    A1
Vel:   100   70    80    95    100   55    90    40
```
Bar 1 is locked drone. Bar 2 adds pitch movement. Loop these two together for constant
evolution that doesn't get predictable.

### L2: "Call and Response"
```
Bar 1 (call):
Note:  A2  A2  C3  A2  G2  A2  C3  D3
Vel:   100  50  90  40  95  55  85  80

Bar 2 (response):
Note:  A1  A1  A1  A1  G1  A1  A1  A1
Vel:   90   45  85  35  95  55  80  40
```
High register in bar 1, low register response in bar 2. Classic call/response structure
common in hypnotic techno.

---

## Clip Setup in Ableton

For each pattern above:
1. Create MIDI clip in EDGE TWIN or EDGE HW track
2. Set loop length: 1 bar (or 2 for L-series patterns)
3. Enter notes at 8th note grid
4. Set velocities per step as shown
5. Name clip with the pattern code (e.g. "D1 Iron Loop")

### Velocity automation within clips
For the "sweep" technique — automate velocity in the clip envelope:
- Clip → Envelopes → MIDI Ctrl → Velocity (or use note velocity)
- Draw a slow ramp up over 8 bars inside a 1-bar loop via Follow Action + clip automation

### Follow Actions for live evolution
Set clips in a group with Follow Action: Jump to Next (50% chance) or Jump to Other (25%)
This creates generative variation — patterns evolve semi-randomly during performance.

---

## Pattern Combination Guide

| Section | EDGE TWIN | EDGE HW |
|---|---|---|
| Intro | I3 (sparse) | — (silent) |
| Build | D1 (locked drone) | D2 (offset) |
| Tension | P4 (Phrygian) | D4 (3-in-8) |
| Peak | A1 (acid) | P2 (fifth drop) |
| Break | L2 Bar 2 only | — |
| Drop back | L1 (32-step build) | I2 (grit) |
| Outro | D3 → I3 | fade out |

Run EDGE TWIN and EDGE HW in the same Session View scene for sync.
Stagger their patterns by 1/2 step (Edge HW starts on the upbeat) via clip launch offset.
