# HKMS LandSD Streetscape 360 Lite

A lightweight, single-file browser tool for exploring **Hong Kong 360° street-level imagery** from the Lands Department (LandsD) and taking **3D LiDAR measurements** directly on the panorama.

**→ [https://hc2105.github.io/landsd-streetscape-360-lite/](https://hc2105.github.io/landsd-streetscape-360-lite/)**

Built on the official LandsD Streetscape 360 SDK, LandsD basemap / imagery tiles, and the LandsD Location Search API. No account or login is required.

## Why this exists

The official Open3Dhk web portal is poorly optimised and can feel sluggish during everyday map and panorama navigation. Even though the features provided here are basically the same, this lightweight single-file client is designed to deliver a **more user-friendly and noticeably smoother experience** with cleaner layout controls and faster switching between the 2D map and 360° Street View.

## What it does

| Feature | Description |
| ------- | ----------- |
| **2D Hong Kong map** | LandsD basemap or aerial imagery, with the Streetscape coverage layer always shown |
| **Location search** | Search Hong Kong places, streets or buildings via the LandsD Location Search API |
| **Enter Street View** | Drag Pegman onto a covered road, or simply click any covered road on the map |
| **3 layout modes** | Full map, half-screen split, or full Street View with a minimap |
| **3D measurement** | Distance, height, point coordinates (XYZ), angle, and point-to-line distance using LiDAR point clouds |
| **Navigation** | Move forward / backward with the on-screen buttons or `W` / `S` / `↑` / `↓` |
| **Image tuning** | Adjust panorama brightness, contrast and saturation |
| **Coordinates & sharing** | Shows capture date plus WGS84 and HK1980 Grid (EPSG:2326) coordinates; copy coordinates or a shareable `#lat,lng` link |
| **Bilingual UI** | English (default) and Traditional Chinese; map labels and the SDK switch language too |

## Running it

Because the Streetscape SDK is loaded as an ES module, the page should be served over `http(s)` rather than opened as a `file://` URL:

```
# Run any static server locally
python -m http.server 8080
# then open http://localhost:8080/
```

## API key

A public LandsD demo key is pre-loaded. For long-term or high-traffic use, request a free personal key from the LandsD Survey and Mapping Office (3dmap@landsd.gov.hk) and enter it via the **API Key** button in the header. The key is stored only in your browser's `localStorage`.

## File layout

| File | Purpose |
| ---- | ------- |
| `index.html` | The entire app: UI, styles, map, SDK integration and i18n |

## Data attribution

Map, imagery, Streetscape panoramas and LiDAR data © Lands Department, HKSAR Government (CSDI / Open3Dhk).

## Credits

HKMS LandSD Streetscape 360 Lite V1.0 — Released by HC2105 @ [HKBTS](https://www.facebook.com/hkbustrainstudio), 2026. Coded with AI.
