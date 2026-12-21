Closes [#1044](https://github.com/dpologdvinity/daydaze/issues/1044). (Replaces [#1069](https://github.com/dpologdvinity/daydaze/issues/1069), which closed when [#1000](https://github.com/dpologdvinity/daydaze/issues/1000) merged.)

Moves street lights, mast-arm signals and crossing corners out of MeshyStreet and the green corner pole out of StreetSigns into pure `src/game/city/streetPoles.ts`; `spots.ts` and its camera-line test now include them plus the utility poles. `food-bistro-rue` joins KNOWN_BLOCKED: a pole stands 0.4 m from its door. Awning posts skipped: dressBuilding awnings have none.

Checked: spots.test.ts, eslint, prettier; CI runs the rest. Shots: all-spots, to review.

#### Summary by Sourcery

Keep entrance camera spots clear of pole-like street furniture throughout the city.

Bug Fixes:
- Keep building-entrance camera spots clear of street-name poles, street lights, mast-arm signals, and utility poles.
- Add food-bistro-rue to the known blocked entrances because a street pole is close to its door.

Enhancements:
- Centralize street-pole placement data in a shared pure city module used by rendering and entrance-spot clearance.

Tests:
- Extend the camera-line obstruction test to include street poles.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1076-fix-spot-corner-poles/README.md)