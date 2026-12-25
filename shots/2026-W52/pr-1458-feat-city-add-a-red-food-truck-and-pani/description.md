Closes [#1415](https://github.com/dpologdvinity/daydaze/issues/1415). Also contributes individual food models to issue [#1413](https://github.com/dpologdvinity/daydaze/issues/1413). The prerequisite [#1380](https://github.com/dpologdvinity/daydaze/issues/1380) has merged, and this PR now targets `main`.

- Replace one remaining generic food truck with the owner's downloaded red Sketchfab food truck. Add two pani puri tricycles on clear sidewalk locations.
- Stream close models with the source material factors and textures. The truck's distance model preserves its layered body panels while simplifying smaller mesh details and combining compatible materials. The tricycle retains its food containers, frame and wheel spokes at a reduced triangle count.
- Extract five source sushi plates for two sidewalk displays, with close and distance models. Archive the complete original Sushi & Ramen Booth GLB separately (a18eb2fb).
- Use the new street-food recordings for local cooking and water-pouring sounds.
- Record attribution in the asset ledger and in-game credits, and archive the original GLB and ZIP with SHA-256 manifests on `original-assets` (204fd4404).