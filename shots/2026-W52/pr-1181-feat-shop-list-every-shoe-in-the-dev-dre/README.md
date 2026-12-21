# [#1181 feat(shop): list every shoe in the dev dressing room](https://github.com/dpologdvinity/daydaze/pull/1181)

https://github.com/dpologdvinity/daydaze/pull/1181

Merged 2026-12-21 22:40 UTC as `9fcea78`. [All weeks](../../../README.md)

Previous: [#1178 fix(avatar): hide the skin a garment covers instead of sinking the body](../../2026-W52/pr-1178-fix-avatar-hide-the-skin-a-garment-cover/README.md) | Next: [#1180 feat(avatar): pan the dressing room and character lab views with the arrow keys](../../2026-W52/pr-1180-feat-avatar-pan-the-dressing-room-and-ch/README.md)

## What this PR did

Owner asked to select any shoe in the dressing room. The picker listed only owned shoes (Platform Palace sells all but sneakers), and loading a save stripped unowned ones. Per the owner's choice, this is **dev builds only**: `unlockAllShoes(true)` (called from `client/main.tsx` under `import.meta.env.DEV`) makes `locked()` treat every shoe as owned, so the picker lists all 30 and saves keep the pick. Production, the shop and the coin economy are unchanged.

## Screenshots

**shop-panel**

| Before | After |
| --- | --- |
| <a href="shop-panel-before.jpg"><img src="shop-panel-before.jpg" width="320" alt="shop-panel"></a> | <a href="shop-panel.jpg"><img src="shop-panel.jpg" width="320" alt="shop-panel"></a> |
