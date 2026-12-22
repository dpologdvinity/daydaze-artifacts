# [#1242 feat(avatar): allow any RGB color for eyeliner and eyelashes](https://github.com/dpologdvinity/daydaze/pull/1242)

https://github.com/dpologdvinity/daydaze/pull/1242

Merged 2026-12-22 23:32 UTC as `8c3b1a0`. [All weeks](../../../README.md)

Previous: [#1225 feat(game): fashion show fit score, NPC verdict and fit-check prize](../../2026-W52/pr-1225-feat-game-fashion-show-fit-score-npc-ver/README.md) | Next: [#1236 fix(avatar): preserve dark hair dye brightness](../../2026-W52/pr-1236-fix-avatar-preserve-dark-hair-dye-bright/README.md)

## What this PR did

#### Summary
- Allow any `#RRGGBB` RGB color for eyeliner (`linerColor`) and eyelashes/mascara (`lashColor`) using the existing `ColorPicker` in the Mirror (`src/client/ui/MirrorPanel.tsx`).
- Extend `encodeMakeup` / `decodeMakeup` (`src/game/look.ts`) to append optional `|<liner>|<lash>` after blush and highlight when either is a custom RGB color. Preset-only and legacy 2-color codes remain byte-identical.
- Raise the `makeup` field wire limit to 64 chars in `src/net/networkProtocol.ts` while keeping other look fields at 48 chars.
- Resolve custom RGB colors directly in `faceCanvas.ts` and `HumanDoll.tsx`.

#### Test plan

#### Summary by Sourcery

Support custom RGB eyeliner and mascara colors throughout avatar editing, rendering, and makeup serialization.

New Features:
- Allow custom RGB colors for eyeliner and mascara in the avatar editor.

Enhancements:
- Preserve compatibility with existing makeup codes while encoding and decoding custom liner and lash colors.

Tests:
- Add coverage for custom makeup color round-tripping, validation, and backward compatibility.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1242-feat-liner-lash-any-color/README.md)

## Screenshots

**closet-glasses**

| Before | After |
| --- | --- |
| <a href="closet-glasses-before.jpg"><img src="closet-glasses-before.jpg" width="320" alt="closet-glasses"></a> | <a href="closet-glasses.jpg"><img src="closet-glasses.jpg" width="320" alt="closet-glasses"></a> |

**closet-hair-pieces**

| Before | After |
| --- | --- |
| <a href="closet-hair-pieces-before.jpg"><img src="closet-hair-pieces-before.jpg" width="320" alt="closet-hair-pieces"></a> | <a href="closet-hair-pieces.jpg"><img src="closet-hair-pieces.jpg" width="320" alt="closet-hair-pieces"></a> |

**closet-jewelry**

| Before | After |
| --- | --- |
| <a href="closet-jewelry-before.jpg"><img src="closet-jewelry-before.jpg" width="320" alt="closet-jewelry"></a> | <a href="closet-jewelry.jpg"><img src="closet-jewelry.jpg" width="320" alt="closet-jewelry"></a> |

**closet-makeup-find**

| Before | After |
| --- | --- |
| <a href="closet-makeup-find-before.jpg"><img src="closet-makeup-find-before.jpg" width="320" alt="closet-makeup-find"></a> | <a href="closet-makeup-find.jpg"><img src="closet-makeup-find.jpg" width="320" alt="closet-makeup-find"></a> |

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
