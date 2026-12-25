# RaySurfaceBerth

[配布ZIPをダウンロード](./RaySurfaceBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Finite Blender Shrinkwrap Project routing for stacked planar layers.** Decide shared projection direction, distance limit, face culling and negative-direction inversion, with limited exceptions and weighted change costs. Protect vertices expected to remain unchanged and route others to named rectangular target layers. Important empirical behavior: Blender 4.3.2 can reject a culled nearest ray hit without continuing to a farther permitted plane. This planner uses that measured behavior, rather than assuming transparent backfaces.

## Run
Python 3.10+ (standard library):
```sh
python3 ray_surface_berth.py examples/layer-kit.json plan.json
blender -b --disable-autoexec --python-exit-code 8 --python blender_export.py -- examples/layer-kit.json plan.json my-proof
```
The second command creates a new editable projection-proof.blend and native-proof.json, evaluating real Shrinkwrap modifiers and verifying output Z, unchanged XY, triangle incidence and intended layer. Refuses HOLD, stale reports and existing output directories. Does not modify an existing .blend. View included examples/native/layer-kit-before.blend and after.blend in Blender (target layer meshes are wire display, source meshes editable). No automatic change to artwork, model imports or protected source files. Original modeled coordinates and topology remain in each un-applied modifier object.

## Finite model
Units 1 tick = 1/1024 Blender unit. 1–20 assets, 1–48 unique recipes. Each asset 1–16 horizontal rectangular layers at unique Z, normal +1 or -1, rectangle [xmin,xmax,ymin,ymax] integer bounds. Source 1–64 distinct integer XYZ vertices (±32768), optional nondegenerate triangular faces. Source point cannot coincide with an overlapping plane or rectangle edge. No rotation/scale/parent, subdivision, offset, vertex group, auxiliary target, target modifications, sloped/curved surfaces or topology deformation safety claim.

Recipe id + direction UP/DOWN/BOTH, limit (0 = unlimited), cull OFF/FRONT/BACK, invert bool (only meaningful when negative direction enabled and cull not OFF). Target normal determines face side for that ray. Determine nearest geometrically intersected layer independently in each enabled direction; if rejected by face cull, do not continue farther in that direction. Among accepted hits within limit choose closest; if none KEEP original. Equality with finite limit and equal-distance accepted opposite hits are conservative AMBIGUOUS, never valid for READY. Every vertex desired is a layer ID or KEEP. before recipe, locked, positive change_cost and nonnegative override_cost per asset; base_before/base_change_cost and exception_cap global. Objective weighted total, exceptions, changed assets, base recipe order, then per-asset recipe order. Common value is planning convention, not linked Blender setting. Exact finite enumeration relative to modeled rules only.

## Cases and proof
- layer-kit: 20 original mismatched vertices→0, shared face_short (BOTH, limit600, FRONT, invert), one UP exception, cost14, five changed objects.
- no-exception / locked-upper / far-blocked: HOLD. In far-blocked case, nearest culled layer does not expose farther target.
- limit-guard / tie-guard: HOLD; native boundary behavior observed but not treated as admissible.
- actual synthetic .blend and reports, RaySurfaceBerth-overview.pdf. bash tests/verify_release.sh NEW_TEMP_DIRECTORY with Blender4.3.2 and ReportLab reproduces all evidence.

No guarantee about arbitrary geometry, floating point boundaries, normal/UV/material outcomes, face collapse/intersection or real-world manufacturing. MIT, synthesized inputs only. See METHODS.md/VERIFICATION.md.
