# [#981 fix(city): fix speckled shop glass and repeat photos from #869](https://github.com/dpologdvinity/daydaze/pull/981)

https://github.com/dpologdvinity/daydaze/pull/981

Merged 2026-12-20 23:42 UTC as `eb9d1c4`. [All weeks](../../../README.md)

Issues: [#795](https://github.com/dpologdvinity/daydaze/issues/795)

Previous: [#958 feat(gallery): add Meshy mobile and sculpture to Gallery 44](../../2026-W51/pr-958-feat-gallery-add-meshy-mobile-and-sculpt/README.md) | Next: [#1000 fix(city): keep spot shots clear of regulation poles](../../2026-W52/pr-1000-fix-city-keep-spot-shots-clear-of-regula/README.md)

## What this PR did

[#869](https://github.com/dpologdvinity/daydaze/issues/869) merged at its first commit, before its follow-ups. Main now has the speckled shop glass (the shader hashed the unquantized interpolated blue channel, so it flickered per pixel). This lands the rest:

- the photo cell (0-9) is stored as a mid-bucket byte in the glass blue and decoded stably in the shader
- neighboring bays step through the cells by 3, so they never repeat
- the test decodes the atlas cells actually read, requires all 10 and per-storefront variety
- updated comments for the blue channel

Refs [#795](https://github.com/dpologdvinity/daydaze/issues/795) (already closed by [#869](https://github.com/dpologdvinity/daydaze/issues/869)).

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
