# Huajiang

Documents of the Huajiang Mecanum chassis by Guangzhou Huajiang Technology Co., Ltd (manufacturer named on the box label; brick-built drive base with four built-in motors for mecanum wheels and its own 2.4 GHz remote control).
Overview of all vendors: [../README.md](../README.md).

The hardware of the chassis and its remote control is documented (own photos). Captures showed a proprietary 2.4 GHz link (not BLE) on 2408 / 2424 / 2440 / 2456 MHz, most likely at 250 kbps, which cannot be decoded with the nRF52840 sniffer and cannot be emulated via BLE advertising. **The analysis is closed** (it could only be reopened with a 2.4 GHz SDR).

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/mecanum_housing_top.png" alt="" height="48"> | [Mecanum.md](Mecanum.md) | Huajiang Mecanum chassis – product label, housing, ports `A` … `D`, USB-C, ON/OFF switch; inside: main board `JF-LK03R-2.4G` (unmarked SOP-16 radio chip, 24 MHz crystal, 2 x `SA8302`, `TC4056A`), module `JF-LK03B`, 4 motors, Li-ion cell; radio: proprietary 2.4 GHz, analysis closed |
| <img src="img/mecanum_remote_front.png" alt="" height="48"> | [Mecanum-Remote.md](Mecanum-Remote.md) | original 2.4 GHz remote control – housing, board `JF-LK03T-2.4G` (unmarked SOP-16, 24 MHz crystal, PCB antenna), controls; measured radio parameters (2408 / 2424 / 2440 / 2456 MHz, continuous, ~250 kbps inferred) and conclusion |
|  | [Mecanum-Manual.md](Mecanum-Manual.md) | summary of the assembly and operation manual (wheel orientation, directions of movement, remote control labels `A1` … `D2` as motion commands, direction switching) |
|  | [Mecanum-Capture-Plan.md](Mecanum-Capture-Plan.md) | capture plan for the remote control: BLE check, channel search, lock on, binding, button mapping; status (closed) and the runs actually done |
|  | [img/](img/README.md) | photos and own 3D renders used by these documents |
|  | [models/](models/README.md) | own 3D models of the chassis and of the remote control (glTF binary `mecanum.glb`, `mecanum_remote.glb`, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mecanum" target="_blank" rel="noopener">3D viewer</a>) |
