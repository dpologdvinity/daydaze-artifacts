# [#1501 feat(graphics): optimize LOD distances from perceptual testing and add Distance detail setting](https://github.com/dpologdvinity/daydaze/pull/1501)

https://github.com/dpologdvinity/daydaze/pull/1501

Merged 2026-12-26 03:44 UTC as `0ded418`. [All weeks](../../../README.md)

Previous: [#1523 refactor(city): remove the unreachable painted water tower](../../2026-W52/pr-1523-refactor-city-remove-the-unreachable-pai/README.md) | Next: [#1505 feat(home): add customizable freshwater aquarium](../../2026-W52/pr-1505-feat-home-add-customizable-freshwater-aq/README.md)

## What this PR did

#### Summary
Why cars and people looked ugly from a distance, the measured math behind fixing it, and a new user-facing **Distance detail** setting (`Performance` / `Both` / `Visuals`).

##### Root causes
1. **Narrow camera lens (`WIDE_FOV = 38°`)**: Objects project **1.68× larger** than in a 60° FOV game, so aggressive cutoffs hit hard:
   - `NEAR_BODY = { low: 8, high: 35 }` switched cars to `-lo` (10-gon rimless discs + collapsed hood/roof detail) at **284 px tall** on low and **65 px tall** on high.
   - `Traffic.tsx` and `ParkedCars.tsx` measured distance from `player.pos` instead of `camera.position`, downgrading cars sitting right in front of the camera behind the player.
   - `HumanDoll.tsx` hid eyeballs and switched to `body-lo` at **0 m** (low NPCs) and **9 m** (high, **296 px tall**, 4.2 px eyes).
   - Only 1 (low) / 4 (high) pedestrians were live dolls; the rest used 875-tri 2-pose flip-books (`crowd/*-far.glb`, 256 px WebP).
2. **Low-tier split-pool overhead**: Keeping both `near` and `-lo` car instanced pools on low tier actually *added* 2–5 draw calls compared to drawing near bodies across low's 80 m traffic range.

##### Perceptual LOD test (Blender 5.3 Workbench, 1080p, FOV 38°)
- **Sedan** (`near` 4,679 tris incl. 4 wheels):
  - `70%` body (3,777 tris): SSIM 0.976 (8 m) → 0.989 (50 m) → 0.991 (120 m)
  - `50%` body (3,179 tris): SSIM 0.966 (8 m) → 0.983 (50 m) → 0.988 (120 m)
  - Shipped `-lo` (1,019 tris): SSIM **0.917** (8 m) → **0.935** (35 m) → **0.958** (120 m)
- **Ambulance** (`near` 6,676 tris):
  - `70%` body (5,175 tris): SSIM 0.964 (8 m) → 0.981 (120 m)
  - Shipped `-lo` (1,002 tris): SSIM **0.744** (8 m) → **0.781** (35 m) → **0.809** (120 m) (loses lightbar/mirrors/grille/rims)
- **Doll body** (`body.glb` 31.5k vs `body-lo.glb` 3.2k): SSIM 0.932 (5 m) → 0.944 (9 m) → 0.954 (15 m) → 0.960 (20 m) → 0.966 (30 m)
- **Crowd figure** (`crowd-near` 2,993 vs `crowd-far` 875): SSIM 0.942 (5 m) → 0.951 (9 m) → 0.959 (15 m) → 0.965 (25 m) → 0.970 (40 m)

##### Changes
- Added pure, tested `src/game/city/lod.ts` (+ `lod.test.ts`) centralizing `performance` / `balanced` (`Both`) / `visuals` thresholds for cars, dolls, pedestrians, chat groups, crowd radius, Meshy props, street furniture, and trees.
- Added `lod: LodMode` to `Graphics` (`src/game/graphics.ts`) with safe validation/migration for older saves and a **Distance detail** segmented control in `GraphicsPanel.tsx`.
- Switched `Traffic.tsx` and `ParkedCars.tsx` LOD checks from `player.pos` to `camera.position`.
- Updated `NEAR_BODY = { low: 80, high: 110 }` (`src/game/city/carDetail.ts`) and `trafficCost()` (`src/game/city/budget.ts`) to price the single full-body pool accurately on low tier.
- Wired `lod` into `Traffic.tsx`, `ParkedCars.tsx`, `HumanDoll.tsx`, `Pedestrians.tsx`, `ChatGroups.tsx`, `MeshyStreet.tsx`, `CityFurniture.tsx`, and `CityTrees.tsx`.

##### Low-tier budget impact (before → after)
| Spot | Tris (cap 580k–600k) | Draws (cap 235–250) |
|---|---|---|
| spawn `[8, 12]` | 190k → **263k** | 160 → **158 (-2)** |
| crossing `[-144, 0]` | 183k → **216k** | 148 → **143 (-5)** |
| crossing `[0, 0]` | 195k → **271k** | 166 → **161 (-5)** |
| park gate `[254, -270]` | 253k → **337k** | 231 → **231 (0)** |
| beach `[0, 250]` | 177k → **239k** | 154 → **149 (-5)** |

##### Verification
- Targeted unit tests: `lod.test.ts`, `carDetail.test.ts`, `graphics.test.ts`, `save.test.ts`, `budget.test.ts` (116/116 pass), `furniture.test.ts` (4/4 pass).
- Pre-commit (gitleaks, prettier) and pre-push (ESLint) passed.
- CI will run full typecheck, build, Playwright, and PR screenshots.

##### Known follow-up (not in this PR)
- Regenerating higher-quality `cars/*-lo.glb` (keeping rims + ~50–65% body tris for far distances past 110 m) would fix `ambulance-lo` / `sedan-lo` visually on distant high-tier traffic too.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1501-feat-distance-detail/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*

![graphics-menu](graphics-menu.jpg)

*graphics-menu*

![plaza](plaza.jpg)

*plaza*

![spot-patisserie](spot-patisserie.jpg)

*spot-patisserie*

![spot-pulse](spot-pulse.jpg)

*spot-pulse*

**spot-velvet-room**

| Before | After |
| --- | --- |
| <a href="spot-velvet-room-before.jpg"><img src="spot-velvet-room-before.jpg" width="320" alt="spot-velvet-room"></a> | <a href="spot-velvet-room.jpg"><img src="spot-velvet-room.jpg" width="320" alt="spot-velvet-room"></a> |
