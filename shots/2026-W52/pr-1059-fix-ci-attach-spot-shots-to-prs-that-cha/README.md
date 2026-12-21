# [#1059 fix(ci): attach spot shots to PRs that change spot placement](https://github.com/dpologdvinity/daydaze/pull/1059)

https://github.com/dpologdvinity/daydaze/pull/1059

Merged 2026-12-21 03:01 UTC as `43333e7`. [All weeks](../../../README.md)

Issues: [#1042](https://github.com/dpologdvinity/daydaze/issues/1042)

Previous: [#1060 fix(city): hide moving traffic in still spot shots](../../2026-W52/pr-1060-fix-city-hide-moving-traffic-in-still-sp/README.md) | Next: [#1021 feat(art): land the remaining Meshy venue decor together](../../2026-W52/pr-1021-feat-art-land-the-remaining-meshy-venue/README.md)

## What this PR did

Closes [#1042](https://github.com/dpologdvinity/daydaze/issues/1042). Registers spot-patisserie/pulse/velvet-room/aquarium shots and maps spots, dressing, furniture and regulation-sign changes to them. Test added.

#### Summary by Sourcery

Show representative spot screenshots on pull requests that modify spot placement and related street details.

New Features:
- Register representative screenshot shots for the patisserie, Pulse, Velvet Room, aquarium, and arcade-square spots.

Bug Fixes:
- Attach the registered spot screenshots to pull requests that change spot placement, regulation poles or signs, dressing, furniture, clutter, or street pieces.

Tests:
- Add coverage verifying spot-placement changes select the relevant registered screenshot shots and update the city-scene mapping test.

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
