# LEGO Power Functions (PF) plug

> Sources: own photos of a PF plug (section 2); pin names, signal table and system behaviour: Philo, "LEGO Power Functions" ([philohome.com/pf/pf.htm](https://www.philohome.com/pf/pf.htm)); contact numbering and fixed / switched pins: Phipli, "Lego Power Functions Connector Pinout" ([elephantandchicken.co.uk](https://elephantandchicken.co.uk/stuffandnonsense/?p=2900)); Mould King PWM frequencies: [igrolabs/ServoBrick](https://github.com/igrolabs/ServoBrick), [pink0D/TechnicPF](https://github.com/pink0D/TechnicPF), [MK4.0 V2 battery box teardown](https://reluctantcitydwellers2.wordpress.com/2025/01/30/mould-king-4-0-v2-battery-box-teardown-lego-alternative/).
> Last updated: 2026-12-20

The 4-wire plug of the LEGO Power Functions system. Mould King (e.g. the [MK4.0](../MouldKing/MK4.0.md#8-hardware-receiver-board)) and other clone modules use the same plug for their motor outputs. The 6-contact Mould King H port is described in [MouldKing-H.md](MouldKing-H.md).

## 1. Overview

| Property | Value |
|---|---|
| Body | 2 x 2 studs (about 15.8 x 15.8 mm), about 7.5 mm high without the studs (estimated from the end-view photo, ± 0.5 mm) |
| Colour | light-bluish grey (LEGO) / grey (clones); the photographed plug is grey with a dark 4-wire flat cable |
| Contacts | 4, in two staggered rows of 2: **on top** in a U-frame slot and **underneath** on a contact pad |
| Stackable | yes: the pad underneath fits the slot of another plug, so plugs and sockets can be chained |
| Keyed | yes, one orientation only (a PF plug cannot be turned round to reverse a motor) |
| Cable | 4-wire flat cable, leaves the plug on one side (cable boss, outside the 2 x 2 body) |
| Signals | `0V`, `C1`, `C2`, `9V` (section 3) |

## 2. Photos

<table>
<tr><td align="center" valign="top"><img src="img/pf_plug_perspective.jpg" alt="PF plug at an angle: top face with the U-frame and the four contacts, two studs" width="300"></td><td align="center" valign="top"><img src="img/pf_plug_top.jpg" alt="PF plug top face: two studs, U-frame with 2 + 2 contacts next to the cable boss" width="265"></td><td align="center" valign="top"><img src="img/pf_plug_bottom.jpg" alt="PF plug underside: contact pad with 2 + 2 contacts, cross bar and round recess" width="280"></td></tr>
</table>

*Angled view, top face and underside (contact face) of a PF plug; in the top and underside photos the cable points up. Top face: two studs (one hollow) on the half away from the cable, the U-frame slot with 2 + 2 contacts on the cable half; the contacts sit on the two long walls of the slot. Underside: a raised contact pad with 2 + 2 contacts on its two long edges next to the cable boss, a cross bar and a round recess on the other half. Own photos, cropped.*

## 3. Contact layout and pin assignment

<img src="img/pf_pinout.svg" alt="PF plug contact layout: top face seen from above with contacts 1 0V, 2 C1, 3 C2, 4 9V and underside seen from below" width="720">

**Numbering rule** (Phipli): plug held with the **two studs at the top** (cable at the bottom), top face seen from above, contacts numbered **left to right, 1 to 4** – counting across both rows, because the rows are staggered by half a contact pitch (contact positions alternate between the rows).

| Contact | Row (top face, studs at the top) | Name | Function |
|---|---|---|---|
| 1 | cable-side row, left | `0V` | ground, fixed |
| 2 | stud-side row, left | `C1` | control / motor line, switched |
| 3 | cable-side row, right | `C2` | control / motor line, switched |
| 4 | stud-side row, right | `9V` | supply, fixed (battery voltage) |

- The outer contacts 1 and 4 carry the fixed supply; never connect them to each other (short circuit of the battery).
- Rows: contacts 1 and 3 sit on the slot wall next to the cable boss, contacts 2 and 4 on the wall next to the studs; the stud-side row is shifted to the right by half a pitch (own photo, top face).
- Underside: the contact pad is the mirror image of the top face seen from below (diagram b); stacked plugs connect contact *n* to contact *n*.
- How the names were placed on the photo: Philo's drawing labels the top face with the studs at the back `C1` – `9V` (stud-side row) and `0V` – `C2` (cable-side row), and the underside with `9V` – `C1` / `C2` – `0V`; Phipli's labelled photo of a PF battery box socket shows the same arrangement and gives the numbering rule. Both agree with the stagger direction of the own photos. The mapping of the names onto the photographed plug is therefore derived from the labelled pictures of the two sources, not measured on this plug.
- Contact pitch along a row about 3 mm, rows staggered by about half a pitch (estimated from the underside photo with the 15.8 mm body width as scale, ± 0.3 mm).

Which of the two switched lines is called `C1` and which `C2` is Philo's naming; Phipli labels them `A` / `B` without assigning them.

## 4. Signals

Philo's signal table (outputs of the IR receiver or battery box):

| Command | `C1` | `C2` | Motor |
|---|---|---|---|
| Forward | +9 V | 0 V | turns clockwise |
| Reverse | 0 V | +9 V | turns counter-clockwise |
| Stop | 0 V | 0 V | brake |

- `0V` / `9V` are passed through by every device with an input and an output plug (daisy chain) and are powered as soon as the battery box is on, with fixed polarity. Plain motors and lights use only `C1` / `C2`; the PF servo motor and the IR receiver take their power from `0V` / `9V`.
- Speed control: the switched line is driven with pulse-width-modulated battery voltage (the other line at 0 V). The PF servo motor reads its target position from the PWM duty cycle and the polarity of `C1` / `C2`.
- With no direction signal (receiver powered, no button pressed) both `C1` and `C2` are at 0 V (Phipli).

### 4.1 Mould King modules

| Item | Value | Source |
|---|---|---|
| PWM frequency on `C1` / `C2` of the MK4.0 / MK6.0 | about 470 – 480 Hz | ServoBrick ("480 Hz"), teardown article ("470 Hz", after a Eurobricks discussion) |
| PWM frequency of LEGO PF (comparison) | about 1200 Hz | teardown article |
| Mould King servo motor | moves to 3 fixed positions (−90° / 0° / +90°) at the hub's frequency; proportional only with PWM at about 980 or 1200 Hz (with fluttering) | ServoBrick, TechnicPF, teardown article |
| Motor driver of the MK4.0 V2 battery box | `SA8321` H-bridge with PWM inputs, one per output, header pins in each corner | teardown article; see also [SA8321](../Chips/SA8321.md) |

The voltage on the `9V` contact of a Mould King module (battery voltage of the module) was not measured here.

## 5. 3D model

<img src="img/pf_plug_render.png" alt="PF plug, own 3D render, top face" height="200"> <img src="img/pf_plug_render_bottom.png" alt="PF plug, own 3D render, underside" height="200"> <img src="img/pf_plug_render_iso.png" alt="PF plug, own 3D render, 3/4 view" height="200">

*Own 3D renders (parametric model, no vendor artwork; 24 px/mm, cable up): `img/pf_plug_render.png` top face with the U-frame and the 2 + 2 contacts, `img/pf_plug_render_bottom.png` underside (plug turned over about the cable axis) with the contact pad, `img/pf_plug_render_iso.png` 3/4 view. Model: [models/pf_plug.glb](models/pf_plug.glb).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#pf_plug" target="_blank" rel="noopener">3D view</a>

The model was built from the own photos (section 2) on the LEGO grid: body 2 x 2 studs (15.8 x 15.8 mm) and 2 plates (6.4 mm) high, frame and studs 1.6 mm above the body, contact pitch 3.0 mm with the rows staggered by 1.5 mm. The body height of the model (6.4 mm) is lower than the estimate in section 1 (about 7.5 mm from one end-view photo; a straight side photo gives about 6.5 mm); a calliper measurement settles it (section 6).

## 6. Open questions

- Voltage on the `9V` contact and idle level of `C1` / `C2` on the Mould King modules (multimeter).
- Exact plug dimensions (calliper) for the 3D model.
