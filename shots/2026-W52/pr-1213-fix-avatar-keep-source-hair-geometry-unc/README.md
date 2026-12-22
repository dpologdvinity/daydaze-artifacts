# [#1213 fix(avatar): keep source hair geometry uncapped by default](https://github.com/dpologdvinity/daydaze/pull/1213)

https://github.com/dpologdvinity/daydaze/pull/1213

Merged 2026-12-22 04:29 UTC as `a6cd6b2`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126)

Previous: [#1201 fix(skatepark): move exit pad clear of bleachers](../../2026-W52/pr-1201-fix-skatepark-move-exit-pad-clear-of-ble/README.md) | Next: [#1191 fix(avatar): keep black hair's own hue instead of lifting it to brown](../../2026-W52/pr-1191-fix-avatar-keep-black-hair-s-own-hue-ins/README.md)

## What this PR did

The owner wants to preserve hair quality even when the source is dense. The refit pipeline's `FULL` setting previously defaulted to 40,000 triangles, ordinary refits to 8,000, and imported hair packs to 6,500. All three now default to no cap. Explicit build budgets remain available for separate distant variants. The repository instructions record the updated owner rule. Existing shipped GLBs remain as built until their individual refits are rebuilt.

Refs [#1126](https://github.com/dpologdvinity/daydaze/issues/1126)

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
