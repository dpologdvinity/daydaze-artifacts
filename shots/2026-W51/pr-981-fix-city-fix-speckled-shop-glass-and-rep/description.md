[#869](https://github.com/dpologdvinity/daydaze/issues/869) merged at its first commit, before its follow-ups. Main now has the speckled shop glass (the shader hashed the unquantized interpolated blue channel, so it flickered per pixel). This lands the rest:

- the photo cell (0-9) is stored as a mid-bucket byte in the glass blue and decoded stably in the shader
- neighboring bays step through the cells by 3, so they never repeat
- the test decodes the atlas cells actually read, requires all 10 and per-storefront variety
- updated comments for the blue channel

Refs [#795](https://github.com/dpologdvinity/daydaze/issues/795) (already closed by [#869](https://github.com/dpologdvinity/daydaze/issues/869)).