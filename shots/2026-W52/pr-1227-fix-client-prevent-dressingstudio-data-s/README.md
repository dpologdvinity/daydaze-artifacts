# [#1227 fix(client): prevent DressingStudio data-studio from staying stuck on loading](https://github.com/dpologdvinity/daydaze/pull/1227)

https://github.com/dpologdvinity/daydaze/pull/1227

Merged 2026-12-22 05:34 UTC as `7fc0fd5`. [All weeks](../../../README.md)

Issues: [#1151](https://github.com/dpologdvinity/daydaze/issues/1151)

Previous: [#1222 fix(net): Go to friend walks into the friend's venue when already in the city](../../2026-W52/pr-1222-fix-net-go-to-friend-walks-into-the-frie/README.md) | Next: [#1210 fix(speedway): derive car roll and pitch from full bankHeight gradient](../../2026-W52/pr-1210-fix-speedway-derive-car-roll-and-pitch-f/README.md)

## What this PR did

Refs [#1151](https://github.com/dpologdvinity/daydaze/issues/1151)

#### Summary
- Change `PreviewReady` in `src/client/avatar/DressingStudio.tsx` from `++frames.current === 10` to `++frames.current >= 10 && gl.domElement.dataset.studio !== "ready"`.
- If the studio effect resets `data-studio` back to `"loading"` after frame 10 (e.g. a remount or effect re-run), the next rendered frame restores `"ready"` instead of leaving it stuck on `"loading"` forever.
- Kept `PreviewReady` inside `<Suspense>` so it still waits for `<HumanDoll>` to finish loading.
- Using `Refs [#1151](https://github.com/dpologdvinity/daydaze/issues/1151)` so the issue stays open until confirmed flake-free across full CI shard runs.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1227-fix-studio-ready-1151/README.md)

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
