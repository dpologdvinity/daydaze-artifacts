# [#1647 feat(ui): refine photo booth session edge cases and visual details](https://github.com/dpologdvinity/daydaze/pull/1647)

https://github.com/dpologdvinity/daydaze/pull/1647

Merged 2026-12-28 08:12 UTC as `ec2e555`. [All weeks](../../../README.md)

Issues: [#1421](https://github.com/dpologdvinity/daydaze/issues/1421)

Previous: [#1654 feat(farm): add farmhand NPC with handwritten lines at Sunny Acres](../../2026-W53/pr-1654-feat-farm-add-farmhand-npc-with-handwrit/README.md) | Next: [#1644 fix(avatar): keep natural lashes as before, release them, make bold, puppy and dark edge distinct](../../2026-W53/pr-1644-fix-avatar-keep-natural-lashes-as-before/README.md)

## What this PR did

Closes [#1421](https://github.com/dpologdvinity/daydaze/issues/1421)

#### Summary
- **Recently closed session retention**: added pure helpers (`boothSessionKey`, `rememberClosedBooth`, `isClosedBooth` with 5-minute TTL and 64-entry bounded eviction) in `src/game/avatar/photoBooth.ts` and wired them into `src/client/net/photoBooth.ts` so delayed/duplicate invitations do not reopen declined, cancelled, rejected, or completed sessions (and do not ping-pong `booth-cancel`).
- **Frozen portrait appearances**: added `self?: Appearance` to `Session` in `src/client/net/photoBoothStore.ts`. Both host and guest freeze cloned `look` and validated `body` snapshots at invite time (and solo freezes at start), and `booth-accept` preserves the frozen partner `look` instead of overwriting it from `remotePlayers`. `PhotoBoothPanel` tracks live appearance in a ref synced via `useEffect` and passes the frozen `session.self` appearance into `PortraitScene`.
- **Retro booth visual details**: added procedural `CanvasTexture` details to `src/client/rooms/water/amusementpark/PhotoBooth.tsx` (example instant print boards on the inner left wall and lower kiosk front, exterior `"STAND HERE"` approach mat, and interior `PAIR`/`SOLO`/`PAIR` pose markers aligned with `PortraitScene` at `-0.46`, `0`, `+0.46`). Created and disposed in `useEffect` so React StrictMode double-mounts are safe, adding only 4 planes (8 triangles).
- **Normal photo StrictMode guard**: verified `src/client/world/Photo.tsx` already tracks module-level `capturedRequest` to guard repeated effects on mount; no change needed there.

#### Tests
- `node --experimental-strip-types --test src/game/avatar/photoBooth.test.ts src/client/net/photoBooth.test.ts` (12/12 passed)
- Pre-commit (`gitleaks`, `prettier`) and pre-push (`eslint`) hooks passed on all 7 touched files.

Shots: photo-booth-exterior photo-booth-print

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1647-feat-photo-booth-1421/README.md)

## Screenshots

**photo-booth-exterior**

| Before | After |
| --- | --- |
| <a href="photo-booth-exterior-before.jpg"><img src="photo-booth-exterior-before.jpg" width="320" alt="photo-booth-exterior"></a> | <a href="photo-booth-exterior.jpg"><img src="photo-booth-exterior.jpg" width="320" alt="photo-booth-exterior"></a> |

**photo-booth-print**

| Before | After |
| --- | --- |
| <a href="photo-booth-print-before.jpg"><img src="photo-booth-print-before.jpg" width="320" alt="photo-booth-print"></a> | <a href="photo-booth-print.jpg"><img src="photo-booth-print.jpg" width="320" alt="photo-booth-print"></a> |
