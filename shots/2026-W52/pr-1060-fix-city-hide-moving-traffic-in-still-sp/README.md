# [#1060 fix(city): hide moving traffic in still spot shots](https://github.com/dpologdvinity/daydaze/pull/1060)

https://github.com/dpologdvinity/daydaze/pull/1060

Merged 2026-12-21 02:17 UTC as `54832e8`. [All weeks](../../../README.md)

Issues: [#1045](https://github.com/dpologdvinity/daydaze/issues/1045)

Previous: [#1000 fix(city): keep spot shots clear of regulation poles](../../2026-W52/pr-1000-fix-city-keep-spot-shots-clear-of-regula/README.md) | Next: [#1059 fix(ci): attach spot shots to PRs that change spot placement](../../2026-W52/pr-1059-fix-ci-attach-spot-shots-to-prs-that-cha/README.md)

## What this PR did

Hides the moving-traffic group when `?still=1` is set with a spawn (`?spot=`/`?at=`), so a passing bus can't fill the lens at capture. Parked cars are unaffected.

Closes [#1045](https://github.com/dpologdvinity/daydaze/issues/1045)

Checks: prettier only; CI runs the rest. Arts-9 shot not yet reviewed.

#### Summary by Sourcery

Bug Fixes:
- Hide moving traffic in still shots taken at a chosen spawn, preventing passing vehicles from obstructing the capture while leaving parked cars visible.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1060-fix-spot-traffic/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
