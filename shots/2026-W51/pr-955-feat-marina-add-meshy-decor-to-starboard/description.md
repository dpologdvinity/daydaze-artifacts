Adds the archived Meshy decor to Starboard Marina (closes [#885](https://github.com/dpologdvinity/daydaze/issues/885), part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)), with zero Meshy credits:

- Boardwalk gateway at the landing exit, sail monument at the first promenade junction, tide gauge on the long dock rail, and the inshore catch trophy on a pedestal by the fishing spot.
- Optional decor behind `AssetBoundary` + `Suspense`; the dock plays without it. Loaded with `Prop` via `meshyDir`, registered in `MESHY_PROPS`.
- Solid footprints in `MARINA_BLOCKERS` come from the same `MARINA_DECOR` numbers as the models. The gateway's two pillar bases are measured from the GLB (opening 1.76 m); the monument and gauge are octagons, the pedestal a square.
- The `STARBOARD MARINA` sign moved up so the gateway does not cover it.
- Scene decor only: no change to prizes or fishing rewards.