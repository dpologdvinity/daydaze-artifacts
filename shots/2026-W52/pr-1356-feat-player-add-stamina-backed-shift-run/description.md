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