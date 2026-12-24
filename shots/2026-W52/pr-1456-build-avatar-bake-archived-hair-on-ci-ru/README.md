# [#1456 build(avatar): bake archived hair on CI runners](https://github.com/dpologdvinity/daydaze/pull/1456)

https://github.com/dpologdvinity/daydaze/pull/1456

Merged 2026-12-24 02:09 UTC as `ec90b71`. [All weeks](../../../README.md)

Issues: [#1450](https://github.com/dpologdvinity/daydaze/issues/1450)

Previous: [#1452 fix(avatar): preserve unlit original hair materials](../../2026-W52/pr-1452-fix-avatar-preserve-unlit-original-hair/README.md) | Next: [#1467 fix(city): preserve fruit stand detail at distance](../../2026-W52/pr-1467-fix-city-preserve-fruit-stand-detail-at/README.md)

## What this PR did

Adds a manually dispatched hair bake for licensed, archived Sketchfab refits. It verifies the selected folders against the archive's checksums and licenses, checks the Blender registry for original maps and uncapped near geometry, and uploads near/far models with source provenance, logs and inspection reports. The bake uses only the MakeHuman body/rig dependencies and skips unused skin baking; outputs stay in runner scratch space.

Closes [#1450](https://github.com/dpologdvinity/daydaze/issues/1450)

## Screenshots

**doll-straight-jeans-boots**

| Before | After |
| --- | --- |
| <a href="doll-straight-jeans-boots-before.jpg"><img src="doll-straight-jeans-boots-before.jpg" width="320" alt="doll-straight-jeans-boots"></a> | <a href="doll-straight-jeans-boots.jpg"><img src="doll-straight-jeans-boots.jpg" width="320" alt="doll-straight-jeans-boots"></a> |

**doll-wear-men**

| Before | After |
| --- | --- |
| <a href="doll-wear-men-before.jpg"><img src="doll-wear-men-before.jpg" width="320" alt="doll-wear-men"></a> | <a href="doll-wear-men.jpg"><img src="doll-wear-men.jpg" width="320" alt="doll-wear-men"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

**jewelry-sets-men**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-men-before.jpg"><img src="jewelry-sets-men-before.jpg" width="320" alt="jewelry-sets-men"></a> | <a href="jewelry-sets-men.jpg"><img src="jewelry-sets-men.jpg" width="320" alt="jewelry-sets-men"></a> |
