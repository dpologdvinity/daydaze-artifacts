# [#1536 feat(dev): add scene type filters, solo, gizmo, texture info & edit ledger](https://github.com/dpologdvinity/daydaze/pull/1536)

https://github.com/dpologdvinity/daydaze/pull/1536

Merged 2026-12-26 05:05 UTC as `8726543`. [All weeks](../../../README.md)

Previous: [#1533 feat(cold): realistic cover range and lingering uncovered germ clouds](../../2026-W52/pr-1533-feat-cold-realistic-cover-range-and-ling/README.md) | Next: [#1478 feat(assets): display plated home cooking recipes](../../2026-W52/pr-1478-feat-assets-display-plated-home-cooking/README.md)

## What this PR did

#### Summary
- Add pure helpers in `src/client/world/dev/inspectorUtil.ts` (`objectMatchesTypeFilter`, `geometryStats`, `materialTextures`, `countMaterialUsers`, `createDiffLedger` / `diffLedger`) with unit tests in `inspectorUtil.test.ts`.
- Add `gizmoMode` (`"off" | "translate" | "rotate" | "scale"`) to `src/client/world/dev/store.ts` (transient, defaults to `"off"`).
- Add type filter chips (`All`, `Mesh`, `Instanced`, `Light`, `Camera`, `Group`) to `SceneTree.tsx`, showing matching objects flat (up to `ROW_LIMIT`) with match count when a filter is active.
- Upgrade `Inspector.tsx` with:
  - Geometry stats (vertices, triangles, instances, bounding box W×H×D).
  - Material user count and assigned textures list (slot, `W×H`, wrap mode).
  - Solo / isolate selection toggle (stashes/restores direct scene children's `visible` flags).
  - Transform gizmo mode chips (`Off` / `Translate` / `Rotate` / `Scale`).
  - Edited objects ledger with "Copy all edits" and "Clear ledger" buttons.
- Attach drei `<TransformControls>` in `DevProbe.tsx` when `selection && selection.instanceId === null && gizmoMode !== "off"`, pausing `OrbitControls` while dragging and recording finished drags in `diffLedger`.

#### Test plan
- `node --experimental-strip-types --test src/client/world/dev/inspectorUtil.test.ts src/client/world/dev/sceneUtil.test.ts src/client/world/dev/store.test.ts src/client/world/dev/transform.test.ts` (22/22 passed)
- CI will run full typecheck, lint, test, and build.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1536-feat-dev-panel-scene/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
