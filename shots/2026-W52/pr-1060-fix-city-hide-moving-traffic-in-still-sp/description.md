Hides the moving-traffic group when `?still=1` is set with a spawn (`?spot=`/`?at=`), so a passing bus can't fill the lens at capture. Parked cars are unaffected.

Closes [#1045](https://github.com/dpologdvinity/daydaze/issues/1045)

Checks: prettier only; CI runs the rest. Arts-9 shot not yet reviewed.

#### Summary by Sourcery

Bug Fixes:
- Hide moving traffic in still shots taken at a chosen spawn, preventing passing vehicles from obstructing the capture while leaving parked cars visible.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1060-fix-spot-traffic/README.md)