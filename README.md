# Vensalia — Outpost Zero

A browser-based third-person 3D shooter built with Three.js. It features custom-built human-like 3D operators, a training outpost, enemy waves, and desktop and touchscreen controls.

## Run it

Serve the repository directory locally (ES modules are commonly blocked when opening files directly):

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in a modern browser. Three.js is loaded from jsDelivr, so an internet connection is required.

## Controls

**Desktop:** WASD to move, mouse to aim, left-click to fire, R to reload, Shift to sprint, and Esc to pause.

**Touchscreen:** Use the left virtual joystick to move, drag on the right side of the screen to aim, and tap/hold FIRE to shoot. RUN toggles sprint while held; RELOAD reloads your weapon.
