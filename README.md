# fpv-drone

A 75 mm FPV drone running my own flight firmware, written from scratch in Rust. The goal is 40 to 50 mph.

## Setup

* No firmware yet. The build and flash commands get added here with the first working version.

1. Install [Rust](https://rustup.rs).
2. Add support for the drone's chip (STM32G473):

```sh
rustup target add thumbv7em-none-eabihf
```

## Documentation

* [Architecture](docs/architecture.md)
* [Board](docs/board.md)
* [Firmware](docs/firmware.md)
* [Roadmap](docs/roadmap.md)
* [Parts list](docs/full-parts-list.md)
* [Flight tests](docs/flight-tests/README.md)
