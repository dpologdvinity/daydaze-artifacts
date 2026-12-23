# [#1389 feat(city): add timed smuggling courier contracts](https://github.com/dpologdvinity/daydaze/pull/1389)

https://github.com/dpologdvinity/daydaze/pull/1389

Merged 2026-12-23 19:58 UTC as `22deea7`. [All weeks](../../../README.md)

Issues: [#251](https://github.com/dpologdvinity/daydaze/issues/251), [#1393](https://github.com/dpologdvinity/daydaze/issues/1393)

Previous: [#1385 feat(city): pedestrians keep daily schedules](../../2026-W52/pr-1385-feat-city-pedestrians-keep-daily-schedul/README.md) | Next: [#1381 feat(game): add fictional weed strain collection](../../2026-W52/pr-1381-feat-game-add-fictional-weed-strain-coll/README.md)

## What this PR did

Closes [#251](https://github.com/dpologdvinity/daydaze/issues/251)

Closes [#1393](https://github.com/dpologdvinity/daydaze/issues/1393)

- Timed 150-second courier contracts from Dex's street contact and two city phone booths. A 50-coin refundable deposit, randomized road drop points, countdown, direction, cargo meter, and map waypoints.
- Two-star minimum heat, district exposure, actual high-impact vehicle collisions, arrest/expiry/abandonment forfeiture, integrity-adjusted payouts, persistent courier reputation, and the exclusive Night runner outfit and a reward-only jacket with a custom painted atlas. The jacket preserves the original fitted geometry for both bodies with a 1024 px near texture, 512 px distant texture and its own rendered closet thumbnail. The original MakeHuman model and source atlases are on [original-assets](https://github.com/dpologdvinity/daydaze/tree/original-assets/makehuman/courier-jacket).
- Courier activity travels in the existing car peer delta without increasing the wire size. Nine owner-supplied Freesound recordings provide distinct payphone, street handoff, cargo damage, countdown, cash payout, success, failure and seizure sounds through the shared SFX bus. Three different cargo impacts cycle. The original files, licenses and checksums are stored on `original-assets/freesound/` and `scripts/import-courier-sounds.sh` builds ten compact Opus and MP3 one-shots.
- Two Sketchfab CC-BY phone booths (637 and 2,999 tris). Full geometry at each distance, 512 px distant textures, 1024 px near textures on every tier, and original 2048 px textures near the camera on Ultra. A visible fallback covers the solid footprint during loading and on failure of both detail variants. Original ZIPs and licenses are archived on [original-assets](https://github.com/dpologdvinity/daydaze/tree/original-assets/sketchfab) and the reproducible import script builds all variants.

## Screenshots

**closet-wardrobe**

| Before | After |
| --- | --- |
| <a href="closet-wardrobe-before.jpg"><img src="closet-wardrobe-before.jpg" width="320" alt="closet-wardrobe"></a> | <a href="closet-wardrobe.jpg"><img src="closet-wardrobe.jpg" width="320" alt="closet-wardrobe"></a> |

![courier-gallery-phone](courier-gallery-phone.jpg)

*courier-gallery-phone*

![courier-jacket-men](courier-jacket-men.jpg)

*courier-jacket-men*

![courier-jacket](courier-jacket.jpg)

*courier-jacket*

![courier-marina-phone-ultra](courier-marina-phone-ultra.jpg)

*courier-marina-phone-ultra*

![courier-marina-phone](courier-marina-phone.jpg)

*courier-marina-phone*
