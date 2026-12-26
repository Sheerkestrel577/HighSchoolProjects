# Science Olympiad Electric Vehicle (2025–26 Season)

A from-scratch electric vehicle built for the Science Olympiad **Electric Vehicle** event, designed in CAD and built without a kit. Competed for Team Eclipse, Tesla STEM High School.

<!-- Replace with the file name of your main photo of the finished vehicle -->
![Finished electric vehicle front view](ev-final-fronview.jpg) ![Finished electric vehicle topdown view](ev-final-topdownview.jpg)



## Results

| Competition | Date | Result |
|---|---|---|
| Raisbeck Invitational | Jan 2026 | Final design debuted |
| Washington Regionals | Feb 2026 | **Silver** |
| Washington State | Apr 2026 | **Bronze** |

## Goal

The vehicle has to travel a set distance (up to 20 m) in a set target time (as short as 10 s). Scoring rewards hitting both the distance and the time as closely as possible.

This season the event added a twist: bonus points for passing through a **gate offset from the straight line** between start and finish. The narrower the gate, the more points it's worth.

## Design overview

The expected solution was a vehicle that drives a smooth curve through the gate. Getting a curved path to repeat precisely is hard, so I took a different approach:

- **Differential drive that turns in place.** Like a Roomba, the vehicle can rotate on the spot instead of steering like a car. That turns the curve into a **rectangular path** made of straight segments and 90° turns, and each piece is much easier to make repeatable.
- **4 wheels**, with the front two powered.
- **Wheel encoders** on both powered wheels for odometry (measuring how far each wheel has traveled).
- **9-axis IMU** for tracking heading and cross-checking position.

<img src="ev-cad.png" width="50%" alt="CAD model">

## Electronics and control

- Arduino UNO
- Brushed DC motors with encoders
- QWIIC connectors for sensor wiring
- 9-axis IMU

The vehicle uses a **closed-loop proportional (P) controller**. On each loop it compares the encoder count to the target for the current segment and sets motor power in proportion to the remaining error, so the car slows down as it reaches each stopping point instead of overshooting.

## IMU drift calibration test rig

Gyroscopes drift over time, so the measured heading slowly wanders even when the vehicle isn't turning. To get consistent 90° turns, I needed to compensate for this drift.

I designed and 3D printed a **test rig** that spins the IMU around its z-axis (the only axis the vehicle uses) in repeatable, predictable patterns. Because the rig's motion was known exactly, I could measure the drift and tune a compensator for it before putting the IMU on the vehicle. After tuning with the rig, the car made consistent 90° turns.

<img src="testbed.jpg" width="50%" alt="IMU drift test rig">

## Iterations and debugging

**Version 1** had two problems:
- It turned randomly by up to 15° at startup.
- Its wheels sometimes locked.

I traced most of these issues to **loose breadboard connections**.

**Version 2** was rebuilt with brushed DC motors, an Arduino UNO and QWIIC connectors instead of breadboard wiring. The errors went away almost immediately.

[![EV test run video](https://img.youtube.com/vi/Ye3jRsMl1h0/hqdefault.jpg)](https://youtube.com/shorts/Ye3jRsMl1h0)

## What I learned

- Changing the strategy (turning in place instead of driving a curve) made the problem far easier than trying to perfect the "intended" solution.
- Reliable wiring matters as much as good code. Many "software" bugs were really hardware connection problems.
- Building a dedicated test rig to calibrate one sensor saved a lot of trial-and-error on the full vehicle.
