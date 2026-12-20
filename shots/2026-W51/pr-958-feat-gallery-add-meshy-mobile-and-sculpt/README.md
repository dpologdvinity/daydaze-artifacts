# [#958 feat(gallery): add Meshy mobile and sculpture to Gallery 44](https://github.com/dpologdvinity/daydaze/pull/958)

https://github.com/dpologdvinity/daydaze/pull/958

Merged 2026-12-20 23:42 UTC as `a25e081`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#911](https://github.com/dpologdvinity/daydaze/issues/911)

Previous: [#982 feat(avatar): add a visual character appearance editor](../../2026-W51/pr-982-feat-avatar-add-a-visual-character-appea/README.md) | Next: [#981 fix(city): fix speckled shop glass and repeat photos from #869](../../2026-W51/pr-981-fix-city-fix-speckled-shop-glass-and-rep/README.md)

## What this PR did

Adds two archived Meshy pieces to Gallery 44 (part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)). No Meshy credits spent.

- **After the Storm** (`gallery-44-dawn-mobile`, creative variant) hangs from the ceiling over the bench. Its origin is its top, so it takes no floor space.
- **Viridian Fold** (`gallery-44-mango-fold`, creative variant) stands on its own square foot in a bay on the left wall between the two hung pieces. It gets a 0.6 m blocker.

Variant choice: creative over placement. Same geometry family, but the creative files carry the graded colors and the emissive coral buttons on the fold (2 draws instead of 1). The `geometry/` folder has no Gallery 44 files. Both GLBs are byte-for-byte copies (sha256 matches the creative manifest), recorded in `art/gallery-44/README.md`.

QA (`qa_glb.mjs`): mobile 7620 tris, 1 draw, PASS (not grounded by design: hangs below its origin). Fold 8460 tris, 2 draws, grounded, flagged only for the per-prop 8000-tri heuristic; with one instance it adds nothing noticeable to the 300k budget.

The decor sits behind `AssetBoundary` + `Suspense`, so the room works if a GLB fails to load. A test walks the game's fixed-step walker from the door to the easel, desk and sculpture, and from the sculpture back out.

Closes [#911](https://github.com/dpologdvinity/daydaze/issues/911)

## Screenshots

![gallery-fold](gallery-fold.jpg)

*gallery-fold*

![gallery-mobile](gallery-mobile.jpg)

*gallery-mobile*

**gallery**

| Before | After |
| --- | --- |
| <a href="gallery-before.jpg"><img src="gallery-before.jpg" width="320" alt="gallery"></a> | <a href="gallery.jpg"><img src="gallery.jpg" width="320" alt="gallery"></a> |
