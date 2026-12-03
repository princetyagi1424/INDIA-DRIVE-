# INDIA DRIVE 🇮🇳

A free, community-first open-world driving simulator project.

## Current milestone — 3D Test Drive (0.1)
- Browser-based real-time 3D scene using Three.js.
- Drivable SUV prototype with acceleration, braking and steering.
- Keyboard and touch controls.
- Chase, close-follow and side camera modes.
- Procedurally arranged countryside highway scenery.

## Run locally
Serve this folder using any static HTTP server (ES modules require HTTP):
```bash
python -m http.server 8000
```
Open http://localhost:8000

## Controls
- W / Up: accelerate
- S / Down: brake
- A / Left and D / Right: steer
- C: switch camera
- Mobile: use on-screen buttons

## Roadmap
1. 3D driving prototype.
2. Improved vehicle physics and models.
3. OpenStreetMap road-data pipeline and chunk streaming.
4. Regional Indian environments and traffic.
5. Offline PC/Android builds.
6. Player-hosted multiplayer.

## Important
This is an early prototype, not a complete India map or production-ready simulator. The current scene is a procedural demonstration. Map data coverage, 3D assets, physics and online play will be added incrementally.

## Credits and licensing
Three.js is loaded from jsDelivr CDN. Future OpenStreetMap-derived data will include required attribution and comply with ODbL.
