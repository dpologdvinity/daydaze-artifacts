# [#1236 fix(avatar): preserve dark hair dye brightness](https://github.com/dpologdvinity/daydaze/pull/1236)

https://github.com/dpologdvinity/daydaze/pull/1236

Merged 2026-12-22 23:34 UTC as `06ac71d`. [All weeks](../../../README.md)

Issues: [#312](https://github.com/dpologdvinity/daydaze/issues/312)

Previous: [#1242 feat(avatar): allow any RGB color for eyeliner and eyelashes](../../2026-W52/pr-1242-feat-avatar-allow-any-rgb-color-for-eyel/README.md) | Next: [#1251 feat(avatar): add five male hairstyles](../../2026-W52/pr-1251-feat-avatar-add-five-male-hairstyles/README.md)

## What this PR did

Follow-up to [#1191](https://github.com/dpologdvinity/daydaze/issues/1191). The hair dye floor preserved hue but used linear lightness. It turned Ink (`#1b1014`) into `#4a323b` and pure black into `#3f3f3f` before lighting. Apply the small floor in the swatch's sRGB color space so Ink and other dark swatches keep their intended brightness. Pure black still has a small amount of diffuse color to show detail.

Refs [#312](https://github.com/dpologdvinity/daydaze/issues/312).

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
