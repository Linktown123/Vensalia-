# Vensalia — Outpost Zero

A small browser-based 3D third-person action game built as a single-page experience with Three.js. Operators are modeled from articulated 3D geometry, with a custom-built training outpost, enemy waves, a health/ammo HUD, pointer-lock aiming, and keyboard movement.

## Run it

Open `index.html` from a local web server (ES modules are commonly blocked when opening files directly). For example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in a modern desktop browser. Three.js is loaded from jsDelivr, so an internet connection is needed.

## Controls

- **WASD** — move
- **Mouse** — aim
- **Left click** — fire
- **R** — reload
- **Shift** — sprint
- **Esc** — pause

The game is a fictional single-player training simulation. No external character assets are required; all characters and scenery are generated in the scene.
