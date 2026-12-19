# Isla Mujeres — vector maps, satellite image and high-resolution height map

Exact geographic extent (WGS84, west / south / east / north):

```
-86.75303, 21.20137, -86.71041, 21.26570
```

## Files

| File | What it is |
|---|---|
| `isla_mujeres_map.svg` | Main layered vector map: ocean, land, vegetation, inland water, footpaths, roads, place labels, title block, legend, north arrow, scale bar, attribution. |
| `isla_mujeres_map_roads_only.svg` | **Colored companion SVG**: transparent background, land-cover colours (white urban, green vegetation, light-brown beaches, blue inland lagoons and ponds, stone-coloured uplands and more) + all roads/paths; no visible text, no ocean water and no building footprints. |
| `isla_mujeres_heightmap_16bit.png` | **Primary elevation / depth map.** 16-bit grayscale, **11314 × 18317 px**, INEGI CEM 4.0 15 m source. Black = 0 m, white = 24 m. |
| `isla_mujeres_heightmap_8bit.png` | 8-bit preview of the same elevation model at half resolution (5657 × 9159 px) for quick viewing. |
| `isla_mujeres_heightmap_16bit.pgw` | World file for the 16-bit heightmap in the local Transverse Mercator system below. |
| `isla_mujeres_heightmap_8bit.pgw` | World file for the 8-bit preview in the same projection. |
| `isla_mujeres_heightmap_metadata.json` | Machine-readable bounds, projection, grid, encoding, resampling, statistics and sources. |
| `isla_mujeres_satellite.jpg` | **Natural-colour satellite / aerial view**, 7945 × 12865 px (~0.56 m ground pixel), exact bbox, north up, no labels/overlays. Esri World Imagery z18; 104 open-ocean no-data tiles in the NE corner reconstructed from surrounding Esri ocean textures. |
| `isla_mujeres_satellite_preview.jpg` | 2000 × 3239 px quick-look preview of the satellite image. |
| `isla_mujeres_satellite.pgw` | World file for the satellite JPEG in **EPSG:3857 Web Mercator** (not the local TM projection of the vectors/heightmap). |
| `isla_mujeres_satellite_metadata.json` | Machine-readable bounds, Web Mercator extent, pixel size, world-file values, source/attribution and gap-fill disclosure. |
| `isla_mujeres_relief.blend` | **Blender 5.2 scene**: colored `isla_mujeres_map_roads_only.svg` (rasterised and packed) draped over a 1132 × 1832 elevated mesh built from the 16-bit heightmap at **true 1:1 scale** (Z = 0–23.1 m, no exaggeration), EEVEE lighting, ocean and hero camera. |
| `isla_mujeres_relief_render.png` | 2560 × 1920 hero render of the Blender relief scene (whole island, oblique view from the south-west). |
| `isla_mujeres_relief_detail.png` | 1920 × 1440 closer view of the southern town / ridge relief. |

## Map SVGs

Both SVGs use the same canvas and geometry:

- Canvas: `1200 × 1942.76` px. The full canvas is exactly the requested bounding box — no padding outside it.
- Projection: local Transverse Mercator used by the supplied Blender-OSM scene: latitude of origin `21.233534812927246`, central meridian `-86.73171997070312`, sphere radius `6378137 m`, scale factor `1`.
- Scale: `0.271290 px/m` (1 km = 271.29 px); north is up.
- Root element carries `data-west`, `data-south`, `data-east`, `data-north`, `data-scale-px-per-metre` and an embedded `<metadata>` block with the georeference.

### `isla_mujeres_map.svg` (main map)

Editable Inkscape layers / ids: `ocean`, `land`, `vegetation`, `inland-water`, `pedestrian-areas`, `footpaths`, `roads` (`road-casings`, `road-fills`), `map-labels`, `title-block`, `legend`, `attribution`.

Road styling: orange = tertiary/main road; white = residential street; thin pale line = service road; dashed brown = footpath; amber = pedestrian street/area.

### `isla_mujeres_map_roads_only.svg` (colored land-cover + roads variant)

The file name is unchanged, but this variant is now a colored land-cover / roads map. It contains the land base, clipped land-cover polygons, coastline outline and the full road and path network.

- **Transparent background** — no ocean rectangle, no shallows, no shadow.
- **Inland water is drawn in blue** — the 12 OSM `natural=water` polygons inside the island (Salina Grande in the south-centre, the Salina Chica lagoons in the north and the smaller ponds) are included in the `inland-water` layer with the same geometry and `#97cadb` fill as the main map. Ocean / sea water (including the Laguna Makax channel and the outer coast), marina basins, non-`natural=water` swimming pools, offshore wrecks and the underwater museum polygon are not drawn; they remain transparent. (Earlier versions of this variant wrongly left the inland lagoons transparent, so the land base showed through — fixed.)
- **No individual buildings are drawn**: the separate building-footprint layer is gone, and building-tagged OSM polygons are excluded from the colored area layers. Only the white generalized urban area, colored land-use areas, and roads/paths remain.
- No visible text at all: no labels, title block, legend, scale bar, north arrow, attribution or frame. (Only non-rendering `<title>`, `<desc>` and `<metadata>` elements remain; the `<metadata>` block includes the complete color key and method.)
- Same road styling, projection, canvas and exact bounding box as the main map.
- Rendering check: about 87% of the canvas is fully transparent (it is still mostly empty sea around the island).

Editable Inkscape layer ids, bottom to top:
`land`, `terrain-low`, `woodland`, `parks`, `terrain-high`, `urban`, `beaches`, `wetland`, `recreation`, `hospitality`, `commercial`, `civic`, `special-landuse`, `inland-water`, `pedestrian-areas`, `coastline`, `roads` (`footpaths`, `road-casings`, `road-fills`).

#### Colour key

| Colour | Fill | Feature / OSM tag or derivation |
|---|---|---|
| White | `#fffefb` | **Urban / built-up** — OSM `landuse=residential` plus a built-up envelope around mapped OSM building footprints (48 m buffer, 24 m erosion). This envelope is a cartographic generalisation, **not** an official urban boundary. Total ≈ 58.7 ha. |
| Deep green | `#8dbb86` | **Woodland** — `natural=wood` (≈ 74.9 ha) |
| Light green | `#afd38f` | **Parks, gardens, nature reserve** — `leisure=park/nature_reserve/garden` (≈ 2.9 ha) |
| Light brown / sand | `#e9cf9b` | **Beaches and sandy coves** — `natural=beach`, `leisure=beach_resort` (≈ 7.0 ha) |
| Teal-green | `#93c6b4` | **Wetland vegetation** — `natural=wetland` (≈ 0.4 ha) |
| Light blue | `#97cadb` | **Inland water** — OSM `natural=water` polygons inside the island: Salina Grande (≈ 14.4 ha), Salina Chica lagoons and small ponds/basins (12 polygons, total ≈ 22.9 ha), same as the main map's `inland-water` layer |
| Mint / aqua | `#8ecbb5` | **Sports fields / pitches** — `leisure=pitch` (≈ 2.6 ha) |
| Peach | `#f3c18c` | **Playgrounds** — `leisure=playground` |
| Soft rose | `#f1c6b7` | **Hotels and hospitality parcels** — non-building `tourism=hotel/hostel`, `leisure=resort` polygons (≈ 1.0 ha) |
| Salmon | `#ecb0a7` | **Commercial / retail** — `landuse=commercial` |
| Pale yellow | `#f3dea0` | **Schools, civic and community sites** — non-building `amenity=school/community_centre/theatre` polygons (≈ 2.6 ha) |
| Light warm grey | `#dcd8cf` | **Parking and small services** — non-building `amenity=parking`, `leisure=bleachers` polygons |
| Sage grey | `#cdd2bb` | **Cemetery** — `landuse=cemetery` (≈ 1.7 ha) |
| Lavender grey | `#d7d0df` | **Military zone** — `landuse=military` (≈ 2.1 ha) |
| Taupe grey | `#cbb9a4` | **Landfill / bare ground** — `landuse=landfill` (≈ 1.5 ha) |
| Amber | `#f5d39b` | **Pedestrian plazas** — closed `highway=pedestrian` polygons mapped as areas (≈ 0.5 ha) |
| Very pale straw | `#eee4cf` | **Dry low rise, 10–14 m** elevation (under vegetation/urban) |
| Warm tan | `#d8c5a6` | **Rocky upland, 14–18 m** elevation |
| Brown-tan | `#bfa283` | **High ridge / rocky upland, 18–21 m** elevation |
| Dark warm brown | `#a6876c` | **Summit rock, 21 m and above** elevation |
| Transparent | none | Ocean / sea water, marina water, non-`natural=water` pools (not drawn) |

All 224 OSM building footprints (≈ 7.2 ha) and 17 building-tagged area polygons (hotels, restaurants, shelters, town hall, etc.) are omitted; building footprints are used only internally to generate the white generalized urban envelope. The file now has 748 `<path>` elements (34 land/terrain/coastline/inland-water/clip paths + 714 individual road/path lines) and no `buildings` layer.

The four upland bands are derived from the same INEGI CEM 4.0 heightmap: the 16-bit height PNG is box-sampled to 566 × 916, Gaussian-smoothed (σ = 1.35 cells ≈ 10 m), and contoured at 10, 14, 18 and 21 m, then clipped to the coastline. They are drawn **over** woodland/park fills, so the high southern ridge reads as warm stone/rocky upland rather than green, while urban and beach polygons stay on top. Treat the contour lines as a smoothed cartographic generalization of the DEM, not survey-grade breaklines.

Area layers are clipped to the OSM coastline; totals are clipped polygon areas (some land-cover tags overlap in OSM, e.g. sports pitches inside the residential polygon or park/woodland overlaps). Land-cover polygons are combined into one compound `<path>` per class, while individual road/path lines remain separate so casings and fills stack cleanly.

## Satellite image

### `isla_mujeres_satellite.jpg`

- **Content:** natural-colour satellite/aerial orthoimage of Isla Mujeres and its surrounding shallows, clouds, roads and town, with no labels, place names, legend, frame or other cartographic overlays; north is up.
- **Raster:** `7945 × 12865` px (102.2 MP), RGB JPEG (quality 90, 4:2:2 chroma, progressive). Approximate ground pixel size ≈ `0.556 × 0.557 m` at 21.23° N (0.597 m in Web Mercator units). Quick-look: `isla_mujeres_satellite_preview.jpg` (2000 × 3239 px).
- **Extent:** exactly the same WGS84 bounding box `-86.75303, 21.20137, -86.71041, 21.26570` (W, S, E, N), clipped to the frame edge (no padding).
- **Projection / world file:** **EPSG:3857 (WGS 84 / Pseudo-Mercator / Web Mercator)** — not the local Transverse Mercator of the SVGs and heightmap. Georeference the JPEG with `isla_mujeres_satellite.pgw` + `isla_mujeres_satellite_metadata.json` (which lists the exact Web Mercator extent and world-file values). To overlay the SVG/heightmap, reproject using their own projection rather than this `.pgw`.
- **Source:** Esri World Imagery (ArcGIS Online `World_Imagery` MapServer), zoom 18, 256 px tiles, 32 × 51 tile window, retrieved 2026-12-19. Attribution: *Source: Esri, Vantor, Earthstar Geographics, and the GIS User Community*. The tiles come from different capture dates/seasons, as is normal for a regional imagery mosaic; keep attribution and Esri/data-provider terms when reusing.
- **Open-ocean gap fill (important):** 104 z18 Esri tiles in the north-east **open-ocean** corner (all ≥ 2.0 km from land; no island, reef or shoreline) returned a dark-blue no-data placeholder rather than imagery. Those tiles were replaced with a seamless cartographic ocean reconstruction built **only from the same Esri scene**: low-frequency water colour interpolated across the gap from surrounding valid Esri ocean pixels, plus real high-frequency Esri wave texture sampled from two clean valid open-ocean patches in the scene, cross-faded and feathered into the real pixels. The island, coastline, shallows and all land detail are untouched real Esri imagery. Treat the NE open-ocean corner as reconstructed water, not real imagery for that spot (do not use it for wave/water-surface analysis).

## Height / depth map

### Resolution and sharpness — what actually improved

| | Previous version | New version |
|---|---|---|
| Raster | 1600 × 2590 px (4.14 MP) | **11314 × 18317 px (207.24 MP, 50.0× the pixels)** |
| Nominal pixel size | 2.76 m | **0.391 m** (7.07× finer pixel grid) |
| Elevation source | SRTM 1″ (30 m) from the supplied Blender scene | **INEGI CEM 4.0, 15 m** (2× finer linear detail than 30 m SRTM) |
| True DEM ground sample | 30 m | **15 m** |

Why the old map looked pixelated when zoomed: it was a 1600 × 2590 raster, and its elevation data was only 30 m SRTM upsampled. The new raster has 50× more pixels and a 7.07× finer pixel grid, so zooming no longer exposes blocky raster cells. The genuine terrain detail also improved because the elevation source is now INEGI's 15 m model instead of 30 m SRTM.

**Honest limit:** 50× more *true measured* detail is not available from free public DEMs for Isla Mujeres. Below 15 m, the terrain in this file is smooth bicubic interpolation, not new survey measurements. The whole island is only ~10.5 km long, so a 50× finer grid (~0.39 m) is far beyond the 15 m source spacing. For real sub-metre terrain, an airborne LiDAR or drone survey would be needed. Also, CEM 4.0 elevations are integer metres, so sub-metre height differences are interpolated.

### Grid and encoding

- Extent: exactly the same WGS84 bounding box and local Transverse Mercator projection as the SVGs, north up.
- 16-bit raster: `11314 × 18317` px, pixel size ≈ `0.390959 × 0.390958 m`.
- 8-bit preview: `5657 × 9159` px, pixel size ≈ `0.781918 × 0.781874 m`.
- Encoding: linear grayscale:
  - `0` = 0 m (black; sea level and ocean)
  - `65535` = 24.0 m (white)
  - `elevation_m = DN / 65535 × 24.0`
  - inverse: `DN = round(elevation_m / 24.0 × 65535)`
- 8-bit preview uses `elevation_m = DN / 255 × 24.0`.
- Ocean outside the OSM coastline polygons is set to 0 m; inside land, elevations are clipped to `0–24 m`. There is **no underwater bathymetry** — this is a terrain height / depth-above-sea-level map, not a seabed chart.
- Inland water bodies (e.g. Salina Grande) are not separately flattened; they follow the CEM elevations clipped at 0 m, so they sit at/near 0 m in the raster and in the main SVG they are drawn as blue water polygons.

### Elevation source and processing

- Source: **INEGI CEM 4.0** (Continuo de Elevaciones Mexicano), 15 m, WCS coverage `cem4_workespace:cem15m_3857`, retrieved 2026-12-19 from `https://gaia.inegi.org.mx/geoserver/wcs`.
  - Native clip: 307 × 492 cells in EPSG:3857, spacing ≈ 15.85 m, no-data value `32767`.
  - All 18,532 native cells inside the OSM land polygons have valid elevation; none are missing.
  - 14,552 valid CEM cells outside the OSM land mask (coastal buffer / water) are masked to 0.
- Resampling: Catmull-Rom bicubic interpolation at output pixel centres, then high-resolution coastline masking from the OSM shoreline.
- Vertical datum: orthometric metres above sea level (INEGI CEM 4.0); source values are 1 m integers.
- Highest native CEM cell: **23 m** at about `21.213153, -86.722468`. Highest interpolated raster value: **23.125 m** at about `21.209299, -86.719554` (slight bicubic overshoot, still inside the 24 m white level).
- Land statistics on the 11314 × 18317 raster (including clipped 0 m coastal/water-edge pixels): min 0 m, max 23.125 m, mean 6.35 m, median 4.403 m, 95th percentile 18.998 m, 99th percentile 21.042 m.
- Native CEM cells inside OSM land: raw range −2…23 m; 851 cells below 0 clipped to 0; clipped mean 6.348 m, median 4.0 m, 95th percentile 19.0 m.
- Land area represented by the raster mask: 4.0452 km² (26,465,592 land pixels × pixel area).

### World files

The `.pgw` values are for the **local** Transverse Mercator projection defined in `isla_mujeres_heightmap_metadata.json`, not for an EPSG code. The PNGs themselves carry the 144 DPI pHYs setting but no georeferencing; use the `.pgw` + metadata JSON (or the SVG root data attributes) for GIS/Blender alignment.

### Opening a 207-megapixel image

- The 16-bit PNG is 11314 × 18317 px (about 414 MB uncompressed). Give viewers/Blender time and RAM; desktop image viewers and GIS software generally handle it.
- In Python/Pillow, raise the decompression-bomb limit first:
  ```python
  from PIL import Image
  Image.MAX_IMAGE_PIXELS = None
  im = Image.open("isla_mujeres_heightmap_16bit.png")
  ```
- For real-time displacement in Blender, a downscaled copy (for example 4096 × 6633) is much lighter; use the full 16-bit image for final renders. Use `isla_mujeres_heightmap_8bit.png` for quick inspection.
- Load 16-bit PNG as **Non-Color** in Blender, use it as a Displace texture or feed it into a Displacement shader, and multiply the sampled value by 24 m for true elevation. Ocean is 0, so a plane displaced directly sits at sea level around the island.

## Blender relief scene

`isla_mujeres_relief.blend` (Blender 5.2.4 LTS, EEVEE) puts the colored SVG map on the terrain so the depth is clearly visible:

- **Drape:** `isla_mujeres_map_roads_only.svg` rasterised with Inkscape to a 2400 × 3886 transparent PNG, UV-mapped onto the mesh and packed into the `.blend`. Land-cover colors and roads therefore follow the actual relief.
- **Mesh:** object `Isla Mujeres · Colored SVG Relief` — 1132 × 1832 vertices (2,073,824) / 2,070,861 quads over the exact local-Transverse-Mercator extent of the heightmap. Vertex heights come from `isla_mujeres_heightmap_16bit.png` resampled with a box filter (0–23.1 m); a point attribute `elevation_m` stores the true un-exaggerated elevation.
- **Vertical scale: true 1:1 displacement, no exaggeration.** 1 Blender unit = 1 metre both horizontally and vertically. Object dimensions are `4423.31 × 7161.18 × 23.10 m` (X × Y × Z); vertex Z runs from 0.0 m to 23.096 m (the map's white level is 24 m). Vertex Z equals the `elevation_m` point attribute exactly (`Z = DN / 65535 × 24 m`), sampled from `isla_mujeres_heightmap_16bit.png`. The mesh sits at the world origin with scale `(1, 1, 1)`.
- **Look:** low raking sun from the south-east (≈ 12° elevation, energy 6.4) so the real 1–23 m relief still shows shading and soft shadows, cool north-west fill, soft north rim light; clean turquoise-to-deep-teal stylized ocean shader; AgX Medium High Contrast view transform, exposure −0.05. The ocean plane sits at z = −0.12 m (true sea level).
- **Camera:** `Camera · relief hero view`, 46 mm lens, oblique view from the south-west; render resolution 2560 × 1920, 64 samples. To re-render: open the `.blend` and press F12 (or `blender -b isla_mujeres_relief.blend -f 1`).
- **Renders:** `isla_mujeres_relief_render.png` (hero, 2560 × 1920) and `isla_mujeres_relief_detail.png` (closer southern town/ridge view, 1920 × 1440). Because the relief is now physically true to scale (max 23 m over an ~8 km island), it reads as gentle low hills, as on the real island; the earlier 15× exaggerated preview is superseded.

## Sources and credits

- Land, water, land cover, buildings and roads: © OpenStreetMap contributors, ODbL — Overpass extracts of 2026-12-19.
- Elevation: INEGI CEM 4.0, 15 m (Continuo de Elevaciones Mexicano, INEGI, Mexico).
- Satellite imagery: **Esri World Imagery** (ArcGIS Online), retrieved 2026-12-19 — *Source: Esri, Vantor, Earthstar Geographics, and the GIS User Community*. NE open-ocean no-data wedge reconstructed from the same Esri ocean imagery (see satellite metadata `gap_fill`).
- Projection constants and the original 30 m SRTM terrain reference: supplied Blender-OSM scene (`mexico.osm.pbf_*`, `Terrain`, scene props `lat` / `lon`).

If you publish or redistribute, keep an attribution such as:
“Map data © OpenStreetMap contributors (ODbL); elevation: INEGI CEM 4.0 (15 m); satellite imagery: Source: Esri, Vantor, Earthstar Geographics, and the GIS User Community.”
