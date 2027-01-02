# [#2617 fix(avatar): fill distant eye sockets with lightweight skinned eyes](https://github.com/dpologdvinity/daydaze/pull/2617)

https://github.com/dpologdvinity/daydaze/pull/2617

Merged 2027-01-02 15:34 UTC as `048e9f6`. [All weeks](../../../README.md)

Issues: [#2615](https://github.com/dpologdvinity/daydaze/issues/2615)

Previous: [#2613 feat(city): add physical secret clue chain and journal](../../2026-W53/pr-2613-feat-city-add-physical-secret-clue-chain/README.md) | Next: [#2534 fix(avatar): replace generated Coils with full-quality source hair](../../2026-W53/pr-2534-fix-avatar-replace-generated-coils-with/README.md)

## What this PR did

Closes [#2615](https://github.com/dpologdvinity/daydaze/issues/2615). The far body has open eye sockets, but its LOD switch hid the full eyes and corneas. Vivid hair was visible through those openings in source-hair QA. Add one combined low-poly skinned eye mesh, derived from the shipped eye mesh extents, rigid skin weights, and eye-spacing/height morphs. Both eyes use the same existing iris material and gaze bones. Full-detail eyes and corneas remain active at near range; the low-detail proxy is 160 triangles and one draw call. Price that cost in pedestrian and NPC budgets. The 8,300-triangle far NPC ceiling, 9,700-triangle pedestrian ceiling, and 8-call pedestrian ceiling still hold.

## Screenshots

![far-eyes](far-eyes.jpg)

*far-eyes*

![near-eyes](near-eyes.jpg)

*near-eyes*
