# lab3-earthquakes

This repository contains a small Mapbox GL web map that loads at least two GeoJSON data sets and displays a floating side panel with a feature table and sorting.

Structure
- `index.html` — main page (full-screen map, right-side overlay panel). Loads `assets/NFL.geojson` and `assets/My_cities.json` and provides a sort button for the table.
- `earthquake.html`, `earthquake-example.html` — example pages included in the repo.
- `assets/` — GeoJSON files used by the pages (already present in the repo).

How to use
1. Open `index.html` in a browser (or publish this repository with GitHub Pages). The map uses Mapbox GL and this repo's assets.
2. To enable GitHub Pages: push this repo to GitHub and enable Pages in repository settings (use `main` branch, root). The site will be available at `https://<your_github_username>.github.io/<your_repository_name>/index.html`.

Notes
- The map style for `index.html` is `mapbox://styles/mapbox/streets-v11` (different from the earthquake example, which used satellite imagery).
- The right-side panel is hidden automatically when the viewport width is narrower than 1024px.

If you want me to also create a small `README.md` tailored for GitHub Pages or help push this to GitHub, tell me the GitHub username and repo name and I can prepare commands you can run locally.
