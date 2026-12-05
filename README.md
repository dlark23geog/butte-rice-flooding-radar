# Butte County Rice Field Flooding from Radar

Mapping when and where rice fields are flooded in the Richvale–Biggs area of Butte County, California, using Sentinel-1 radar in Google Earth Engine (Python).

Rice fields in the Sacramento Valley are flooded twice a year: in winter, after harvest, to break down rice straw and provide habitat for migrating waterfowl, and again in spring for planting. Winter is cloudy, so optical satellites like Sentinel-2 miss much of it. Radar sees through clouds, which makes it a good tool for tracking flooding all year.

## How radar sees water
Sentinel-1 sends out microwave pulses and measures how much energy bounces back (backscatter, in decibels). Calm open water reflects the pulse away from the satellite like a mirror, so flooded fields appear very dark. Bare soil appears medium gray, and vegetation and buildings appear bright.

## Data and methods
- **Data:** Sentinel-1 GRD (`COPERNICUS/S1_GRD`), IW mode, VV polarization, October 2024 – September 2025
- **Images:** 46 descending-pass images covering the full study area (one orbit direction only, so every date is viewed from the same angle)
- **Study area:** rectangle from 121.95°W to 121.65°W and 39.35°N to 39.60°N, around Richvale and Biggs
- **Speckle filter:** 30 m focal median
- **Water threshold:** VV backscatter below **-17 dB**, checked visually against satellite imagery
- **Flood time series:** percent of the study area classified as water on each date
- **Winter flood frequency:** percent of the 10 winter images (Nov 2024 – Feb 2025) in which each pixel was classified as water

## Results

### Flooding through the year
![Area under water through the year](rice_flooding_2025.png)

| Period | What the radar shows | Interpretation |
|---|---|---|
| Nov – Feb | Rises to 30–40% of the area; peak **40% on January 19, 2025** | Post-harvest winter flooding |
| Early March | Drops to about 3% | Fields drained and prepared for planting |
| Late May | Peak of **47% on May 25, 2025** | Planting flood: fields flooded and seeded |
| June | Dips to about 6% | Likely double-bounce: young rice stems standing in water reflect the pulse back to the satellite, so flooded fields look bright |
| Late July | Rises again to about 44% | Likely the dense canopy weakening the VV signal, not new flooding |
| August – September | Falls to about 4% | Fields drained before harvest |

The planting flood and pre-harvest drain line up with the NDVI time series in my [Butte County NDVI project](https://github.com/dlark23geog/butte-county-ndvi), which supports this reading.

### Winter flood frequency
![Winter flood frequency map](winter_flood_frequency_map.png)

Winter flooding is concentrated in the low, flat basin land in the center and west of the study area. It fades toward Biggs and Gridley in the east, where orchards and towns are more common. Thermalito Afterbay, a reservoir, is labeled on the map so it isn't mistaken for flooded farmland.

## What I learned
- **Dark in radar usually means water, but not always.** Over a growing rice crop, plant structure changes the signal. The June dip and July rise are mostly the crop, not changes in flooding.
- **Wind-roughened water can be missed.** Thermalito Afterbay looked dark in summer but gray in winter, when wind roughened its surface. Threshold methods can miss open water in windy conditions.
- **Checking against a second data source matters.** Comparing the radar results with the NDVI time series made the June and July radar patterns explainable instead of confusing.

## Files
- `rice_flooding_radar.ipynb`: full analysis notebook
- `rice_flooding_2025.png`: flooding time series chart
- `rice_flooding_2025.csv`: percent flooded on each radar date
- `winter_flood_frequency_map.png`: finished winter flood frequency map

## Tools
Google Earth Engine (Python API), Sentinel-1, Google Colab, pandas, matplotlib

## Author
Dominic Larkin, Geography, California State University, Chico
Built with guidance from an AI assistant (Claude); I ran the analysis, checked results and wrote the interpretation.
