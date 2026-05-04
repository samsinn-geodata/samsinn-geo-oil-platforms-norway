# samsinn-geo-oil-platforms-norway

Curated coordinates of major oil & gas platforms on the Norwegian continental shelf, for the [samsinn](https://github.com/michaelhil/samsinn) geo discovery system.

## Layout

A single `geodata.geojson` at the root, in standard GeoJSON `FeatureCollection` shape. Categories are derived from feature properties:

- `properties.category` — required (`oil-platforms` here)
- `properties.category_display` — optional category metadata, attached to the first feature only (Wind Farm, Oil Platforms, etc.)
- `properties.category_icon` — marker icon name (one of: pin, platform, airport, plane, ship, city, dot)
- `properties.category_osm_query` — Overpass query template using `{name}` placeholder (used by the geo_lookup cascade for live OSM lookups)

See [michaelhil/samsinn `deploy/RUNBOOK.md`](https://github.com/michaelhil/samsinn/blob/master/deploy/RUNBOOK.md) for the full discovery model.

## Sources

Coordinates verified against the Norwegian Offshore Directorate (Sokkeldirektoratet, formerly NPD) facility registry and OpenStreetMap.

## Contributing

PRs welcome. Each feature must have a stable `properties.id` so re-fetches don't churn references downstream.
