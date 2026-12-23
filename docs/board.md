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

* These are the wires inside the board that connect each part to the main chip.
* Read from my own board on 2026-12-23, before any changes. Short version: [stock-config.txt](stock-config.txt). Every setting: [stock-config-full.txt](stock-config-full.txt).
* The board calls itself `BETAFPVG473_V2` and shipped with Betaflight 2026.6.0-alpha.

| What | Connection | Notes |
| --- | --- | --- |
| Motion sensor (BMI270) | SPI1: PA5, PA6, PA7, select pin PC14, data ready pin PC15 | Data ready tells the chip a new reading is waiting |
| Sensor rotation | Turned -135 degrees | The firmware corrects for the turn |
| Motors 1 to 4 | PB0, PB1, PC6, PA4 | Speed commands (DShot300). The motor drivers also report motor speed back |
| Receiver | UART3: PB10, PB11 | Stick positions (CRSF) |
| Video transmitter control | UART2: PA2, PA3 | Channel and power |
| Video text chip (MAX7456 type) | SPI2: PB13, PB14, PB15, select pin PB12 | Draws the OSD |
| Log memory (16 MB) | SPI3: PB3, PB4, PB5, select pin PC13 | Flight logs. Betaflight calls this the blackbox |
| Battery voltage | PA0 | To be checked against my multimeter |
| Battery current | PA1 | How much current the drone is drawing |
| LEDs | PB6, PC4 | |
| LED strip | PB2 | Not used |
| Beeper | PA8 | Not used |
| Spare connections | UART1: PA9, PA10. UART4: PC10, PC11 | Free for later add-ons |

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
* Motor numbers follow Betaflight. The drawing shows "props in", where the front props spin in toward the camera. Many whoops fly "props out", with every direction reversed. My board is set to props in, and I keep that.
* Which plug drives which corner, and which way each motor spins, is checked and set in software. Nothing gets re-soldered.
