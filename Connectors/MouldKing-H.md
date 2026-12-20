# Mould King H port (6-contact plug and socket)

> Sources: own photos of an H plug (section 2) and of the MKH6.0 / MKH4.0 hubs ([MKH6.0 §9](../MouldKing/MKH6.0.md#9-hardware), [MKH4.0 §7](../MouldKing/MKH4.0.md#7-hardware)); LEGO PF: [PF.md](PF.md); LEGO Powered Up: Philo, "The Power Functions 2.0 connector" ([philohome.com/wedo2reverse/connect.htm](https://www.philohome.com/wedo2reverse/connect.htm)). No public pin assignment of the H port was found.
> Last updated: 2026-12-20

The 6-contact port of the Mould King **MKH4.0** and **MKH6.0** hubs and of the Mould King H motors (L / M motors with position feedback for the servo mode of the hubs, see [MKH4.0 §4](../MouldKing/MKH4.0.md#4-command-reference)). The **pin assignment is not confirmed yet**; this page fixes the contact numbering and describes the measurement that fills in the table (section 5).

## 1. Overview

| Property | Value |
|---|---|
| Plug body | 2 x 2 studs (about 15.8 x 15.8 mm), black, about 6.5 mm high without the studs (estimated from the end-view photo, ± 0.5 mm) |
| Plug contacts | 6 gold-plated sleeve contacts **underneath only**, in two staggered rows of 3, on a contact pad next to the cable boss |
| Plug top face | 2 studs (one hollow) and a raised panel with a slot over the cable boss; **no contacts on top** – the plug is not stackable (own photos) |
| Cable | 6-wire flat cable |
| Hub socket | U-frame on the lid with 3 + 3 contacts on its two long inner faces, on the board two 1 x 3 pin headers per port (section 3) |
| Contact pitch | plug about 3 mm (photo estimate, ± 0.3 mm); board headers 2.54 mm; rows staggered by about half a pitch |
| Used on | [MKH4.0](../MouldKing/MKH4.0.md#71-housing) (4 ports), [MKH6.0](../MouldKing/MKH6.0.md#91-housing) (6 ports); the [MK6.0](../MouldKing/MK6.0.md#81-housing-lid-on) has sockets of the same style (two rows of 3 pins) |
| Pin assignment | **not confirmed** (section 4) |

## 2. Photos

<table>
<tr><td align="center" valign="top"><img src="img/h_plug_perspective.png" alt="H plug at an angle: top face with two studs and the raised panel over the cable boss" width="270"></td><td align="center" valign="top"><img src="img/h_plug_side.png" alt="H plug from the side: two side windows, studs and cable" width="245"></td></tr>
<tr><td align="center" valign="top"><img src="img/h_plug_top.png" alt="H plug top face: two studs (one hollow), raised panel with a slot, no contacts" width="255"></td><td align="center" valign="top"><img src="img/h_plug_bottom.png" alt="H plug underside: six gold contacts in two staggered rows of three, cross bar and round recess" width="255"></td></tr>
</table>

*Angled view and side view (first row), top face and underside (contact face, second row); in the top and underside photos the cable points up. The underside has the same layout as the PF plug (contact pad next to the cable boss, cross bar, round recess on the stud half), but 3 + 3 contacts instead of 2 + 2. The narrow sides carry two rectangular windows each. Own photos, cropped.*

### 2.1 Comparison

| | LEGO PF ([PF.md](PF.md)) | Mould King H | LEGO Powered Up (PU / LPF2) |
|---|---|---|---|
| Body | 2 x 2 studs, contacts in a U-frame / on a pad | same body family as PF | different plug, not the 2 x 2 stud body |
| Contacts | 4 (2 + 2 staggered), on top and underneath | 6 (3 + 3 staggered), underneath only | 6 |
| Stackable | yes | no | no |
| Signals | `0V`, `C1`, `C2`, `9V` | not confirmed (section 4) | `M1`, `M2` (motor), `GND`, `VCC` (3.3 V), `ID1`, `ID2` (identification / serial data of smart devices), after Philo |

So the H port is neither a PF nor a Powered Up port: it is a PF-style body with two extra contacts.

## 3. Contact numbering and hub socket

<img src="img/h_pinout.svg" alt="H port: hub socket seen from above with contacts H1 to H6 and the plug contact face seen from below" width="720">

**Numbering (proposal)**, chosen to follow the PF rule: socket seen from above with the **key-tab wall at the bottom** (an inserted plug then has its studs at the top and its cable at the bottom), contacts numbered **left to right, H1 to H6**, counting across both rows. Odd contacts sit on the bar of the U-frame (away from the key tabs), even contacts on the wall with the key tabs. On the plug the same contact carries the same number; seen from below with the cable at the top it looks like diagram b.

<img src="img/h_socket_mkh6.jpg" alt="Port A socket of the MKH6.0 enlarged, contacts H1, H3, H5 on the bar and H2, H4, H6 on the key-tab wall" width="465">

*Port A socket of the MKH6.0, seen from above, key tabs at the bottom. Own photo, enlarged, contrast enhanced.*

| Contact | Socket row | Board header (MKH6.0) |
|---|---|---|
| H1 | bar, left | inner row (board centre side) |
| H2 | key-tab wall, left | outer row (board edge) |
| H3 | bar, middle | inner row |
| H4 | key-tab wall, middle | outer row |
| H5 | bar, right | inner row |
| H6 | key-tab wall, right | outer row |

Socket geometry from the MKH6.0 photos:

| Item | Value | Confidence |
|---|---|---|
| Headers per port | two 1 x 3 through-hole headers, the two rows staggered | read from the photos |
| Pitch along a row | 2.54 mm (board); about 2.8 mm between the contact tips visible in the lid | read / estimated |
| Row distance | about 3.4 – 3.5 mm | estimated (± 0.2 mm) |
| Row stagger | about 1.4 – 1.6 mm, close to but not exactly half a pitch | estimated (± 0.2 mm) |
| Header row ↔ socket row | outer header row = key-tab wall, inner header row = bar | derived (the sockets sit right above the headers) |
| Driver | one `SA8321` H-bridge next to each header pair | derived (proximity, the copper link is hidden) |
| Sockets B / D / F | turned by 180° in the lid; the numbering rule (key tabs at the bottom) applies unchanged | read from the photos |

Derived, not checked by plugging in: the key-tab wall faces the cable side of the plug (the cable boss sits over the tabs). The MKH4.0 board has the same port build (two staggered 1 x 3 headers per port in each corner); both hubs drive the same H motors, so the assignment is very probably the same on both.

### 3.1 PF plug in an H socket (derived)

A PF plug has 2 + 2 contacts on the same half-pitch grid. Placed centrally in an H socket with the cable on the key-tab side, its contacts fall on **H2 – H5**: `0V` = H2, `C1` = H3, `C2` = H4, `9V` = H5 (green in the diagram; PF contact *n* = H*n+1*). This follows from the stagger of both photographed plugs (PF: contact 1 in the cable-side row; H: H1 in the far row, so H2 is the first cable-side contact) and is a geometric derivation only: it is not tested whether a PF plug fits the H socket mechanically, nor whether the hub puts PF-compatible signals on these contacts.

## 4. Pin assignment (not confirmed)

| Contact | Function | Status |
|---|---|---|
| H1 | ? | not measured |
| H2 | ? | not measured |
| H3 | ? | not measured |
| H4 | ? | not measured |
| H5 | ? | not measured |
| H6 | ? | not measured |

**Expected signals (expectation, not a source and not measured):** the hubs move the H motors to absolute positions and read the position back (servo mode, [MKH4.0 §4](../MouldKing/MKH4.0.md#4-command-reference)), so the motors must report their position, most likely with an incremental encoder. A port with 6 lines then needs: `M+` and `M−` (outputs of the `SA8321` H-bridge), `GND`, `VCC` (sensor supply, e.g. 3.3 V from the hub regulator, or battery voltage), encoder `A` and encoder `B`. This matches the usual wiring of 6-wire encoder motors of other vendors (motor +, motor −, sensor GND, sensor VCC, A, B). If the hub keeps PF compatibility (section 3.1), the motor lines would be on H3 / H4, supply on H2 / H5 and the encoder lines on H1 / H6 – this is a hypothesis only.

The traces could not be followed on the board photos (header pads hidden under the header bodies, copper pour on the front, flux on the back, no `SA8321` pinout available).

## 5. Measurement procedure

Fills in the table in section 4; written for the MKH6.0 (board parts from [MKH6.0 §9.3](../MouldKing/MKH6.0.md#93-components)). Tools: multimeter (continuity / resistance and DC volts); optional logic analyser or oscilloscope. Reference ground: the `B-` battery pad on the back of the hub board (black battery wire) or the shield of the Micro-USB socket. The contacts are less than 3 mm apart – use thin probes and do not bridge two contacts.

1. **Hub off, no motor – ground and shared lines.** Resistance of H1 – H6 of port A to `B-`: the contact with about 0 Ω is `GND`. Then contact H*n* of port A to H*n* of port C for n = 1 … 6: about 0 Ω means a shared line (ground or supply).
2. **Supply.** Resistance of each contact to the output of the 3.3 V regulator (`7333`, SOT-23 on the back; the pin that reads 3.3 V when the hub is on): about 0 Ω = sensor supply. If no contact matches, check against `B+` (battery).
3. **Hub on, connected to the app, no motor.** DC voltage of every contact against `B-` while idle; then drive port A forward and backward (MKH6.0 speed telegrams `T1E404CCC0000000000000000000000000W` = A forward 0.6, `T1E40CCCC0000000000000000000000000W` = A reverse 0.6, `T1E4000000000000000000000000000000W` = stop; [MKH6.0 §3.1](../MouldKing/MKH6.0.md#31-4--set-speed)). The two contacts whose voltage changes and swaps with the direction are `M+` / `M−` (with PWM the meter shows an average). Note which one is high for forward.
4. **Hub on, H motor plugged in, motor stopped.** Turn the motor output slowly by hand and watch the two remaining contacts: each toggles between about 0 V and the supply voltage = encoder `A` / `B`. With a logic analyser: which channel leads when turning forward, and the number of edges per output revolution.
5. Repeat steps 1 and 3 briefly on one port of the other side (B, D or F) to confirm the numbering of the rotated sockets.

Report per contact H1 – H6 of port A: resistance to `B-`, resistance to the regulator output, idle voltage, voltage at forward / backward, toggling when turned by hand.

## 6. 3D models

<img src="img/h_plug_render.png" alt="H plug, own 3D render, top face" height="200"> <img src="img/h_plug_render_bottom.png" alt="H plug, own 3D render, underside" height="200"> <img src="img/h_plug_render_iso.png" alt="H plug, own 3D render, 3/4 view" height="200">

*Own 3D renders of the H plug (parametric model, no vendor artwork; 24 px/mm, cable up): `img/h_plug_render.png` top face, `img/h_plug_render_bottom.png` underside with the 3 + 3 contacts (plug turned over about the cable axis), `img/h_plug_render_iso.png` 3/4 view. Model: [models/h_plug.glb](models/h_plug.glb).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#h_plug" target="_blank" rel="noopener">3D view</a>

The model was built from the own photos (section 2): body 2 x 2 studs (15.8 x 15.8 mm), 2 plates (6.4 mm, measured) high, contact pitch 3.0 mm, rows staggered by 1.5 mm.

### 6.1 H motors

<img src="../MouldKing/img/mkh_l_motor_render_iso.png" alt="Mould King H L-motor, own 3D render, 3/4 view" height="200"> <img src="../MouldKing/img/mkh_m_motor_render_iso.png" alt="Mould King H M-motor, own 3D render, 3/4 view" height="200">

*Own 3D renders of the Mould King H L-motor and H M-motor with their 35 cm 6-wire lead and H plug (parametric models after reference photos and own measurements, no vendor artwork): standard 3/4 views `../MouldKing/img/mkh_l_motor_render_iso.png`, `../MouldKing/img/mkh_m_motor_render_iso.png` and top views [`mkh_l_motor_render.png`](../MouldKing/img/mkh_l_motor_render.png), [`mkh_m_motor_render.png`](../MouldKing/img/mkh_m_motor_render.png) (8 px/mm, the same scale as the hub renders). Models: [mkh_l_motor.glb](../MouldKing/models/mkh_l_motor.glb), [mkh_m_motor.glb](../MouldKing/models/mkh_m_motor.glb).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mkh_l_motor" target="_blank" rel="noopener">3D view L-motor</a> · <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mkh_m_motor" target="_blank" rel="noopener">3D view M-motor</a>

## 7. Open questions

- Pin assignment H1 – H6 (section 5).
- Whether a PF plug fits the H socket and which signals it then receives (section 3.1).
- Whether the visible socket contacts in the lid are the header pins themselves or separate spring contacts (lid not opened).
- Encoder resolution of the H motors (edges per revolution) and its relation to the 1650 position units per degree of the hub protocol.
- Exact plug dimensions apart from the body height (measured: 6.4 mm) for the 3D model.
