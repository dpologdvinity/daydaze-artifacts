`postprocessing@6.39.7` now declares `peer three >=0.168.0 <0.189.0`, which unblocks the three 0.188 bump that Dependabot [#1573](https://github.com/dpologdvinity/daydaze/issues/1573) could not land (`ERESOLVE`). This bumps `three` and `@types/three` to 0.188.0 and `postprocessing` to 6.39.7 together. `@react-three/fiber` (`>=0.156`), `drei` (`>=0.159`) and `@react-three/postprocessing` (`>=0.156`) already allow it. The lockfile also moves `@types/three`'s transitive `@dimforge/rapier3d-compat` to 0.21.0 (types only).

Visual risk: the renderer, lights, shadows and the postprocessing chain run on the new three, so lighting or effects could shift. Shots below cover the city by day and at night.

Shots: room=city&at=10,5 room=city&at=10,5&time=22:00

Closes [#1577](https://github.com/dpologdvinity/daydaze/issues/1577)