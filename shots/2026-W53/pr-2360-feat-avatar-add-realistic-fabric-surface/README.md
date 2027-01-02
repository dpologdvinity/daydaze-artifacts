# [#2360 feat(avatar): add realistic fabric surfaces and secondary cloth motion](https://github.com/dpologdvinity/daydaze/pull/2360)

https://github.com/dpologdvinity/daydaze/pull/2360

Merged 2027-01-02 09:20 UTC as `6cc4762`. [All weeks](../../../README.md)

Issues: [#240](https://github.com/dpologdvinity/daydaze/issues/240)

Previous: [#2359 feat(rooms): venue backroom infiltration and safe-cracking heists (#253)](../../2026-W53/pr-2359-feat-rooms-venue-backroom-infiltration-a/README.md) | Next: [#2357 feat(pottery): support a shelf of up to 8 pots](../../2026-W53/pr-2357-feat-pottery-support-a-shelf-of-up-to-8/README.md)

## What this PR did

Closes [#240](https://github.com/dpologdvinity/daydaze/issues/240).

- Extends the closet with five archived CC0 PBR fabric sets (fine satin/silk weave, wool, faux fur, sports mesh and sequins). At high detail the new sets share 1K color, normal and packed roughness/metalness textures. At low detail only the selected color map is loaded, and distant garments keep their merged atlas.
- Applies the shared relief to the authored default cloth while retaining garment UV detail, seams and folds. Existing wear codes stay valid.
- Adds an allocation-free, bounded, fixed-step two-link Verlet solver. Near skinned skirt, dress, fur and hair panels use its offsets in the color and depth shaders, and existing ponytail bones follow the spring. The panel roots stay pinned, the displacement is outward, and seated, swimming and reduced-motion poses reset it.
- Existing pieces of both body fits retain their skinning and geometry. New Blender skirt exports carry a cloth-motion extra. All new source maps and checksum manifests are on `original-assets`.

The seated review exposed existing leg-through-cloth defects in the source sundress, sequin gown and maxi skirt. [The main baseline capture](https://github.com/dpologdvinity/daydaze/actions/runs/53268124890) reproduces them before this change. The existing Blender garment fit pass in [#236](https://github.com/dpologdvinity/daydaze/issues/236) has the reproduction and screenshot evidence. The spring motion resets in seated poses.

## Screenshots

![doll-fabric-dance](doll-fabric-dance.jpg)

*doll-fabric-dance*

![doll-fabric-low](doll-fabric-low.jpg)

*doll-fabric-low*

![doll-fabric-materials](doll-fabric-materials.jpg)

*doll-fabric-materials*

![doll-fabric-men](doll-fabric-men.jpg)

*doll-fabric-men*

![doll-fabric-sit](doll-fabric-sit.jpg)

*doll-fabric-sit*

![doll-fabric-walk](doll-fabric-walk.jpg)

*doll-fabric-walk*
