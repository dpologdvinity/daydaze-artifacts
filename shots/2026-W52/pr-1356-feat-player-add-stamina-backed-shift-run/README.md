# [#1356 feat(player): add stamina-backed Shift running, double-Shift sprint, and Space jump](https://github.com/dpologdvinity/daydaze/pull/1356)

https://github.com/dpologdvinity/daydaze/pull/1356

Merged 2026-12-23 09:15 UTC as `9a3fec4`. [All weeks](../../../README.md)

Issues: [#1357](https://github.com/dpologdvinity/daydaze/issues/1357)

Previous: [#1358 feat(city): make all outdoor land walkable to shoreline](../../2026-W52/pr-1358-feat-city-make-all-outdoor-land-walkable/README.md) | Next: [#1367 fix(avatar): add missing VP08 closet tiles](../../2026-W52/pr-1367-fix-avatar-add-missing-vp08-closet-tiles/README.md)

## What this PR did

Closes [#1357](https://github.com/dpologdvinity/daydaze/issues/1357)

Adds a pure stamina and energy system (`src/game/stamina.ts`) wired into movement (`Shift` run, double-Shift sprint), `Space` jumping (with dedicated baked Mixamo clips for standing, running, and sprinting jumps), food/drink needs, and the HUD.

##### Changes
- **Pure stamina logic** (`src/game/stamina.ts`, `src/game/stamina.test.ts`):
  - Two exertion tiers: **run** (`Shift`, `RUN_SPEED = 4.2 m/s`, `RUN_STAMINA_DRAIN_PER_SEC = 0.029`, ~31-32s straight) and **sprint** (double-tap `Shift` within `DOUBLE_SHIFT_MS = 600` + `W`/`ArrowUp`, `SPRINT_SPEED = 5.8 m/s`, `SPRINT_STAMINA_DRAIN_PER_SEC = 0.058`, ~15-16s straight).
  - Hitting `0` sets `exhausted` until stamina recovers past `RECOVER_AT` (`0.25` of cap).
  - Standing recovers stamina faster (`0.22/s`) than walking (`0.11/s`); gentle energy recovery happens at rest (`0.008/s`).
  - Hunger, thirst, and low energy lower max stamina cap (floor `0.25`), slow recovery, and raise exertion cost.
  - Jumping spends stamina and energy (`JUMP_STAMINA_COST = 0.22`, `JUMP_ENERGY_COST = 0.015`) and is blocked when too tired.
- **Input & pace** (`src/game/input.ts`, `src/game/dance/pace.ts`, `src/game/dance/pace.test.ts`):
  - Exported `SPRINT_CODES` (`ShiftLeft`, `ShiftRight`) and `JUMP_CODES` (`Space`).
  - `stepPace` ramps to `RUN_SPEED` (`4.2 m/s`) when running and `SPRINT_SPEED` (`5.8 m/s`) when sprinting with hands free.
- **Baked jump animations** (`art/doll/blender/mocap_clips.py`, `public/models/doll/anims.glb`, `public/models/doll/anims-m.glb`, `src/game/dance/mocap.ts`, `src/game/dance/mocapSources.ts`):
  - Added `jump-run` (`Mixamo Forward-Running-Jump`, `1.0s`) and `jump-sprint` (`Mixamo Jumping-From-a-Sprint`, `0.9s`) to the `core` pack for both female and male rigs (`122` animations each).
- **Client wiring** (`src/client/world/stamina.ts`, `src/client/world/stamina.test.ts`, `src/client/world/jump.ts`, `src/client/world/jump.test.ts`, `src/client/world/PlayerController.tsx`, `src/client/avatar/Doll.tsx`, `src/client/avatar/human/HumanDoll.tsx`, `src/client/food/store.ts`):
  - Hold `Shift` while moving to run; tap `Shift` then hold `Shift` + `W`/`ArrowUp` to sprint.
  - Press `Space` in any room (standing, walking, running, or sprinting) to jump unless an active minigame claims `Space` (`claimSpace()` in `usePressKeys`, `SurfPanel`, `PourPanel`, `BowlingPanel`, `GolfPanel`).
  - Plays `jump` standing (cancels on walk), `jump-run` walking/running, and `jump-sprint` sprinting; moving jumps play through without being interrupted by locomotion transition clips.
  - Eating food restores `+0.25` energy and drinking restores `+0.15` energy.
  - Exposes `data-stamina`, `data-energy`, `data-sprinting`, and `data-run-mode` on the canvas.
- **HUD** (`src/client/ui/phone/FoodHud.tsx`):
  - Shows Stamina (`Running`, `Sprinting`, `Catching breath`, or `Stamina`) and Energy meters only when active, exhausted, or energy is below `0.75`.

##### Verification
- `node --experimental-strip-types --test src/client/world/jump.test.ts src/client/world/stamina.test.ts src/game/stamina.test.ts src/game/dance/pace.test.ts src/game/dance/clips.test.ts src/game/credits.test.ts src/game/input.test.ts` -> 48/48 passed
- `ci/lint`, `ci/test`, `ci/build`, `Node minimum`, `codecov/patch` (98.77%), `Codacy`, `CodeQL`, `gitleaks`, `autofix` green on `3305cdf2f`.
- Reviewed PR screenshots (run `51277303093`) and approved `screenshot-review`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1356-feat-stamina-run-jump/README.md)

## Screenshots

**bowling**

| Before | After |
| --- | --- |
| <a href="bowling-before.jpg"><img src="bowling-before.jpg" width="320" alt="bowling"></a> | <a href="bowling.jpg"><img src="bowling.jpg" width="320" alt="bowling"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

**hungry-hud**

| Before | After |
| --- | --- |
| <a href="hungry-hud-before.jpg"><img src="hungry-hud-before.jpg" width="320" alt="hungry-hud"></a> | <a href="hungry-hud.jpg"><img src="hungry-hud.jpg" width="320" alt="hungry-hud"></a> |

**mini-golf**

| Before | After |
| --- | --- |
| <a href="mini-golf-before.jpg"><img src="mini-golf-before.jpg" width="320" alt="mini-golf"></a> | <a href="mini-golf.jpg"><img src="mini-golf.jpg" width="320" alt="mini-golf"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |

**walk-feminine-short-00**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-00-before.jpg"><img src="walk-feminine-short-00-before.jpg" width="320" alt="walk-feminine-short-00"></a> | <a href="walk-feminine-short-00.jpg"><img src="walk-feminine-short-00.jpg" width="320" alt="walk-feminine-short-00"></a> |

**walk-feminine-short-01**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-01-before.jpg"><img src="walk-feminine-short-01-before.jpg" width="320" alt="walk-feminine-short-01"></a> | <a href="walk-feminine-short-01.jpg"><img src="walk-feminine-short-01.jpg" width="320" alt="walk-feminine-short-01"></a> |

**walk-feminine-short-02**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-02-before.jpg"><img src="walk-feminine-short-02-before.jpg" width="320" alt="walk-feminine-short-02"></a> | <a href="walk-feminine-short-02.jpg"><img src="walk-feminine-short-02.jpg" width="320" alt="walk-feminine-short-02"></a> |

**walk-feminine-short-03**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-03-before.jpg"><img src="walk-feminine-short-03-before.jpg" width="320" alt="walk-feminine-short-03"></a> | <a href="walk-feminine-short-03.jpg"><img src="walk-feminine-short-03.jpg" width="320" alt="walk-feminine-short-03"></a> |

**walk-feminine-short-04**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-04-before.jpg"><img src="walk-feminine-short-04-before.jpg" width="320" alt="walk-feminine-short-04"></a> | <a href="walk-feminine-short-04.jpg"><img src="walk-feminine-short-04.jpg" width="320" alt="walk-feminine-short-04"></a> |

**walk-feminine-short-05**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-05-before.jpg"><img src="walk-feminine-short-05-before.jpg" width="320" alt="walk-feminine-short-05"></a> | <a href="walk-feminine-short-05.jpg"><img src="walk-feminine-short-05.jpg" width="320" alt="walk-feminine-short-05"></a> |

**walk-feminine-short-06**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-06-before.jpg"><img src="walk-feminine-short-06-before.jpg" width="320" alt="walk-feminine-short-06"></a> | <a href="walk-feminine-short-06.jpg"><img src="walk-feminine-short-06.jpg" width="320" alt="walk-feminine-short-06"></a> |

**walk-feminine-short-07**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-07-before.jpg"><img src="walk-feminine-short-07-before.jpg" width="320" alt="walk-feminine-short-07"></a> | <a href="walk-feminine-short-07.jpg"><img src="walk-feminine-short-07.jpg" width="320" alt="walk-feminine-short-07"></a> |

**walk-feminine-short-08**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-08-before.jpg"><img src="walk-feminine-short-08-before.jpg" width="320" alt="walk-feminine-short-08"></a> | <a href="walk-feminine-short-08.jpg"><img src="walk-feminine-short-08.jpg" width="320" alt="walk-feminine-short-08"></a> |

**walk-feminine-short-09**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-09-before.jpg"><img src="walk-feminine-short-09-before.jpg" width="320" alt="walk-feminine-short-09"></a> | <a href="walk-feminine-short-09.jpg"><img src="walk-feminine-short-09.jpg" width="320" alt="walk-feminine-short-09"></a> |

**walk-feminine-short-10**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-10-before.jpg"><img src="walk-feminine-short-10-before.jpg" width="320" alt="walk-feminine-short-10"></a> | <a href="walk-feminine-short-10.jpg"><img src="walk-feminine-short-10.jpg" width="320" alt="walk-feminine-short-10"></a> |

**walk-feminine-short-11**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-11-before.jpg"><img src="walk-feminine-short-11-before.jpg" width="320" alt="walk-feminine-short-11"></a> | <a href="walk-feminine-short-11.jpg"><img src="walk-feminine-short-11.jpg" width="320" alt="walk-feminine-short-11"></a> |

**walk-feminine-short-12**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-12-before.jpg"><img src="walk-feminine-short-12-before.jpg" width="320" alt="walk-feminine-short-12"></a> | <a href="walk-feminine-short-12.jpg"><img src="walk-feminine-short-12.jpg" width="320" alt="walk-feminine-short-12"></a> |

**walk-feminine-short-13**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-13-before.jpg"><img src="walk-feminine-short-13-before.jpg" width="320" alt="walk-feminine-short-13"></a> | <a href="walk-feminine-short-13.jpg"><img src="walk-feminine-short-13.jpg" width="320" alt="walk-feminine-short-13"></a> |

**walk-feminine-short-14**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-14-before.jpg"><img src="walk-feminine-short-14-before.jpg" width="320" alt="walk-feminine-short-14"></a> | <a href="walk-feminine-short-14.jpg"><img src="walk-feminine-short-14.jpg" width="320" alt="walk-feminine-short-14"></a> |

![walk-feminine-short-15](walk-feminine-short-15.jpg)

*walk-feminine-short-15*

![walk-feminine-short-16](walk-feminine-short-16.jpg)

*walk-feminine-short-16*

**walk-feminine-short**

| Before | After |
| --- | --- |
| <a href="walk-feminine-short-before.jpg"><img src="walk-feminine-short-before.jpg" width="320" alt="walk-feminine-short"></a> | <a href="walk-feminine-short.jpg"><img src="walk-feminine-short.jpg" width="320" alt="walk-feminine-short"></a> |
