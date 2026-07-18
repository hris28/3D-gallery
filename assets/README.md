# 3D-gallery assets — replacement checklist

Original assets were hosted on Glitch's CDN (`cdn.glitch.global`), now decommissioned.

## Skybox cube-map (active) — placeholders provided, replace with real images
`posx/negx/posy/negy/posz/negz.jpeg` form the 6 faces of the environment cube map.
Per the credit in `main.js`, these are by **Emil Persson (Humus)**, CC-BY 3.0 —
freely re-downloadable from https://www.humus.name/ (Textures). Drop the 6 faces in
keeping these filenames.

## 3D model (active) — NOT recoverable online, re-export from your Blender source
`museum.glb` is loaded by the GLTFLoader. The code comment notes you built it in
Blender, so re-export it from your `.blend` file to `assets/museum.glb`.

## Unused (commented-out in main.js)
`mus.mtl`, `mus.obj` — the OBJ/MTL loader block is disabled; only needed if you
re-enable it. No placeholder generated.
