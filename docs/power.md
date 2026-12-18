# Power

!!! warning "MHEV only"
    This describes the **520d mild hybrid**. On this car the 12 V battery is under the hood, and the trunk holds the 48 V battery with a 12 V distribution post next to it. Petrol, PHEV and electric versions have a different layout. Find your own tap point in ISTA.

!!! danger "48 V"
    Only touch the **12 V** post. Never touch the 48 V battery's own terminals or cables.

## Before you start

I did all the power work with the **car asleep** and the **fuse removed** from the amp's + cable. I never disconnected any factory cables from the 12 V post or the ground stud. I only loosened the nut and added my ring terminal.

**Putting the car to sleep (Digital Key on the phone):**

1. Unlock the car and open the trunk.
2. On the phone, turn off **Bluetooth** and, to be sure, **UWB** too, so the car can't detect the key and wake up.
3. Wait until the **hazard light button backlight goes off**. The car is now asleep.

## Cable and fuse

- Cable: **8 AWG**, about 3 m in total. Most of it is the +12 V run; ~50 cm goes to ground.
- Fuse: **60 A**, as close to the 12 V post as possible (rule of thumb: within 30 cm). My + cable came with a pre-fitted inline fuse holder; any fuse holder works.
- Optional: run the + cable in **corrugated loom** so the insulation can't chafe through on sharp edges.

**Keep the fuse out** until the amp is connected. It goes in during the [Amp install](amp-mount.md).

## Cable routing

The 12 V post sits in the **well under the trunk floor**, to the right of the 48 V battery. The amp goes behind the **left** trunk side trim, so take that trim off now and run the + cable from the well across to the left side, under the floor.

Under the floor there are a few **empty holes** in the body. I pushed **cable ties with a fir-tree clip** (push-mount ties) into them to hold the cable along the way. Any size works, as long as the clip fits the hole. Mine were for 6.0–6.5 mm holes and hold fine; a clip ~1 mm thicker would probably sit even tighter.

## 12 V positive

There was no free terminal for an extra cable at the 12 V post, so I did this:

1. Loosen the **middle nut** on the 12 V post.
2. Add the ring terminal of the amp cable under it, next to the existing terminals.
3. Tighten the nut again. **TODO: stud size / torque**

## Ground

There's a body ground stud just **right of the RAM**, behind the left trunk side trim. On my car there were no ring terminals on it, only a factory plug-type ground connector.

![Ground stud right of the RAM](img/ground-point.jpg){ width="350" }

1. Loosen the nut on the ground stud.
2. Add the ring terminal of the amp ground cable (8 AWG, short run).
3. Tighten the nut again.

Keep the ground cable as short as possible. A quick check with a multimeter between the amp's GND and bare body metal should read ~0 Ω.

## Remote / turn-on

No remote wire needed in the car. The UP 8DSP MK2 has **Auto Remote**: it wakes up on the RAM's speaker signal (BTL high-level inputs) and goes to sleep with the car.

- Amp: `Auto Remote = On`, **nothing connected to REM IN** (remove the bench bridge, see [Bench prep](bench-prep.md)).
- Don't bridge permanent +12 V to REM IN in the car. The amp would never sleep and would drain the battery (idle draw ~380 mA).

---

**Next step →** [Amp install (in the car)](amp-mount.md)
