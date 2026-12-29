Fixes [#2068](https://github.com/dpologdvinity/daydaze/issues/2068).

Flips seabed triangle winding in `OpenWater.tsx` from `(a, a+2, a+1, a+1, a+2, a+3)` to `(a, a+1, a+2, a+1, a+3, a+2)` so normals point upward.

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2160-fix-2068-open-water-seabed-winding/README.md)