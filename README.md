# 2-Channel-Analog-DJ-Mixer

Credentials: I like to DJ and I like to design circuits. Now I can DJ at home on my own board.

A fully analog 2-channel DJ mixer designed from first principles, 
simulated in LTspice, and laid out in KiCad for JLCPCB fabrication.

## Signal Chain

[3.5mm Input] → [L+R Sum] → [Sallen-Key HPF] → [SVF EQ Stage 1: 200Hz]
    → [SVF EQ Stage 2: 4kHz] → [Gain/Trim] → [Channel Fader]
    → [Crossfader] → [Virtual-Earth Sum] → [Master Output]

## Features

- 3-band parametric EQ per channel (HI/MID/LOW) with kill switches
- Cascaded Kerwin-Huelsman-Newcomb state-variable filters; Qs chosen for maximum passband flatness
  - Stage 1: f₀ = 200 Hz, Q = ~1.0
  - Stage 2: f₀ = 4 kHz, Q = ~.83
- Reduced summing-node phase cancellation, achieving <1.1 dB response variation across the band-pass (200 Hz–4 kHz)
- Pre-fader listen (PFL) cue system with headphone output; tapped after gain/trim stage and before channel fader
- Clipping LED indicator with 9.1V zener threshold (~11V signal threshold)
- Isolated ±15V dual-rail power supply (Traco TMR 6-1223)
- 15+ NE5532/TL072 op-amps throughout signal path

## Specifications

| Parameter | Value |
|-----------|-------|
| Input | 3.5mm TRS, line level |
| EQ crossovers | 200 Hz, 4 kHz |
| EQ range | Cut to +14 dB per band |
| Power supply | 12V DC input → ±15V isolated |
| Op-amps | NE5532 (signal path), TL072 (monitor path) |
| PCB | 2-layer, JLCPCB fabrication |

## Design Revisions: Post-Bringup

Changes made during physical bring-up, based on measured circuit behavior vs. simulation.

| Issue | Root Cause | Fix |
|---|---|---|
| The Traco TMR 6-1223 measured as producing only ±.5V instead of ±15V; it was being forced into overcurrent protection| Uncharged capacitors in the board were demanding an inrush of current upon start-up | Added a variable resistor between the Traco TMR 6-1223 ±15V outputs to the board ±15V nets, allowing the capacitors to charge slowly through the series resistance |
| Op-amps 1 (Track A) and 3 (Track B) had outputs that were saturating to rail value| Capacitors C3, C7 (Track A) and C4, C8 (Track B) were charging through the op-amps' internal bias current | Shorted the capacitors, soldering the pads together; filter crossover frequencies remained intact|

## Repository Structure

```
/ltspice     — LTspice simulation files (.asc) for each circuit stage
/kicad       — KiCad schematic (.kicad_sch) and PCB layout (.kicad_pcb)
/gerbers     — Fabrication files for JLCPCB 2-layer PCB production
/docs        — Schematic PDF, simulation result plots, BOM
README.md    — Project overview & fixes
```
