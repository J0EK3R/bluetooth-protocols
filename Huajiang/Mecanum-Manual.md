# Huajiang Mecanum Chassis – Assembly and operation manual (summary)

> Source: the 8-page PDF manual linked by the QR code "PDF Manual" on the shipping box
> (<https://share.hj-aiot.com/-rVKV4NatqN>, see [Mecanum.md §1.1](Mecanum.md#11-product-label)). The pages are
> mostly photos with short English captions and carry a seller watermark. Content summarised and re-worded here, not
> reproduced; no page images in this repository.
> Last updated: 2026-12-02

The manual is titled **"ASSEMBLY AND OPERATION MANUAL"**. It covers mounting the four mecanum wheels, the directions
of movement and the remote control. Statements of the manual are not verified unless a measurement is linked; the
radio link itself could not be decoded ([Mecanum-Remote.md §6](Mecanum-Remote.md#6-conclusion)).

## 1. Pages

| Page | Content |
|---|---|
| 1 | title "ASSEMBLY AND OPERATION MANUAL", photo of the chassis with four mecanum wheels and the remote control |
| 2 | note on missing or damaged parts: free replacement parts via the seller (contact data left out here) |
| 3 | warning (section 5) |
| 4 … 6 | wheel assembly (section 2) |
| 7 | "Direction of Movement" (section 4) |
| 8 | "Instructions for operating the remote control" (section 3) |

## 2. Assembly (pages 4 … 6)

1. **Page 4 – wheel parts:** photo of one mecanum wheel (transparent hub, black rollers) with three labelled parts:
   *Axle*, *Liftarm thick* and *Coupling* – the axle runs through the coupling and the thick liftarm into the wheel
   hub.
2. **Page 5 – "Install the screw":** the wheel is fixed by a screw in the centre of the hub (photo of the outer side
   of the wheel with an arrow to the screw).
3. **Page 6 – wheel orientation:** *"The direction of the four wheels must be installed according to the following
   diagram"*. Top view of the chassis with the end carrying the two Power Functions sockets at the top:

   | Position (top view, PF socket end at the top) | Wheel |
   |---|---|
   | top left | "A wheel" |
   | top right | "B wheel" |
   | bottom left | "B wheel" |
   | bottom right | "A wheel" |

   "A wheel" and "B wheel" are the two mirror-image mecanum wheel types (rollers inclined to the left or to the
   right); the wheels on each diagonal are of the same type. These letters have nothing to do with the motor outputs
   `A` … `D` on the chassis bottom ([Mecanum.md §2](Mecanum.md#2-housing)) or with the remote buttons `A1` … `D2`
   (section 3).

## 3. Remote control (page 8)

Title *"Instructions for operating the remote control"*. The drawing shows the remote in **landscape orientation with
the switch at the top**, one cross pad on the left and one on the right:

| Pad | Label | Button | Meaning (symbol in the manual) |
|---|---|---|---|
| left | `A1` / `A2` | up / down | forward / backward (vertical arrow) |
| left | `B1` / `B2` | left / right | sideways left / right (horizontal arrow) |
| right | `C1` / `C2` | up / down | diagonal (V-shaped arrows) |
| right | `D1` / `D2` | left / right | rotate (circle) |

Tip (quote): *"Simultaneously press and hold two buttons of the same label for more than 3 seconds to switch the
direction of movement"*.

The two square buttons of the remote are **not explained**. The pads are motion commands of the whole chassis, not
one button pair per motor port; the four wheels are mixed accordingly, either in the remote or in the chassis
(unknown). Relation to the photos and the moulded marks of the real remote:
[Mecanum-Remote.md §4](Mecanum-Remote.md#4-controls).

## 4. Directions of movement (page 7)

Title *"Direction of Movement"*: top view of the chassis with the wheels mounted (same orientation as page 6), inside a
circle with arrowheads (rotation on the spot) and surrounded by eight arrows: forward, backward, sideways left and
right, and the four diagonals. This matches the commands of page 8: `A` forward / backward, `B` sideways, `C`
diagonal, `D` rotate. Which end of the chassis is the front is not stated.

## 5. Notes

Warning of page 3: the product is only suitable for **smooth floors**; it must not be driven on rough ground or fall
from a height, to avoid breaking the axles.

## 6. Open points from the manual

| Point | Status |
|---|---|
| Mixing done in the remote or in the chassis? | open – telegram not decoded ([Mecanum-Remote.md §6](Mecanum-Remote.md#6-conclusion)) |
| Which diagonal do `C1` / `C2` select, which rotation direction `D1` / `D2`? | not shown in detail; to check by driving |
| What does "switch the direction of movement" (two buttons of the same label, > 3 s) change? | open |
| Function of the two square buttons | open ([capture plan Q7](Mecanum-Capture-Plan.md#1-purpose-and-open-questions)) |
| Assignment of the motor outputs `A` … `D` to the wheel positions | open ([Mecanum.md §2](Mecanum.md#2-housing)) |
