# [#1000 fix(city): keep spot shots clear of regulation poles](https://github.com/dpologdvinity/daydaze/pull/1000)

https://github.com/dpologdvinity/daydaze/pull/1000

Merged 2026-12-21 00:51 UTC as `73d6ed5`. [All weeks](../../../README.md)

Issues: [#811](https://github.com/dpologdvinity/daydaze/issues/811)

Previous: [#981 fix(city): fix speckled shop glass and repeat photos from #869](../../2026-W51/pr-981-fix-city-fix-speckled-shop-glass-and-rep/README.md) | Next: [#1060 fix(city): hide moving traffic in still spot shots](../../2026-W52/pr-1060-fix-city-hide-moving-traffic-in-still-sp/README.md)

## What this PR did

Refs [#811](https://github.com/dpologdvinity/daydaze/issues/811) (follow-up to [#937](https://github.com/dpologdvinity/daydaze/issues/937))

[#937](https://github.com/dpologdvinity/daydaze/issues/937)'s merged shots still showed a pole crossing the doll at `patisserie` (also `pulse`, `velvet-room`, `aquarium`): regulation-sign poles are drawn by `RegulationSigns.tsx` but spots.ts did not know them.

- Pole placement moved to `src/game/city/regulationPoles.ts` (pure), used by the client and by `spots.ts`.
- Spots also check the camera ray on past the player, since a pole behind her crosses her on screen.
- Test extended to the same poles and ray.

Not fixed here: the `arts-9` shot where a passing bus/truck filled the lens (moving traffic, not placement).

#### Summary by Sourcery

Prevent regulation-sign poles from obstructing city spot shots.

Bug Fixes:
- Keep generated city spot shots clear of regulation-sign poles, including poles behind the player that cross the camera view.

Enhancements:
- Share regulation-pole placement between the city sign rendering and spot-shot clearance checks.

Tests:
- Extend the spot-clearance test to cover regulation poles and the camera ray beyond the player.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1000-fix-spot-poles/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
