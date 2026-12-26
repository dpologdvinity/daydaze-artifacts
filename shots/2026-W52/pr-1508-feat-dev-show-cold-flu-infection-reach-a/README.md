# [#1508 feat(dev): show cold/flu infection reach and distances in dev panel](https://github.com/dpologdvinity/daydaze/pull/1508)

https://github.com/dpologdvinity/daydaze/pull/1508

Merged 2026-12-26 02:03 UTC as `aa8611a`. [All weeks](../../../README.md)

Previous: [#1473 feat(assets): add detailed mature farm crops](../../2026-W52/pr-1473-feat-assets-add-detailed-mature-farm-cro/README.md) | Next: [#1408 feat(crafting): assemble and keep handmade crafts](../../2026-W52/pr-1408-feat-crafting-assemble-and-keep-handmade/README.md)

## What this PR did

#### Summary
Adds a dev-only infection distance and spray-cone visualizer to the Dev Panel (**Player → Cold & health → Show reach / Hide reach**):

- **Pure helper (`src/game/coldReach.ts`)**: Computes distance (`m`) and directional outgoing (`you → npc`) and incoming (`npc → you`) sneeze/cough infection chances via the real `sneezeInfectionChance` / `coughInfectionChance` functions, plus range/avoidance flags.
- **3D ground overlay (`src/client/world/dev/ColdReachOverlay.tsx`)**: Renders inside `DevProbe` (dev-only, zero per-frame allocations, full geometry/material disposal on unmount):
  - Player forward sneeze (`2.6 m`, `±35°`) and cough (`1.8 m`) cones (green when masked).
  - Player `sickAvoidance` ring when sick.
  - Up to 8 closest mounted NPCs (within `12 m`): `2.6 m` ground range ring, forward sneeze/cough cones when `yaw` is available, and color-coded connecting distance lines (red = active infection chance, orange = inside sneeze distance, yellow = inside avoid radius, cyan = outer range).
- **DevPanel live readout**: Toggle button plus compact table of up to 5 closest NPCs showing `[SICK]`, distance (`m`), `you→` sneeze/cough `%`, and `→you` sneeze/cough `%`.
- **Yaw tracking**: Stores optional `yaw` on `mountedWalkers` from `Pedestrians.tsx` and adds `collectReachCharacters()`.

#### Verification
- `npx prettier --write` on all 8 touched files
- `node --experimental-strip-types --test src/game/coldReach.test.ts src/client/world/cold.test.ts` — 9/9 passed

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1508-feat-cold-reach-dev/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
