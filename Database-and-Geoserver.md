# Database
Postgres and PostGIS

## Databases for different stages
- `cellular` for **deployment** on [map.mringelborn.com]()
- `cellular_jan` for **development** on [jan.mringelborn.com]()
- `cellular_marcus` for **development** on [marcus.mringelborn.com]()

## Tables in each database
`Primary key []` and `Foreign key {}`
- users (OAuth email matched to internal id)
  - `[id] | email | name | created_at`
- measurements
  - `[id] | latitude | longitude | quality | created_at`
- measurement2user (which measurements were made by which user)
  - `{users.id as userid} | {measurements.id as measurementid}`
- mapdata (data data for geoserver)
  - `[gid] | the_geom | quality | samples`
  - The geometry shall depict a grid over the world with squares with `width = 0.x degrees` *(To be discussed)*

# Geoserver
We have 3 different workspaces, 1 for each database, each having 1 store and 1 layer called `cellularcoverage`. Each workspace has its own style for the layer.

Remember to manually synchronize the styles via the `CSS Styles` tab.

---
Follow progress of realization [here](https://github.com/nitzel/cellularcoverage/issues/9)