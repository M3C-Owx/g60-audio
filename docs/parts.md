# Parts & tools

## Required

| Part | Qty | Notes |
|---|---|---|
| Helix Ci5 S200FM-S2 | Set of two | 8" under-seat sub, 2 Ω. Same impedance as the OE subs |
| Helix CFMK200 BMW.1S (FlexMount adapter rings) | Set of two | Makes the universal Ci5 S200FM fit the OE under-seat location. The factory grilles fit on top. Quick, but not cheap (~90 € a pair). A cheaper DIY route would be a 3D-printed ring + your own connector |
| Match UP 8DSP MK2 | 1 | DSP amplifier with high-level inputs and Auto Remote |
| Match Extension Card 2.0 ANALOG IN (EC20001) | 1 | Extra input for the 7th RAM channel (center) |
| 42-pin RAM pass-through extension (male + female) | 1 | AliExpress, ~45 €. See [RAM harness](harness.md) |
| Tinned copper wire 1.5 mm² / 18 AWG | ~10 m | Speaker lines between harness and amp |
| Power cable 8 AWG | ~3 m | Most of it for +12 V (post → amp), ~50 cm for ground |
| Fuse holder + 60 A fuse | 1 | As close to the 12 V post as possible. My + cable came with an inline fuse already |
| Ring terminals (power + ground) | 2+ | **TODO: stud sizes** |
| Cable ties | A handful | Any size. Fix the cables behind the side trim so nothing rattles |

## Optional

| Part | Qty | Notes |
|---|---|---|
| Corrugated loom (split conduit) | ~3 m | Protects the power cable, so the insulation doesn't wear through over time |
| Cable ties with fir-tree clip (push mount) | ~10 | Any that fit the empty holes under the trunk floor (mine were for 6.0–6.5 mm holes). Hold the + cable in place. See [Power](power.md) |
| OEM BMW booster bracket (holder booster) | 1 | BMW **65155A308E8**. The easy way to mount the amp; you can also make your own bracket. See [Bench prep](bench-prep.md) |
| Fabric harness tape | 1 roll | I wrapped the cables between amp and RAM into one neat bundle |
| USB-C extension (male/female) | 1 | Brings the DSP's USB port out, so you can connect the laptop with the trim closed. I did the input gain setup this way |

## Tools

- Torx and socket set, trim removal tools
- Drill (optional: for the amp bracket)
- Crimping tool for the 42-pin terminals, soldering iron, heat shrink
- Multimeter
- 12 V bench power supply (~1.5 A is enough), for configuring the amp at home
- Laptop with **DSP PC-Tool** (Match / Audiotec Fischer)
- USB stick with the Audiotec Fischer test tones (for input gain setup)
- Optional but strongly recommended: a USB measurement mic + REW. I used an Eversolo EM-01.
- Access to **ISTA**, for seat removal steps, torque values and wiring diagrams for your VIN

---

**Next step →** [Bench prep](bench-prep.md)
