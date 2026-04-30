# Firmware Architecture

## Overview

The firmware is a single-module, event-polling loop:

1. `setup()` configures all LED GPIOs as outputs and initializes them LOW.
2. `loop()` polls keypad state (`keypad.getKey()`).
3. If a key is detected, a `switch` statement applies LED actions.
4. The loop sleeps for 10 ms (`delay(10)`).

## Module and Data Layout

- `keys[4][4]`: keypad character map.
- `ledPins[12]`: GPIO assignment for each logical LED output.
- `rowPins[4]` / `colPins[4]`: keypad matrix wiring.
- `Keypad keypad`: keypad driver instance.

## Behavior Mapping

### Numeric group 1..8

- `1`..`8`: turn ON corresponding LED indices 0..7.
- `9`: turn ON LED indices 0..7.
- `0`: turn OFF LED indices 0..7.

### Alpha group A..D

- `A`..`D`: turn ON LED indices 8..11.
- `*`: turn ON LED indices 8..11.
- `#`: turn OFF LED indices 8..11.

## Notes on Preservation

- Core logic and key-action mapping are intentionally unchanged.
- No debounce redesign or architectural refactor was introduced.
- No Wi-Fi stack integration was added to avoid behavior changes.

## Portability Notes

The source uses Arduino conventions (`setup/loop`, `Keypad`, `digitalWrite`).
For strict Pico SDK environments, add an adaptation layer or port APIs while keeping switch-case behavior identical.
