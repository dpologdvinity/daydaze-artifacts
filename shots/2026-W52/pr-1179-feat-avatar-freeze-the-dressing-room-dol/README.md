# [#1179 feat(avatar): freeze the dressing-room doll's pose with a button](https://github.com/dpologdvinity/daydaze/pull/1179)

https://github.com/dpologdvinity/daydaze/pull/1179

Merged 2026-12-21 23:55 UTC as `953c936`. [All weeks](../../../README.md)

Previous: [#1185 feat(avatar): character lab view tools](../../2026-W52/pr-1185-feat-avatar-character-lab-view-tools/README.md) | Next: [#1186 feat(avatar): split lab meshes into pieces to move and resize](../../2026-W52/pr-1186-feat-avatar-split-lab-meshes-into-pieces/README.md)

## What this PR did

A **Freeze pose** button under the dressing room's "Drag to rotate" hint stops the preview doll's clip and sway so it can be inspected still; it turns into **Resume movement**. State lives in `App` and is passed to `World` -> `DressingStudio` -> `HumanDoll` (new optional `frozen` prop, which skips `updateAnimation`). It resets on reload and does not touch the saved look.

## Screenshots

![city-day](city-day.jpg)

*city-day*

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

![closet-wardrobe](closet-wardrobe.jpg)

*closet-wardrobe*

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |

![plaza](plaza.jpg)

*plaza*
