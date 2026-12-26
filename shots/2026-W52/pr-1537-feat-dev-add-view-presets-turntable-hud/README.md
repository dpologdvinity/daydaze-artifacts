# [#1537 feat(dev): add view presets, turntable, HUD hide, hi-res shot & 3D overlays](https://github.com/dpologdvinity/daydaze/pull/1537)

https://github.com/dpologdvinity/daydaze/pull/1537

Merged 2026-12-26 07:33 UTC as `a660259`. [All weeks](../../../README.md)

Previous: [#1532 feat(ui): add close/hide X buttons to screen popups and status HUDs](../../2026-W52/pr-1532-feat-ui-add-close-hide-x-buttons-to-scre/README.md) | Next: [#1541 fix(ui): use kit Button in car meet panel](../../2026-W52/pr-1541-fix-ui-use-kit-button-in-car-meet-panel/README.md)

## What this PR did

#### Summary
- Added pure helpers in `src/client/world/dev/cameraPresets.ts` (+ `cameraPresets.test.ts`):
  - `computeCameraPreset` for `room`, `full`, `face`, `detail`, and `top-down` around `{ x, y, z, yaw }`.
  - `SHOT_RES_PRESETS` / `getShotResolution` for `Viewport`, `1280×720`, `1920×1080`, and `390×844`.
  - `stepTurntableOrbit` for horizontal orbiting around the camera target.
- Added `src/client/world/dev/DebugOverlays.tsx` mounted in `DevProbe.tsx`:
  - Walkable area polygon/blocker wireframe (`y = 0.05`, cyan surfaces / amber blockers).
  - Shadow camera frustum `THREE.CameraHelper` for shadow-casting directional lights.
  - Optional `VertexNormalsHelper` on the selected mesh.
- Added `src/client/world/dev/ViewExtras.tsx` in the View tab:
  - Hide HUD toggle (`data-dev-hide-hud="true"` on `<html>`, CSS hides `.app > :not(.world):not([data-dev-panel])` so the canvas and dev panel stay visible).
  - Camera preset buttons that enable free cam and ease smoothly to the target.
  - Turntable auto-orbit toggle and speed slider (`0.1`–`3.0` rad/s).
  - Resolution-aware PNG screenshot capture (temporarily resizes renderer, restores size/DPR/aspect in `finally`).
  - Overlay toggles and selected box dimension readout.
- Wired non-persisted view/overlay toggles and `actions.applyPreset` into `store.ts`, `DevProbe.tsx`, `DevPanel.tsx`, and `devPanel.css`.

#### Verification
- `node --experimental-strip-types --test src/client/world/dev/cameraPresets.test.ts src/client/world/dev/store.test.ts`: 13/13 passed.
- Prettier and pre-push ESLint passed on all changed files.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1537-feat-dev-panel-view/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
