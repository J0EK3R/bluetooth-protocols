# Mecanum Chassis – Hardware

> Source: own photos of the closed housing (section 2). There is no radio documentation, no BrickController2 support and no capture for this device yet; part functions are interpretations of what is visible unless stated otherwise.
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

## 3. Remote control (open)

The chassis comes with its own remote control. Planned measurements:

1. Identify the radio type: check with the [nRF Sniffer for Bluetooth LE](../Tools/nrf-sniffer-ble/README.md) whether the
   remote or the chassis sends BLE advertising; otherwise search the 2.4 GHz band with the
   [XN297L sniffer](../Tools/xn297l-sniffer/README.md).
2. Record binding / power-on of the remote and the chassis.
3. Record each control element on its own (sticks, buttons) to map telegram bytes to functions and to ports `A` … `D`.

Results will be added here (or in a separate `Mecanum-Remote.md`), following the [reverse engineering guide](../Tools/Reverse-Engineering-Guide.md).
