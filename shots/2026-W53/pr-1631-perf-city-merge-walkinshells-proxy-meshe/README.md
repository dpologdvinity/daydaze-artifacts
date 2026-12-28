# [#1631 perf(city): merge WalkInShells proxy meshes and drop unused cityDream.set](https://github.com/dpologdvinity/daydaze/pull/1631)

https://github.com/dpologdvinity/daydaze/pull/1631

Merged 2026-12-28 05:17 UTC as `d181879`. [All weeks](../../../README.md)

Issues: [#1629](https://github.com/dpologdvinity/daydaze/issues/1629)

Previous: [#1606 perf(city): cull occluded city detail inside walk-ins on low tier](../../2026-W53/pr-1606-perf-city-cull-occluded-city-detail-insi/README.md) | Next: [#1625 fix(avatar): rebuild slick-pony with full source geometry and matching root cap](../../2026-W53/pr-1625-fix-avatar-rebuild-slick-pony-with-full/README.md)

## What this PR did

Fixes [#1629](https://github.com/dpologdvinity/daydaze/issues/1629)

##### Summary
- Merged all 21 per-venue furnishing proxy meshes in `WalkInShells.tsx` into a single indexed `BufferGeometry` (`WALK_IN_MERGED_CALLS` / `WALK_IN_DRAW_CALLS` = 7 total) with a reusable index-compaction helper (`compactProxyIndices` in `src/game/city/walkInShells.ts`). When `WalkInInteriors` mounts a venue, `useLayoutEffect` excludes that venue's index range and updates `drawRange` (hiding the mesh when 0 indices remain) with zero per-update allocations and unchanged geometry, vertex colors, material, and shadow casting/receiving.
- Removed the dead `cityDream` import and `cityDream.set({ spots: plan.dream })` call from `CityScene.tsx` (verified nothing reads `cityDream` anywhere in the repo).
- Updated `walkInShellsCost` in `src/game/city/budget.ts` to reflect the single merged proxy mesh (removing the now-unused `WALK_IN_PROXY_ALWAYS_SEEN` constant and unused `alwaysSeen` parameter on `worstView`), and updated the `WALK_IN_DRAW_CALLS` comment in `src/game/city/walkIns.ts`.
- Tightened draw-call ceilings across `budget.test.ts`, `interiorBudget.test.ts`, `walkIns.test.ts`, and `meshyFacadeProps.test.ts`, and added unit tests for `compactProxyIndices`.

##### Draw-call savings (low tier)
| Metric | Before | After | Delta |
| --- | ---: | ---: | ---: |
| `walkInShellsCost` (spawn street) | 19 draws / 4,852 tris | 7 draws / 5,020 tris | -12 draws (+168 tris) |
| `walkInShellsCost` (overview) | 27 draws / 5,020 tris | 7 draws / 5,020 tris | -20 draws (0 tris) |
| Worst street grid | 343 draws | 325 draws | -18 draws |
| Worst overview grid | 332 draws | 312 draws | -20 draws |
| Park gate / fine-grid peak | 332 / 353 draws | 314 / 335 draws | -18 / -18 draws |
| Worst facade grid | 344 draws | 326 draws | -18 draws |
| Beachside drinks view | 282 draws | 262 draws | -20 draws |
| Worst walk-in point | 325 draws | 307 draws | -18 draws |
| Sidewalk streamed / street room | 335 / 321 draws | 317 / 301 draws | -18 / -20 draws |

##### Verification
- Targeted tests (55/55 passed): `budget.test.ts`, `meshyFacadeProps.test.ts`, `walkIns.test.ts`, `realCityCosts.test.ts`, `interiorBudget.test.ts`
- Verified `mergeGeometries` index ordering with Three.js
- `prettier --write` + `eslint` on touched files (0 errors; 2 pre-existing complexity warnings in `CityScene.tsx` and `budget.ts`)
- `pre-commit` (gitleaks, prettier) and `pre-push` (eslint) hooks passed

Shots: city-day city-walk-in-karaoke spot-pulse

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1631-perf-walkin-shells-merge-1629/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*

![city-walk-in-karaoke](city-walk-in-karaoke.jpg)

*city-walk-in-karaoke*

![spot-pulse](spot-pulse.jpg)

*spot-pulse*
