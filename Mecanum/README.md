# Mecanum

Documents of the Mecanum chassis (brick-built drive base with four built-in motors for mecanum wheels and its own 2.4 GHz remote control).
Overview of all vendors: [../README.md](../README.md).

The radio protocol is **not known yet**; so far only the hardware of the chassis and its remote control is documented (own photos).
The next step is a capture of the remote control.

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/mecanum_housing_top.png" alt="" height="48"> | [Mecanum.md](Mecanum.md) | Mecanum chassis – housing, ports `A` … `D`, USB-C, ON/OFF switch; inside: main board `JF-LK03R-2.4G` (unmarked SOP-16 radio chip, 24 MHz crystal, 2 x `SA8302`, `TC4056A`), module `JF-LK03B`, 4 motors, Li-ion cell; radio protocol still open |
| <img src="img/mecanum_remote_front.png" alt="" height="48"> | [Mecanum-Remote.md](Mecanum-Remote.md) | original 2.4 GHz remote control – housing, board `JF-LK03T-2.4G` (unmarked SOP-16, 24 MHz crystal, PCB antenna), controls; capture planned |
|  | [Mecanum-Capture-Plan.md](Mecanum-Capture-Plan.md) | capture plan for the remote control: BLE check, channel search, lock on, binding, button mapping |
|  | [img/](img/README.md) | photos and own 3D renders used by these documents |
|  | [models/](models/README.md) | own 3D models of the chassis and of the remote control (glTF binary `mecanum.glb`, `mecanum_remote.glb`, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mecanum" target="_blank" rel="noopener">3D viewer</a>) |
