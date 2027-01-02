# [#2334 feat(avatar): bake Cosindra standing surrender mocap for hands-up](https://github.com/dpologdvinity/daydaze/pull/2334)

https://github.com/dpologdvinity/daydaze/pull/2334

Merged 2027-01-02 07:06 UTC as `fc9b5a6`. [All weeks](../../../README.md)

Issues: [#38](https://github.com/dpologdvinity/daydaze/issues/38)

Previous: [#2335 feat(avatar): add Bow Braids with independent bow color](../../2026-W53/pr-2335-feat-avatar-add-bow-braids-with-independ/README.md) | Next: [#2348 feat(art): shiver clip from Cosindra idle-cold (#77)](../../2026-W53/pr-2348-feat-art-shiver-clip-from-cosindra-idle/README.md)

## What this PR did

Closes [#38](https://github.com/dpologdvinity/daydaze/issues/38)

#### Summary
- Retargets and bakes Cosindra MotionSmith's standing surrender clip (`Cosindra_surrender_standing_take3.fbx`, frames 21–42) onto both the female and male doll rigs in the `moves` pack (`public/models/doll/anims-moves.glb`, `public/models/doll/anims-moves-m.glb`).
- Adds `CLIP_WINDOW` in `art/doll/blender/mocap.py` so takes with a lead-in raise (frames 1–20) loop only the overhead hands-up hold (`0.7 s`, loop-eased).
- Moves `hands-up` from the procedural `DANCE_MOVES` entry in `src/game/dance/moves.ts` to the baked `MOCAP_EMOTE_IDS` catalog (`src/game/dance/mocap.ts`, `src/game/dance/mocapSources.ts`). `Heist.tsx` already plays `dance="hands-up"` when `frame.caught` is true, and `GAME_CLIP_IDS` keeps it out of the solo dance picker.
- Documents the asset license (`Cosindra Library License (free commercial use, no attribution required)`) in `docs/assets.md` and `src/game/core/credits.ts`.

Shots: city-heist-hands-up city-heist-bust

#### Verification
- `node --experimental-strip-types --test src/game/dance/moves.test.ts src/game/dance/clips.test.ts src/game/dance/packs.test.ts src/game/core/credits.test.ts` — 41/41 passing
- `npx prettier --check` on touched TS/MD files — passed
- `ruff check art/doll/blender/mocap.py art/doll/blender/mocap_clips.py` — passed
- Verified retargeted joint positions in Blender (hands ~0.4 m overhead, upright torso, feet grounded, clean loop wrap).

#### Notes
- The remaining Cosindra surrender takes (`surrender_hands_up`, `kneeling_surrender_idle`, `surrender_lower_hands`) stay in `local-assets/animations/` unused for potential future transitions.
- `ArrestSequence.tsx` is still a text overlay with no doll to animate yet.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2334-feat-hands-up-mocap/README.md)

## Screenshots

![city-heist-bust](city-heist-bust.jpg)

*city-heist-bust*

![city-heist-hands-up](city-heist-hands-up.jpg)

*city-heist-hands-up*
