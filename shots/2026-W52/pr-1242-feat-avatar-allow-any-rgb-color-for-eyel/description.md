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