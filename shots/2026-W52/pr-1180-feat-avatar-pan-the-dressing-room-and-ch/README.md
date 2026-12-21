# [#1180 feat(avatar): pan the dressing room and character lab views with the arrow keys](https://github.com/dpologdvinity/daydaze/pull/1180)

https://github.com/dpologdvinity/daydaze/pull/1180

Merged 2026-12-21 22:43 UTC as `3faff31`. [All weeks](../../../README.md)

Previous: [#1181 feat(shop): list every shoe in the dev dressing room](../../2026-W52/pr-1181-feat-shop-list-every-shoe-in-the-dev-dre/README.md) | Next: [#1187 Revert "fix(avatar): hide the skin a garment covers instead of sinking the body"](../../2026-W52/pr-1187-revert-fix-avatar-hide-the-skin-a-garmen/README.md)

## What this PR did

Arrow keys now pan the view (Up moves the view up) in the dressing room and in the Character Lab, by moving the camera and its orbit target together. Both use one `useKeyPan` hook (`src/client/avatar/useKeyPan.ts`). In the dressing room the target stays within 1.5 m of where the doll was framed; the lab has no limit (right-drag pans freely there too). Keys are ignored while a slider, radio group, text field or dialog has focus (`ignoresKeys`). The lab renders on demand while still, so the hook invalidates the canvas while panning. The dressing hint reads "Arrow keys to pan"; `docs/character-lab.md` mentions it.

## Screenshots

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

**closet-wardrobe**

| Before | After |
| --- | --- |
| <a href="closet-wardrobe-before.jpg"><img src="closet-wardrobe-before.jpg" width="320" alt="closet-wardrobe"></a> | <a href="closet-wardrobe.jpg"><img src="closet-wardrobe.jpg" width="320" alt="closet-wardrobe"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
