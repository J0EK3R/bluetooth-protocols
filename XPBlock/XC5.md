# XPBlock XC5 – Hardware

> Source: own photos of the opened receiver (section 3). There is no radio documentation, no BrickController2 support and no capture for this device yet; everything below is read from the board markings, part functions are interpretations unless stated otherwise.
> Last updated: 2026-11-27

<img src="img/xc5_board_front.png" alt="XPBlock XC5 board JM060RX V2.1" height="180">

*Image: own photo (front of the board, background removed).*

## 1. Overview

The XPBlock XC5 is a battery-powered receiver for building bricks with six motor outputs (`A` … `F`), a push button, a Micro-USB charging socket and a small LiPo pack. **The radio protocol is not known yet** (BLE advertising, GATT or a proprietary 2.4 GHz link such as XN297L is all possible); this document only records the hardware so that a later analysis can start from it.

The board is similar to the Mould King [MK6.0 board](../MouldKing/MK6.0.md#82-board-lid-removed): same six outputs with two 3-pin headers each, same kind of battery cable. The board label `JM060RX` resembles the MK6.0 label `JM6.0R`; this is an observation only and may mean that the same designer or manufacturer made both boards.

## 2. Board

| Property | Value |
|---|---|
| Board name | `JM060RX V2.1` (silkscreen, left edge, front) |
| Outputs | silkscreen `A` … `F` (`E`, `C`, `A` along the top edge, `F`, `D`, `B` along the bottom edge); each output has two 3-pin headers (6 pins per output, 12 headers in total), pin assignment not determined |
| Controller / RF | not identified; probably `CP2303C` (see 2.1) next to the crystal and the `ANT` pad |
| Crystal | 24.000 MHz (SMD, marking `24.000` / `MHz`) |
| Antenna | round `ANT` pad at the left end (wire or external antenna, probable) |
| Motor drivers | 6 x `MX6208` / `313ABH`, SOP-8, one per output (probable: H-bridge motor drivers) |
| Memory | `24C64` / `2306`, SOP-8 (probable: I²C EEPROM, 64 kbit) |
| User interface | push button and 2 SMD LEDs (probable: one left of the `CP2303C`, one next to the `BAT` pads) |
| Charging | Micro-USB socket at the right end, SOT-23 parts and a 14-pin IC next to it (probable: charge and power section) |
| Battery | 3 pads in a row, silkscreen `BAT`; blue LiPo pack with red / white / black wires, soldered from the back (see 2.2) |
| Back side | no components; solder joints of the headers, traces, 2 mounting holes, 2 bare tinned rectangles and the test pads `GND`, `3V6`, `TCE` |

### 2.1 Components (front)

| Marking | Package | Function (interpretation) |
|---|---|---|
| `CP2303C` / `C006484` / `2125` | SSOP-24 (12 pins per side) | unknown. Placed next to the crystal and the `ANT` pad, so possibly the RF controller; not confirmed. The `2125` is probably a date code (year 2021, week 25) |
| `24C64` / `2306` | SOP-8 | probable I²C EEPROM, 64 kbit (`2306` probably date code, 2023 week 6) |
| 24.000 MHz | SMD crystal, 4 pads | reference clock |
| 6 x `MX6208` / `313ABH` | SOP-8 | probable motor driver, one per output. Four sit in two pairs on the left, two are rotated by 90° and stacked in the center (so the pair shows 8 pads per column) |
| (no readable marking) | SOP-14 (7 pins per side), right of the center | unknown, probably the MCU or a power / charge IC |
| `A18E5` (4x, two of them partly unreadable), `A21E…` (2x), `H13…` (left of `F`, not fully readable) | SOT-23 | unknown, probably transistors or small ICs of the power section |
| `S4` (2x) | SOD-123 style, next to the button and at the bottom right | probably Schottky diodes |
| `R010` (probable reading, rotated; marking not fully readable) | large SMD resistor, between the `C` and `A` headers, orange end caps | probably a 10 mΩ current-sense resistor |
| `102`, `101`, `100`, `222`, `3R3`, `01C` ... | 0603 / 0805 | resistors (marking = value code) |
| push button, Micro-USB socket | | user interface, charging |

### 2.2 Back and battery

The back carries only solder joints and traces. The labelled test pads are `GND` (left), `3V6` (below it) and `TCE` (top center); two bare tinned rectangles are also visible. The battery cable has three wires, red, white and black, soldered to three pads at the right end of the board; the white wire runs next to a partly hidden `3.7…` mark and the black wire ends at a pad marked `…0V`. Interpretation, not verified: as on the [MK6.0](../MouldKing/MK6.0.md#82-board-lid-removed), red = `B+`, white = middle tap (`3.7V`), black = `B-`. The pack is a blue shrink-wrapped LiPo; no voltage or capacity marking is readable on the photo.

## 3. Photos

<table>
<tr><td align="center" valign="top"><img src="img/xc5_board_front.png" alt="Front (component side) of the XC5 board JM060RX V2.1" width="520"></td><td align="center" valign="top"><img src="img/xc5_board_back.png" alt="Back of the XC5 board with the LiPo pack attached" width="520"></td></tr>
</table>

*Front (left, component side) and back with the battery attached (right). Front: the output headers `E`, `C`, `A` (top) and `F`, `D`, `B` (bottom), `BAT` pads, Micro-USB socket and push button at the right end, `CP2303C`, `24C64`, the crystal and `ANT` at the left end, six `MX6208` in the middle, silkscreen `JM060RX` / `V2.1`. Back: pads of the headers, test pads `GND`, `3V6`, `TCE`, battery wires. Own photos.*

<table>
<tr><td align="center" valign="top"><img src="img/xc5_chip_left.jpg" alt="Close-up of the left half of the XC5 board" width="520"></td><td align="center" valign="top"><img src="img/xc5_chip_right.jpg" alt="Close-up of the right half of the XC5 board" width="520"></td></tr>
</table>

*Close-ups of the left half (left: `CP2303C`, `24C64`, crystal, `ANT`, four `MX6208`) and the right half (right: two rotated `MX6208`, SOP-14 without readable marking, SOT-23 parts `A18E5` / `A21E…`, `S4` diodes, `BAT` pads, push button, Micro-USB socket, the `R010` resistor). Own photos.*

## 4. Open questions

- Radio protocol: BLE advertising, GATT or a proprietary 2.4 GHz link (XN297L-compatible?); no capture and no app support known.
- Identity and function of the `CP2303C` (RF controller or something else) and of the unmarked SOP-14.
- Meaning of the `A18E5`, `A21E…` and `H13…` SOT-23 parts.
- Pin assignment of the output headers and of the three `BAT` pads (red / white / black wires).
- Battery voltage and capacity (no marking readable); meaning of the `3V6` and `TCE` test pads.
- Whether the relationship to the Mould King MK6.0 board (label `JM6.0R`) is more than a similar name.
