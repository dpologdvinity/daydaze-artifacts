# [#1211 fix(rooms): keep seal show active across Aquarium remounts](https://github.com/dpologdvinity/daydaze/pull/1211)

https://github.com/dpologdvinity/daydaze/pull/1211

Merged 2026-12-22 04:22 UTC as `a6c0549`. [All weeks](../../../README.md)

Issues: [#1092](https://github.com/dpologdvinity/daydaze/issues/1092)

Previous: [#1218 fix(ui): give smoking prompt buttons full row and stop repeating vending title](../../2026-W52/pr-1218-fix-ui-give-smoking-prompt-buttons-full/README.md) | Next: [#1212 fix(avatar): fit bangs and top knot to its source mannequin](../../2026-W52/pr-1212-fix-avatar-fit-bangs-and-top-knot-to-its/README.md)

## What this PR did

Closes [#1092](https://github.com/dpologdvinity/daydaze/issues/1092)

#### Summary
- Remove `sealShow.leave()` from `SealShow.tsx`'s unmount cleanup so a Suspense re-suspension or remount inside the city walk-in doesn't cancel the show and release `cameraHold.by` before steering the camera to the pool.
- Only release `cameraHold.by = null` if owned by `"aquarium"` (matching `Museum.tsx`'s tour cleanup).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1211-fix-aquarium-seal-camera/README.md)

## Screenshots

**aquarium**

| Before | After |
| --- | --- |
| <a href="aquarium-before.jpg"><img src="aquarium-before.jpg" width="320" alt="aquarium"></a> | <a href="aquarium.jpg"><img src="aquarium.jpg" width="320" alt="aquarium"></a> |
