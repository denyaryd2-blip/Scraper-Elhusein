# Local Business Finder (v25)

A single-file client-side web app for discovering local businesses from **OpenStreetMap** (via Overpass with auto-failover and Photon/Nominatim geocoding) and enriching them with **Overture Maps** GeoJSON imports.

## Features
- **Search & failover:** Auto-failover across Overpass mirrors, Nominatim geocoding fallback, radius expansion (`+10 km`, `+25 km`), custom OSM filters, and recent searches.
- **Map & views:** Switch between **Table**, **Map**, and **Split** views (Leaflet), plus click-to-inspect radius pins and status-colored markers.
- **CRM & outreach:** Lead scoring (`0–100`), statuses, follow-up dates, tags, notes, activity logs, pipeline breakdown, and an assisted WhatsApp queue (`wa.me` one lead at a time on click).
- **Backup & export:** Export filtered/loaded leads to **Excel (`.xlsx`)**, **CSV**, or **Backup JSON**, and restore JSON backups.

## Deploy on GitHub Pages
1. Create a repository and add `index.html`, `README.md`, and `.nojekyll` to the root.
2. Go to **Settings → Pages → Build and deployment → Source** and select **Deploy from a branch** (`main`, `/ (root)`).

## Data & Privacy
- CRM statuses, notes, templates, and history are stored locally in your browser (`localStorage`).
- Map & place data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL); imported places © [Overture Maps Foundation](https://overturemaps.org/).
