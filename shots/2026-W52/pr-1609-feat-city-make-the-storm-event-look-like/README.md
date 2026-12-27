# [#1609 feat(city): make the storm event look like a thunderstorm](https://github.com/dpologdvinity/daydaze/pull/1609)

https://github.com/dpologdvinity/daydaze/pull/1609

Merged 2026-12-27 22:16 UTC as `6b0a688`. [All weeks](../../../README.md)

Issues: [#1019](https://github.com/dpologdvinity/daydaze/issues/1019)

Previous: [#1608 fix(avatar): bring far twins of locs, box braids and braided crown curls within far-hair budget](../../2026-W52/pr-1608-fix-avatar-bring-far-twins-of-locs-box-b/README.md) | Next: [#1617 feat(city): register Little Manila plaza spec, luminaire, and bandstand](../../2026-W52/pr-1617-feat-city-register-little-manila-plaza-s/README.md)

## What this PR did

#### Summary

Makes the city storm event look and sound like a thunderstorm across low and high tiers while keeping the existing light budget (no new real lights, <= 4 on low tier), zero per-frame allocations, and `prefers-reduced-motion` gating for lightning flashes.

- **Sky, fog, and daylight (`CitySky.tsx`, `CityScene.tsx`, `CityHdri.tsx`, `storm.ts`)**: Replaced the washed-out linear storm tint (and white horizon gap) with dark linear-space billowing thunderheads and slate mist matching darkened storm fog/background. Dimmed directional sunlight and hemisphere fill smoothly during storms, dimmed HDRI ambience on high/ultra tiers and kept `CitySky` visible as backdrop during full daylight storms, hid stars/moon under storm clouds, and softly lifted street/window glow so lights read against the gloom.
- **Visible rain & splashes (`Rain.tsx`)**: Replaced 1px `lineSegments` (invisible on SwiftShader/low-tier and capped at `y=0..21`) with camera-facing ribbon quads wrapped around `cameraPosition.xyz`, slanted by storm wind, tinted cool silver-blue, and paired with boosted ground splashes. Snow keeps the existing `lineSegments` path.
- **Wet-street sheen (`wetSurface.ts`)**: Added storm sky-sheen Fresnel reflections and puddle contrast (plus faint lightning glint gated by reduced motion) with zero extra draw passes or lights.
- **Procedural thunder & rain audio (`worldSounds.ts`, `StormAudio.tsx`, `storm.ts`)**: Synthesized a layered rain/wind loop (muffled inside walk-in venues) and multi-layer thunderclaps delayed from each deterministic lightning strike via `stormStrike` / `thunderStrikeAt`.
- **Shot camera (`scripts/shots/screenshots.ts`)**: Moved `city-storm` from `cam=0,2,30,0,30,8` (clamped onto the roofs by `OrbitControls` `maxPolarAngle`) to `cam=-10,4.2,36,2,2.0,4`, framing the popup, wet plaza/street, rain streaks, flanking buildings, and open storm sky.

#### Testing

- `prettier --write` & `eslint` on touched files (0 errors; 1 pre-existing complexity warning on `CityScene.tsx` `useFrame`)
- `node --experimental-strip-types --test src/game/city/storm.test.ts src/audio/worldSounds.running.test.ts src/audio/worldSounds.test.ts src/client/city/daylight.test.ts src/game/city/atmosphere.test.ts src/game/city/weather.test.ts` (43/43 passing)
- `npm run lint:deps` (0 violations across 1463 modules)

#### Screenshots

Shots: city-storm room=city&view=room&quality=high&time=14:00&storm=100&at=0,24&cam=-10,4.2,36,2,2.0,4

Closes [#1019](https://github.com/dpologdvinity/daydaze/issues/1019)

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1609-feat-thunderstorm-1019/README.md)

## Screenshots

![city-storm](city-storm.jpg)

*city-storm*

![room-city-view-room-quality-high-time-14-00-storm-100-at-0-24-cam-10-4-2-36-2-2-0-4](room-city-view-room-quality-high-time-14-00-storm-100-at-0-24-cam-10-4-2-36-2-2-0-4.jpg)

*room-city-view-room-quality-high-time-14-00-storm-100-at-0-24-cam-10-4-2-36-2-2-0-4*
