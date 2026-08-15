# Kumiko Pattern Generator

A self-contained, parametric generator for traditional Japanese **kumiko** panels, with a
live 3D viewer and **STL export** for 3D printing. Everything runs in one file — no build step.

## Run it

Double-click **`index.html`** (opens in Chrome / Edge / Firefox). An internet connection is
required the first time you open it, because Three.js, the Clipper geometry library, and the
manifold-3d CAD kernel (WASM) load from a CDN (they are then browser-cached). The pattern appears
immediately as a preview; the watertight mesh is ready once the manifold engine finishes loading.

> If your browser ever blocks the CDN modules over `file://`, serve the folder locally instead:
> run `python -m http.server` in this folder and open `http://localhost:8000`.

## Patterns (Core 6)

| Pattern | 日本語 | Notes |
|---|---|---|
| **Asanoha** | 麻の葉 | Hemp-leaf stars on a triangular lattice |
| **Sakura** | 桜 | Hex-grid floral rosette *(stylised — tunable)* |
| **Kagome** | 籠目 | Trihexagonal basket weave (triangles + hexagons) |
| **Masu-koushi** | 枡格子 | Square lattice |
| **Senbon-koushi** | 千本格子 | Dense vertical bars; horizontal bars as a single top/bottom rail with clusters between (bars-per-group and gap adjustable) |
| **Shippo** | 七宝 | Interlocking circles (seven treasures) |

## Controls

- **Sizing mode** – choose how the pattern is scaled:
  - **By pattern size (mm)** – you set the motif/repeat size directly; the number of repeats then
    follows the panel size (grow the panel → more repeats at the same scale). Best for keeping a
    consistent look across different panel sizes.
  - **By repeat count** – you set how many times the pattern repeats across the short side; the
    motif size is derived from the panel size.
  The estimate panel always shows both the resulting **pattern size (mm)** and the **~repeat count**.
- **Panel width / height** (mm) – tick *Lock to square* to keep them equal, untick for rectangular panels.
- **Strip width** (mm) – thickness of the kumiko "sticks" (the walls of the pattern). Keep ≥ ~1.2 mm for reliable FDM printing.
- **Pattern depth** (mm) – how far the pattern is extruded (the printed thickness of the grille).
- **Frame / border width** (mm) – solid outer border; set to 0 for no frame.
- **Backing** – tick *Print with a solid backing* to fuse a solid back plate behind the pattern
  (turns the open grille into a solid decorative tile / lamp face). Set its thickness, and choose:
  - **Fused** – pattern + backing exported as one watertight STL (single-colour print).
  - **Separate** – two STLs (`…_pattern.stl` + `…_backing.stl`) for multi-material / two-colour prints.
- **Export STL** – saves the current design. In Chrome/Edge a native **Save As** dialog lets you
  choose the file name and location; other browsers fall back to a normal download. **Fit view**
  re-centres the camera. **Reset** restores defaults.
- **Presets** – save/load/delete named parameter sets. Saving under a name that already exists
  asks you to confirm before overwriting it. These live in your browser's `localStorage`
  (per-browser, per-machine — they don't travel with the file). Use **Export to file… / Import
  from file…** to save the whole preset set to a portable `kumiko_presets.json` you can back up,
  move between machines, or share; importing merges into your existing presets (same names overwrite).
- **Pattern options** – some patterns show extra controls of their own. Selecting **Senbon-koushi**
  reveals *Bars per group*, *Gap between groups*, and *Gap from frame* (the rail-to-frame spacing,
  independent of the between-group gap), which control the repeating clusters of horizontal bars.
- **Estimate** – live panel size, solid volume (cm³), rough mass (g at 100 % PLA), and triangle count.

**Tip:** every slider value can be set precisely — **double-click the number** next to a slider,
type an exact value, and press **Enter** (or click away) to apply; **Esc** cancels. Typed values
are clamped to the slider's range and snapped to its step.

The viewer: **drag** to orbit, **scroll** to zoom, **right-drag** to pan.

## How it works (geometry)

Each pattern emits a network of stick centre-lines. Those lines are stroked into strips of the
chosen width using **Clipper** polygon offsetting (integer arithmetic → robust, no self-
intersection failures), clipped to the interior, and unioned with the frame into a set of 2D
contours. Those contours are then extruded into a **watertight, manifold** solid with
[**manifold-3d**](https://github.com/elalish/manifold) (a WASM CAD kernel) — this guarantees every
STL is closed with no non-manifold/open edges, even for hundreds of holes. With a fused backing,
the pattern and backing plate are combined with a true boolean union. STLs are written as binary
via Three.js `STLExporter`.

Slider *dragging* shows a fast merged-box preview; the watertight rebuild follows a moment after
you settle. On first load the app briefly shows the preview while the manifold engine downloads,
then switches to the watertight mesh.

> **Note:** an earlier version extruded with Three.js `ExtrudeGeometry`, whose earcut triangulator
> silently under-triangulates polygons with many holes, producing STLs with open edges (reported
> by slicers as "non-manifold edges"). manifold-3d replaces that path. A **chamfer** control was
> also removed in this change; it will return once implemented in a watertight way.

## Printing tips

- Print the panel **flat on the bed**. With a backing, put the backing on the bed (pattern up).
- Strip width ≥ nozzle-friendly (≈ 1.2–2 mm for a 0.4 mm nozzle) prints most reliably.
- Overlapping strips form a single fused body — modern slicers (Bambu/Orca, Prusa, Cura) handle it directly.

## Known limitations / next steps

- **Sakura** and **Shippo** are geometric interpretations; they can be tuned closer to the
  reference sheet on request. The engine is line-network based, so adding the remaining 12
  reference patterns (Shokko, Seikaiha, the Kikkō family, Rindō, etc.) is mostly a matter of
  writing new centre-line generators.
- Very high density is capped (~9,000 sticks) to keep the UI responsive; lower the density if you
  hit the cap.
