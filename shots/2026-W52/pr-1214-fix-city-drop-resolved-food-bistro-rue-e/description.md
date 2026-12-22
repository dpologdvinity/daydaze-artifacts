Closes [#1087](https://github.com/dpologdvinity/daydaze/issues/1087)

`food-bistro-rue`'s door at `(328.5, -200)` and spot camera line are now clear of all props, furniture, signs, lights, and poles on `main`.

Removed `food-bistro-rue` from `KNOWN_BLOCKED` in `src/game/city/spots.test.ts`.

Verification:
- `node --experimental-strip-types --test src/game/city/spots.test.ts` (10/10 pass)

#### Summary by Sourcery

Enhancements:
- Remove `food-bistro-rue` from the known-blocked exceptions so it is checked by the city spot test.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1214-fix-bistro-rue-door/README.md)