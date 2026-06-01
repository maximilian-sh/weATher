# weATher

Rain radar for Vienna and eastern Austria, powered by GeoSphere Austria's INCA nowcast model.

**https://weather.maximilian.sh**

## What it does

- Shows precipitation nowcast for the next 3 hours at 1 km resolution
- Animates rain movement using advection interpolation between 15-minute data frames
- Light and dark mode, remembered across sessions
- Shows your current location on the map

## Data source

[GeoSphere Austria](https://www.geosphere.at) — INCA nowcast system (`nowcast-v1-15min-1km`)

- 12 frames × 15-minute intervals = 3 hours ahead
- 54,000+ grid points covering ~250 km around Vienna
- Refreshes every 15 minutes
- Free, open data (CC BY 4.0)

## How the animation works

The INCA model produces snapshots every 15 minutes. Between snapshots, the app estimates rain movement using a precipitation-weighted centroid displacement (advection). A single global motion vector is averaged across all frame pairs so rain flows at constant speed and direction — no jumps at data boundaries.

Rendering uses a canvas overlay on Leaflet with pre-projected layer points for performance. The animation runs at 60 fps via `requestAnimationFrame` with a continuous phase float rather than discrete frame indices.

## Map tiles

[CARTO](https://carto.com) Dark Matter / Positron, based on OpenStreetMap data.
