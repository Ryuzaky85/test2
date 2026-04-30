# Pico W Keypad-to-LED Controller

A Raspberry Pi Pico W project that reads a 4x4 matrix keypad and controls 12 LEDs. The firmware logic is preserved from the provided source: each key maps to one LED or a group action.

## Repository Structure

- `src/main.cpp` - main firmware source (original control logic preserved)
- `include/` - reserved for headers and future abstraction layers
- `docs/wiring.md` - wiring, GPIO map, and parts list
- `docs/architecture.md` - firmware architecture and behavior mapping
- `CMakeLists.txt` - Pico SDK project scaffold

## Features

- 4x4 keypad scanning using the `Keypad` API
- Individual LED activation for keys `1..8` and `A..D`
- Group control:
  - `9` turns ON LEDs `1..8`
  - `0` turns OFF LEDs `1..8`
  - `*` turns ON LEDs `A..D`
  - `#` turns OFF LEDs `A..D`
- 10 ms loop delay for stable polling

## Hardware Summary

- Board: Raspberry Pi Pico / Pico W (RP2040)
- Input: 4x4 membrane keypad
- Output: 12 LEDs (8 blue + 4 red), each with 220 Ω resistor
- Additional pull-ups: four 1 kΩ resistors on keypad row lines to 3V3

See [`docs/wiring.md`](docs/wiring.md) for full mapping.

## Build and Flash (Real Hardware)

> Important: The source uses Arduino-style APIs (`setup()`, `loop()`, `digitalWrite`, `Keypad`).
> The repository keeps logic unchanged and documents structure; for direct compilation, use either:
> 1) an Arduino core flow (recommended for unchanged source), or
> 2) a Pico SDK port layer.

### Option A: Arduino IDE / Arduino-Pico (recommended)

1. Install Arduino IDE.
2. Add Pico boards package (`arduino-pico` / RP2040 support).
3. Install the `Keypad` library.
4. Open `src/main.cpp` content as the sketch source.
5. Select **Raspberry Pi Pico W** board.
6. Hold **BOOTSEL**, plug USB, then upload.

### Option B: Pico SDK scaffold (advanced)

1. Install Pico SDK toolchain.
2. Provide `pico_sdk_import.cmake` and set `PICO_SDK_PATH`.
3. Add compatibility wrappers or port code away from Arduino-only calls.
4. Configure and build:
   ```bash
   mkdir -p build && cd build
   cmake ..
   make -j
   ```
5. Copy generated `.uf2` to mounted `RPI-RP2` drive.

## Run in Wokwi

1. Create a new **Raspberry Pi Pico** project in Wokwi.
2. Paste the provided `diagram.json` into Wokwi's diagram file.
3. Use firmware source from `src/main.cpp`.
4. Start simulation and press keypad buttons to observe LED behavior.

## Wi-Fi Note

Although the target board is Pico W, this project does not use Wi-Fi APIs. No credentials are required or stored.

## Self-Review Notes

- Kept control logic byte-for-byte equivalent in behavior.
- Added only project scaffolding and documentation.
- Explicitly documented compile-path caveat due to Arduino `Keypad` dependency.
