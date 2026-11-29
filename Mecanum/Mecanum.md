# Mecanum Chassis – Hardware

> Source: own photos of the closed and the opened housing (sections 2 and 3). There is no radio documentation, no BrickController2 support and no capture for this device yet; part functions are interpretations of what is visible unless stated otherwise.
> Last updated: 2026-11-29

<img src="img/mecanum_housing_top.jpg" alt="Mecanum chassis, top view" height="180">

*Image: own photo.*

## 1. Overview

The Mecanum chassis is a brick-built drive base: a light-grey housing with studs on top, four built-in motors with orange
cross-axle outputs at the four corners (intended for mecanum wheels), a USB-C charging socket, an ON/OFF switch and a
battery compartment on the bottom. It is controlled by its own 2.4 GHz remote control.

**The radio protocol is not known yet** (BLE advertising, GATT or a proprietary 2.4 GHz link such as
[XN297L](../Chips/XN297L.md) are all possible). This document records the hardware; the remote control will be
captured next (see section 3).

## 2. Housing

Own photos; the description is an interpretation of what is visible. Dimensions are counted in studs (1 stud = 8 mm)
and are approximate.

<table>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_top.jpg" alt="Top view of the Mecanum chassis" width="600"></td></tr>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_side.jpg" alt="Long side of the Mecanum chassis with USB-C socket and two orange axle outputs" width="600"></td></tr>
<tr><td align="center" valign="top" colspan="2"><img src="img/mecanum_housing_bottom.jpg" alt="Bottom of the Mecanum chassis with port letters A to D and ON/OFF switch" width="600"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_housing_end.jpg" alt="End face of the Mecanum chassis" width="300"></td><td align="center" valign="top"><img src="img/mecanum_housing_end2.jpg" alt="End face of the Mecanum chassis (second photo)" width="300"></td></tr>
</table>

*Top view, long side, bottom and end faces. Own photos, cropped.*

| Property | Value |
|---|---|
| Footprint | about 15 x 8 studs (≈ 120 x 64 mm), counted on the top view |
| Top | stepped stud surface: a raised centre plate (10 x 2 studs front and back, 11 x 4 studs in the middle), lower corner plates with 3 x 2 studs each |
| Connectors (top) | 2 rectangular sockets with metal contacts at one end, next to 4 flat round elements (buttons or plain antistuds – not determined); function unknown (probable: extension outputs, e.g. lights) |
| Sound | a ring of small holes near the other end of the top (probable: speaker or buzzer opening) |
| Motor outputs | 4 orange cross-axle outputs, one at each corner, in dark-grey Technic blocks (2 pin holes and 1 axle hole each); bottom marks `A`, `B` (one end) and `C`, `D` (other end) next to them |
| Charging | USB-C socket in the middle of one long side, moulded text `5V1A` and a symbol next to it |
| Switch | slide switch on the bottom, marks `ON` / `OFF` |
| Battery | large central cover on the bottom with 2 screws (probable: battery compartment or built-in pack) |
| Marks | `CE` and WEEE (crossed-out wheelie bin) on the bottom |
| Technic holes | long side: row of pin and axle holes; end faces: dark-grey cross-shaped Technic block (3 pin holes vertical, 2 axle holes horizontal) |

Port assignment of `A` … `D` to the wheels (front/rear, left/right) and the motor direction per port have not been determined yet.

## 3. Inside

The housing opens into a top shell and a bottom shell. Own photo of the opened chassis and close-ups; the
description is an interpretation of what is visible.

<table>
<tr><td align="center" valign="top" rowspan="2"><img src="img/mecanum_housing_open.jpg" alt="Opened chassis: top shell with receiver module (left), bottom shell with four motors, main board and battery (right)" width="350"></td><td align="center" valign="top"><img src="img/mecanum_rx_module.jpg" alt="Receiver module JF-LK03B with pads VIN, GND, DAT" width="250"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_board_main.jpg" alt="Main board with four 2-pin motor connectors" width="250"></td></tr>
</table>

*Opened chassis (left: top shell, right: bottom shell), receiver module and main board. Own photos, cropped.*

<img src="img/mecanum_battery.jpg" alt="Cylindrical Li-ion cell" height="200">

*Battery cell. Own photo, cropped.*

| Part | Observation |
|---|---|
| Receiver module | separate small board **`JF-LK03B`** screwed into the top shell, 3 wired pads `VIN`, `GND`, `DAT` (red / black / white wires to the main board); a short bent wire across the board (probable: antenna); the IC sits on the hidden side. The name matches the remote board `JF-LK03T-2.4G` ([Mecanum-Remote.md](Mecanum-Remote.md)) – probable: `T` = transmitter, `B` = receiver of the same set |
| Main board | in the middle of the bottom shell between the motors, held by 2 screws; partly readable silkscreen `…K…2.4G…` and the letters `B`, `A`; 4 white 2-pin connectors, one per motor (red / black wires), an electrolytic capacitor; the IC side is covered by the wires and has not been inspected |
| Motors | 4 small DC motors, one per corner, each in a black gearbox housing that ends in the orange axle output |
| Battery | 1 cylindrical Li-ion cell, held by a foam ring; label partly readable: `Cylindrical Lithium-ion`, `Model:18500 900mAh` (probable reading), the rest is covered |
| Switch | orange part next to the lower-left gearbox (probable: the ON/OFF slide switch seen from inside) |
| Top shell | round mount with a ring of holes under the sound holes of the top (probable: speaker mount; no speaker visible in it) |

**Consequence for the analysis:** the radio part is a separate module that hands its result to the main board over a
single data line `DAT`. Besides the radio capture, this line can be recorded with a logic analyzer (`DAT` against
`GND`) to see what the receiver delivers per button press – see [Mecanum-Remote.md §5](Mecanum-Remote.md#5-planned-measurements).

## 4. Remote control

The chassis comes with its own 2.4 GHz handset (board `JF-LK03T-2.4G`, 2 x AAA, two cross pads for ports `A` … `D`); the matching receiver module `JF-LK03B` sits in the chassis (section 3).
Hardware and the plan for the captures: [Mecanum-Remote.md](Mecanum-Remote.md).
