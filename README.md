
# US Wind Power: Annual Cycle and Transmission Smoothing

Course project for EN.530.637 Energy Meteorology, 2026Fall, Johns Hopkins University.
This project examines the typical annual cycle of wind power production in different regions of the United States and explores how increased transmission capacity could smooth out its variability. Monthly plant-level wind generation from the U.S. Energy Information Administration (EIA) is converted to capacity factors, aggregated by region, and compared across regions. The analysis then quantifies how much the variability of pooled (interconnected) regions is reduced relative to individual regions, using Wyoming to California as an example case.

The project is organized around four questions:

1. What is the typical annual cycle of wind power production in different parts of the US?
2. How can increased transmission smooth out this variability, and by how much?
3. Why does smoothing work (physical and statistical mechanisms)?
4. What are the limitations of this approach?

## Data
- **EIA-923** (monthly plant-level generation): https://www.eia.gov/electricity/data/eia923/

  Wind plants are selected using fuel code `WND` and prime mover `WT`.
- **EIA-860** (plant location and nameplate capacity): https://www.eia.gov/electricity/data/eia860/

  The data used in this study cover the period from January 2021 to December 2025. The EIA-923 and EIA-860 source files are organized by year in the data/ directory. The original datasets can also be obtained from the official EIA websites provided above.

- Temporal resolution: Monthly
- Study period: 2021–2025
- Spatial coverage: Eight U.S. regions
- Data processing: Capacity-weighted aggregation and screening of newly commissioned plants

## Analysis Workflow
- 01_load_eia923: Load and process monthly wind electricity generation data.
- 02_merge_eia860: Merge generation, installed capacity, and plant location data to calculate capacity factors.
- 03_annual_cycle: Analyze regional seasonal patterns and monthly capacity factor climatologies.
- 04_correlation: Examine regional correlations, seasonal anomalies, and geographical distances.
- 05_pooling: Evaluate the smoothing benefits of combining wind resources across states and regions.
- 06_limitation: Conduct sensitivity analyses for new plants, interannual variability, and capacity shares.

## Key Findings
- Wind power production exhibits distinct seasonal patterns across the eight U.S. regions.
- Regional correlations generally decrease with geographical distance, even after removing the seasonal cycle.
- Combining wind resources from Wyoming and California reduces the CV of monthly capacity factors by 43.7% relative to Wyoming and 49.7% relative to California.
- Geographic aggregation reduces average variability, although the additional smoothing benefits diminish as more regions are included.
- Sensitivity analyses indicate that the smoothing effect remains robust under different data-screening conditions and interannual variations.
