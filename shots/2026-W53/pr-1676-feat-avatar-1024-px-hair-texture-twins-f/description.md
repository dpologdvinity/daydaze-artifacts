Closes [#1176](https://github.com/dpologdvinity/daydaze/issues/1176).

The issue assumed every hair map ships at 1024 px. It no longer does: `optimize-doll.sh` keeps near hair at its authored size (bob 3600 px, slick-pony 4096 px PNG), so the high and ultra tiers are already sharp. The gap is the low tier, which downloads and uploads those same maps (about 208 MB of GPU texture memory for one bob).

This adds `hair-<id>[-m]-1k.glb` twins (same geometry, maps capped at 1024 px, never upscaled) for the 18 styles with a larger map, made by `scripts/hair-low-textures.mjs` from the existing offline variant tool. `hairTextureUrl()` picks the twin when `useDetail()` is low. The far `-lo` twins are unchanged. The lineup page now accepts `?quality=low`. High stays on the authored maps rather than a 2048 cap, per the near-hair rule in AGENTS.md.

Decoded GPU memory with mipmaps: bob 208 to 27 MB, slick-pony 91 to 11 MB, top-knot 112 to 32 MB, puffs 53 to 21 MB. Six-style lineup: 529 to 123 MB.