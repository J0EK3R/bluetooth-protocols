# PowerBox

Protocol descriptions of the PowerBox modules.
Overview of all vendors: [../README.md](../README.md).

The modules are controlled via **BLE advertising** (manufacturer ID `0xFF00`); on air the
telegrams appear as XN297L frames, the same radio layer as Mould King
(see [../Chips/XN297L.md](../Chips/XN297L.md)).

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/powerboxaseries_image.png" alt="" height="48"> | [A-Series.md](A-Series.md) | PowerBox A Series – 4 analog channels (nibble) |
| <img src="img/powerboxmbattery_image.png" alt="" height="48"> | [M-Battery.md](M-Battery.md) | PowerBox M Battery – 1 analog channel (special byte, sent twice) |
|  | [img/](img/README.md) | device images and SVG frame diagrams used by these documents |
|  | [models/](models/README.md) | own 3D models of the A Series and the M Battery (glTF binary, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">3D viewer</a>) |
