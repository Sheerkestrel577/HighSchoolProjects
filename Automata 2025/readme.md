# Automata (2025)

A walking machine I designed and built for my 9th-grade project-based engineering course at Tesla STEM. My goal was to make something that walks using only mechanical linkages: one motor turns a gear train, and the gears drive cranks connected to linkages that move each leg through a full step.

<img src="20250515_003950.jpg" width="50%" alt="Automata build">

## How it works

- **Body:** a wooden box with the gear train mounted on its sides.
- **Gear train:** a large drive gear meshes with smaller gears that turn the cranks.
- **Linkages:** wooden bars connect the cranks to the legs, joined with bolts at each pivot.
- **Legs and feet:** 3D printed white and black parts, including the triangular feet.
- **Power:** [motor type], tethered to power for testing.

## Design process

I modeled the whole machine in Fusion 360 before building anything.

![Automata in fusion](Fusion360-Automata screenshot.jpeg)

Then, I ran a motion study on the full assembly to watch how the legs move through one step cycle.

<img src="cad_motion_study.gif" width="50%" alt="CAD motion study">

To understand the motion, I modeled how [the foot's height] changes over one full crank turn:

**y = 1.24·cos(πx/180 − 31π)**, for 0° < x < 360°

Here x is the crank angle. The curve traces one smooth rise and fall of about ±1.24 [units] per turn, which is the rhythm of a single step. (Since cos(θ − 31π) = −cos θ, this simplifies to y = −1.24·cos x°.)

<img src="Automata-2.jpeg" width="50%" alt="Motion graph">

## First motion test

In the first test, the legs moved through their cycle and lifted and placed the feet in turn. But **the legs hit each other** during parts of the cycle.

<img src="Initial_motion_test_2.gif" width="50%" alt="Initial motion test">

## What I learned from the legs colliding

- The legs looked fine in the CAD animation, but I never turned on interference detection, so the motion study didn't actually check for collisions.

## Tools

- Fusion 360 (CAD and motion study)
- 3D printing
- Desmos (motion curve)
