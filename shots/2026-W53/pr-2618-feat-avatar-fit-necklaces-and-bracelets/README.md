# [#2618 feat(avatar): fit necklaces and bracelets over clothing](https://github.com/dpologdvinity/daydaze/pull/2618)

https://github.com/dpologdvinity/daydaze/pull/2618

Merged 2027-01-02 16:10 UTC as `606501a`. [All weeks](../../../README.md)

Issues: [#577](https://github.com/dpologdvinity/daydaze/issues/577), [#1100](https://github.com/dpologdvinity/daydaze/issues/1100)

Previous: [#2587 feat(avatar): add full-quality Polybit waves and low ponytail](../../2026-W53/pr-2587-feat-avatar-add-full-quality-polybit-wav/README.md)

## What this PR did

Closes [#577](https://github.com/dpologdvinity/daydaze/issues/577). Refs [#1100](https://github.com/dpologdvinity/daydaze/issues/1100).

Necklaces, chokers, watches and bracelets can now sit over their actual clothing layers. The fitted jewelry selection uses both bodies' measured neck opening depths, necklace drops and garment thickness at the chest and wrists. The outermost covering garment wins, and open necklines retain the skin fit. The fit is applied per piece before the existing four-bucket jewelry merge while body shape sliders remain active.

Both-body builds add clothing-fit morph targets to 96 existing jewelry GLBs. Every shipped base triangle count, material role and embedded texture hash matches its prior model, including both source-density pearl necklace variants. Original licensed imported sources are in the existing original-assets archive. The neck fit preserves the original vertical pendant drop, and the measured clearance scales the shape for thick coats and cuffs. The generated data covers all 265 tops, dresses and outerwear items and 23 neck pieces per body.

## Screenshots

**jewelry-necks-men**

| Before | After |
| --- | --- |
| <a href="jewelry-necks-men-before.jpg"><img src="jewelry-necks-men-before.jpg" width="320" alt="jewelry-necks-men"></a> | <a href="jewelry-necks-men.jpg"><img src="jewelry-necks-men.jpg" width="320" alt="jewelry-necks-men"></a> |

**jewelry-necks**

| Before | After |
| --- | --- |
| <a href="jewelry-necks-before.jpg"><img src="jewelry-necks-before.jpg" width="320" alt="jewelry-necks"></a> | <a href="jewelry-necks.jpg"><img src="jewelry-necks.jpg" width="320" alt="jewelry-necks"></a> |

![jewelry-over-neck-men](jewelry-over-neck-men.jpg)

*jewelry-over-neck-men*

![jewelry-over-neck](jewelry-over-neck.jpg)

*jewelry-over-neck*

![jewelry-over-wrist-men](jewelry-over-wrist-men.jpg)

*jewelry-over-wrist-men*

![jewelry-over-wrist](jewelry-over-wrist.jpg)

*jewelry-over-wrist*

**jewelry-sets-men**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-men-before.jpg"><img src="jewelry-sets-men-before.jpg" width="320" alt="jewelry-sets-men"></a> | <a href="jewelry-sets-men.jpg"><img src="jewelry-sets-men.jpg" width="320" alt="jewelry-sets-men"></a> |

**jewelry-sets**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-before.jpg"><img src="jewelry-sets-before.jpg" width="320" alt="jewelry-sets"></a> | <a href="jewelry-sets.jpg"><img src="jewelry-sets.jpg" width="320" alt="jewelry-sets"></a> |
