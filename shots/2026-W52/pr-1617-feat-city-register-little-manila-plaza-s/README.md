# [#1617 feat(city): register Little Manila plaza spec, luminaire, and bandstand](https://github.com/dpologdvinity/daydaze/pull/1617)

https://github.com/dpologdvinity/daydaze/pull/1617

Merged 2026-12-27 22:32 UTC as `65b7099`. [All weeks](../../../README.md)

Issues: [#1024](https://github.com/dpologdvinity/daydaze/issues/1024)

Previous: [#1609 feat(city): make the storm event look like a thunderstorm](../../2026-W52/pr-1609-feat-city-make-the-storm-event-look-like/README.md) | Next: [#1616 fix(avatar): improve tall boot clearance under existing garments](../../2026-W53/pr-1616-fix-avatar-improve-tall-boot-clearance-u/README.md)

## What this PR did

Refs [#1024](https://github.com/dpologdvinity/daydaze/issues/1024)

Slice 1 of the Little Manila plaza and performance nook:

- Adds concise design spec in `docs/specs/2026-12-27-little-manila-plaza.md` specifying the south avenue lot (`x: -216..-193, z: 14..38`, strictly inside Little Manila `x < -192`), clearances from `manila-6` (`HALO-HALO`), `museum` (`MUSEO`), `glass-tower`, `infill-178`, streets, and East District food street decor (`x = -310, z = 52.9..58.1`), plus walkable route checks.
- Copies both archived creative heritage GLBs unchanged (sha256 verified) to `public/models/meshy/little-manila-plaza/`:
  - `little-manila-plaza-capiz-luminaire.glb` (`0d064e3c86c13c6780a6252dc1bf833284a10e6649a48304a05a532cb7645279`, 7,528 tris, 2 draws, baked emissive, `qa_glb.mjs` PASS at 8k)
  - `little-manila-mango-leaf-bandstand.glb` (`abad696d53f40fcf26a0677c217fd44d9a0d8898e0dffe1292cc71e07ecc3339`, 10,500 tris, 1 draw, `qa_glb.mjs` PASS at 16k)
- Note: `gltf-transform` CLI is not installed in this environment; validated both shipped GLBs with `art/lib/blender/qa_glb.mjs`.
- Registers both assets in `src/game/meshyModels.ts`, `art/little-manila/README.md`, `docs/assets.md`, and `src/game/credits.ts`.
- Places both through `src/game/city/meshyDecor.ts` (`reach: { low: 60, high: 140 }`):
  - `little-manila-plaza-capiz-luminaire` at `[-209.5, 0, 20.5]`, `scale: 1`, `yaw: Math.PI`, 1 base disc blocker (`r = 0.48 m`)
  - `little-manila-mango-leaf-bandstand` at `[-204, 0, 29]`, `scale: 1`, `yaw: 0`, 6 measured post disc blockers (`r = 0.34 m`, interior and 3.77 m front bay open)
- Adds placement, clearance, blocker, and radius-aware walk tests in `src/game/city/meshyDecor.test.ts`.

Shots: room=city&quality=low&time=14:00&at=-204,13&cam=-204,2.6,10,-204,1.6,29 room=city&quality=low&time=21:30&at=-208,16&cam=-211.5,2.2,15.5,-206,1.8,25

#### Verification

- `node --experimental-strip-types --test src/game/city/meshyDecor.test.ts src/game/city/meshyDecorSkylineB.test.ts src/game/credits.test.ts src/game/meshyModels.test.ts src/client/city/meshyDecor.test.ts` — 40/40 pass
- `npx eslint` on touched TS files + pre-push `eslint` — pass
- `npm run lint:deps` — 0 violations (1,462 modules, 8,519 dependencies)
- `npx prettier --check` + pre-commit `prettier` / `gitleaks` — pass
- `npx markdownlint-cli2` — 0 issues
- `node art/lib/blender/qa_glb.mjs` on both copied GLBs — PASS
- `scripts/shots/pr-shot-request.ts` validated the `Shots:` line above
- Slice 2 (paving surface, seating, greenery, `BandShell.tsx`-inspired stage dressing, lighting mood, music event integration) stays out of scope for this draft PR.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1617-feat-little-manila-plaza-1024/README.md)

## Screenshots

![room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29](room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29.jpg)

*room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29*

![room-city-quality-low-time-21-30-at-208-16-cam-211-5-2-2-15-5-206-1-8-25](room-city-quality-low-time-21-30-at-208-16-cam-211-5-2-2-15-5-206-1-8-25.jpg)

*room-city-quality-low-time-21-30-at-208-16-cam-211-5-2-2-15-5-206-1-8-25*
