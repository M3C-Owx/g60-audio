# Bench prep (at home)

Everything on this page is done at home, before you go to the car. Then the work in the car is mostly plugging things in.

## 1. Amp on the bracket

I used the **original BMW bracket for the booster amplifier** (**65155A308E8**), which bolts into the factory location behind the left trunk side trim. Two ways to fix the amp to it:

- **Drill & screw (what I did):** hold the amp on the bracket, mark and drill the holes, screw it down. I put **thread locker** (medium strength) on the screws so vibration can't loosen them.
- **No drilling:** strong double-sided automotive tape (e.g. 3M VHB) between amp and bracket, plus zip ties around both as a backup. Clean both surfaces first, and keep the tape and ties off the heatsink fins.

You can also make your own bracket. The OEM one is just the easy way.

## 2. Extension Card 2.0 (center input)

The amp has 6 high-level inputs, but the RAM has 7 speaker channels. The 7th (center) goes in through the **Extension Card 2.0 ANALOG IN**.

- Install the card in the amp.
- Fit the **load jumper**. The RAM center channel is ~25 W @ 4 Ω, about 10 V RMS.
- The input range is set in DSP PC-Tool in the next step.

## 3. Base DSP configuration

1. Power the amp from a **12 V bench power supply**. A small one is enough; I used a ~1.5 A unit.
2. Bridge **+12 V to REM IN** so the amp turns on. On the bench there is no speaker signal, so Auto Remote can't wake it.
3. Connect the laptop over USB and open **DSP PC-Tool**.
4. Set:
    - Device: `Auto Remote = On`, `Power Save Mode = Disabled`
    - Extension Card: input range **11 V / 3.5 V** (default is 30 V), `Auto Remote = Off` on the card
    - Routing and crossovers as in [DSP setup](dsp-subs.md). Clear any default filters the amp came with; mine had leftover filters at 3237 Hz.
5. Save to Setup 1.
6. **Remove the REM IN bridge** before the amp goes into the car.

!!! warning "Extension Card input range"
    With the default 30 V range and the load jumper fitted, the amp raised an alarm and the load resistors were at risk of overheating. Set 11 V / 3.5 V.

!!! note "Why Power Save Mode off"
    With it enabled, the amp sleeps after a while of silence. It then needs about 2 s to wake up and cuts off the start of BMW chimes and PDC beeps. Auto Remote still turns it off when the car goes to sleep.

The input gain setup (IGS) needs the real RAM signal, so it's done later in the car.

---

**Next step →** [RAM harness](harness.md)
