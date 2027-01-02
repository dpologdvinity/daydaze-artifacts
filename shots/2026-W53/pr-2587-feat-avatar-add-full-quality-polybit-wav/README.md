# [#2587 feat(avatar): add full-quality Polybit waves and low ponytail](https://github.com/dpologdvinity/daydaze/pull/2587)

https://github.com/dpologdvinity/daydaze/pull/2587

Merged 2027-01-02 15:37 UTC as `fabaad7`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126), [#1145](https://github.com/dpologdvinity/daydaze/issues/1145)

Previous: [#2586 fix(hair): restore Wavy Fringe original sculpt and texture](../../2026-W53/pr-2586-fix-hair-restore-wavy-fringe-original-sc/README.md) | Next: [#2618 feat(avatar): fit necklaces and bracelets over clothing](../../2026-W53/pr-2618-feat-avatar-fit-necklaces-and-bracelets/README.md)

## What this PR did

Adds the two CC-BY 4.0 Polybit styles, Waist-length waves and Elegant low ponytail, fitted to both doll bodies. The unmodified source downloads and checksums are archived on `original-assets`. Each textured hair material retains its authored base color, alpha, normal and metallic/roughness maps, with the source color selectable and hair dye supported. The ponytail's separate black bow supports independent color changes.

Every authored near triangle survives the fit. Distant variants alone add a 680-triangle underlay for scalp coverage. The source hairlines and the original blend-sort draw groups (3 on waves, 9 plus the separate bow on ponytail) remain intact on the near models. Crowd variants share a single strand material.

| Style | Source triangles | Near triangles | Distant triangles (F/M) | Near size (F/M, MiB) |
| --- | ---: | ---: | ---: | ---: |
| Waist-length waves | 81,727 | 81,727 | 2,780 / 2,780 | 19.20 / 19.30 |
| Elegant low ponytail | 308,236 | 308,236 | 2,780 / 2,780 | 22.43 / 22.64 |

All three 4096 × 4096 source maps are preserved at full resolution. The source PNGs alone are 30.56 MiB (lossless WebP still 25.99 MiB), exceeding the 25 MiB hosting limit. Base RGB uses quality-97 WebP with mean visible RGB error 1.966/255 and exact alpha; normal and metallic/roughness are lossless. The 1024-pixel texture variants keep the same geometry, and independently simplified distant models retain all root-cap triangles.

Closes [#1145](https://github.com/dpologdvinity/daydaze/issues/1145). Refs [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

## Screenshots

![pp-fangle](pp-fangle.jpg)

*pp-fangle*

![pp-far](pp-far.jpg)

*pp-far*

![pp-mdye](pp-mdye.jpg)

*pp-mdye*

![pp-near](pp-near.jpg)

*pp-near*

![pw-fangle](pw-fangle.jpg)

*pw-fangle*

![pw-far](pw-far.jpg)

*pw-far*

![pw-mangle](pw-mangle.jpg)

*pw-mangle*

![pw-near](pw-near.jpg)

*pw-near*
