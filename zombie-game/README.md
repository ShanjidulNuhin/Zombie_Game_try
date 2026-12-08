# Zombie Survival (Three.js)

Third-person 3D survival shooter. Keyboard + mouse or gamepad.

## Run it
GLB models can't load from a double-clicked file, so use a tiny local server in this folder:

    python -m http.server 8000      # then open http://localhost:8000
    (or VS Code "Live Server", or: npx serve)

## Controls
- WASD / Left stick: move
- Mouse / Right stick: camera (click the game to capture the mouse)
- Left click / Space / RT or A: shoot

## Use your own models (realistic human, zombies, animals)
Put .glb files in `models/` and edit the CONFIG block at the top of the script in index.html.
- Player + human zombie: Mixamo.com (free Adobe login). Download a character, then
  download animations "With Skin": Idle, Walk, Run. Convert FBX -> GLB (Blender, or the
  online "fbx2gltf"/gltf.report tools). Mixamo also has zombie characters.
- Animals / zombie animals: Quaternius.com (free animated animal packs, CC0), Sketchfab (check license).
- Animation clips are picked by name: "idle", "walk", "run", "gallop".
- Model faces the wrong way? set `rot: Math.PI` for that model.
- Model too big/small? change `height` (metres).
- Add more enemy types by adding entries to ENEMIES (`from` = first wave it appears).

The included Soldier.glb and Horse.glb are placeholders from the three.js examples (MIT license).
