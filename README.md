# fpv-drone

A 75 mm FPV drone running my own flight firmware, written from scratch in Rust. The goal is 40 to 50 mph.

<p align="center">
  <img src="docs/photos/front.jpg" alt="Front of the drone" width="42%">
  <img src="docs/photos/underside.jpg" alt="Underside of the drone" width="42%">
</p>

## Setup

Install [Rust](https://rustup.rs).

Add support for the drone's chip (STM32G473):

```sh
rustup target add thumbv7em-none-eabihf
```

Build the firmware:

```sh
cd firmware/fc-firmware
cargo build --release
```

The firmware only blinks an LED so far. It builds, but has not run on the drone yet.

## Documentation

* [Architecture](docs/architecture.md)
* [Board](docs/board.md)
* [Firmware](docs/firmware.md)
* [Roadmap](docs/roadmap.md)
* [Parts list](docs/full-parts-list.md)
* [Flight tests](docs/flight-tests/README.md)
