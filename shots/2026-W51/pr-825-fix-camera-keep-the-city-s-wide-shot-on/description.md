The city's wide shot (`ROOM_SHOTS.city` in `CameraRig`) is framed in world coordinates around the plaza spawn. For any visit that starts elsewhere (`?at=` in a screenshot, a saved spot) the camera first cut to the right place and then flew back to the plaza, 280 m from a player at the beach, while the city streamed for the beach. That is why the `boardwalk-beach` frames showed a bare plain: the camera sat downtown, where nothing is streamed for a player at the beach, and why the four turned frames were identical.

The wide shot now moves with her (`arrivalShot.ts`: shifted by her distance from the spawn, height and angle kept). It applies only to the plain city shot, not to night shots or a `?cam=` override. A visit at the spawn is unchanged.

Found with a production build: the dev server hid it because the first frame already had her at `?at=`, while in the production build a second flight to the shot replaced the first cut.

Closes [#797](https://github.com/dpologdvinity/daydaze/issues/797).