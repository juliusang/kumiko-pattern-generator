# Kumiko Pattern Generator — Build Plan

## Context
Goal: an interactive **kumiko pattern generator** with real-time sliders, a Three.js 3D
viewer, and **STL export** for 3D printing (with an optional solid **backing**). This
replaces the manual per-pattern workflow of Bambu's "Parametric Model Maker" (the source of
the existing `Pattern_*.3mf` files: ~60 mm square, multi-object layered panels, mm units).

Decisions locked with the user:
- **Patterns (Core 6):** Asanoha, Sakura, Kagome, Masu-koushi (square grid),
  Senbon-koushi (linear bars), Shippo (interlocking circles).
- **Delivery:** one self-contained `index.html` (Three.js + polygon-clipping via CDN import
  map). No build step — double-click to open. Needs internet for the CDN modules.
- **Backing export:** UI toggle — either one fused watertight solid, or pattern + backing as
  two separate STLs (for multi-material/color).
- **Extras:** outer frame/border, non-square panels, chamfered front edges,
  presets (localStorage) + live size/volume/mass estimate.

## Architecture (single `index.html`)
1. **Pattern engine** — each pattern is a pure function `(interiorRect, pitch, params) ->
   segments[]` (stick centerlines as `[x1,y1,x2,y2]`), clipped to the interior via
   Liang–Barsky. Shared triangular-lattice helper feeds Asanoha (edges + centroid spokes)
   and Kagome (edge-midpoint triangles → trihexagonal). Masu/Senbon are line grids; Shippo
   is polygonal circles on a square grid (r = s/√2 → classic seven-treasure overlap); Sakura
   is a hex-grid rosette (approximate, tunable against the reference).
2. **Geometry build (two paths):**
   - *Fast preview* (on slider drag): each segment → oriented `BoxGeometry`, merged with
     `mergeGeometries`. Instant, overlaps hidden visually.
   - *Clean export* (on settle / export): each segment → a capped rectangle polygon; **union
     all** with `polygon-clipping` (divide-and-conquer) + a frame ring → `THREE.Shape`s with
     holes → `ExtrudeGeometry` (bevel = chamfer). Manifold, clean STL.
3. **Backing:** full-panel box behind the pattern (top at z=0). Fused = export pattern+backing
   as one group; separate = two STL downloads.
4. **Viewer:** renderer + OrbitControls + hemisphere/directional lights, warm-wood
   `MeshStandardMaterial`, auto-fit camera, resize handling.
5. **UI:** left sidebar of labelled sliders/selects bound to a `params` object; debounced
   rebuild; buttons Export / Reset / Fit; preset save/load/delete in `localStorage`; info
   readout (panel W×H×D, solid volume cm³, ~mass g @100% PLA, triangle count).
6. **Export:** `STLExporter` (binary) → Blob download. Guards: clamp min pitch, cap segment
   count, try/catch union with box-merge fallback.

## Files
- `index.html` — the whole app (new).
- `README.md` — usage + parameter notes (new).

## Verification
- Node smoke-test of the pure pattern generators (segment counts finite, within bounds, no
  NaN) before shipping.
- Open in browser: cycle all 6 patterns, drag every slider, toggle backing + export modes,
  export STL and confirm it downloads; eyeball geometry against the reference sheet.
- Note pattern-fidelity caveats (Sakura/Shippo tunable) for a follow-up pass.
