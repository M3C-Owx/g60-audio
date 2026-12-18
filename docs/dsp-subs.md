# DSP setup

These are the final settings in my car (DSP PC-Tool 6, Setup 1). Your cabin, seat position and taste will differ, so treat them as a starting point and measure. EQ for the doors and center will come with Part 2, because new speakers change it anyway.

## Before you start

- **iDrive:** EQ flat, balance/fader 0, surround (*Klangumhüllung*) **off**.
- **Input gain setup (IGS):** done in the car with the amp already mounted and the trim closed, laptop connected through the USB-C extension. Play the Audiotec Fischer test tones from USB and run the IGS wizard. My result: **8.7 Vrms** on all inputs (A–F + Extension Card).
- **Measure:** REW + a USB mic (Eversolo EM-01) at head height. Use RTA with pink noise, and MMM (moving mic) for the final curves.

## Routing

Each RAM channel goes straight to one amp output at 100 %. No mixing between inputs.

| Input (from RAM) | → Output (to speaker) |
|---|---|
| A – front door L | A – front door L |
| B – front door R | B – front door R |
| C – rear door L | C – rear door L |
| D – rear door R | D – rear door R |
| E – sub L | **G** – sub L |
| F – sub R | **H** – sub R |
| Extension Card AUX L 1 – center | **E** – center |

Output F is unused.

I first tried mixing front + sub inputs (50/50) to recover bass the RAM filters away. It cost level and caused phase cancellations, so I went back to one input per output.

## Crossovers

All 24 dB/oct.

| Output | HPF | LPF |
|---|---|---|
| A + B (front doors) | 100 Hz Linkwitz-Riley | – |
| C + D (rear doors) | 120 Hz Linkwitz-Riley | – |
| E (center) | 200 Hz Linkwitz-Riley | – |
| G + H (subs) | **30 Hz Butterworth** (subsonic) | **180 Hz Linkwitz-Riley** |

**Why the sub LPF is at 180 Hz and not 80–120 Hz:** the RAM already low-passes the subs at ~100 Hz, and the doors only start at ~125 Hz. Adding another 120 Hz low-pass (and a 120 Hz high-pass on the doors) stacked on the factory filters and left a **−40 dB hole at 125 Hz**. Opening the sub LPF to 180 Hz and the door HPF to 100 Hz filled it immediately.

## Polarity, delay and level

| Output | Polarity | Delay (Delay mode) | Level |
|---|---|---|---|
| A + B (front doors) | normal | 1.04 ms | −5.0 dB |
| C + D (rear doors) | normal | 7.50 ms | −7.5 dB |
| E (center) | normal | 0.45 ms | −9.0 dB |
| G + H (subs) | normal | **0.00 ms** (reference) | −7.0 dB |

- **Subs** are the time reference. With both subs playing, inverting one lost **11–13 dB** across 31–125 Hz.
- **Rear** is delayed ~6.5 ms behind the front. That fills the cabin (Haas effect) without pulling the stage backwards.
- **Center** sits ~21 cm farther from both seats than the nearer front door, hence the shorter delay.
- **Sub level −7.0 dB:** Peak Hold stayed just under 0 dB at max volume on heavily compressed EDM.

This is a symmetric two-seat tune (L/R linked), not a driver-only time alignment.

## Sub EQ (G + H linked)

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
- **High shelf 3500 Hz:** 0 dB → **−2.5 dB** over the same range, against harsh highs at high volume

## What I left off

- **Dynamic Bass Enhancement (DBE): off.** Even the smallest step added +5–6 dB at 28–56 Hz, including below the 30 Hz HPF, and ate all the headroom.
- **TuneToTarget (auto-EQ, beta): rejected.** It cut 40–80 Hz on the subs by 6 dB and lowered the gain to −19 dB. The bass went flat and lifeless.

## Result

Measured at the driver's seat (1/3 octave, vs midrange average): about **+16…+17 dB at 31.5–50 Hz**, +11.6 dB at 80 Hz, +5 dB at 125 Hz. After that it's flat. That's a strong but clean car-audio bass curve, and driver and passenger seats matched within ~1 dB in the bass.

**TODO: add REW graph (`img/`)**

---

**Next step →** [Lessons learned](lessons.md)
