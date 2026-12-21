# [#1185 feat(avatar): character lab view tools](https://github.com/dpologdvinity/daydaze/pull/1185)

https://github.com/dpologdvinity/daydaze/pull/1185

Merged 2026-12-21 23:44 UTC as `18b60da`. [All weeks](../../../README.md)

Previous: [#1177 feat(avatar): hide clothes in the character lab to see the bare body](../../2026-W52/pr-1177-feat-avatar-hide-clothes-in-the-characte/README.md) | Next: [#1179 feat(avatar): freeze the dressing-room doll's pose with a button](../../2026-W52/pr-1179-feat-avatar-freeze-the-dressing-room-dol/README.md)

## What this PR did

Owner asked for more ways to experiment in the Character Lab and picked view tools. New second toolbar row:

- **View**: Shaded, Wireframe, X-ray, Normals (per-mesh material swap on the doll)
- **Show only the selected piece**: hides every other mesh
- **Turntable**: spins the doll slowly
- **Screenshot (transparent)**: PNG without the studio background

All preview-only: `ViewTools` (`src/client/avatar/lab/viewTools.ts`) saves each mesh's material and visibility and restores them when a tool is off; nothing is saved or exported. It runs at frame priority 0.5 because `HumanDoll` resets body visibility every frame in the lab. Imported GLBs keep their own look. Docs: `docs/character-lab.md`.

## Screenshots

![plaza](plaza.jpg)

*plaza*
