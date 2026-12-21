Owner asked for more ways to experiment in the Character Lab and picked view tools. New second toolbar row:

- **View**: Shaded, Wireframe, X-ray, Normals (per-mesh material swap on the doll)
- **Show only the selected piece**: hides every other mesh
- **Turntable**: spins the doll slowly
- **Screenshot (transparent)**: PNG without the studio background

All preview-only: `ViewTools` (`src/client/avatar/lab/viewTools.ts`) saves each mesh's material and visibility and restores them when a tool is off; nothing is saved or exported. It runs at frame priority 0.5 because `HumanDoll` resets body visibility every frame in the lab. Imported GLBs keep their own look. Docs: `docs/character-lab.md`.