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

I modeled the whole machine in Fusion 360 before building anything, then ran a motion study on the full assembly to watch how the legs move through one step cycle.

<img src="cad_motion_study.gif" width="50%" alt="CAD motion study">

To understand the motion, I modeled how [the foot's height] changes over one full crank turn:

**y = 1.24·cos(πx/180 − 31π)**, for 0° < x < 360°

Here x is the crank angle. The curve traces one smooth rise and fall of about ±1.24 [units] per turn, which is the rhythm of a single step. (Since cos(θ − 31π) = −cos θ, this simplifies to y = −1.24·cos x°.)

<!-- Replace with the file name of your photo of the graph -->
![Motion graph](motion-graph.jpg)

## First motion test

In the first test, the legs moved through their cycle and lifted and placed the feet in turn. But **the legs hit each other** during parts of the cycle.

<!-- Replace with the file name of your test video -->
[Initial motion test video](Initial_motion_test_2.mp4)

## What I learned from the legs colliding

- The legs looked fine in the CAD animation, but I never turned on interference detection, so the motion study didn't actually check for collisions.
- The real build has play in the bolt holes, some flex in the wood, and printed parts that aren't exactly to size. Legs that barely cleared in CAD hit in real life, so I need more clearance between moving parts.
- Each leg's path was fine on its own. The problem was timing: neighboring legs reached the same spot at the same time.
- [What I changed or would change next time.]

## Tools

- Fusion 360 (CAD and motion study)
- 3D printing
- Desmos (motion curve)
