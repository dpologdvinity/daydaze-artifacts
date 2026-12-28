# [#1684 feat(art): dress up the Catwalk with downloaded props and lighting](https://github.com/dpologdvinity/daydaze/pull/1684)

https://github.com/dpologdvinity/daydaze/pull/1684

Merged 2026-12-28 20:28 UTC as `60563dc`. [All weeks](../../../README.md)

Issues: [#1681](https://github.com/dpologdvinity/daydaze/issues/1681)

Previous: [#1691 feat(dialogue): Sloane's runway-theme lines and a {theme} token](../../2026-W53/pr-1691-feat-dialogue-sloane-s-runway-theme-line/README.md) | Next: [#1686 feat(avatar): skin redness, hyperpigmentation and tan lines](../../2026-W53/pr-1686-feat-avatar-skin-redness-hyperpigmentati/README.md)

## What this PR did

The Catwalk read as bland and basic (owner, 2026-12-28). This dresses it like a fashion-week venue with downloaded Sketchfab models (CC0/CC-BY) plus a few procedural pieces:

- Overhead truss rig with stage lights over the runway (truss simplified to ~1.9k triangles, instanced).
- Scrolling LED walls either side of the entrance arch, and glowing pilasters down both side walls.
- Backstage: three vanity stations with Hollywood bulb rings, three garment rails with pastel shirts on hangers, dress forms by the arch.
- Six back-row sofas with seated guests, four gold chandeliers, press cameras on tripods, mannequins and flower tables by the door, a standing mirror.
- The neon sign moves up so the truss no longer hides it. Old spotlight fixtures are gone (the rig replaces them); the light cones stay.
- Layout for the vanities, rails and sofas lives in `src/game/events/catwalk.ts` with floor blockers and a test that the door, spawn, exit and host spot stay clear.

Low tier measured locally: 186 draw calls, ~421k triangles (budget 250 / 600k), no new real lights. Everything is instanced or a single prop; each model loads behind an `AssetBoundary`, so a failed load leaves the room working.

Originals are archived on `original-assets` (`sketchfab/catwalk-2026-12-28/`, commit `a694dfa84`, SHA-256 in `SHA256SUMS`). Credits: `docs/assets.md` and `src/game/core/credits.ts`.

Closes [#1681](https://github.com/dpologdvinity/daydaze/issues/1681)

## Screenshots

![catwalk-backstage](catwalk-backstage.jpg)

*catwalk-backstage*

![catwalk-rails](catwalk-rails.jpg)

*catwalk-rails*

![catwalk](catwalk.jpg)

*catwalk*
