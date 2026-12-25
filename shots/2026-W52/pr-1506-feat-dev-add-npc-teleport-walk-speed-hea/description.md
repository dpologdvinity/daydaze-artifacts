#### Summary
- **Teleport to nearest NPC** button in **Go → Teleport**: places the player 1.2 m from the nearest mounted pedestrian facing them (clamped to the walkable area; no-op while seated or riding).
- **Walk speed** slider (`0.25×`–`5×`, step `0.25×`) and preset buttons (`0.5×`, `1×`, `2×`, `3×`, `5×`) in **Player → Movement**: scales player movement and gait speed in dev builds only (`getDevWalkSpeed()` always returns `1` in production; resets to `1` on reload / Reset prefs).
- **Heal nearest NPC** button in **Player → Cold**: clears caught infections and records the NPC in `healedNpcs` so natural hourly colds are also suppressed until re-infected via `infectNearestNpc()` or a player sneeze. Also clears queued build-up sneezes when healed.
- **Resize handle** on the bottom-right corner of the dev panel: persists `size` (`[width, height]`, min `280×200`) in `localStorage`, clamped to viewport bounds; double-click resets to default size.

#### Verification
- `node --experimental-strip-types --test src/client/world/dev/store.test.ts src/client/world/cold.test.ts` (12/12 passed)
- Pre-commit (`gitleaks`, `prettier`) and pre-push (`eslint`) hooks passed on both pushes
- Code review subagent found and resolved: cleared `healedNpcs` on player-sneeze re-infection and canceled pending build-up sneezes for healed NPCs in `Pedestrians.tsx`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1506-feat-dev-panel-npc-speed/README.md)