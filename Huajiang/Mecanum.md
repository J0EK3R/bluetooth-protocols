# Huajiang Mecanum Chassis – Hardware

> Source: own reading of the label on the shipping box (section 1.1); the assembly and operation manual linked from the box ([Mecanum-Manual.md](Mecanum-Manual.md), section 1.2); own photos of the closed and the opened housing (sections 2 and 3); captures of the remote control 2026-12-01 / 2026-12-02 ([Mecanum-Remote.md §5](Mecanum-Remote.md#5-radio-parameters-measured)). There is no radio documentation and no BrickController2 support for this device; part functions are interpretations of what is visible unless stated otherwise.
> Status: **analysis closed** (2026-12-02), see section 1.
> Last updated: 2026-12-02

<img src="img/mecanum_housing_top.png" alt="Mecanum chassis, top view" height="180">

*Image: own photo (background removed).*

<img src="img/mecanum_render.png" alt="Mecanum chassis (own 3D render, top view)" height="160"> <img src="img/mecanum_render_iso.png" alt="Mecanum chassis (own 3D render, 3/4 view)" height="160">

*Own 3D renders (`img/mecanum_render.png` top view, `img/mecanum_render_iso.png` standard 3/4 view; parametric model of the closed housing built from the housing photos below, no wheels, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mecanum" target="_blank" rel="noopener">3D view</a>

## 1. Overview

The Huajiang Mecanum chassis is a brick-built drive base: a light-grey housing with studs on top, four built-in motors with orange
cross-axle outputs at the four corners (intended for mecanum wheels), a USB-C charging socket, an ON/OFF switch and a
battery compartment on the bottom. It is controlled by its own 2.4 GHz remote control.

**Radio link (measured, [Mecanum-Remote.md §5](Mecanum-Remote.md#5-radio-parameters-measured)):** not BLE, but a
proprietary 2.4 GHz link on 2408 / 2424 / 2440 / 2456 MHz; the remote transmits continuously, most likely at
250 kbps GFSK (inferred, not confirmed). About 2 s after the chassis is switched on remote and chassis link up (both
LEDs steady green, changed burst timing); the link is probably bidirectional. No valid XN297L / nRF24 frame was
found, so address and telegram layout are unknown.

**Status: closed.** Control from BrickController2 / via BLE advertising is not feasible – BLE radios offer no
250 kbps GFSK, the chassis appears to acknowledge and the frame format is unknown
([conclusion](Mecanum-Remote.md#6-conclusion)). The analysis could only be reopened with a 2.4 GHz SDR or an
identification of the radio chip. This document records the hardware.

### 1.1 Product label

Own reading of the sticker on the shipping box (only the product data; contact data, representative addresses and
barcode numbers are left out):

| Field | Label text |
|---|---|
| Item | "Technical MOC EVA Mecanum Wheels 4WD electric building block RC Vehicle Universal everydirectional Tires EVA Educational Toys" |
| Color | "RC Mecanum" |
| Manufacturer | **Guangzhou Huajiang Technology Co., Ltd**, Nansha District, Guangzhou, Guangdong, China |
| Product name | "BUILDING BLOCK" |
| Model No. | `ZY-WM` (probable reading, the print is blurry) |
| Applicable age | 14+ |
| Manufacture date | 2025/01/01 |
| Marks | CE; an EU representative (EC REP) and a US representative (US REP) are listed; "Made in China" |
| Manual | a second sticker with a QR code labelled "PDF Manual" pointing to <https://share.hj-aiot.com/-rVKV4NatqN> (8-page PDF, mostly images; summary: [Mecanum-Manual.md](Mecanum-Manual.md)) |

The folder name `Huajiang/` follows the manufacturer on this label; the board names `JF-LK0x` (section 3) carry no
manufacturer name.

### 1.2 Motion control (per manual)

Per the manual ([Mecanum-Manual.md §3](Mecanum-Manual.md#3-remote-control-page-8)) the remote does **not** have one
button pair per motor: its two pads send **motion commands** – forward / backward, sideways left / right, diagonal and
rotate – and the four wheels are combined to that motion (mecanum mixing). The mixing is therefore done either in the
chassis or in the remote; which of the two is unknown, because the telegram could not be decoded
([Mecanum-Remote.md §6](Mecanum-Remote.md#6-conclusion)). Consequently the marks `A` … `D` on the bottom of the chassis
(section 2) label the **four motor outputs**, not the buttons `A1` … `D2` of the remote. The letters "A wheel" /
"B wheel" in the manual are a third, unrelated use: they name the two mirror-image mecanum wheel types
([Mecanum-Manual.md §2](Mecanum-Manual.md#2-assembly-pages-4--6)). Not verified by capture.

## 2. Housing

Own photos; the description is an interpretation of what is visible. Dimensions are counted in studs (1 stud = 8 mm)
and are approximate.

<table>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_top.png" alt="Top view of the Mecanum chassis" width="600"></td></tr>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_side.png" alt="Long side of the Mecanum chassis with USB-C socket and two orange axle outputs" width="600"></td></tr>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_bottom.png" alt="Bottom of the Mecanum chassis with port letters A to D and ON/OFF switch" width="600"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_housing_end.png" alt="End face of the Mecanum chassis" width="300"></td><td align="center" valign="top"><img src="img/mecanum_housing_end2.png" alt="End face of the Mecanum chassis (second photo)" width="300"></td></tr>
</table>

*Top view, long side, bottom and end faces. Own photos, background removed.*

| Property | Value |
|---|---|
| Footprint | 16 x 8 studs (≈ 128 x 64 mm), counted on the top view (3 + 10 + 3 stud columns, 8 rows); the two dark end blocks protrude about 2.5 mm, so the silhouette on the long-side photo is about 16.5 studs |
| Height | about 40 mm including studs: corner plates 9 plates (28.8 mm), middle level 11 plates, centre plate one brick higher (38.4 mm), counted on the long-side photo |
| Top | one flat top plane carrying the centre stud plate (10 studs wide, 8 rows, with a 1 x 4 stud notch at the connector end) and, flush with it, the connector band at one end (two PF sockets and flat tiles) and 2 x 4 studs at the other end; lower corner plates with 3 x 2 studs each (top plane confirmed flush on the device) |
| Power Functions outputs (top) | 2 LEGO Power Functions (PF) outputs: two PF sockets with metal contacts on the middle level at one end, next to 4 flat round elements (buttons or plain antistuds – not determined); the wiring behind them is not documented yet |
| Sound | a ring of small holes near the other end of the top (probable: speaker or buzzer opening) |
| Motor outputs | 4 orange cross-axle outputs, one at each corner, in dark-grey Technic blocks (2 x 2 pin holes and 1 axle hole each); bottom marks `A`, `B` (one end) and `C`, `D` (other end) next to them |
| Charging | USB-C socket in the middle of one long side, moulded text `5V1A` and a symbol next to it |
| Switch | slide switch on the bottom, marks `ON` / `OFF` |
| Battery | large central cover on the bottom with 2 screws (probable: battery compartment or built-in pack) |
| Marks | `CE` and WEEE (crossed-out wheelie bin) on the bottom |
| Technic holes | long side: upper row 3 pin holes between 2 axle holes, lower row 4 + 4 pin holes on both sides of the USB-C socket, a keyhole slot with a pin hole in the middle; end faces: dark-grey cross-shaped Technic block (3 pin holes vertical, 2 axle holes horizontal) |

Port assignment of the motor outputs `A` … `D` to the wheels (front/rear, left/right) and the motor direction per port have not been determined yet. The ports are motor outputs; they are not driven one by one from the remote, whose pads send motion commands per the manual (section 1.2).

## 3. Inside

The housing opens into a top shell and a bottom shell. Own photos; part functions are interpretations unless stated
otherwise.

<table>
<tr><td align="center" valign="top"><img src="img/mecanum_housing_open.png" alt="Opened chassis: top shell with the small module JF-LK03B (left), bottom shell with four motors, main board and battery (right)" width="350"></td><td align="center" valign="top"><img src="img/mecanum_housing_bottom_open.png" alt="Bottom shell with the main board JF-LK03R-2.4G and the four motors lifted out" width="180"></td></tr>
</table>

*Opened chassis (left: top shell, right: bottom shell) and the bottom shell with the motors lifted out. Own photos, background removed.*

### 3.1 Overview

| Part | Observation |
|---|---|
| Main board | **`JF-LK03R-2.4G`**, date `2025.04.23` (silkscreen), in the middle of the bottom shell, 2 screws; carries the radio, the motor drivers, the charger and the USB-C socket (see 3.2) |
| Second module | small board **`JF-LK03B`** screwed into the top shell under the sound holes, pads `VIN`, `GND`, `DAT`, connected with red / black / white wires to a 3-pin connector of the main board; a short bent wire across the board; IC on the hidden side (not inspected). Function unknown – probable: sound or light module driven by the main board over `DAT` (it sits at the speaker mount) |
| Motors | 4 small DC motors, one per corner, each in a black gearbox housing ending in the orange axle output; each motor has an orange ceramic capacitor `104` (100 nF) soldered across its terminals (interference suppression); 2-pin connectors on the main board |
| Battery | 1 cylindrical Li-ion cell, held by a foam ring; label partly readable: `Cylindrical Lithium-ion`, `Model:18500 900mAh` (probable reading) |
| Top shell | round mount with a ring of holes under the sound holes of the top (probable: speaker mount; no speaker visible) |

Board family: remote `JF-LK03T-2.4G` (`T` = transmitter, [Mecanum-Remote.md](Mecanum-Remote.md)), chassis main board
`JF-LK03R-2.4G` (`R` = receiver), plus the module `JF-LK03B` – probable reading of the suffixes, not confirmed.

### 3.2 Main board `JF-LK03R-2.4G`

<table>
<tr><td align="center" valign="top" rowspan="2"><img src="img/mecanum_board_front.png" alt="Main board JF-LK03R-2.4G, component side" width="350"></td><td align="center" valign="top"><img src="img/mecanum_chip_drivers.jpg" alt="Close-up: TC4056A, two SA8302, slide switch, HT33" width="250"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_chip_rf.jpg" alt="Close-up: unmarked SOP-16, 24 MHz crystal, USB-C socket" width="250"></td></tr>
</table>

*Main board, component side, and two close-ups. Own photos.*

| Marking | Package | Function (interpretation) |
|---|---|---|
| none (unmarked) | SOP-16 | **radio receiver + controller** (probable): next to the 24 MHz crystal and fed to the PCB meander antenna – the same arrangement as the unmarked SOP-16 on the remote board; not identified |
| `24.000` / `HG.68D` | SMD crystal, 4 pads | 24 MHz reference for the radio chip |
| – | PCB meander antenna | at the board edge next to the USB-C socket |
| [`SA8302`](../Chips/SA8302.md) / `6012` | SOP-16, 2 x | motor drivers (probable: two channels each → 4 motors); Sytatek hexagon logo |
| `TC4056A` / `26077310` | SOP-8 | Li-ion linear charger (TC4056A family); the `122` resistor next to it (1.2 kΩ) is probably the charge-current setting, which fits the `5V1A` mark on the housing |
| `HT33` | SOT-23 | probable: 3.3 V LDO regulator for the radio chip |
| – | USB-C socket | charging input (`5V1A`) |
| – | slide switch | ON/OFF |
| `LED1`, `LED` | SMD LEDs with `101` / `102` series resistors | probable: charge status and power / link indicator |
| `104`, `473`, `472` x 2, `2R2` | SMD resistors | around the radio chip and the USB-C socket (CC pull-downs probable for the `472`s at the USB-C pins) |
| `GND`, `+5V`, `B+` | pads | supply pads; `B+` at the battery side |
| `A`, `B` | silkscreen | next to two of the motor connectors (port assignment of the connectors still to be checked) |

**Consequence for the analysis:** the chassis receives the remote directly on its main board (RF chip + 24 MHz
crystal + PCB antenna), mirroring the remote board. The `DAT` line to the module `JF-LK03B` carries something the
main board sends out (sound / light commands probable), not the radio data. It can still be recorded with a logic
analyzer as a side channel.

## 4. Remote control

The chassis comes with its own 2.4 GHz handset (board `JF-LK03T-2.4G`, 2 x AAA, two cross pads with motion commands `A1` … `D2` per the manual, section 1.2); the matching receiver is the chassis main board `JF-LK03R-2.4G` (section 3.2).
Hardware and measured radio parameters: [Mecanum-Remote.md](Mecanum-Remote.md); runs:
[Mecanum-Capture-Plan.md](Mecanum-Capture-Plan.md); manual: [Mecanum-Manual.md](Mecanum-Manual.md).
