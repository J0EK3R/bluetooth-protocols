---
name: device-renders-photo-review
description: How to run photo-vs-render comparisons and finals in workspace/device-renders
metadata:
  type: reference
---

- Compare tool: `~/img-tools/venv/bin/python tools/photo_compare_b.py <device> [samples] [view...]` (view table in tools/pc_views_b.py, output out/preview/photo_review_<device>.png).
- Finals: `tools/finals_b.sh g1|g3 <device> 128` (BC2 large, std iso, small refit, GLB + check); mecanum: tools/render_mecanum.sh + render_std.sh + export_glb.sh.
- Photos with white bodies lose their edges in the cut-out (alpha); photos of close-ups have perspective: judge tiers by stud counts.
- Background polls with `until ! pgrep ...` hit the 10 min limit; the Blender finals keep running anyway.
