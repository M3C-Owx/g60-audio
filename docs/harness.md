# RAM harness (42-pin bypass)

The goal: get every speaker signal from the RAM into the amp, and the amp outputs back to the car's speaker wires, **without cutting the factory harness**. You build this at home.

## How it works

A **42-pin pass-through extension** (male on one end, female on the other) goes between the RAM and the car harness:

- **Non-speaker pins** go straight through 1:1.
- **Speaker pins** are split: the RAM side goes to the amp's **inputs**, and the amp's **outputs** go back to the car side.

Unplug the extension and the car is back to stock.

## Options

| Option | Cost | Effort |
|---|---|---|
| Ready-made 42-pin extension from AliExpress, speaker lines cut and extended *(what I did)* | ~45 € | Medium |
| Buy just the male + female housings and terminals, then crimp/solder everything 1:1 yourself and leave out the speaker lines | Cheapest | Most work |
| Amp-specific plug-and-play harness, or a universal "add-a-sub" style harness | Most expensive | Least work |

## How I built it

1. Take the ready-made 42-pin extension.
2. For each speaker pair (see the pin map below), **cut both wires in the middle**.
3. **Solder extension wires** to both cut ends, long enough to reach from the RAM to the amp:
    - **RAM-side ends** → amp **inputs**
    - **Car-side ends** → amp **outputs**
4. Insulate every joint with heat shrink and **label every wire** (channel, in/out). You'll thank yourself later.
5. Optional: wrap the bundle in fabric harness tape so it stays one neat loom.

That took a while, but it's all on the extension, not on the car.

Wire: tinned copper **1.5 mm² / 18 AWG**.

## Pin map (my car)

!!! warning
    Verify the pins against the **ISTA wiring diagram for your VIN**. Equipment and pinout can differ.

| Speaker | RAM 42-pin (+ / −) | ISTA code | Amp input (from RAM) | Amp output (to car) |
|---|:---:|:---:|---|---|
| Front door L | 2 / 3 | MTVL | SysConn In A (12+ / 2−) | SysConn Out A (18+ / 8−) |
| Front door R | 4 / 5 | MTVR | SysConn In B (13+ / 3−) | SysConn Out B (17+ / 7−) |
| Rear door L | 37 / 38 | MTHL | SysConn In C (11+ / 1−) | SysConn Out C (16+ / 6−) |
| Rear door R | 39 / 40 | MTHR | SysConn In D (14+ / 4−) | SysConn Out D (15+ / 5−) |
| **Sub L (2 Ω)** | **23 / 24** | **MTKS1** | **Hi-In E (24+ / 22−)** | **Sub Out G (30+ / 26−)** |
| **Sub R (2 Ω)** | **25 / 26** | **MTKS2** | **Hi-In F (23+ / 21−)** | **Sub Out H (29+ / 25−)** |
| Center | 35 / 36 | MTVM | EC 2.0 Molex left (AUX L 1) | Speaker Out E (32+ / 28−) |

The center goes in through the Extension Card 2.0 (see [Bench prep](bench-prep.md)).

---

**Next step →** [Subwoofer swap](subwoofers.md)
