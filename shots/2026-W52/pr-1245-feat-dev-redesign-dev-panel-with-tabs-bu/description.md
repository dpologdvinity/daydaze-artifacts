#### Summary
- Replaces the bright-green monospace wall of controls with a compact, dark translucent utility panel (`src/client/world/dev/devPanel.css`, scoped to `[data-dev-panel]` and kept dev-only via `import.meta.env.DEV`).
- Adds a **live low-tier budget strip** (`FPS`, `Calls /250`, `Tris /300k`, `Lights /4`) color-coded good/warn/bad, plus a **minimized pill mode** (`–`/`+`) and close button (`×`).
- Organizes controls into **tabs**: `Go`, `View`, `Player`, `Render`, `Scene`, and `Net` (when online frames exist). Remembers `tab` and `minimized` in `localStorage` (validated by `parsePrefs` + unit tests).
- Ignores Backquote toggle when typing in an input, textarea, select, or contentEditable element.

##### New controls & quality-of-life additions
- **Go**: room quick-filter (shows direct jump buttons when narrowed to <=12 rooms), city hour presets (`Dawn`, `Noon`, `Golden`, `Night`, `Real`), live player `x, z` and `yaw` readout, **Copy `?at=&yaw=`** button.
- **View**: styled toggle chips, **Copy cam pos**, **Copy `?cam=`** next to camera override `Pin`/`Clear`.
- **Player**: `+100` / `+1,000` / `+5,000` coins, **Reactions** buttons for all `REACTIONS` entries (`react(id)`), `Log $save`, `Copy save JSON`, **Reset panel layout & switches**.
- **Render**: **Reset exposure** button, light count badge, light filter input (when >6 lights), aligned swatch + slider rows.
- **Scene & Inspector**: `Collapse all` button, cleaner node labels with type/child counts, colored `X/Y/Z` transform inputs, **Copy path**, **Reset scale**, material **Wireframe** and **Double-sided** toggles, and `"Copied"` feedback on all copy buttons.
- **Net**: frame count badge, message count chips, `Include update / delta stream` toggle, **Copy log**.

#### Test plan
- `node --experimental-strip-types --test src/client/world/dev/store.test.ts src/client/world/dev/sceneUtil.test.ts src/client/world/dev/transform.test.ts` (9/9 passing)
- Prettier + ESLint clean on all touched files (also verified by lefthook pre-commit/pre-push).
- Let CI run full typecheck, tests, and build.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1245-feat-dev-panel-redesign/README.md)