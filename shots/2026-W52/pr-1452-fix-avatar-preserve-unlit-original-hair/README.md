# [#1452 fix(avatar): preserve unlit original hair materials](https://github.com/dpologdvinity/daydaze/pull/1452)

https://github.com/dpologdvinity/daydaze/pull/1452

Merged 2026-12-24 02:04 UTC as `18445a4`. [All weeks](../../../README.md)

Issues: [#1448](https://github.com/dpologdvinity/daydaze/issues/1448)

Previous: [#1449 fix(net): use performance.now() when broadcasting player jump state](../../2026-W52/pr-1449-fix-net-use-performance-now-when-broadca/README.md) | Next: [#1456 build(avatar): bake archived hair on CI runners](../../2026-W52/pr-1456-build-avatar-bake-archived-hair-on-ci-ru/README.md)

## What this PR did

Closes [#1448](https://github.com/dpologdvinity/daydaze/issues/1448); supports [#1143](https://github.com/dpologdvinity/daydaze/issues/1143). A licensed source hairstyle uses glTF's unlit material. Retain its authored material and alpha/map settings when attaching it to a doll, and reuse the existing luminance-preserving source dye for recolors. Original and dyed appearances each get their own material clone, with the shared source map and UV transform preserved. Other hair attachments keep their existing material selection.

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
