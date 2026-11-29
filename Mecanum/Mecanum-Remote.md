# Mecanum Chassis – Remote Control (Hardware)

> Source: own photos of the closed and opened remote control. No capture exists yet; everything below is read from the housing and the board markings, part functions are interpretations unless stated otherwise.
> Last updated: 2026-11-29

<img src="img/mecanum_remote_front.png" alt="Mecanum remote control, front" height="180">

*Image: own photo (background removed).*

<img src="img/mecanum_remote_render.png" alt="Mecanum remote control (own 3D render, front)" height="160"> <img src="img/mecanum_remote_render_iso.png" alt="Mecanum remote control (own 3D render, 3/4 view)" height="160">

*Own 3D renders (`img/mecanum_remote_render.png` front, `img/mecanum_remote_render_iso.png` standard 3/4 view; parametric model of the closed housing built from the remote photos below, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mecanum_remote" target="_blank" rel="noopener">3D view</a>

Chassis: [Mecanum.md](Mecanum.md).

## 1. Overview

A brick-styled handset in white with orange buttons: two cross-shaped button pads (ports `A` / `B` and `C` / `D`),
two square buttons, an ON/OFF slide switch and two AAA cells. The board is labelled **`JF-LK03T-2.4G`** and carries a
single 16-pin IC, a **24.000 MHz** crystal and a PCB meander antenna, i.e. a 2.4 GHz transmitter. The radio protocol
is **not known yet** (see section 5).

## 2. Housing

<table>
<tr><td align="center" valign="top"><img src="img/mecanum_remote_front.png" alt="Front with two cross pads, two square buttons and ON/OFF switch" width="250"></td><td align="center" valign="top"><img src="img/mecanum_remote_back.png" alt="Back with two rows of round recesses and the battery cover screw" width="250"></td><td align="center" valign="top"><img src="img/mecanum_remote_battery.png" alt="Back with the battery cover removed: 2 x AAA" width="250"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_remote_side.png" alt="Long side 1" width="150"></td><td align="center" valign="top"><img src="img/mecanum_remote_side2.png" alt="Long side 2" width="150"></td><td align="center" valign="top"><img src="img/mecanum_remote_shell_inside.png" alt="Inside of the front shell with the orange button caps" width="250"></td></tr>
</table>

*Front, back, battery compartment (top row); the two long sides and the inside of the front shell (bottom row). Own photos, cropped.*

| Property | Value |
|---|---|
| Front | 2 cross-shaped pads with 4 orange buttons each, arrow marks: upper pad `A` (left / right) and `B` (up / down), lower pad `C` (left / right) and `D` (up / down) – one forward / backward pair per port |
| Extra buttons | 2 square orange buttons left of the switch, unlabelled (function unknown) |
| Switch | orange slide switch, marks `ON` / `OFF`; next to it a white square window (probable: LED window) and a small hole on the edge |
| Back | 2 rows of 5 round recesses, a single screw for the battery cover |
| Battery | 2 x AAA 1.5 V (marked in the compartment), i.e. 3 V; 4 screws hold the two shell halves together |
| Marks | `CE` and WEEE (crossed-out wheelie bin) in the battery compartment; two dark rectangular inserts at one end of the back (function unknown) |
| Ends | a round tube on each end face (probable: for attaching it to a model) |
| Inside | the orange button caps are one moulded part per pad; the two square buttons are joined by a sprue as well |

## 3. Board

<table>
<tr><td align="center" valign="top"><img src="img/mecanum_remote_board_front.png" alt="Board JF-LK03T-2.4G, component side" width="350"></td><td align="center" valign="top"><img src="img/mecanum_remote_chip.jpg" alt="Close-up: 16-pin IC, 24 MHz crystal, C1 to C4, LED, antenna feed" width="350"></td></tr>
</table>

*Board, component side, and close-up of the RF area. Own photos.*

| Property | Value |
|---|---|
| Board name | `JF-LK03T-2.4G` (silkscreen); the receiver in the chassis is the main board `JF-LK03R-2.4G` ([Mecanum.md §3.2](Mecanum.md#32-main-board-jf-lk03r-24g)) |
| Controller / RF | 1 x SOP-16 IC, **no readable marking** (see 3.1) |
| Crystal | 24.000 MHz (SMD, marking `24.000` / `MHZ`, silkscreen `Y`) |
| Antenna | PCB meander antenna along one long edge, fed via the matching parts `C1` … `C3` |
| Passives | `C1` … `C4`, `R`; `C4` directly next to the IC (probable: supply decoupling) |
| LED | 1 SMD LED (silkscreen `LED+`) with series resistor `R`, behind the white window next to the switch (probable) |
| Buttons | 10 tactile switches: 8 for the two cross pads, 2 for the square buttons |
| Switch | `K1`, 6-pin slide switch (ON/OFF) |
| Supply | red / black wires from the battery compartment, soldered at one end of the board |
| Test pads | about a dozen round copper pads spread over the board (probable: production test points for the button lines) |

### 3.1 Controller

The only IC is an unmarked SOP-16 (pin 1 dot visible, no laser marking). Together with the 24 MHz crystal, the
matching network and the PCB antenna this looks like a single-chip 2.4 GHz transmitter with integrated MCU. The
[XN297L](../Chips/XN297L.md)-compatible chips of the [MK4.0 handset](../MouldKing/MK4.0-Remote.md) and the
[SCM8 handset](../JieStar/SCM8-Remote.md) are a possible match, but this is **not confirmed**; the capture
(section 5) has to show the frame format. The chassis main board `JF-LK03R-2.4G` carries the same kind of unmarked
SOP-16 with a 24 MHz crystal and PCB antenna.

## 4. Controls → ports (interpretation)

| Control | Port | Probable meaning |
|---|---|---|
| upper pad left / right | `A` | motor `A` forward / backward |
| upper pad up / down | `B` | motor `B` forward / backward |
| lower pad left / right | `C` | motor `C` forward / backward |
| lower pad up / down | `D` | motor `D` forward / backward |
| 2 square buttons | – | unknown (e.g. speed step, mode or light) |

The buttons are digital (no stick, no potentiometer), so the telegram probably carries on/off bits or fixed speed
values per port. To be checked by the capture.

## 5. Planned measurements

1. Identify the radio type: [nRF Sniffer for Bluetooth LE](../Tools/nrf-sniffer-ble/README.md) (BLE advertising?),
   otherwise search the 2.4 GHz band with the [XN297L sniffer](../Tools/xn297l-sniffer/README.md)
   (the 24 MHz crystal and the single-chip layout point towards an XN297L-type link).
2. Record power-on and binding of the remote and the chassis (frequency, address).
   Optionally record the `DAT` line from the main board to the module `JF-LK03B` with a logic analyzer
   ([Mecanum.md §3](Mecanum.md#3-inside)) as a side channel (probable: sound / light commands).
3. Record each of the 10 buttons on its own, then combinations (two pads at the same time).
4. Map telegram bytes to ports `A` … `D` and to the wheels of the [chassis](Mecanum.md).

Detailed runs with all sniffer settings: [Mecanum-Capture-Plan.md](Mecanum-Capture-Plan.md). Results will be added here following the [reverse engineering guide](../Tools/Reverse-Engineering-Guide.md).
