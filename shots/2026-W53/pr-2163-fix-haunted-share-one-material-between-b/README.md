# [#2163 fix(haunted): share one material between both portrait eyes](https://github.com/dpologdvinity/daydaze/pull/2163)

https://github.com/dpologdvinity/daydaze/pull/2163

Merged 2026-12-29 20:38 UTC as `a840c85`. [All weeks](../../../README.md)

Issues: [#2062](https://github.com/dpologdvinity/daydaze/issues/2062)

Previous: [#2162 fix(amusement-park): tilt Super Slide chain-lift rail toward tower](../../2026-W53/pr-2162-fix-amusement-park-tilt-super-slide-chai/README.md) | Next: [#2165 fix(roller-rink): skate counterclockwise to match rules board](../../2026-W53/pr-2165-fix-roller-rink-skate-counterclockwise-t/README.md)

## What this PR did

Fixes [#2062](https://github.com/dpologdvinity/daydaze/issues/2062).

Shares one memoized and disposed `MeshBasicMaterial` between both portrait eye meshes in `EscapeSet.tsx` so both eyes light up during the scare.

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2163-fix-2062-haunted-portrait-eyes/README.md)

## Screenshots

**haunted-house**

| Before | After |
| --- | --- |
| <a href="haunted-house-before.jpg"><img src="haunted-house-before.jpg" width="320" alt="haunted-house"></a> | <a href="haunted-house.jpg"><img src="haunted-house.jpg" width="320" alt="haunted-house"></a> |
