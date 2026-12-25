# Cascade: What Does Zooming From Wafer to Atom Actually Look Like?

A semiconductor chip architecture, thermal and yield intelligence platform: one continuous zoom value carries the camera from a 64-die wafer down through interconnects, logic blocks and standard cells to the atomic lattice, with thermal, power and yield overlays recomputed live.

- Live demo: https://mrrishit909.github.io/projects/cascade/demo/
- Case study: https://mrrishit909.github.io/projects/cascade/

## What is real and what is not

Everything is synthetic: the die defect map, cell thermal/current values and fab log come from a deterministic function, not a real wafer. Not built: WebGPU compute, a Python numerical service, auth, a physical-GPU measurement.

## What is in the repository

One repository with the whole pipeline.
- A scripted asset: `model/build.py` builds a die block and an atomic lattice unit cell.
- A domain model: deterministic wafer defect density (radial bias, like a real wafer's edge effects), per-cell thermal and current fields, pure and unit-tested.
- A browser runtime where a single zoom value (`state.t`, 0 to 6) drives both the camera's dolly distance and every layer's fade-in/fade-out opacity, so crossing a scale boundary cross-fades instead of popping.
- An intro that scans the wafer, dives through every scale station, and hands off through a light mask at the same screen point.
- Fallbacks: poster for no WebGL, static keyframes for reduced motion.

## Stack

- Blender 4.5 (Python, headless)
- glTF / GLB
- TypeScript
- Next.js 16 (static export)
- React Three Fiber / three.js
- Instanced-mesh color overlays
- GSAP
- Node (http + ws)
- OpenAPI 3.1
- Playwright
- 11 unit/API tests, 19 e2e tests

## Run it

Needs Node 24.

```
npm ci
npm run seed        # writes the seeded synthetic data
npm run typecheck
npm test            # unit and API tests
npm run build       # static export of the web app
npm run e2e         # Playwright, needs a build
```

`npm run model` rebuilds the 3D assets with Blender 4.5 in the background; the script expects Blender at `~/Applications/Blender.app`.

`apps/api` serves the same data over HTTP and WebSocket for a future server deployment; the public demo is static and does not use it.

## Documents

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/asset-contract.md`](docs/asset-contract.md)
- [`docs/performance-report.md`](docs/performance-report.md)
- [`docs/qa-report.md`](docs/qa-report.md)
