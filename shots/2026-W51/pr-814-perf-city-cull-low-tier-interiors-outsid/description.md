Nightlife Row submits Pulse’s interior meshes even when its only opening is behind the camera. In a local SwiftShader capture, Pulse accounted for 65 of 257 draw calls in that view.

On the low tier, a mounted walk-in draws when the camera is inside its shell or can see a door or window. The renderer uses the final camera for each draw. The near clip can pass through an opening without hiding the room behind it. Existing placement, interaction, and material warmup still run.

Closes [#807](https://github.com/dpologdvinity/daydaze/issues/807). Unblocks the city render-budget guard in [#805](https://github.com/dpologdvinity/daydaze/issues/805).