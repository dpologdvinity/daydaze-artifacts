Two eye sliders from the [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) likeness list, appended to the face code's fine sliders (positional, so every saved code keeps decoding; older codes get 0 for both):

- **Iris size**: scales the iris on the eyeball by about ±15% in the eye shader. The pupil mapping and heterochromia texture scale with it, and the sclera keeps sampling outside the painted iris, so a shrunken iris shows no ring of iris texels around it.
- **Limbal ring**: darkens the outer iris band in the shader. -1 leaves only the painted edge, 0 adds a subtle rim (most real eyes have one; the default look changes very slightly), +1 is a heavy dark ring. Shared by every iris color.

Both appear with the other fine sliders in the dressing room's Face tab. Four eye-tile shots (each slider at both ends) join the screenshot registry.

The look tests' face-code length asserts used stale local limits (32); they now use the protocol's exported `MAX_FACE_CODE`.