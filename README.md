# Temporal and Spatial Analysis of Spectral Indices in Bangalore

A geospatial analysis pipeline that quantifies a decade of land-cover change (2015–2025) in Bengaluru using satellite-derived spectral indices — vegetation, water, and built-up area — computed on Google Earth Engine.

## Overview

Urban areas like Bengaluru have seen rapid land-use transformation over the past decade. This project uses Landsat surface reflectance imagery to compute three spectral indices for 2015 and 2025, compares them at both the city-wide and grid-cell level, and identifies the specific zones that changed the most.

## Indices Computed

| Index | Measures | 2015 | 2025 | Change |
|-------|----------|------|------|--------|
| NDVI  | Vegetation cover | 0.3738 | 0.3445 | -0.0292 |
| NDWI  | Water content | -0.4256 | -0.3909 | +0.0347 |
| NDBI  | Built-up/urban area | -0.0374 | -0.0205 | +0.0169 |

These trends indicate a decline in vegetation cover alongside an increase in built-up area — consistent with urban expansion.

## Methodology

1. **Data Acquisition** — Cloud-free Landsat composites for 2015 and 2025 pulled via the Earth Engine API for a defined AOI over Bengaluru.
2. **Cloud/Shadow Masking** — QA band-based masking to remove contaminated pixels before analysis.
3. **Spectral Index Computation** — NDVI, NDWI, and NDBI calculated using standard band-ratio formulas.
4. **Grid-Based Zonal Statistics** — AOI split into an 8x8 grid; mean index values computed per cell, per year, to enable spatial (not just aggregate) comparison.
5. **Change Detection** — Per-cell change calculated for each index to flag the most- and least-changed areas across the decade.
6. **Visualization** — Interactive map (via `geemap`/Folium) with toggleable index layers and highlighted change hotspots.
7. **Export** — Final index rasters exported as GeoTIFFs for use in external GIS software.

## Tools & Libraries

- Google Earth Engine (Python API)
- `geemap`
- `pandas`
- Landsat Surface Reflectance imagery

## Key Findings

- Mean NDVI dropped ~7.8%, pointing to measurable vegetation loss.
- NDBI increased, reflecting expanding built-up/impervious surfaces.
- NDWI increased, suggesting changes in surface water/moisture presence, though this warrants further ground-truthing.
- Grid-level analysis pinpointed specific zones with the sharpest changes, rather than relying on a single city-wide average.

## How to Run

1. Open the notebook in Google Colab.
2. Authenticate with a free Earth Engine account: https://code.earthengine.google.com/register
3. Run all cells in order — the AOI can be changed to any region by editing the bounding box coordinates in Step 3.

## Future Work

- Extend the time series with additional years for trend analysis rather than a single before/after comparison.
- Validate NDWI results against ground-truth water body data.
- Automate the workflow for other Indian cities to enable comparative urban growth studies.
