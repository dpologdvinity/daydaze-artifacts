# [#1175 fix(avatar): level the dressing-room doll's head so the face shows](https://github.com/dpologdvinity/daydaze/pull/1175)

https://github.com/dpologdvinity/daydaze/pull/1175

Merged 2026-12-21 22:05 UTC as `15bba3e`. [All weeks](../../../README.md)

Previous: [#1163 feat(avatar): rebuild the MakeHuman braids and culturalibre hair with their own textures](../../2026-W52/pr-1163-feat-avatar-rebuild-the-makehuman-braids/README.md) | Next: [#1178 fix(avatar): hide the skin a garment covers instead of sinking the body](../../2026-W52/pr-1178-fix-avatar-hide-the-skin-a-garment-cover/README.md)

## What this PR did

In the dressing room the doll is `still`, which skipped the head gaze entirely, so an idle clip's lowered head showed and the face was hard to see. A still doll now brings its head up level (pitch only), without following the orbiting camera (which the earlier hold-still fix removed on purpose).

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
