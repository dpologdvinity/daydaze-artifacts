# [#2417 feat(avatar): restore full-quality Continuum curls and curly bob](https://github.com/dpologdvinity/daydaze/pull/2417)

https://github.com/dpologdvinity/daydaze/pull/2417

Merged 2027-01-02 10:03 UTC as `dd6ea12`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126), [#1136](https://github.com/dpologdvinity/daydaze/issues/1136)

Previous: [#2418 feat(avatar): add full-quality Victorian Afro hairstyle](../../2026-W53/pr-2418-feat-avatar-add-full-quality-victorian-a/README.md) | Next: [#2590 feat(city): give City Trust a circular medallion facade accent](../../2026-W53/pr-2590-feat-city-give-city-trust-a-circular-med/README.md)

## What this PR did

Refit continuumreed's Shoulder curls (Beatrice) and add Curly bob (Angel), both CC-BY 4.0, to both bodies. Keep the original scalp beneath the strands, remove the generated overlay that previously obscured the curls, and preserve authored normals and textures.

- Beatrice: all 39,250 source triangles per near model, four original PNGs byte for byte, 2,723/2,724 distant triangles.
- Angel: all 24,552 distinct source triangles per near model, six original PNGs byte for byte, 2,766 distant triangles. The source has 24,564 triangles including 12 repeated triangles with identical positions, normals, tangents, UVs and winding.
- Both have texture-only 1024 px low-detail variants, source-color dye, original-color chooser portraits and accessory anchors.

All 18 original archive SHA-256 entries match local sources. The original files and licenses remain on original-assets.

## Screenshots

![cb-far](cb-far.jpg)

*cb-far*

![cb-near](cb-near.jpg)

*cb-near*

![mc-far](mc-far.jpg)

*mc-far*

![mc-near](mc-near.jpg)

*mc-near*
