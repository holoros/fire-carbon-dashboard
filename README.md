# Wildfire carbon losses in western US forests: results dashboard

Interactive results for Weiskittel, Woodall, and Daigneault, "Wildfire carbon losses in western US forests persist for more than a decade after fire" (manuscript in review; estimates may change before publication).

Dashboard: https://holoros.github.io/fire-carbon-dashboard/

The page summarizes the 2025 total live tree carbon loss from wildfires since 1999 across 11 western states at four scales (12 km cells, states, National Forest administrative units, and forest ownership classes), with 95% intervals, summaries for a reader's own area, and shareable links such as `#state=CA&scale=nf&view=est`.

## Contents

- `index.html`, `vendor/` (D3, ISC license), `assets/`: the static page. No build step.
- `data/`: the aggregated tables the page reads.
- `rasters/`: eight GeoTIFFs (EPSG:5070, NAD83 / CONUS Albers) of the mapped layers.
- `ABOUT-DATA.md`: how the tables were built and their limits.

Everything here is aggregated. No plot data or plot coordinates are in this repository. Every cell, unit and owner class carries its state's loss per hectare, so they differ in where and when forest burned and not in a measured local loss rate.

## Cite

Weiskittel A, Woodall CW, Daigneault A. Wildfire carbon losses in western US forests persist for more than a decade after fire: analysis code and aggregated results. Zenodo. https://doi.org/10.5281/zenodo.24281093

Public inputs: US Forest Service FIA database; Monitoring Trends in Burn Severity fire perimeters; USDA Forest Service administrative forest boundaries; Harris V, Caputo J, Butler BJ (2025) Forest ownership in the conterminous United States circa 2022, https://doi.org/10.2737/RDS-2025-0045.

## License

Page and data: CC BY 4.0. D3: ISC (see `vendor/LICENSE-d3.txt`).

Center for Research on Sustainable Forests, University of Maine, with CTrees.
