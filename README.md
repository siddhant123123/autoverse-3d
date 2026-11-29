# AUTOVERSE — The Car Universe

A cinematic, responsive automotive showcase with ten brands, model selectors, zoom/drag image controls, feature hotspots, and quick specifications.

## Run locally
Open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## Images
The explorer searches Wikimedia Commons for photos at runtime using the public MediaWiki API. The image metadata title is shown in the UI. A fallback image is used if the API is unavailable. The hero image is a linked Wikimedia Commons image.

## Notes
- This is a photo-based viewer with zoom and pan, not a true 3D mesh viewer. It provides an orbit-like interaction feel; a genuine 3D model viewer can be added when suitable licensed models are available.
- Specifications are indicative and may vary by year, model, trim and market. Confirm with manufacturer sources before relying on them.
- Hotspot descriptions are general feature explainers; clicking them opens a detail panel.

## Hosting
GitHub Pages can host this static site: Repository Settings → Pages → deploy from branch `main`, folder `/`.
