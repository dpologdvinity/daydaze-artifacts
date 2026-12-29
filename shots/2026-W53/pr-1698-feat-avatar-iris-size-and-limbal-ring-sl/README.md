# [#1698 feat(avatar): iris size and limbal ring sliders](https://github.com/dpologdvinity/daydaze/pull/1698)

https://github.com/dpologdvinity/daydaze/pull/1698

Merged 2026-12-29 01:05 UTC as `fe6d3f5`. [All weeks](../../../README.md)

Issues: [#1689](https://github.com/dpologdvinity/daydaze/issues/1689)

Previous: [#1718 feat(city): build Little Manila plaza paving, seating, lights and stage props](../../2026-W53/pr-1718-feat-city-build-little-manila-plaza-pavi/README.md) | Next: [#1713 feat(garden): reward first bouquets and share displays with visitors](../../2026-W53/pr-1713-feat-garden-reward-first-bouquets-and-sh/README.md)

## What this PR did

Two eye sliders from the [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) likeness list, appended to the face code's fine sliders (positional, so every saved code keeps decoding; older codes get 0 for both):

- **Iris size**: scales the iris on the eyeball by about ±15% in the eye shader. The pupil mapping and heterochromia texture scale with it, and the sclera keeps sampling outside the painted iris, so a shrunken iris shows no ring of iris texels around it.
- **Limbal ring**: darkens the outer iris band in the shader. -1 leaves only the painted edge, 0 adds a subtle rim (most real eyes have one; the default look changes very slightly), +1 is a heavy dark ring. Shared by every iris color.

Both appear with the other fine sliders in the dressing room's Face tab. Four eye-tile shots (each slider at both ends) join the screenshot registry.

The look tests' face-code length asserts used stale local limits (32); they now use the protocol's exported `MAX_FACE_CODE`.

## Screenshots

![doll-eyes-iris-size-minus](doll-eyes-iris-size-minus.jpg)

*doll-eyes-iris-size-minus*

![doll-eyes-iris-size-plus](doll-eyes-iris-size-plus.jpg)

*doll-eyes-iris-size-plus*

![doll-eyes-limbal-ring-minus](doll-eyes-limbal-ring-minus.jpg)

*doll-eyes-limbal-ring-minus*

![doll-eyes-limbal-ring-plus](doll-eyes-limbal-ring-plus.jpg)

*doll-eyes-limbal-ring-plus*

![doll-eyes](doll-eyes.jpg)

*doll-eyes*
