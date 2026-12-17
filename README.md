# Lumen

An interactive 120,000-star particle galaxy with a slow, powerful heartbeat, rendered with WebGL 2. Drag to orbit, scroll or pinch to zoom, move the cursor to bend the stars, hold to charge a supernova, and plant constellations that persist across reloads.

## Live demo

https://amerucandior.github.io/lumen/

## Controls

- Drag or one-finger swipe: orbit the galaxy
- Scroll or pinch: zoom in and out
- Two-finger twist: rotate the galaxy
- Click, tap, or `Space`: trigger a small supernova shockwave
- Hold click or tap: charge the supernova; the shockwave, flash, core glow, and heart-rate surge scale with how long you hold
- `Shift` + click, the Seed button, or `S`: plant a constellation at that spot, or toggle Seed mode for the next click or tap
- Hover near a constellation, or tap near a discovered one: reveal its lines and name; three hidden constellations are waiting to be discovered
- Heartbeat: automatic lub-dub pulse at about 42 BPM with a live ECG trace; fast movement raises the heart rate, stillness lowers it, and a higher rate brightens and stirs the galaxy
- `P`: cycle the Aurora, Ember, Tidal, and Orchid palettes
- `O`: toggle auto orbit
- `H`: hide or show the interface
- `R`: reset the view
- `Esc`: leave Seed mode
- Fullscreen button: expand the scene

Up to nine planted constellations and all discoveries are saved in `localStorage` under `lumen.constellations.v1`. Charged supernovae and constellation discoveries also send short haptic pulses on devices that support `navigator.vibrate`.

## Run locally

Open `index.html` in a modern browser. There is no build step and no runtime dependency.

## Technical notes

- WebGL 2 point sprites with additive blending
- 120,000 procedurally generated stars on a two-arm spiral, plus a small dynamic buffer for constellation stars
- Vertex-shader cursor vortex, charge contraction, and power-scaled shockwave deformation
- Two-phase lub-dub core contraction with a pressure wave through the disk, plus an exertion-driven heart drive uniform for brightness and turbulence
- Live 2D canvas ECG trace and BPM readout synced to the simulation clock
- Deterministic constellation layouts rendered as extra star clusters and a 2D line and label overlay
- Animated fBm nebula background
- Palette transitions interpolate per-star colors on the CPU and upload to the GPU
- Pointer events handle mouse, touch, pinch zoom, two-finger rotation, and long-press charging without a gesture library
