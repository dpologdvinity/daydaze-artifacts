# [#1204 fix(rooms): brighten Glow Bowl shoe counter and wall on low tier](https://github.com/dpologdvinity/daydaze/pull/1204)

https://github.com/dpologdvinity/daydaze/pull/1204

Merged 2026-12-22 04:18 UTC as `1ac68b1`. [All weeks](../../../README.md)

Issues: [#992](https://github.com/dpologdvinity/daydaze/issues/992)

Previous: [#1218 fix(ui): give smoking prompt buttons full row and stop repeating vending title](../../2026-W52/pr-1218-fix-ui-give-smoking-prompt-buttons-full/README.md) | Next: [#1211 fix(rooms): keep seal show active across Aquarium remounts](../../2026-W52/pr-1211-fix-rooms-keep-seal-show-active-across-a/README.md)

## What this PR did

Closes [#992](https://github.com/dpologdvinity/daydaze/issues/992)

Raised Glow Bowl's hemisphere light intensity from `0.3` to `0.9` and lightened `LAMINATE` (`#34283c` -> `#5a4868`) and `WALL` (`#241a3c` -> `#3a2c58`) in `src/client/rooms/Bowling.tsx` so the shoe counter body and the wall behind it read clearly on the low tier without an environment map.

Automatic PR screenshots will show the updated bowling view.

#### Summary by Sourcery

Enhancements:
- Improve visibility of the bowling shoe counter and rear wall on the low tier by brightening their materials and increasing hemisphere lighting.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1204-fix-bowling-counter-light/README.md)

## Screenshots

**bowling-trophy**

| Before | After |
| --- | --- |
| <a href="bowling-trophy-before.jpg"><img src="bowling-trophy-before.jpg" width="320" alt="bowling-trophy"></a> | <a href="bowling-trophy.jpg"><img src="bowling-trophy.jpg" width="320" alt="bowling-trophy"></a> |

**bowling**

| Before | After |
| --- | --- |
| <a href="bowling-before.jpg"><img src="bowling-before.jpg" width="320" alt="bowling"></a> | <a href="bowling.jpg"><img src="bowling.jpg" width="320" alt="bowling"></a> |
