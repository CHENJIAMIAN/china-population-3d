# China Population 3D Interactive Map

[简体中文](README.md) · [English](README.en.md)

An interactive 3D population map of China rendered with Three.js from the WorldPop 2020 1 km population grid. It supports full 360° orbit, native touch pinch/pan, province-level viewing, city population labels, and administrative boundaries.

**Live:** https://chenjiamian.github.io/china-population-3d/ ([open](https://chenjiamian.github.io/china-population-3d/))

![China Population 3D Interactive Map preview](preview.png)

## Features

- **Full 360° viewing**: Three.js `OrbitControls`; unlimited horizontal orbit, polar angle 0–180°; double-click any terrain point to set the orbit center there.
- **Native mouse / touch gestures**: left-drag rotate, right-drag pan, wheel zoom; touch: one-finger rotate, two-finger pinch zoom and two-finger drag pan.
- **Detailed mesh**: block5 grid (~4.6 km spacing), 558,853 vertices and 1,108,230 triangles, with a bottom cap and vertical boundary skirts so side views stay closed.
- **Cities and population**: top 10 cities with 2020 resident population by default; top 20 and then top 30 appear as you zoom in (labels auto-hide at far zoom to avoid clutter). Each label has a leader line to its peak anchor.
- **Administrative boundaries**: province and prefecture boundaries drawn flat on the ground; toggleable; province view shows only that province's boundaries with an auto-fitted camera.
- **Province view**: pick any province from the top-right selector to see its population, city count, and all city population labels; select 全国 to return.
- **Taiwan data**: WorldPop 2020 Taiwan 1 km raster, 22 county/city boundaries and population labels; population uses 23,561,236 year-end 2020 registered residents (Ministry of the Interior, R.O.C.).
- **Visual height compression**: global `hscale=1500` (half of the previous 3000) so extreme peaks are not absurdly tall; relative data ordering is unchanged.

## Data notes

- Population raster: WorldPop 2020 China 1 km population count (Global_2000_2020_1km), plus WorldPop 2020 Taiwan 1 km raster.
- Administrative boundaries: DataV GeoAtlas (Alibaba Cloud) province/prefecture GeoJSON; Taiwan county boundaries from taiwan-atlas.
- City resident population: 2020 Seventh National Population Census city panel; Taiwan uses 2020 year-end registered population.
- Height mapping: 5×5 pixel aggregation → Gaussian smoothing (σ=6 cells) → `t=(S/Smax)^0.58` → height `t×1500`. Smoothed and power-compressed for visualization only; not for measurement.

## Deployment

- Static site: `site/index.html` (data, Three.js and OrbitControls are all embedded; works offline).
- A push to `main` runs `.github/workflows/pages.yml` to deploy GitHub Pages; it only listens to `site/**` and the workflow file, with `concurrency: cancel-in-progress`.
- No build step and no npm dependencies: Actions only does checkout → upload-pages-artifact → deploy-pages to keep the update loop short. Measured: a `site/index.html` change takes about 22 s from trigger to deployment completion (≈8 s queue + ≈10 s job); GitHub's native branch build took ≈73 s, so the direct workflow is used.
- You can also open `site/index.html` locally by double-clicking it.

## Layout

- `site/index.html` — deployable page
- `site/favicon.ico` — site icon
- `preview.png` — page screenshot
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow

## License

Page code MIT. WorldPop data CC BY 4.0; DataV boundaries and population data follow their original terms.

