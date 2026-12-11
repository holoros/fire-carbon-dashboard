# About the data

The page (`index.html`) reads the aggregated tables in `data/` and draws them with the bundled D3. Script names below refer to the analysis code archived with the Zenodo record (doi:10.5281/zenodo.24281093).

The tables are written by `py/116_dashboard-data.py` from aggregated outputs (`out/96`, `out/91`, `out/114`, `out/100`, `out/117`, `ms/vals.json`). No plot data or plot coordinates are in this folder.

## Summary scales

The map section summarizes the 2025 total live tree carbon loss at four scales, switched with "Summarize by": 12 km cells, states, National Forest administrative units, and forest ownership classes. "Show" switches between the estimate and its 95% bootstrap interval. "Your area" sums the 12 km cells whose centers fall within 10, 25 or 50 km of the reader or inside an uploaded GeoJSON polygon (longitude and latitude, WGS84); the location and the file stay in the browser. The address carries the view (`#state=CA&scale=nf&view=est`), so a view can be shared as a link.

`py/117_zonal-summaries.py` builds the cell, National Forest and ownership tables with the construction of `py/100`: mapped fire perimeters by state and fire year on the 500 m forest grid, times that state's loss per hectare at the years elapsed. Every zone therefore carries its state's loss rate; zones differ in where and when forest burned, not in a unit- or owner-specific loss rate. Intervals apply each bootstrap draw of the state paths (`R/117_path-draws.R`) to the zone and omit uncertainty in burned area.

- `grid_12km.csv`: 12 km cell centers (EPSG:5070 in km; the page converts them to longitude and latitude itself), forest and burned fractions, total loss with its interval, carbon absent from sites, dead wood on site, the most common forest owner and the National Forest unit covering most of the cell's forest.
- `national_forests.csv` and `nf_outline.json`: units from the USDA Forest Service `S_USA.AdministrativeForest` layer. Boundaries are administrative and include inholdings.
- `ownership.csv`: classes from Harris, Caputo and Butler (2025), Forest ownership in the conterminous United States circa 2022, doi:10.2737/RDS-2025-0045, taken as the most common forest class in each 500 m cell (`sh/117_ownership-500m.sh`).
- `zone_totals.csv`: the western total from this construction, all National Forest units together, and federal forest inside them.

The grid construction sums to 628.8 Tg C against the manuscript's 626 Tg C, which uses the tabulated state by year burned areas.

## Rasters

`rasters/` holds the eight GeoTIFFs written by `py/115_export-rasters.py` (EPSG:5070). The citable copy is the Zenodo record (doi:10.5281/zenodo.24281093, version 1.2.0 onward).
