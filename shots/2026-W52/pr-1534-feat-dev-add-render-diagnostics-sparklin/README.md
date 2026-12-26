# [#1534 feat(dev): add render diagnostics, sparkline, fog, shadows & DPR controls](https://github.com/dpologdvinity/daydaze/pull/1534)

https://github.com/dpologdvinity/daydaze/pull/1534

Merged 2026-12-26 06:34 UTC as `48a610e`. [All weeks](../../../README.md)

Previous: [#1535 feat(dev): add go history, bookmarks, share URL, timescale & schedule controls](../../2026-W52/pr-1535-feat-dev-add-go-history-bookmarks-share/README.md) | Next: [#1532 feat(ui): add close/hide X buttons to screen popups and status HUDs](../../2026-W52/pr-1532-feat-ui-add-close-hide-x-buttons-to-scre/README.md)

## What this PR did

#### Summary
- Add `pushSample` and `sampleStats` pure rolling-buffer helpers in `src/client/world/dev/format.ts` (+ tests).
- Add `topTriangleOffenders` pure scene walk in `src/client/world/dev/sceneUtil.ts` accounting for `InstancedMesh.count`, indexed/non-indexed geometries, and ancestor visibility (+ tests).
- Add runtime (non-persisted) render diagnostic fields (`programs`, `geoBaseline`, `texBaseline`, `fpsHistory`, `msHistory`, `dprOverride`) and `actions.stepFrame` / `actions.resetMemoryBaseline` in `src/client/world/dev/store.ts` (+ tests).
- Wire `DevProbe.tsx` to sample shader programs and 60-sample FPS/ms history on the 500ms tick, initialize/reset memory baselines per mounted scene, apply `dprOverride` (overriding `halfRes` cleanly), and render one frame on `stepFrame`.
- Expand `RenderSection.tsx` (with scoped styles in `devPanel.css`) with:
  - **Performance & Memory**: SVG sparkline (FPS / ms toggle) with min/avg/max, shader programs count, geometry/texture deltas with baseline reset, and collapsible Top 10 triangle offenders table with refresh and click-to-select.
  - **Rendering**: exposure + reset, DPR override slider (0.5–2.0) + reset, tone mapping selector, background color picker, FOV slider, and "Step 1 frame" when paused.
  - **Fog**: per-scene WeakMap stash/restore toggle, color picker, near/far sliders (`THREE.Fog`), density slider (`THREE.FogExp2`).
  - **Shadows**: `shadowMap.enabled` / `autoUpdate` toggles, manual "Update shadows" button, and per-shadow-casting light `castShadow`, `bias`, and `normalBias` controls.
  - Existing **Lights** section preserved.

#### Verification
- `node --experimental-strip-types --test src/client/world/dev/sceneUtil.test.ts src/client/world/dev/store.test.ts src/client/world/dev/format.test.ts` (21/21 passing)
- `npx prettier --write` on all 9 touched files (clean)
- Pre-push hooks: `gitleaks` passed, `eslint` passed (0 errors, 1 complexity warning in `RenderSection.tsx`).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1534-feat-dev-panel-render/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
