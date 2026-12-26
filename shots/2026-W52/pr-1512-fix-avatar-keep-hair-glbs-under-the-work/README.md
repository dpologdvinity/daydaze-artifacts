# [#1512 fix(avatar): keep hair GLBs under the Workers 25 MiB asset limit](https://github.com/dpologdvinity/daydaze/pull/1512)

https://github.com/dpologdvinity/daydaze/pull/1512

Merged 2026-12-25 22:08 UTC as `55d27a7`. [All weeks](../../../README.md)

Previous: [#1507 feat(audio): match sneeze and cough SFX to female/male characters](../../2026-W52/pr-1507-feat-audio-match-sneeze-and-cough-sfx-to/README.md) | Next: [#1502 feat(home): restore a thrift antique for apartment decor](../../2026-W52/pr-1502-feat-home-restore-a-thrift-antique-for-a/README.md)

## What this PR did

Main is broken: since [#1369](https://github.com/dpologdvinity/daydaze/issues/1369), hair-blunt-bob and hair-lob GLBs are ~25.5 MiB (bob, sidebob 23 MiB), over the Workers per-asset limit, so wrangler dev refuses to start and online e2e fails with 'Asset too large'.

Cause: restore-proxy-hair.mjs embedded the 3600 px source PNGs. Fix: textures re-encoded as q92 WebP at full resolution (geometry, UVs, names untouched); the script now emits WebP. Sizes: blunt-bob 25.5 -> 4.8 MiB, lob 25.6 -> 4.6, bob 23.4 -> 4.5, sidebob 22.9 -> 4.3, top-knot 14.4 -> 4.3, others smaller too.

Guard: oversized() in scripts/perf-budget.ts (fails the budget on dist/) and a test over public/.

Checks: perf-budget and hair tests pass locally; screenshots to review for the hair look.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1512-fix-hair-glb-size/README.md)

## Screenshots

![hair-blunt-bob-near-both-bodies](hair-blunt-bob-near-both-bodies.jpg)

*hair-blunt-bob-near-both-bodies*

![hair-bob-near-both-bodies](hair-bob-near-both-bodies.jpg)

*hair-bob-near-both-bodies*

![hair-crew-near-both-bodies](hair-crew-near-both-bodies.jpg)

*hair-crew-near-both-bodies*

![hair-crop-near-both-bodies](hair-crop-near-both-bodies.jpg)

*hair-crop-near-both-bodies*

![hair-fishtail-near-both-bodies](hair-fishtail-near-both-bodies.jpg)

*hair-fishtail-near-both-bodies*

![hair-ivy-league-near-both-bodies](hair-ivy-league-near-both-bodies.jpg)

*hair-ivy-league-near-both-bodies*

![hair-lob-near-both-bodies](hair-lob-near-both-bodies.jpg)

*hair-lob-near-both-bodies*

![hair-messy-bun-near-both-bodies](hair-messy-bun-near-both-bodies.jpg)

*hair-messy-bun-near-both-bodies*

![hair-puffs-near-both-bodies](hair-puffs-near-both-bodies.jpg)

*hair-puffs-near-both-bodies*

![hair-sidebob-near-both-bodies](hair-sidebob-near-both-bodies.jpg)

*hair-sidebob-near-both-bodies*

![hair-slick-back-near-both-bodies](hair-slick-back-near-both-bodies.jpg)

*hair-slick-back-near-both-bodies*

![hair-top-knot-near-both-bodies](hair-top-knot-near-both-bodies.jpg)

*hair-top-knot-near-both-bodies*

![item-hair-blunt-bob-front](item-hair-blunt-bob-front.jpg)

*item-hair-blunt-bob-front*

![item-hair-blunt-bob-m-front](item-hair-blunt-bob-m-front.jpg)

*item-hair-blunt-bob-m-front*

![item-hair-bob-front](item-hair-bob-front.jpg)

*item-hair-bob-front*

![item-hair-bob-m-front](item-hair-bob-m-front.jpg)

*item-hair-bob-m-front*

![item-hair-crew-front](item-hair-crew-front.jpg)

*item-hair-crew-front*

![item-hair-crew-m-front](item-hair-crew-m-front.jpg)

*item-hair-crew-m-front*
