# [#1191 fix(avatar): keep black hair's own hue instead of lifting it to brown](https://github.com/dpologdvinity/daydaze/pull/1191)

https://github.com/dpologdvinity/daydaze/pull/1191

Merged 2026-12-22 04:33 UTC as `3bf4649`. [All weeks](../../../README.md)

Previous: [#1213 fix(avatar): keep source hair geometry uncapped by default](../../2026-W52/pr-1213-fix-avatar-keep-source-hair-geometry-unc/README.md) | Next: [#1202 fix(city): keep furniture and street trees clear of doors](../../2026-W52/pr-1202-fix-city-keep-furniture-and-street-trees/README.md)

## What this PR did

Ink (`#1b1014`) has lightness below 0.1, so `hairMaterial` replaced it with a fixed warm brown (hsl 0.07, 0.6, 0.08). Black hair therefore always rendered brown. Now only lightness is floored (at 0.05, so pure black still shows strands) and the dye keeps its own hue.

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
