<div align="center">
  <img src="https://api.iconify.design/uil/subway.svg?color=%23A9D066" alt="Railway Map icon" width="80" height="80" />
  <h1>Railway Map</h1>
  <p><strong>Fuel your railway fever. Any network, any country.</strong></p>
  <p>
    <img alt="Category: Collectibles" src="https://img.shields.io/badge/CATEGORY-COLLECTIBLES-A9D066?style=for-the-badge&labelColor=181818" />
    <img alt="4 languages supported" src="https://img.shields.io/badge/I18N-4%20LANGUAGES-A9D066?style=for-the-badge&labelColor=181818" />
  </p>
  <p>
    <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
    <a href="#features">Features</a> &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
    <a href="#good-to-know">Good to know</a>
  </p>
</div>

<div align="center">
  <img src="screenshots/map.png" alt="Railway Map showing the Singapore MRT and LRT network as an interactive route map with coloured lines, station codes, and station labels" width="100%" />
</div>

## Highlights

### 🌏 Any network, any country

Upload your own railway map data as JSON — lines, station positions, labels, and codes — and explore it on the same interactive map. No region is hardcoded.

### 🗺️ Your whole network at a glance

Explore a smooth D3 route map with pan and zoom, coloured lines, station codes, and live station search that flies straight to any stop.

### 🚉 Stations and sign collecting

Browse stations in list or grid view, filter by line, sort by name or code, upload sign photos, and straighten them with a four-corner perspective editor.

### 📊 Track line completion

See an overall collection percentage, a coverage map, and per-line progress bars with completion dates as you fill in every station code.

## Features

### Route map

- Interactive SVG route map rendered with D3, with drag-to-pan and zoom from 0.5× to 3×.
- Coloured route lines, station code badges, interchange badges, and station labels placed from the imported map data.
- Search stations directly from the map, see matching line badges, and jump straight to a result.
- Click any station to select it and animate the map to centre on it.
- Toggle individual lines on or off from the Railway Lines menu.
- Overlay sign collection status on the map, colouring station codes green, yellow, or neutral.
- Light and dark theme-aware rendering that follows your LifeForge personalization.

### Station directory & sign photos

- Switch between the Map and Stations tabs, with the active tab kept in the URL.
- Browse stations in list or grid view, filter by line, search by name, and sort by name or station code.
- Line-coloured station code badges with multiple codes shown for interchange stations.
- Upload station sign photos (PNG or JPEG), choose the station code, and drag four corner points with a magnified loupe to match the sign edges.
- Uploaded signs are perspective-corrected and brightness/white-balance normalized on the server.
- Show cropped sign photos by default, or switch to the original images from the Stations header.
- Manage signs for each station code: view all uploaded signs, edit their crop, or delete them.
- Rename any station from the station actions menu.

### Sign collection status

- Overall collected codes count and percentage, plus a coverage map showing each station's state.
- Per-line progress cards with collected/total counts, progress bars, and completion dates.
- Completed lines are highlighted first so you can see what is left to collect.
- Completion dates are recalculated automatically when signs are added or removed, while existing completion dates are preserved.
- Collection status can be shown both in the map overlay and in the dedicated Sign Collection Status modal.

### Map library & import

- Bring your own map data: there is no built-in limit to Malaysia or Singapore, or to any single region.
- Library page showing each map's preview, country flag, name, line count, and station count.
- Create a map by entering its name and country and importing a JSON file with `mrtLines` and `mrtStations`.
- Map previews are generated automatically from the imported lines and stations.
- Works with any network and country — the map data defines the lines, colours, station positions, labels, and codes.

### Localization

Locale files are included for:

- 🇬🇧 English
- 🇲🇾 Bahasa Malaysia
- 🇨🇳 简体中文 (Simplified Chinese)
- 🇹🇼 繁體中文 (Traditional Chinese)

## Screenshots

<p align="center">
  <img src="screenshots/map-lines.png" alt="Klang Valley route map with the Railway Lines menu open and sign collection status colours shown on station codes" width="100%" />
  <br />
  <sub><strong>Map filters</strong> — toggle lines and overlay sign collection status</sub>
</p>

<p align="center">
  <img src="screenshots/stations.png" alt="Klang Valley station list showing station sign photos, line badges, search, line filter, and sort controls" width="100%" />
  <br />
  <sub><strong>Station list</strong> — sign photos and line codes beside every station</sub>
</p>

<p align="center">
  <img src="screenshots/stations-grid.png" alt="Klang Valley station grid filtered to the Shah Alam Line and sorted by station code, showing sign photos and SA codes" width="100%" />
  <br />
  <sub><strong>Station grid</strong> — filter by line and scan sign photos by station code</sub>
</p>

<p align="center">
  <img src="screenshots/upload-sign.png" alt="Upload Station Sign dialog with a Glenmarie station photo, four draggable corner points, and a magnified loupe" width="100%" />
  <br />
  <sub><strong>Upload station sign</strong> — drag four corners with a magnifier to straighten the photo</sub>
</p>

<p align="center">
  <img src="screenshots/manage-signs.png" alt="Manage Station Signs dialog showing uploaded KJ9 and PY20 sign photos for Ampang Park" width="100%" />
  <br />
  <sub><strong>Manage station signs</strong> — view, edit, or delete signs per station code</sub>
</p>

<p align="center">
  <img src="screenshots/collection-status.png" alt="Sign Collection Status dialog showing a coverage map, 172 of 257 codes collected at 67 percent, and per-line progress cards" width="100%" />
  <br />
  <sub><strong>Sign collection status</strong> — coverage map, overall progress, and completion dates per line</sub>
</p>

## Good to know

- **Maps are user-imported.** The module is not limited to Malaysia or Singapore: upload JSON with `mrtLines` and `mrtStations` for any railway network or country. No transit maps are bundled.
- **Sign photos are processed with ImageMagick.** Perspective correction and brightness/white-balance normalization use the `magick` CLI on the server.
- **Signs are tracked per station code.** Interchange stations can have multiple codes and therefore multiple sign photos.
- **Stored with LifeForge.** Map definitions, station names, and sign metadata live in your LifeForge database; sign images use your LifeForge file storage.
- **No external API keys required.** Everything runs inside your LifeForge instance.

## Links

- [LifeForge](https://github.com/LifeForge-app/lifeforge)
- [Documentation](https://docs.lifeforge.dev)
- [Module repository](https://github.com/melvinchia3636/lifeforge-module-railway-map)

<div align="center">
  <sub>Part of the LifeForge module collection.</sub>
</div>
