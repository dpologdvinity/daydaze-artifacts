# [#2367 feat(avatar): expand swim and lounge wardrobe and improve posed fits](https://github.com/dpologdvinity/daydaze/pull/2367)

https://github.com/dpologdvinity/daydaze/pull/2367

Merged 2027-01-02 15:36 UTC as `76ec34b`. [All weeks](../../../README.md)

Issues: [#236](https://github.com/dpologdvinity/daydaze/issues/236)

Previous: [#2534 fix(avatar): replace generated Coils with full-quality source hair](../../2026-W53/pr-2534-fix-avatar-replace-generated-coils-with/README.md) | Next: [#2587 feat(avatar): add full-quality Polybit waves and low ponytail](../../2026-W53/pr-2587-feat-avatar-add-full-quality-polybit-wav/README.md)

## What this PR did

Refs [#236](https://github.com/dpologdvinity/daydaze/issues/236). Completes the remaining wardrobe selection and addresses the posed-fit problems reported in the issue.

- Expands saved swimwear from five to eleven tintable styles using the fitted community garments. The swim proxy fits now retain their waistbands outside the body, subdivide sparse surfaces and clear the corresponding body shapes.
- Adds a separate pajama top and a bathrobe (with its bundled clogs removed), plus a matching-color Filipiniana terno outfit preset. The existing MakeHuman overalls contain the raised bib and straps, so the closet identifies them as bib overalls.
- Subdivides and retargets the stretched skirt helper for the sundress, sequin gown and maxi skirt, blending local skin weights around the knee and shin. Adds fitted shorts under the sundress; the bathrobe retains its original opening and corrected coverage mask. Fits the subdivided cargo shell and keeps the waistband outside the skin, including when a jacket is worn. Refreshes its coverage masks.
- Rebuilds both body fits and their far variants. The new garment coverage masks are transferred from the Blender build into the shipped body files, preserving the existing rest geometry and rig.
- Original lounge sources are archived under [makehuman/community-236](https://github.com/dpologdvinity/daydaze/tree/original-assets/makehuman/community-236), with license and checksums.

## Screenshots

![f-robe-side](f-robe-side.jpg)

*f-robe-side*

![m-robe-side](m-robe-side.jpg)

*m-robe-side*

![wardrobe-gown-feminine](wardrobe-gown-feminine.jpg)

*wardrobe-gown-feminine*

![wardrobe-gown-masculine](wardrobe-gown-masculine.jpg)

*wardrobe-gown-masculine*

![wardrobe-maxi-feminine](wardrobe-maxi-feminine.jpg)

*wardrobe-maxi-feminine*

![wardrobe-maxi-masculine](wardrobe-maxi-masculine.jpg)

*wardrobe-maxi-masculine*

![wardrobe-sundress-feminine](wardrobe-sundress-feminine.jpg)

*wardrobe-sundress-feminine*

![wardrobe-sundress-masculine](wardrobe-sundress-masculine.jpg)

*wardrobe-sundress-masculine*
