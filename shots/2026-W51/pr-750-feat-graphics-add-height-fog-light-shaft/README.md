# [#750 feat(graphics): add height fog, light shafts, splashes, dust, and film camera](https://github.com/dpologdvinity/daydaze/pull/750)

https://github.com/dpologdvinity/daydaze/pull/750

Merged 2026-12-15 04:12 UTC as `c1d7f4c`. [All weeks](../../../README.md)

Issues: [#290](https://github.com/dpologdvinity/daydaze/issues/290)

Previous: [#754 feat(debug): dose buttons, strain picker and clear in the debug panel](../../2026-W51/pr-754-feat-debug-dose-buttons-strain-picker-an/README.md) | Next: [#808 fix(city): draw cars' full bodies near the camera on the low tier](../../2026-W51/pr-808-fix-city-draw-cars-full-bodies-near-the/README.md)

## What this PR did

Closes [#290](https://github.com/dpologdvinity/daydaze/issues/290).

- **Height fog and aerial perspective** (`src/client/city/heightFog.ts`, `src/client/city/CityScene.tsx`, `src/game/city/atmosphere.ts`): replaces linear `<fog>` in the city with `<fogExp2>` using exponential height falloff and daytime Rayleigh-like bluish haze on distant buildings (while leaving rooms' linear `<fog>` untouched and adding zero draw calls).
- **Golden-hour light shafts** (`src/client/city/sunShaftsState.ts`, `src/client/city/CityScene.tsx`, `src/client/effects/FilmCameraPost.tsx`): adds a distant sun emitter and screen-space `GodRays` in `Effects.tsx`, fading smoothly by sun elevation, golden-hour glow, weather and camera alignment (and unmounting cleanly at night).
- **Rain splashes, wet sidewalks and atmospheric dust** (`src/client/city/Rain.tsx`, `src/client/city/sidewalkLook.ts`, `src/client/city/DustMotes.tsx`): adds GPU-animated raindrop ground splashes snapped to road/beach vs raised sidewalk/boardwalk heights (`rainSplashY`), extends `wetSurface` to sidewalks/city concrete ground, and adds subtle sunlit floating dust motes on `Balanced` and `Realistic` (`0` draw calls on `Performance`).
- **Toggleable film camera on Realistic** (`src/game/graphics.ts`, `src/client/effects/FilmCameraPost.tsx`, `src/client/world/Effects.tsx`, `src/client/ui/GraphicsPanel.tsx`): adds `shafts`, `dof` (subject-tracked subtle depth of field syncing `cameraNear`/`cameraFar` and `driving.focus` via `ChaseCamera`), `motionBlur` (peripheral speed blur while driving, using `playerSpeed` in `src/game/speedway/session.ts`), and `film` (subtle grain and highlight-triggered lens dirt) enabled on Realistic and toggleable under Graphics -> Advanced.

## Screenshots

![city-boardwalk-rain](city-boardwalk-rain.jpg)

*city-boardwalk-rain*

![city-day](city-day.jpg)

*city-day*

![graphics-menu](graphics-menu.jpg)

*graphics-menu*

**speedway-grid**

| Before | After |
| --- | --- |
| <a href="speedway-grid-before.jpg"><img src="speedway-grid-before.jpg" width="320" alt="speedway-grid"></a> | <a href="speedway-grid.jpg"><img src="speedway-grid.jpg" width="320" alt="speedway-grid"></a> |
