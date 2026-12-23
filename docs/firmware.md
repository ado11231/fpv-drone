# Firmware

* How my flight firmware works and the order I build it in.
* The board it runs on: [board](board.md). How it gets tested: [testing and proof](architecture.md#testing-and-proof).

## Contents

1. [Overview](#overview)
2. [The Control Loop](#the-control-loop)
3. [Flight Modes](#flight-modes)
4. [Safety In The Code](#safety-in-the-code)
5. [Loading Firmware And Going Back To Betaflight](#loading-firmware-and-going-back-to-betaflight)
6. [Build Order](#build-order)

## Overview

* Written in Rust with [Embassy](https://embassy.dev), a toolkit for running Rust on small chips. C only if needed.
* The motor drivers keep their Bluejay firmware. My firmware sends them speed commands.
* The flight logic has no hardware code, so the same code runs on the drone, in tests on the laptop and in a simulator.

| Part | Job |
| --- | --- |
| `fc-core` | The flight logic: cleans up sensor readings, works out the drone's angle, reads the stick messages, decides the motor speeds, and handles arming and the failsafe. No hardware code |
| `fc-firmware` | Runs on the board. Talks to the motion sensor, motors, receiver, battery sensor, log memory and video text chip. Uses `fc-core` |
| `sim` | Runs `fc-core` with a simple model of the drone's physics, on the laptop and in the browser. Replays real flight logs |
| `goggles` | Later: firmware for the Raspberry Pi Pico in my goggles |

## The Control Loop

* Runs thousands of times a second.

```mermaid
flowchart LR
    S["1. Read motion<br/>sensor"] --> F["2. Filter<br/>noise"] --> P["3. Compare to<br/>the sticks (PID)"] --> M["4. Work out<br/>4 motor speeds"] --> D["5. Send to<br/>motor drivers"]
    R(["Sticks from<br/>receiver"]) --> P
    FS(["No radio signal<br/>= motors off"]) -.-> D

    classDef step fill:#e2edfb,stroke:#2e6fd8,color:#111
    classDef in fill:#eeeeee,stroke:#333,color:#111
    class S,F,P,M,D step
    class R,FS in
```

1. **Read:** get how fast the drone is rotating from the motion sensor.
2. **Filter:** remove the false readings caused by motor and frame vibration.
3. **Compare (PID):** compare how the drone is rotating with how the sticks want it to rotate, and work out a correction. PID is the standard math for this. It looks at how big the error is, how long it has lasted and how fast it is changing.
4. **Mix:** combine the throttle with the tilt and turn corrections to get 4 motor speeds.
5. **Send:** send the speeds to the motor drivers.

## Flight Modes

| Mode | Sticks control | Used for |
| --- | --- | --- |
| Angle | How far the drone tilts. It levels itself when the sticks are centered | First flights |
| Acro | How fast the drone rotates. It does not level itself | Speed and normal FPV flying |

## Safety In The Code

* **Arming:** the motors only spin after a switch is flipped with the throttle low.
* **Failsafe:** if the radio signal stops for a moment, the motors stop.
* **USB:** the drone won't arm while USB is connected.

## Loading Firmware And Going Back To Betaflight

* New firmware is loaded over USB. The chip has a built-in loading mode for this, so no extra tool is needed.
* If the board has debug contacts (SWD pads), a Raspberry Pi Pico can connect to them. That lets me pause the code, step through it and read messages.
* BetaFPV's original firmware file is kept, so the board can always go back to Betaflight.

## Build Order

1. Blink an LED and print over USB.
2. Read the motion sensor.
3. Read the sticks from the receiver.
4. Read the battery voltage.
5. Spin the motors, props off.
6. Arming and failsafe.
7. Flight logging.
8. The control loop, then first hover.
9. Later: text on the video, changing the video channel, sending drone data back to the controller, filtering out motor vibration.
