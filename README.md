# Sir MVIT Campus Navigator (prototype)

A responsive browser-based campus map prototype.

## Run locally

Open `index.html` in a modern browser. An internet connection is required for Leaflet, OpenStreetMap tiles and Google Fonts. GPS requires HTTPS or localhost; opening as a local `file://` page may prevent geolocation in some browsers.

## Free hosting

1. Create a GitHub repository and upload `index.html`.
2. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/root`.
3. Save. GitHub Pages will publish a public URL.

Alternatively, upload the folder to a static hosting service that offers a free tier.

## Current limitations

- Only the college campus reference coordinate is included; individual building locations are not surveyed.
- Map clicks let a user choose a temporary destination.
- The displayed distance is straight-line distance, not a walkable route.
- Turn-by-turn walking navigation must wait until campus pedestrian paths are mapped and verified.
- Public OpenStreetMap tile servers have a usage policy; for wider deployment, select a suitable tile provider and retain attribution.
