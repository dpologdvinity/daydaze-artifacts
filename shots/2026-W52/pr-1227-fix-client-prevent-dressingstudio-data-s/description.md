Refs [#1151](https://github.com/dpologdvinity/daydaze/issues/1151)

#### Summary
- Change `PreviewReady` in `src/client/avatar/DressingStudio.tsx` from `++frames.current === 10` to `++frames.current >= 10 && gl.domElement.dataset.studio !== "ready"`.
- If the studio effect resets `data-studio` back to `"loading"` after frame 10 (e.g. a remount or effect re-run), the next rendered frame restores `"ready"` instead of leaving it stuck on `"loading"` forever.
- Kept `PreviewReady` inside `<Suspense>` so it still waits for `<HumanDoll>` to finish loading.
- Using `Refs [#1151](https://github.com/dpologdvinity/daydaze/issues/1151)` so the issue stays open until confirmed flake-free across full CI shard runs.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1227-fix-studio-ready-1151/README.md)