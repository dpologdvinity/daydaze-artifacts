Closes [#1092](https://github.com/dpologdvinity/daydaze/issues/1092)

#### Summary
- Remove `sealShow.leave()` from `SealShow.tsx`'s unmount cleanup so a Suspense re-suspension or remount inside the city walk-in doesn't cancel the show and release `cameraHold.by` before steering the camera to the pool.
- Only release `cameraHold.by = null` if owned by `"aquarium"` (matching `Museum.tsx`'s tour cleanup).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1211-fix-aquarium-seal-camera/README.md)