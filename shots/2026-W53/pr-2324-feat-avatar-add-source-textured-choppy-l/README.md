# [#2324 feat(avatar): add source-textured Choppy Layers](https://github.com/dpologdvinity/daydaze/pull/2324)

https://github.com/dpologdvinity/daydaze/pull/2324

Merged 2027-01-02 00:36 UTC as `c02c765`. [All weeks](../../../README.md)

Issues: [#1143](https://github.com/dpologdvinity/daydaze/issues/1143)

Previous: [#2323 feat(avatar): add source-textured coily crop](../../2026-W53/pr-2323-feat-avatar-add-source-textured-coily-cr/README.md) | Next: [#2325 feat(avatar): add the VP08 braided mohawk](../../2026-W53/pr-2325-feat-avatar-add-the-vp08-braided-mohawk/README.md)

## What this PR did

Closes [#1143](https://github.com/dpologdvinity/daydaze/issues/1143).

Add Choppy Layers from Cinemorph.org's CC-BY model. The original 512 × 1024 JPEG is byte-for-byte intact, with its authored UV rotation applied once. Each near model retains all 4,134 authored triangles plus 680 scalp triangles. Move the front locks around the eyes while retaining the layered silhouette and original color swatch.

The crowd models retain 2,402 and 2,404 triangles to hold the forehead silhouette. Coily Crop shipped in [#2323](https://github.com/dpologdvinity/daydaze/issues/2323). The two requested styles are now covered. The unmodified original and license are archived on `original-assets`.

## Screenshots

![cl-f-3q](cl-f-3q.jpg)

*cl-f-3q*

![cl-far](cl-far.jpg)

*cl-far*

![cl-m-3q](cl-m-3q.jpg)

*cl-m-3q*

![cl-near](cl-near.jpg)

*cl-near*
