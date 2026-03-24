# Spider Fidget Spinner (Three.js)

A lightweight Three.js scene that builds a spider-inspired 3D fidget spinner with:

- free 3D orbit controls (drag/zoom/pan),
- spin/pause toggle,
- spin speed slider,
- reference texture loading from `spiderfs.webp` (with fallback generated spider decal if the image is missing).

## Run

Because this uses ES modules, run it with any static server:

```bash
python3 -m http.server 5173
```

Then open:

- <http://localhost:5173>

## Replace reference image

Drop your reference image into the project root as `spiderfs.webp` (this file is intentionally gitignored to avoid binary-file PR issues).

The spinner center decal will automatically use it when present; otherwise, the app uses the built-in procedural spider fallback.
