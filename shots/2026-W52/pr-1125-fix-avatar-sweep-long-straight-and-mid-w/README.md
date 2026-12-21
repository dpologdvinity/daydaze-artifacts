# [#1125 fix(avatar): sweep long-straight and mid-wavy hair back off the eyes](https://github.com/dpologdvinity/daydaze/pull/1125)

https://github.com/dpologdvinity/daydaze/pull/1125

Merged 2026-12-21 14:13 UTC as `bd2846d`. [All weeks](../../../README.md)

Issues: [#1102](https://github.com/dpologdvinity/daydaze/issues/1102)

Previous: [#943 feat(city): mount walk-in interiors by what the camera can see](../../2026-W52/pr-943-feat-city-mount-walk-in-interiors-by-wha/README.md) | Next: [#1153 fix(city): park wildlife count no longer waits on the animals' models](../../2026-W52/pr-1153-fix-city-park-wildlife-count-no-longer-w/README.md)

## What this PR did

Long and sleek (`long-straight`) and Shoulder waves (`mid-wavy`) hung over the doll's eyes (#1102).

`art/doll/blender/doll_hair.py` gets a per-style option, `CLEAR_EYES`, and `clear_eyes()`, which runs on those two styles only. Every other style keeps its bangs.

- Each lock (a mesh island) turns about the head's vertical axis toward its own side. It ends up past the outer eye corner, as if tucked back.
- The sweep fades in from a per-style height and fades back out below the chin. Long-straight's sweep starts under its blunt fringe, so the fringe stays. Mid-wavy's starts at the hairline, so its center part becomes a curtain.
- Each moved vertex is put back at its old height over the nearest skin, and never closer than 3 mm. Without this the fringe flared out at the temples, and a ray-cast version spiked over the ears.
- Shape keys get the same offsets as the basis.
- Nothing is cut, deleted or decimated. GLB sizes are within 1% of before.

I rebuilt both styles on both builds (`HAIR_ONLY=long-straight,mid-wavy`, with and without `DOLL_SEX=male`), then ran `scripts/optimize-doll.sh` with `ONLY='hair-(long-straight|mid-wavy)'`.

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
