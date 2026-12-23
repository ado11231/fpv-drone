# Board

* What is on the flight board, how it connects to the main chip, and which motor goes where.
* The code that runs on it: [firmware](firmware.md).

## Contents

1. [Inside The Board](#inside-the-board)
2. [Board Pins](#board-pins)
3. [Motor Layout](#motor-layout)

## Inside The Board

```mermaid
flowchart LR
    BAT(["Battery 1S"])
    RADIO(["T8L radio"])
    CAM(["Camera"])

    subgraph AIO["Matrix 1S 5IN1 II"]
        direction TB
        RX["Receiver"]
        MCU["Main chip<br/>(STM32G473)"]
        IMU["Motion sensor"]
        ESC["4 motor drivers"]
        OSD["Text on video"]
        VTX["Video transmitter"]
        REG["Voltage<br/>regulators"]
    end

    MOT(["4 motors"])

    RADIO -. "2.4 GHz" .-> RX
    RX -->|"stick positions"| MCU
    IMU -->|"rotation"| MCU
    MCU -->|"motor speeds"| ESC --> MOT
    CAM --> OSD --> VTX
    MCU -->|"text"| OSD
    BAT --> ESC
    BAT --> REG --> MCU

    classDef chip fill:#e2edfb,stroke:#2e6fd8,color:#111
    classDef power fill:#fde4e1,stroke:#c0392b,color:#111
    classDef part fill:#eeeeee,stroke:#333,color:#111
    class RX,MCU,IMU,OSD,VTX chip
    class ESC,REG power
    class BAT,RADIO,CAM,MOT part
    style AIO fill:none,stroke:#888
```

* Everything inside the box is already connected on the board.
* The voltage regulators turn battery power into the steady voltage the chips need.
* I solder only the 4 motor plugs and the battery lead. The motors and the camera plug in.
* These names show up in the code, in Betaflight and in the pin table below:

| Term | Plain meaning |
| --- | --- |
| Flight controller | The main chip and the firmware on it. The chip here is an STM32G473 |
| Gyro and accelerometer | The two halves of the motion sensor. The gyro measures how fast the drone rotates. The accelerometer helps work out which way is down |
| ESC | Motor driver. It turns a speed command into power for one motor. It runs its own firmware, called Bluejay, which I keep |
| CRSF | The message format the receiver uses to send stick positions to the flight controller |
| DShot | The digital signal that tells each motor driver how fast to spin |
| SPI, UART | Two common ways chips talk to each other on a board |
| OSD | Text drawn on top of the video: battery, timer, warnings |
| VTX | Video transmitter. Sends the camera picture to a screen or goggles |

* **Battery:** 4.35 V full, about 3.3 V empty while flying. Land at about 3.5 V.

## Board Pins

* **Not confirmed yet.** These are the wires inside the board that connect each part to the main chip. They come from Betaflight's closest board file ([BETAFPVG473_V3](https://github.com/betaflight/config/blob/master/configs/BEFH/BETAFPVG473_V3/config.h)). Shops name the board `BETAFPVG473_V2`.
* The real pins come from my board's original settings, saved to `docs/stock-config.txt` before I load any of my own firmware. This table gets corrected from it.

| What | Connection | Notes |
| --- | --- | --- |
| Motion sensor | SPI1: PA5, PA6, PA7, select pin PC14 | Different batches use different sensor chips. The firmware checks which one it is at startup |
| Sensor rotation | Board is turned 45 degrees in the frame | The firmware corrects for the turn |
| Motors 1 to 4 | PB0, PB1, PB6, PB9 | Speed commands (DShot) |
| Receiver | UART3: PB10, PB11 | Shops list UART3 for the receiver |
| Video transmitter control | UART2 | Channel and power |
| Video text chip (AT7456E) | SPI2: PB12 to PB15 | Draws the OSD |
| Log memory (16 MB) | SPI3: PB3 to PB5, select pin PC13 | Flight logs. Betaflight calls this the blackbox |
| Battery voltage | PA4 | To be checked against my multimeter |
| Battery current | PA0 | How much current the drone is drawing |
| Video transmitter power switch | PA13 | If the board has it, it can turn the transmitter fully off |
| LEDs, beeper | PC6, PC4, PA8 | |
| Spare connections | UART1, UART4 | Free for later add-ons |

## Motor Layout

```
        FRONT
   M4 ●       ● M2
  (CW)  \   /  (CCW)
         [FC]
  (CCW) /   \  (CW)
   M3 ●       ● M1
        BACK
```

* CW is clockwise, CCW is counterclockwise. FC is the flight controller.
* Motor numbers follow Betaflight. The drawing shows "props in", where the front props spin in toward the camera. Many whoops fly "props out", with every direction reversed. I keep whatever the original settings use.
* Which plug drives which corner, and which way each motor spins, is checked and set in software. Nothing gets re-soldered.
