# [#1495 feat(city): give NPCs daily routines and personal space](https://github.com/dpologdvinity/daydaze/pull/1495)

https://github.com/dpologdvinity/daydaze/pull/1495

Merged 2026-12-26 05:46 UTC as `3be7ed9`. [All weeks](../../../README.md)

Issues: [#1494](https://github.com/dpologdvinity/daydaze/issues/1494)

Previous: [#1503 feat(museum): add ordered city field trails and exhibits](../../2026-W52/pr-1503-feat-museum-add-ordered-city-field-trail/README.md) | Next: [#1535 feat(dev): add go history, bookmarks, share URL, timescale & schedule controls](../../2026-W52/pr-1535-feat-dev-add-go-history-bookmarks-share/README.md)

## What this PR did

- Reserve clear, separate pedestrian corridors around other walkers, conversations, street furniture and queues. Remove duplicate identities during near/far crowd handoffs.
- Give the street crowd timed phone breaks, shop browsing, fountain stops and visits to transit stops. Some paused pedestrians acknowledge a passing player. Distant figures have a matching build, skin tone and height, and show an actual idle when stopped.
- Give the Galleria shoppers room to walk apart and pause facing the storefronts. Give venue patrons posture changes and seated conversation turns. Add a pair of regulars on a plaza bench, reserving their two seats. Curate the seated outfits, align the bench to the actual sidewalk height and make its plank and back physically solid.
- Treat NPCs as solid bodies wherever they are rendered, including baked crowd instances. Both walking systems stop at them; moving NPCs yield to people and respect the existing walk area and 3D solid volumes. Occupied seats cannot be used as a shortcut through a body. Canonical street bodies retain stable identities across rendering tiers; sequential updates keep two moving people from entering the same space. Car reactions sweep against street obstacles, police capture uses collision-resolved movement, seated players reserve their visible position, and both walking systems slide around people.

Closes [#1494](https://github.com/dpologdvinity/daydaze/issues/1494)

## Screenshots

![city-day](city-day.jpg)

*city-day*

**city-flashmob**

| Before | After |
| --- | --- |
| <a href="city-flashmob-before.jpg"><img src="city-flashmob-before.jpg" width="320" alt="city-flashmob"></a> | <a href="city-flashmob.jpg"><img src="city-flashmob.jpg" width="320" alt="city-flashmob"></a> |

![city-plaza-npc-bench](city-plaza-npc-bench.jpg)

*city-plaza-npc-bench*

![galleria](galleria.jpg)

*galleria*

![plaza](plaza.jpg)

*plaza*

**stadium**

| Before | After |
| --- | --- |
| <a href="stadium-before.jpg"><img src="stadium-before.jpg" width="320" alt="stadium"></a> | <a href="stadium.jpg"><img src="stadium.jpg" width="320" alt="stadium"></a> |
