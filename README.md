# BMW G60 5 Series – Harman Kardon audio upgrade (DIY)

Notes from upgrading the Harman Kardon system (option **S674**) in my **BMW G60 520d xDrive mild hybrid (MHEV)**, built 07/2025.

📖 **Read it as a website:** https://M3C-Owx.github.io/g60-audio/ 

> [!WARNING]
> Everything here comes from **one car**: G60 520d **MHEV** with HK S674. Petrol, plug-in hybrid and electric (i5) versions are different, especially the trunk layout and where you can tap 12 V. Before you buy or cut anything, check ISTA for your own VIN.

## Why bother? The stock HK S674

Honestly, the stock Harman Kardon system is a letdown. It's tuned to impress on a test drive at moderate volume, and it fooled me too. In daily use, especially at higher volume, it fell apart: the bass was either missing or too low and boomy. Part of the reason is the RAM's volume-dependent loudness. It piles on bass at low volume and takes it away as you turn up (see [DSP setup](docs/dsp-subs.md)).

On paper there isn't much "premium" in it either. Harman Kardon lists the 5 Series system as [205 W and 12 speakers](https://kh.harmankardon.com/bmw.html), and S674 is reported to use [the same amp class and channel count as the cheaper HiFi option (S676)](https://www.bimmer-tech.net/blog/item/39-harman-kardon-vs-hi-fi-vs-standard-audio-for-bmw). Even BMW's own name gives it away: in my car's equipment list the option is called **HiFi System Harman Kardon (0674)**. The BMW parts catalogue (ETK) for the G60 tells the same story. It has only three speaker groups for the front doors: **Stereo** (base), **HiFi System** (= Harman Kardon) and **Top-HiFi** (= Bowers & Wilkins). There is no separate "Harman Kardon" group. My guess: it's the HiFi system with HK branding and a different EQ in the RAM.

## Part 1: under-seat subwoofers + DSP amplifier

| | |
|---|---|
| Subwoofers | 2× Helix Ci5 S200FM-S2 (2 Ω, direct fit under the front seats) |
| Amplifier / DSP | Match UP 8DSP MK2 + Extension Card 2.0 ANALOG IN |
| Signal | Plug-and-play pass-through on the 42-pin RAM connector. **No factory wires cut** |
| Power | 8 AWG from the 12 V post next to the 48 V battery (trunk), 60 A fuse |
| Mounting | OEM BMW booster bracket with holes drilled for the amp |

Chapters:

1. [Parts & tools](docs/parts.md)
2. [Subwoofer swap](docs/subwoofers.md)
3. [Power](docs/power.md)
4. [Amp mounting](docs/amp-mount.md)
5. [RAM harness (42-pin bypass)](docs/harness.md)
6. [DSP setup for the subs](docs/dsp-subs.md)
7. [Lessons learned](docs/lessons.md)

**Coming later:** front doors + center (FaitalPRO 4FE42 + Dayton ND25FN-4, DIY passive crossover, 3D-printed adapters) and the full tuning notes.

## Disclaimer

You do this at your own risk. The front seats contain airbag and seat-belt pretensioner wiring, and the car has a 48 V system. Neither is something to improvise with. This is not affiliated with BMW, Harman Kardon, Audiotec Fischer (Match) or Helix.

## License

Text and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
