# BMW G60 – Harman Kardon audio upgrade

DIY notes from upgrading the Harman Kardon system (option **S674**) in a **BMW G60 520d xDrive mild hybrid (MHEV)**, built 07/2025.

!!! warning "One car, one configuration"
    Everything here comes from a G60 520d **MHEV** with HK S674. Petrol, plug-in hybrid and electric (i5) versions differ, especially the trunk layout and the 12 V tap point. Check ISTA for your own VIN before you buy or cut anything.

## Part 1: under-seat subwoofers + DSP amplifier

| | |
|---|---|
| Subwoofers | 2× Helix Ci5 S200FM-S2 (2 Ω, direct fit under the front seats) |
| Amplifier / DSP | Match UP 8DSP MK2 + Extension Card 2.0 ANALOG IN |
| Signal | Plug-and-play pass-through on the 42-pin RAM connector. **No factory wires cut** |
| Power | 8 AWG from the 12 V post next to the 48 V battery (trunk), 60 A fuse |
| Mounting | OEM BMW booster bracket with holes drilled for the amp |

## How the factory system works (HK S674)

- The **RAM** (receiver audio module) in the trunk has the amplifier built in: 5 × 25 W @ 4 Ω (doors + center) and 2 × 40 W @ 2 Ω (the two under-seat subs).
- The sub outputs are low-passed hard at **~100 Hz**. The door outputs start at **~125 Hz** and have a large electrical peak at 315 Hz. That peak is BMW's compensation for the cabin and disappears acoustically, so leave it alone.
- The RAM applies **volume-dependent loudness**: lots of extra bass at low volume, less as you turn it up.

The DSP amp takes all speaker outputs from the RAM as high-level inputs, re-filters and EQs them, and drives the speakers itself. The RAM stays in the car, so there are no error messages and chimes, PDC and navigation keep working.

## Chapters

1. [Parts & tools](parts.md)
2. [Subwoofer swap](subwoofers.md)
3. [Power](power.md)
4. [Amp mounting](amp-mount.md)
5. [RAM harness (42-pin bypass)](harness.md)
6. [DSP setup for the subs](dsp-subs.md)
7. [Lessons learned](lessons.md)

**Coming later:** front doors + center (FaitalPRO 4FE42 + Dayton ND25FN-4, DIY passive crossover, 3D-printed adapters) and the full tuning notes.
