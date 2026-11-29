# 3D viewer

A small static page that shows the own (parametric, no vendor artwork) 3D models of the devices described in this repository. It runs on a phone: rotate with one finger, zoom with two fingers, and "View in AR" places the device in real size on a table (Android Scene Viewer, WebXR, iOS Quick Look).

Page: <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">https://j0ek3r.github.io/bluetooth-protocols/viewer/</a>

Open a device directly with a hash, e.g. <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mk4" target="_blank" rel="noopener">https://j0ek3r.github.io/bluetooth-protocols/viewer/#mk4</a>. The hash follows the selection.

## Files

- `index.html` - the whole page (no build step).
- `vendor/` - the vendored [model-viewer](https://github.com/google/model-viewer) library (Apache-2.0).
- `../<Vendor>/models/<id>.glb` - the models (glTF binary, metres, real size).

## Local test

```
python3 -m http.server      # in the repository root
# open http://localhost:8000/viewer/#mk4
```

## Add a device

1. Put `<id>.glb` into `<Vendor>/models/` (real size in metres).
2. Add `{ id, label, doc }` to the matching vendor in the `VENDORS` list in `index.html`.
3. Add `<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#<id>" target="_blank" rel="noopener">3D view</a>` below the image caption of the device document.
