# [#1382 feat(fishing): add species journal and rare catches](https://github.com/dpologdvinity/daydaze/pull/1382)

https://github.com/dpologdvinity/daydaze/pull/1382

Merged 2026-12-23 15:07 UTC as `5ec275a`. [All weeks](../../../README.md)

Issues: [#1370](https://github.com/dpologdvinity/daydaze/issues/1370)

Previous: [#1326 feat(wardrobe): fit three additional MakeHuman hats](../../2026-W52/pr-1326-feat-wardrobe-fit-three-additional-makeh/README.md) | Next: [#1387 feat(rooms): add adult-only private home grow hobby](../../2026-W52/pr-1387-feat-rooms-add-adult-only-private-home-g/README.md)

## What this PR did

Closes [#1370](https://github.com/dpologdvinity/daydaze/issues/1370). First child of [#269](https://github.com/dpologdvinity/daydaze/issues/269), the approved hobbies and collections epic.

- Add five rare catches to the existing five fishing waters, with a permanent species checklist, heaviest catches, cast reach and full-power bite odds.
- Save a landed catch immediately even if the trip ends early. Old saves start with an empty journal. Duplicate landings only update a personal best when they improve it.
- Add the fishing page of the Collections book and progress in the existing fishing panel. The existing trip grades, coins and Hustle XP continue through the prize flow.
- Add five new CC0 recordings for rod casting, water entry, reeling, landed catches and rare-catch rewards. Fetch and decode them when fishing starts.
- Merge records on every account upload using a conditional save write, merge server acknowledgments and retry outstanding records.
- Record the approved epic design and the seven child issues. The broader stable local/cloud save identity migration for concurrent renames is tracked in [#1397](https://github.com/dpologdvinity/daydaze/issues/1397).

## Screenshots

**city-menu**

| Before | After |
| --- | --- |
| <a href="city-menu-before.jpg"><img src="city-menu-before.jpg" width="320" alt="city-menu"></a> | <a href="city-menu.jpg"><img src="city-menu.jpg" width="320" alt="city-menu"></a> |

**collections**

| Before | After |
| --- | --- |
| <a href="collections-before.jpg"><img src="collections-before.jpg" width="320" alt="collections"></a> | <a href="collections.jpg"><img src="collections.jpg" width="320" alt="collections"></a> |

![fish-journal](fish-journal.jpg)

*fish-journal*

**friends-panel**

| Before | After |
| --- | --- |
| <a href="friends-panel-before.jpg"><img src="friends-panel-before.jpg" width="320" alt="friends-panel"></a> | <a href="friends-panel.jpg"><img src="friends-panel.jpg" width="320" alt="friends-panel"></a> |

**marina**

| Before | After |
| --- | --- |
| <a href="marina-before.jpg"><img src="marina-before.jpg" width="320" alt="marina"></a> | <a href="marina.jpg"><img src="marina.jpg" width="320" alt="marina"></a> |

**peer-card**

| Before | After |
| --- | --- |
| <a href="peer-card-before.jpg"><img src="peer-card-before.jpg" width="320" alt="peer-card"></a> | <a href="peer-card.jpg"><img src="peer-card.jpg" width="320" alt="peer-card"></a> |
