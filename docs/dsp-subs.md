# DSP setup for the subs

These are the final sub settings in my car (DSP PC-Tool 6). Your cabin, seat position and taste will differ, so treat them as a starting point and measure.

## Before you start

- **iDrive:** EQ flat, balance/fader 0, surround (*Klangumhüllung*) **off**.
- **Input gain:** set with the Input Gain Setup (IGS) wizard and the Audiotec Fischer test tones from USB. My result: **8.7 Vrms** on all inputs (A–F + EC 2.0).
- **Measure:** REW + a USB mic (Eversolo EM-01) at head height. Use RTA with pink noise, and MMM (moving mic) for the final curves.

## Routing: keep it 1:1

| Input | → Output |
|---|---|
| Hi-In E (Sub L from RAM) | **G** (Sub L), 100 % |
| Hi-In F (Sub R from RAM) | **H** (Sub R), 100 % |

I first tried summing front + sub (50/50) to recover bass the RAM filters away. It cost level and caused phase cancellations. Plain 1:1 was better.

## Crossover

| Channel | HPF | LPF |
|---|---|---|
| G + H (subs) | **30 Hz Butterworth 24 dB** (subsonic) | **180 Hz Linkwitz-Riley 24 dB** |
| A + B (front doors) | 100 Hz Linkwitz-Riley 24 dB | – |

**Why the LPF is at 180 Hz and not 80–120 Hz:** the RAM already low-passes the subs at ~100 Hz, and the doors only start at ~125 Hz. Adding another 120 Hz low-pass (and a 120 Hz high-pass on the doors) stacked on the factory filters and left a **−40 dB hole at 125 Hz**. Opening the sub LPF to 180 Hz and the door HPF to 100 Hz filled it immediately.

## Polarity and delay

- **Polarity: normal** on both subs. With both subs playing, inverting one lost **11–13 dB** across 31–125 Hz.
- **Time alignment** (Delay mode): subs are the reference, **G + H = 0.00 ms**. In my symmetric two-seat tune, the front doors sit at 1.04 ms.

## Level and EQ

- **G + H output level: −7.0 dB** (linked). Peak Hold stayed just under 0 dB at max volume on heavily compressed EDM.
- **Output EQ, G + H linked:**

| Freq | Gain | Q | Why |
|---|---|---|---|
| 38 Hz | +2.5 dB | 1.3 | More low-end "woob" |
| 62 Hz | −3.5 dB | 1.1 | Tame the boom that masked the low end |
| 97 Hz | −4.5 dB | 8.0 | Narrow cabin resonance |
| 128 Hz | +5.0 dB | 1.2 | Fill the sub ↔ door transition |

!!! note
    Don't boost below ~35 Hz. An 8" sub under a seat runs out of excursion fast. Every dB of boost costs a dB of headroom.

## Dynamic Loudness Control (DLC)

The RAM's own loudness takes away bass as you turn the volume up. At 40 Hz I measured about **+28 dB vs the midrange at low volume, but only +15 dB at high volume**. The DSP's DLC adds it back:

- `IO → Input EQ → DLC`, applied to **all analog inputs incl. the Extension Card**
- **Low shelf 75 Hz:** 0 dB at −25 dB input level → **+4.5 dB** at −5 dB input level

## What I left off

- **Dynamic Bass Enhancement (DBE): off.** Even the smallest step added +5–6 dB at 28–56 Hz, including below the 30 Hz HPF, and ate all the headroom.
- **TuneToTarget (auto-EQ, beta): rejected.** It cut 40–80 Hz on the subs by 6 dB and lowered the gain to −19 dB. The bass went flat and lifeless.

## Result

Measured at the driver's seat (1/3 octave, vs midrange average): about **+16…+17 dB at 31.5–50 Hz**, +11.6 dB at 80 Hz, +5 dB at 125 Hz. After that it's flat. That's a strong but clean car-audio bass curve, and driver and passenger seats matched within ~1 dB in the bass.

**TODO: add REW graph (`img/`)**
