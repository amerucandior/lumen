# Lumen

An interactive 120,000-star particle galaxy with a slow, powerful heartbeat, rendered with WebGL 2. Drag to orbit, scroll to zoom, move the cursor to bend the stars, and click to send a shockwave through the disk.

## Live demo

https://amerucandior.github.io/lumen/

## Controls

- Drag: orbit the galaxy
- Scroll: zoom in and out
- Click or `Space`: trigger a supernova shockwave
- Heartbeat: automatic lub-dub pulse at about 42 BPM with a live ECG trace; supernovae briefly raise the heart rate
- `P`: cycle the Aurora, Ember, Tidal, and Orchid palettes
- `O`: toggle auto orbit
- `H`: hide or show the interface
- `R`: reset the view
- Fullscreen button: expand the scene

## Run locally

Open `index.html` in a modern browser. There is no build step and no runtime dependency.

## Technical notes

- WebGL 2 point sprites with additive blending
- 120,000 procedurally generated stars on a two-arm spiral
- Vertex-shader cursor vortex and shockwave deformation
- Two-phase lub-dub core contraction with a pressure wave through the disk
- Live 2D canvas ECG trace and BPM readout synced to the simulation clock
- Animated fBm nebula background
- Palette transitions interpolate per-star colors on the CPU and upload to the GPU
