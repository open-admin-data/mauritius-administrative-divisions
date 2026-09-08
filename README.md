# Mauritius Administrative Divisions / Maurice



## Overview

| Item | Details |
|------|---------|
| District | 12 |
| City | 111 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/mu](https://openadmindata.org/mu/) |
| API | [openadmindata.org/api/mu](https://openadmindata.org/api/mu/) |
| Flag | [PNG](https://onlygames.me/flags-png/mu/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Mauritius National Anthem MP3](https://onlygames.me/national-anthems/mu/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/mus) · [Population](https://nationdata.org/population/country/mus) — via [NationData.org](https://nationdata.org) |

## Browse by District

| # | District | Citys | Link |
|---|----|----|------|
| 1 | Riviиre Noire (Black River) | 6 | [Browse](divisions/black-river/) |
| 2 | Flacq | 8 | [Browse](divisions/flacq/) |
| 3 | Grand Port | 11 | [Browse](divisions/grand-port/) |
| 4 | Moka | 9 | [Browse](divisions/moka/) |
| 5 | Pamplemousses | 19 | [Browse](divisions/pamplemousses/) |
| 6 | Plaines Wilhems (Plaine Wilhems) | 46 | [Browse](divisions/plaine-wilhems/) |
| 7 | Port-Louis (Port Louis) | 2 | [Browse](divisions/port-louis/) |
| 8 | Riviиre du Rempart (Riviere du Rempart) | 0 | [Browse](divisions/riviere-du-rempart/) |
| 9 | Savannah (Savanne) | 8 | [Browse](divisions/savanne/) |
| 10 | Cargados Carajos Shoals (Saint Brandon Islands) | 0 | [Browse](divisions/saint-brandon-islands/) |
| 11 | Оle Rodrigues (Rodriguez Island) | 2 | [Browse](divisions/rodriguez-island/) |
| 12 | Agalйga Islands (North Islands) | 0 | [Browse](divisions/north-islands/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-district.json](data/all-district.json) | JSON | All 12 district records |
| [all-city.json](data/all-city.json) | JSON | All 111 city records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-district.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['city']} citys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-district.json", "utf-8"));
console.log(`Total: ${data.length} districts`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=district, 2=city |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{district-slug}/
```

Citys are listed inline in each district's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-district links
- [Per-district data](docs/llms-full/) — Full data by district

## Citation

```
Mauritius Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/mauritius-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
