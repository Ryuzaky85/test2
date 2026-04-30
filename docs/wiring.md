# Wiring and GPIO Mapping

## Components (from `diagram.json`)

- 1x Raspberry Pi Pico / Pico W (`wokwi-pi-pico`)
- 1x 4x4 membrane keypad (`wokwi-membrane-keypad`)
- 12x LEDs
  - 8x blue (`led1..led8`, labels `8..1`)
  - 4x red (`led9..led12`, labels `A..D`)
- 12x LED current-limiting resistors (220 Ω, `r1..r12`)
- 4x keypad row pull-up resistors (1 kΩ, `rp1..rp4`)

## Keypad Connections

| Keypad Pin | Pico GPIO |
|---|---|
| C1 | GP19 |
| C2 | GP18 |
| C3 | GP17 |
| C4 | GP16 |
| R1 | GP26 |
| R2 | GP22 |
| R3 | GP21 |
| R4 | GP20 |

### Pull-up Network

- R1, R2, R3, R4 row lines are each connected through 1 kΩ resistors to 3V3.
- This creates external pull-ups for row sensing stability.

## LED Connections

All LED cathodes connect to Pico GND. Each LED anode is driven from a GPIO through a 220 Ω resistor.

| Logical LED Index (`ledPins[]`) | Label in Diagram | Pico GPIO |
|---|---|---|
| 0 | 1 | GP11 |
| 1 | 2 | GP10 |
| 2 | 3 | GP9 |
| 3 | 4 | GP8 |
| 4 | 5 | GP7 |
| 5 | 6 | GP6 |
| 6 | 7 | GP5 |
| 7 | 8 | GP4 |
| 8 | A | GP3 |
| 9 | B | GP2 |
| 10 | C | GP28 |
| 11 | D | GP27 |

## Power and Ground

- Common ground ties all LED cathodes to Pico GND.
- Pico 3V3 feeds keypad row pull-up resistor chain.

## Assumptions

- The board type in diagram is `wokwi-pi-pico`; this documentation targets Pico W compatibility since GPIO mapping is identical for these pins.
- LED labels in Wokwi are presentation labels; firmware mapping follows `ledPins[]` order.
