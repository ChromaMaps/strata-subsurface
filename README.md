# WaterWell

Alberta water wells, cross-sections and bedrock, in your browser.

**Open it:** https://chromamaps.github.io/waterwell/

- `index.html`: landing page
- `app.html`: the tool (v3.23)

## What it does
- Fetches water wells and lithology logs live from the Alberta Water Well Information Database (AWWID).
- Imports your own boreholes (CSV, TXT, TSV, Excel) or an AGS ZIP.
- Draws a section line, then builds the cross-section with a bedrock line fitted to well picks, plus a 3D view.

Your logs are processed in your browser and are never uploaded.

## Data included in this repository
Both files are redistributed under the [Open Government Licence – Alberta](https://open.alberta.ca/licence):

- `data/btopo_tm_v2.bin.gz`: Alberta Geological Survey **DIG 2020-0022**, bedrock topography grid (`btopo_tm_v2.asc`, 500 m, NAD83 10TM). It is repacked to a compact binary form (0.1 m precision) so the online version loads it automatically. Source: https://ags.aer.ca/publications/all-publications/dig-2020-0022
- `data/DIG_2014_0012.zip`: Alberta Geological Survey **DIG 2014-0012**, borehole compilation. It is copied here because the AGS server does not allow cross-site downloads. Source: https://static.ags.aer.ca/files/document/DIG/DIG_2014_0012.zip

Other data is fetched live: AWWID (Government of Alberta), Copernicus 90 m DEM via Open-Meteo, place search via Nominatim / OpenStreetMap, and imagery from Esri.

## Grid file format
`btopo_tm_v2.bin.gz` is gzip-compressed and laid out as:
1. A uint32 (little-endian) header length.
2. A JSON header (`nc`, `nr`, `cs`, `xllcorner`, `yllcorner`, ...).
3. `nc × nr` uint16 values (little-endian), rows running north to south. Each value is elevation in decimetres + 1; 0 means no data.

Preliminary screening tool. It does not replace site-specific investigation.
