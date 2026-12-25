Main is broken: since [#1369](https://github.com/dpologdvinity/daydaze/issues/1369), hair-blunt-bob and hair-lob GLBs are ~25.5 MiB (bob, sidebob 23 MiB), over the Workers per-asset limit, so wrangler dev refuses to start and online e2e fails with 'Asset too large'.

Cause: restore-proxy-hair.mjs embedded the 3600 px source PNGs. Fix: textures re-encoded as q92 WebP at full resolution (geometry, UVs, names untouched); the script now emits WebP. Sizes: blunt-bob 25.5 -> 4.8 MiB, lob 25.6 -> 4.6, bob 23.4 -> 4.5, sidebob 22.9 -> 4.3, top-knot 14.4 -> 4.3, others smaller too.

Guard: oversized() in scripts/perf-budget.ts (fails the budget on dist/) and a test over public/.

Checks: perf-budget and hair tests pass locally; screenshots to review for the hair look.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1512-fix-hair-glb-size/README.md)