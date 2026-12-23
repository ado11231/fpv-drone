# Architecture

* What this drone is, what I am trying to achieve, how it is built and how my firmware will fly it.
* Parts: [parts list](full-parts-list.md). Step by step plan: [roadmap](roadmap.md).

## Contents

1. [Goal](#goal)
2. [What Is Mine](#what-is-mine)
3. [Specs](#specs)
4. [How A Whoop Flies](#how-a-whoop-flies)
5. [Parts And Jobs](#parts-and-jobs)
6. [Board](#board)
7. [Firmware](#firmware)
8. [Frame And Canopy](#frame-and-canopy)
9. [Weight](#weight)
10. [Speed](#speed)
11. [Testing And Proof](#testing-and-proof)
12. [Files](#files)

## Goal

* Build a 75 mm whoop (a tiny drone with rings around its propellers) and fly it on **flight firmware I wrote myself in Rust**.
* Make it fast: **40 to 50 mph**, measured on video.
* Compare my firmware with Betaflight, the standard open source firmware, on the same drone.
* Show the work in my portfolio: code that runs directly on a chip, talks to real hardware, and is tested and measured.

| Level | What it means |
| --- | --- |
| Minimum finished project | The drone hovers and flies gently on my firmware (Phase 3) |
| Full goal | Top speed measured and the Betaflight comparison published (Phase 4) |
| Extra | My own goggles, with flight info drawn on the video (Phase 5) |

## What Is Mine

| Bought | Mine |
| --- | --- |
| Flight board, motors, frame, camera, batteries, radio | The flight firmware on the board |
| The firmware on the motor drivers (Bluejay) | The simulator and tests |
| Betaflight, used only to prove the hardware and as the comparison | The printed canopy (designed in FreeCAD) |
| | The goggles (later), the display stand, the docs and test reports |

* The hardware is mostly bought on purpose. Then if something goes wrong in flight, I know it is my code, not a bad solder joint on a homemade board.

## Specs

| Spec | Value |
| --- | --- |
| Size | 75 mm class, 80 mm between motor centers, about 4.5 x 4.5 in |
| Weight | About 42 g with battery |
| Battery | One cell (1S), 580 mAh, 4.35 V full |
| Motors | 1102 size, 21000KV (KV is how fast a motor spins per volt) |
| Props | 45 mm 3-blade (learning), 1811 3-blade (speed) |
| Flight time | About 3 to 5 min flown hard |
| Controller | RadioMaster T8L, using the ExpressLRS (ELRS) 2.4 GHz radio link |
| Video | Analog, sent over 5.8 GHz radio at up to 400 mW |
| Firmware | Betaflight first, then mine in Rust |

## How A Whoop Flies

* A quadcopter has 4 motors. It has no flaps or rudder like a plane. It steers only by changing motor speeds.
* **Up and down:** all 4 motors faster or slower.
* **Tilt (roll and pitch):** the motors on one side spin faster than the other side.
* **Turn (yaw):** two motors spin clockwise and two counterclockwise. Speeding up one pair turns the drone.
* **Moving forward:** the drone tilts forward and the motors push it. The faster it flies, the more it tilts.
* A drone can't balance on its own. A motion sensor measures how it is rotating thousands of times a second, and the firmware corrects the motor speeds each time. That loop is the core of the firmware.

## Parts And Jobs

| Part | Job |
| --- | --- |
| BetaFPV Matrix 1S 5IN1 II | All the electronics on one 26 mm board: main chip, 4 motor drivers, radio receiver, video transmitter |
| 1102 21000KV motors (4) | Spin the props. They plug into the board |
| Meteor75 Pro II frame | Holds everything. Its rings (ducts) protect the props |
| C03 camera | Sends live video, so I can fly by looking at a screen or goggles |
| Air II canopy | Holds the camera. My printed canopy replaces it later |
| LAVA II 580 battery | Power. It slides into the frame and connects with a BT2.0 plug |
| RadioMaster T8L | The controller in my hands. No screen, so battery and status show on the video |
| Kapton tape | Heat-proof tape. Holds parts while soldering, insulates pins and tidies wires |

* **Flight board:** the No Plugs version, so I solder the motor plugs and battery lead myself. This saves about 0.3 g. The box includes 4 JST 1.25 motor plugs, a BT2.0 battery cable, the 5.8 GHz antenna, USB adapters, mounting screws and 4 rubber dampers.
* **Motors:** M1.4 mounting screws come with them.
* **Props:** the 45 mm props are for learning and first flights. The 1811 props have steeper blades that push more air, and are for speed runs. Comparing the two is part of the speed tests.
* **Frames:** one to fly and one spare. Frames are the part most likely to crack in a crash.
* **Canopy:** the Air II is temporary. My printed canopy replaces it in Phase 4.
* **Batteries:** these are LiHV, a type that charges to 4.35 V instead of the usual 4.2 V.
* **Charger:** charges 2 batteries at a time from any USB-C phone or laptop charger, and shows each battery's voltage.
* **Radio:** works with any ELRS receiver, so it can fly other drones too. It may be swapped for a RadioMaster Pocket later, for more switches and a screen that shows drone data. The drone side doesn't change.
* Parts for later phases (screen, video receiver, goggles, Pico) are not bought yet. They get added to the parts list when I buy them.

## Board

* One 26 mm board holds all the electronics. I solder only the 4 motor plugs and the battery lead.
* Diagram, pins and motor layout: [board](board.md).

## Firmware

* Written in Rust. It reads the motion sensor and the sticks, then corrects the 4 motor speeds, thousands of times a second.
* The same flight logic runs on the drone, in tests and in a simulator.
* How it works and the build order: [firmware](firmware.md).

## Frame And Canopy

* **Frame:** Meteor75 Pro II. 5.8 g, 45 mm props, 26 x 26 mm board mount. One spare frame.
* **Canopy now:** Air II. It holds the C03 camera at a 15 to 45 degree tilt.
* **My canopy (Phase 4):** designed in FreeCAD, printed in TPU 95A, a flexible plastic that survives crashes.

| Canopy goal | How |
| --- | --- |
| Less air resistance | A smooth, pointed nose shaped for flying tilted 45 to 60 degrees forward |
| Camera tilt | 25 degrees in the first version, 35 degrees for speed |
| Antenna | Held up and back, away from the props |
| Weight | Under 2 g |
| Fit | Uses the frame's canopy screw holes |

## Weight

* Estimates. Fill in "Real" if I get a small scale.

| Part | Estimate | Real |
| --- | --- | --- |
| Frame | 5.8 g | |
| Board | 3.8 g | |
| Motors (4) | 11.4 g | |
| Props (4) | 1.3 g | |
| Camera | 1.5 g | |
| Canopy | 1.5 to 2.5 g | |
| Antenna, screws, wires | 1.5 g | |
| **Without battery** | **About 27 to 28 g** | |
| Battery | 14.1 g | |
| **Ready to fly** | **About 42 g** | |

## Speed

* **Motor speed:** 21000 turns per minute per volt x about 3.8 V x about 0.8 (motors slow down when pushing air) = about 64,000 RPM.
* **Pitch** is how far a prop would move forward in one turn, if air were solid.
* **In theory:** 64,000 RPM x 1.8 inch pitch = about 109 mph. The frame's rings, air resistance and props slipping through the air take more than half of that, which leaves about 45 to 55 mph.
* **Unknown:** some sources list the 1811 pitch as 1.8 inches and others as 1.1. At 1.1 inches the theory drops to about 67 mph. Measuring both props answers this.
* **Limits:** the battery's voltage drops as it drains, so top speed lasts the first 30 to 60 seconds of each flight. Wind matters outdoors.

| What helps | Why |
| --- | --- |
| 12 A motor drivers | Full throttle without the drivers limiting power |
| 1811 props | More pitch, more top speed |
| My canopy | Less air resistance at the angle it flies |
| More camera tilt | I can see ahead while tilted far forward |
| Filtering out motor vibration (RPM filtering) | Keeps the motion sensor readings clean, so it stays smooth at full throttle |
| Light build | Every gram counts at 42 g |

## Testing And Proof

* Every claim gets a measurement: a log, a chart or a video.

| Claim | How it is shown |
| --- | --- |
| The code keeps up in flight | How long each loop takes, the slowest one, and how much the timing varies, measured on the board |
| Same code everywhere | `fc-core` runs on the drone, in tests and in `sim` |
| Bugs can be reproduced | Real flight logs replay through `fc-core`. Crashes become tests |
| Holds up against Betaflight | Same drone, same props, both firmwares: how they handle, how much noise they see, how fast the code runs |
| Fails safely | Video of the radio turned off and the motors stopping |
| Top speed | Filmed between two markers a known distance apart, both directions, averaged |

* Every test gets a numbered [flight test report](flight-tests/README.md).

## Files

```
firmware/   Rust code: fc-core, fc-firmware
sim/        Simulator for fc-core
goggles/    Goggle firmware (Raspberry Pi Pico)
cad/        FreeCAD canopy
stl/        Print files
docs/       Architecture, board, firmware, roadmap, parts list, original settings, flight tests, photos
```
