# [#1177 feat(avatar): hide clothes in the character lab to see the bare body](https://github.com/dpologdvinity/daydaze/pull/1177)

https://github.com/dpologdvinity/daydaze/pull/1177

Merged 2026-12-21 22:49 UTC as `ae654d6`. [All weeks](../../../README.md)

Previous: [#1187 Revert "fix(avatar): hide the skin a garment covers instead of sinking the body"](../../2026-W52/pr-1187-revert-fix-avatar-hide-the-skin-a-garmen/README.md) | Next: [#1185 feat(avatar): character lab view tools](../../2026-W52/pr-1185-feat-avatar-character-lab-view-tools/README.md)

## What this PR did

A **Hide clothes (bare body)** checkbox in the Character Lab toolbar takes off every garment and the shoes, and drops the body's tucks under them, so the body can be inspected alone (and how clothes sit on it, by toggling). Hair and jewelry stay. Preview only: the look, session and saved source are untouched.

Implemented as an optional `bare` prop on `HumanDoll` (`partsFor(look, swim, bare)`); nothing in the game passes it, and the lab is development-only.

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
