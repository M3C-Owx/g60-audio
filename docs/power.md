# Power

!!! warning "MHEV only"
    This describes the **520d mild hybrid**. On this car the 12 V battery is under the hood, and the trunk holds the 48 V battery with a 12 V distribution post next to it. Petrol, PHEV and electric versions have a different layout. Find your own tap point in ISTA.

!!! danger "48 V"
    Only touch the **12 V** post. Never touch the 48 V battery's own terminals or cables.

## Before you start

I did all the power work with the **car asleep** and the **fuse removed** from the amp's + cable. I never disconnected any factory cables from the 12 V post. I only loosened the nut and added my ring terminal (see below).

**Putting the car to sleep (Digital Key on the phone):**

1. Unlock the car and open the trunk.
2. On the phone, turn off **Bluetooth** and, to be sure, **UWB** too, so the car can't detect the key and wake up.
3. Wait until the **hazard light button backlight goes off**. The car is now asleep.

Insert the fuse **last**, after everything is connected.

## 12 V positive

There was no free terminal for an extra cable at the 12 V post next to the 48 V battery, so I did this:

1. Loosen the **middle nut** on the 12 V post.
2. Add the ring terminal of the amp cable under it, next to the existing terminals.
3. Tighten the nut again. **TODO: stud size / torque**

- Cable: **8 AWG**, about 3 m in total. Most of it is the +12 V run; ~50 cm goes to ground.
- Fuse: **60 A**, as close to the post as possible (rule of thumb: within 30 cm). My + cable came with a pre-fitted inline fuse holder; any fuse holder works.
- I ran the + cable in **corrugated loom** to protect it from chafing on sharp edges.

## Cable routing

The 12 V post sits in the **well under the trunk floor**, to the right of the 48 V battery. The amp is behind the **left** trunk side trim, so the + cable runs from the well across to the left side, under the floor.

Under the floor there are a few **empty holes** in the body. I pushed **cable ties with a fir-tree clip** (push-mount ties, for 6.0–6.5 mm holes, 200 mm long) into them and used them to hold the cable along the way. They hold fine; a clip ~1 mm thicker would probably sit even tighter.

## Ground

The closest factory ground point is the ground stud just **right of the RAM**, in the left side of the trunk:

1. Loosen the nut on the ground stud.
2. Add the ring terminal of the amp ground cable (8 AWG, short run) next to the existing ones.
3. Tighten the nut again.

Keep the ground cable as short as possible. A quick check with a multimeter between the amp's GND and bare body metal should read ~0 Ω.

## Remote / turn-on

No remote wire needed. The UP 8DSP MK2 has **Auto Remote**: it wakes up on the RAM's speaker signal (BTL high-level inputs) and goes to sleep with the car.

- Amp: `Auto Remote = On`, **nothing connected to REM IN**.
- Don't bridge permanent +12 V to REM IN. The amp would never sleep and would drain the battery (idle draw ~380 mA).

## Power Save Mode

In DSP PC-Tool → Device, I set `Power Save Mode = Disabled`. With it enabled, the amp sleeps after a while of silence. It then needs about 2 s to wake up and cuts off the start of BMW chimes and PDC beeps. Auto Remote still turns it off when the car goes to sleep.
