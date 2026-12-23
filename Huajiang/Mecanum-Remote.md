# Huajiang Mecanum Chassis – Remote Control (Hardware and radio parameters)

> Source: own photos of the closed and opened remote control (sections 1 … 4); button labels and meanings of the assembly and operation manual ([Mecanum-Manual.md](Mecanum-Manual.md)) in sections 2 and 4, marked "per manual"; captures of 2026-12-01 / 2026-12-02 with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware) (firmware 2.1, XN297L and BLE interface) for section 5. Part functions are interpretations unless stated otherwise.
> Status: **analysis closed** – radio parameters partly measured, frame format not decodable with the available tools (section 6).
> Last updated: 2026-12-02

<img src="img/mecanum_remote_front.png" alt="Mecanum remote control, front" height="180">

*Image: own photo (background removed).*

<img src="img/mecanum_remote_render.png" alt="Mecanum remote control (own 3D render, front)" height="160"> <img src="img/mecanum_remote_render_iso.png" alt="Mecanum remote control (own 3D render, 3/4 view)" height="160">

*Own 3D renders (`img/mecanum_remote_render.png` front, `img/mecanum_remote_render_iso.png` standard 3/4 view; parametric model of the closed housing built from the remote photos below, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mecanum_remote" target="_blank" rel="noopener">3D view</a>

Chassis: [Mecanum.md](Mecanum.md).

## 1. Overview

A brick-styled handset in white with orange buttons: two cross-shaped button pads (marks `A` / `B` and `C` / `D`;
per the manual motion commands, not ports – section 4), two square buttons, an ON/OFF slide switch and two AAA cells. The board is labelled **`JF-LK03T-2.4G`** and carries a
single 16-pin IC, a **24.000 MHz** crystal and a PCB meander antenna, i.e. a 2.4 GHz transmitter. The remote does **not** use BLE: it transmits a proprietary 2.4 GHz signal on four
channels (2408 / 2424 / 2440 / 2456 MHz), most likely at 250 kbps, which the nRF52840-based sniffer cannot
demodulate (section 5). The analysis is closed (section 6).

## 2. Housing

<table>
<tr><td align="center" valign="top"><img src="img/mecanum_remote_front.png" alt="Front with two cross pads, two square buttons and ON/OFF switch" width="250"></td><td align="center" valign="top"><img src="img/mecanum_remote_back.png" alt="Back with two rows of round recesses and the battery cover screw" width="250"></td><td align="center" valign="top"><img src="img/mecanum_remote_battery.png" alt="Back with the battery cover removed: 2 x AAA" width="250"></td></tr>
<tr><td align="center" valign="top"><img src="img/mecanum_remote_side.png" alt="Long side 1" width="150"></td><td align="center" valign="top"><img src="img/mecanum_remote_side2.png" alt="Long side 2" width="150"></td><td align="center" valign="top"><img src="img/mecanum_remote_shell_inside.png" alt="Inside of the front shell with the orange button caps" width="250"></td></tr>
</table>

*Front, back, battery compartment (top row); the two long sides and the inside of the front shell (bottom row). Own photos, cropped.*

| Property | Value |
|---|---|
| Front | 2 cross-shaped pads with 4 orange buttons each, triangle marks with a letter (no digits), seen in the portrait view of the photo (pads above and below the switch): upper pad `A` (left / right) and `B` (up / down), lower pad `C` (left / right) and `D` (up / down). **Per manual** (not verified by capture) the remote is held in landscape orientation with the switch at the top, the pads then sit left and right and carry the labels `A1` / `A2`, `B1` / `B2`, `C1` / `C2`, `D1` / `D2`; they are motion commands, not one button pair per port (section 4) |
| Extra buttons | 2 square orange buttons left of the switch (portrait view; below the switch in landscape orientation), unlabelled; not explained in the manual either (function unknown) |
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
[SCM8 handset](../JieStar/SCM8-Remote.md) were a possible match; the captures (section 5) found no valid
XN297L / nRF24 frame at 1 or 2 Mbps and point to a slower data rate, so the chip is **not identified**. The chassis main board `JF-LK03R-2.4G` carries the same kind of unmarked
SOP-16 with a 24 MHz crystal and PCB antenna.

## 4. Controls

**Own observation (photo, portrait view as in section 2):** upper pad with the marks `A` (left / right) and `B`
(up / down), lower pad with `C` (left / right) and `D` (up / down), two unlabelled square buttons. The buttons are
digital (no stick, no potentiometer). An earlier interpretation of this document assumed one forward / backward button
pair per motor port (`A` … `D`); the manual contradicts it.

**Per manual, not verified by capture** ([Mecanum-Manual.md §3](Mecanum-Manual.md#3-remote-control-page-8)): the
remote is shown in landscape orientation with the switch at the top; the pads are labelled with a digit, and every
pair is a **motion command** of the whole chassis (mecanum mixing), not a motor port:

| Pad (landscape, switch at the top) | Label | Button | Meaning per manual (symbol) |
|---|---|---|---|
| left pad | `A1` / `A2` | up / down | forward / backward (vertical arrow) |
| left pad | `B1` / `B2` | left / right | sideways left / right (horizontal arrow) |
| right pad | `C1` / `C2` | up / down | diagonal (V-shaped arrows) |
| right pad | `D1` / `D2` | left / right | rotate (circle) |
| – | 2 square buttons | – | not explained in the manual |

Tip of the manual (quote): *"Simultaneously press and hold two buttons of the same label for more than 3 seconds to
switch the direction of movement"*.

The two views agree: turning the photo by 90° counter-clockwise (switch to the top) moves the upper pad to the left
with `A` on up / down and `B` on left / right, and the lower pad to the right with `C` on up / down and `D` on left /
right – exactly the layout of the manual. Which physical button carries digit 1 or 2 follows from the manual drawing
only (photo: digits are not moulded on the caps); probable: `A1` / `C1` = the right-hand `A` / `C` button of the
photo, `B1` / `D1` = the upper `B` / `D` button of the photo.

Consequence: the mixing of the four wheels is done either in the remote (telegram carries wheel values) or in the
chassis (telegram carries the pressed buttons) – which one is unknown, because the telegram could not be decoded
(section 6). The marks `A` … `D` on the chassis bottom are the motor outputs ([Mecanum.md §1.2](Mecanum.md#12-motion-control-per-manual)),
not these buttons. What "switch the direction of movement" changes (reversing the pair, or the motor directions) is
not described further.

## 5. Radio parameters (measured)

Captures 2026-12-01 / 2026-12-02: nRF52840 dongle with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware)
firmware 2.1, console mode, remote 5 … 10 cm from the dongle, 2.4 GHz Wi-Fi off, always with a reference run with the
remote switched off. Runs and settings: [capture plan §11](Mecanum-Capture-Plan.md#11-runs-done). Channel numbers are
MHz − 2400.

| Parameter | Value | Basis |
|---|---|---|
| BLE | **no** – no advertiser of the remote on the BLE interface (remote on, every button pressed) | runs A1 / A2 |
| Radio | proprietary 2.4 GHz link | runs B1 … B3 |
| Channels | **2408 / 2424 / 2440 / 2456 MHz** (channels 8 / 24 / 40 / 56, 16 MHz spacing); the reference run with the remote off shows nothing there | raw scan B1 … B3, fixed channels D1 … D4 |
| Transmission per channel | one burst of ~1.4 … 1.5 ms every **19.05 ms** on average (jitter about ±2 ms, single intervals 16.5 … 22 ms) | D1 … D4, E1 |
| Hop order, slot length | not measured. Interpretation: if every hop carries one burst, the slot is 19.05 ms / 4 ≈ 4.8 ms | – |
| Data rate | **below 1 Mbps, most likely 250 kbps GFSK** (interpretation): at 1 Mbps sampling the captured bytes show bit-pair patterns (every second sample constant) and run lengths of about 4 … 5 samples; RSSI never above −69 dBm even at 5 … 10 cm. Not confirmed – would need an SDR | B2 / B3, D1 … D4 |
| XN297L / nRF24 framing | promiscuous decoding at 1 and 2 Mbps on all four channels: **no frame with a valid CRC** | C1 / C2 |
| Transmit behaviour | **continuous** while the remote is on, with or without a key press; transmission resumes within ~0.5 s after power-on | E1 |
| Bind channel | none seen – the unbound remote uses the same four channels | B2 / B3, E1 |
| Linking | ~2 s after the chassis is switched on the per-channel period changes from 19.05 ms to **~19.9 ms** and the burst structure changes; it stays so while both are on | F1 |
| LEDs | unbound: remote green LED blinks ~1 / s, chassis green LED blinks ≥ 5 / s; linked: both steady green | F1 (notes) |
| Direction | probable **bidirectional** link (interpretation): the chassis evidently acknowledges (both LEDs change to steady), but no separate transmitter of the chassis was seen – a reply would sit inside the same burst | F1 |
| Address, payload, telegram layout, button mapping | **not known** | – |

**Pitfall:** in one raw scan hits on 2440 / 2456 MHz were partly Wi-Fi beacons (bursts locked to a 102.4 ms grid);
only the runs with Wi-Fi off and the remote-off reference separate the remote from Wi-Fi.

## 6. Conclusion

- An emulation with BrickController2 / BLE advertising – as for the XN297L devices, where the on-air bits of the
  wanted frame are sent inside a BLE 1M advertising packet ([XN297L](../Chips/XN297L.md)) – is **not feasible**:
  BLE radios only offer the 1M, 2M and Coded PHYs, no 250 kbps GFSK. In addition the link appears to be
  bidirectional (the chassis acknowledges) and the frame format is unknown.
- The analysis of this device is **closed**. It can only be reopened with a 2.4 GHz SDR (e.g. HackRF, ADALM-Pluto,
  LimeSDR) to demodulate the 250 kbps signal, or with an identification of the radio chip.

Status of the questions: [capture plan §1](Mecanum-Capture-Plan.md#1-purpose-and-open-questions). Capture workflow
used: [Capture workflow – human and AI](../Tools/Capture-Workflow.md).
