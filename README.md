# Historic Nusach Ari Shuls of North America — 1881–1945

An interactive archival map (Leaflet) of historic Nusach Ari congregations.

## Structure
- `index.html` — the map: HTML, CSS, JS, and the shul data inline. Open this to view.
- `images/`
  - `intro.jpg` — photo shown on the opening screen
  - `thumb/` — sidebar-sized photos (loaded when a pin's panel opens)
  - `full/` — full-resolution archival scans (loaded when a photo is opened for zoom)

## Viewing
Open `index.html` in any web browser — no build step or local server required.
Keep `index.html` and the `images/` folder together, since photos are referenced by
relative path. Leaflet and the base-map tiles load from the internet, so a connection
is needed for the map background.

## Notes
- `index.html` is ~140 KB and photos load on demand, so the page opens instantly.
- Sidebar panels show the lightweight thumbnails from `images/thumb/`; clicking a photo
  opens the full-resolution scan from `images/full/` in the zoom-and-pan viewer.
