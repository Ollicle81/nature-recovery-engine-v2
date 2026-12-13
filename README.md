# Nature Recovery Opportunity Engine, version 2

Pick a place in England and a habitat (woodland, grassland, wetland, or heath and bog). The engine maps the habitat that is already there, finds the gaps that keep it apart, and spends a small land budget where new habitat joins it up most. It then writes a one-page design brief.

It turns Lawton's "more, bigger, better and joined" into a connectivity model, and is aimed at client conversations and Local Nature Recovery Strategy work.

Live: https://ollicle81.github.io/nature-recovery-engine-v2/

## What version 2 adds

Version 1 is still live at https://ollicle81.github.io/nature-recovery-engine/ (code: [Ollicle81/nature-recovery-engine](https://github.com/Ollicle81/nature-recovery-engine)). The first commit here is version 1 unchanged, so the history shows the step from one to the other.

- **A wider natural palette.** The brand colours keep their jobs (Mallard Green for ink and the chosen habitat, Potters Pink for built land and panels, Inca Orange for new habitat only). Around them sits a range of field colours: oak, pine, sage, meadow, straw, bracken, heather, peat, reed, water, stone and sand, plus geology tones such as ochre, slate, chalk and clay. Each is used as a tint, so the map stays calm. Dark mode lifts the same colours from the dark ground.
- **Ground layers**, swapped in under the network:
  - provisional Agricultural Land Classification grade
  - peaty soils
  - bedrock geology and superficial deposits (BGS, 1:625 000)
- **SSSI unit condition**: each unit outlined and hatched by its latest assessment, from favourable to declining.
- **Priority species**: records since 2000 of all 943 species on the Section 41 list (species of principal importance in England), from GBIF. Tap a species to find it on the map. Records placed to more than 250 m, or with no stated accuracy, are drawn hollow.
- **A richer brief**: a ground note for every site (for example, no trees on deep peat; chalk favours calcareous grassland; sand and gravel may not hold water), condition-led priorities for "better", and the priority species to design for, with those recorded within 500 m of each site.

The connectivity model itself is unchanged. The new layers shape the design and the brief; they are not weighted in the network model.

## Version 2.1: the map comes first

- **A full-screen map.** The map fills the screen, and the basemap carries on past the study square, which is outlined. Drag to pan. Use + and −, double-click, pinch with two fingers, or hold Ctrl (⌘ on a Mac) and scroll to zoom. Full-screen mode frees one-finger and scroll-wheel moves. The arrows on the square's edges move it half a square.
- **A side panel** with four tabs: Plan (habitat, headline numbers, land budget, sites; tap a site to zoom to it), Layers, Key and Species. On a phone it becomes a bottom sheet.
- **Species by threat.** Each Section 41 species carries its GB or England Red List category and, for birds, its Birds of Conservation Concern list, from JNCC's Conservation Designations for UK Taxa (June 2026). The Species tab filters by threat (default: threatened only) and by group. Picking a species highlights and zooms to its records. Tapping a dot on the map names it. The full table, ordered by threat, sits below the map.

## Run it

Static site, no build step. Serve the folder and open `index.html`:

    python3 -m http.server 8000

On GitHub Pages it can map anywhere in England, because the browser fetches open data directly from Natural England, the Environment Agency, the British Geological Survey and GBIF. Without network access it runs on the four saved examples in `presets/`.

## Files

- `index.html`: the page, the drawing and the brief writer
- `engine.js`: the model (rasterising, least-cost spread, joining routes, scoring, before and after) and, new in v2, the context layers and species queries. Runs in the browser and in Node.
- `s41.json`: the Section 41 species list matched to GBIF species keys (936 of 943 matched; the rest are aggregates or names GBIF merges with common species), with Red List category (`r`) and bird list (`b`) from JNCC
- `d3-contour.js`: d3-array and d3-contour 4.0.2 (ISC licence), used to draw smooth map outlines
- `presets/`: four example areas saved from live data in December 2026. `*.json` holds the model rasters, `*.ctx.json` the v2 layers and species.

## Data

- Living England 2022-23, Natural England
- Priority Habitats Inventory (England), Natural England
- SSSIs and SSSI units with condition, National and Local Nature Reserves, Ancient Woodland Inventory, Natural England
- Provisional Agricultural Land Classification, Natural England
- Peaty Soils Location (England), Natural England, derived from the National Soil Map © Cranfield University. Published under the Non-Commercial Government Licence, so check before any commercial use.
- Flood Map for Planning, flood zones 2 and 3, Environment Agency
- BGS Geology 625k, bedrock and superficial © UKRI, British Geological Survey
- Species records: GBIF.org occurrence search, records since 2000. Each record keeps its publisher's licence (CC0, CC BY or CC BY-NC).
- Section 41 list of species of principal importance in England, Defra and Natural England
- Threat status: Conservation Designations for UK Taxa, JNCC (June 2026). Contains JNCC/NE/NRW/NatureScot data © copyright and database right 2026, Open Government Licence v3.0
- Place search: postcodes.io
- Basemaps: © OpenStreetMap contributors; Imagery © Esri, Maxar, Earthstar Geographics

Contains Natural England, Environment Agency and British Geological Survey data © Crown copyright and database right 2026 and © UKRI 2026, used under the Open Government Licence v3.0 except where stated. Contains Ordnance Survey data © Crown copyright and database right 2026.

## Limits

Living England is modelled from satellite imagery and is wrong in places. Geology is at 1:625 000 scale and the land grade map is provisional and coarse; neither replaces a soil survey. National soil-type maps (Soilscapes, NATMAP) are not open data, so they are not included. Species records show where people have looked as much as where species live: no record is not an absence, and the local environmental records centre will hold more. The model has no ownership, heritage or access data. It is a first look for discussion, not a survey or a plan.
