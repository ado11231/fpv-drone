# Roadmap

* The plan from a box of parts to a fast drone running my own firmware.
* Each phase has a "done when" line. A phase is not done until that line is true.

## Contents

1. [Phases](#phases)
2. [Where I Am](#where-i-am)
3. [Phase Details](#phase-details)
4. [Rules](#rules)
5. [Timeline](#timeline)

## Phases

```mermaid
flowchart LR
    P0["0 · Prep<br/>license, reading"]
    P1["1 · Build<br/>fly on Betaflight"]
    P2["2 · Desk tests<br/>my firmware, props off"]
    P3["3 · Hover<br/>on my firmware"]
    P4["4 · Speed<br/>vs Betaflight"]
    P5["5 · Goggles<br/>+ screen text"]

    P0 --> P1 --> P2 --> P3 --> P4 --> P5

    classDef p fill:#e2edfb,stroke:#2e6fd8,color:#111
    classDef goal fill:#fff0d9,stroke:#d68910,color:#111
    class P0,P1,P2,P5 p
    class P3,P4 goal
```

* Orange: Phase 3 is the minimum finished project. Phase 4 is the full goal.

## Where I Am

* **2026-12-23:** all parts in hand except the GetFPV box (batteries, frame, charger), which is on the way. weBLEEDfpv sent a free spare frame.
* No code yet.

| Next up | Phase |
| --- | --- |
| Plug the board into the laptop and check it works | 1 |
| Save the board's original settings | 1 |
| Solder the motor plugs and battery cable | 1 |
| Book the ham radio license exam | 0 |

## Phase Details

### Phase 0: Prep

* Study for and book the **ham radio Technician license** exam. The license is required to use the drone's video transmitter at full power.
* Read up on Embassy (the Rust framework I will use) and how the receiver and motor signals work.
* **Done when:** the exam is booked.

### Phase 1: Build And Fly On Betaflight

* Betaflight is the firmware the board ships with. Flying on it first proves the hardware works before my code is involved.
* Steps: check the board over USB, save its original settings, solder, put the drone together, pair the controller, test that the motors stop when the controller is turned off, then first flights.
* Record flight logs to compare with my firmware later.
* **Done when:** it flies reliably on Betaflight, and the original settings are saved in `docs/stock-config.txt`.

### Phase 2: My Firmware On The Desk (Props Off)

* Build the firmware one piece at a time, testing each before the next:
  1. Blink an LED.
  2. Print messages to the laptop over USB.
  3. Read the motion sensor.
  4. Read the stick positions from the receiver.
  5. Read the battery voltage.
  6. Spin the motors.
  7. Arming switch, and motors stop when the radio signal is lost.
  8. Save flight logs to the board's memory.
* At the same time, write the flight logic and the simulator on the laptop, with tests.
* **Done when:** the motors respond to the sticks with props off, turning the controller off stops them, and a saved log can be read on the laptop.

### Phase 3: First Hover

* Tune the flight logic in the simulator first.
* Then short, low hovers indoors with self-leveling on, then without it.
* Play every real flight log back through the flight logic on the laptop. Every crash becomes a test.
* **Done when:** it hovers and flies gently on my firmware. **Minimum finished project.**

### Phase 4: Speed And Video

* Make it faster: compare the 1811 props with the 45 mm props, add my printed canopy, tilt the camera more.
* Filter out motor vibration from the motion sensor, so it stays smooth at full throttle.
* Watch the camera video on a small screen, using a video receiver (later reused in the goggles).
* Fly the same drone on Betaflight and on my firmware, and compare how they handle, how much noise they see, how fast the code runs and the top speed.
* **Done when:** top speed is measured and the comparison is published. **Full goal.**

### Phase 5: Goggles And On-Screen Text

* 3D printed goggles: a video receiver, a screen and a Raspberry Pi Pico running my Rust code.
* My firmware draws text on the video: battery, timer, flight mode and warnings.
* **Done when:** a full flight through the goggles, on my firmware.

## Rules

* **One new thing at a time.** Hardware works on Betaflight before my firmware runs on it.
* **Props off** for all desk tests. The loss-of-signal stop is tested before any flight.
* **Simulator before real flights.** New flight code flies in the simulator first.
* **Every claim gets a measurement.** See [Testing and proof](architecture.md#testing-and-proof).
* **Every test gets a report** in [`flight-tests/`](flight-tests/README.md).

## Timeline

* Guesses, working part-time around school.

| Milestone | Rough time |
| --- | --- |
| Flying on Betaflight | 1 to 2 weekends after the parts arrive |
| Hovering on my firmware | 2 to 4 months |
| Speed comparison published | 1 to 2 more months |
