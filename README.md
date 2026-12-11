# Karachi Temperature Anomaly Analysis (1980–2026)

## Overview

This project explores long-term temperature variations in Karachi, Pakistan, using ERA5 climate reanalysis data. It presents monthly temperature anomalies through an interactive-looking 3D-style visualization and a statistical trend chart.

The analysis uses Python to process daily temperature observations, calculate monthly averages, estimate temperature anomalies, and examine long-term trends.

## Objectives

- Analyze long-term temperature variations in Karachi.
- Calculate monthly temperature anomalies relative to the 1991–2020 climate baseline.
- Visualize temperature anomalies using a 3D-style temporal visualization.
- Examine long-term temperature trends using linear regression.
- Present climate data through clear and reproducible visualizations.

## Data Source

- Dataset: ERA5 Reanalysis
- Provider: Copernicus Climate Change Service
- Access: Open-Meteo Historical Weather API
- Location: Karachi, Pakistan
- Coordinates: 24.86° N, 67.01° E
- Study period: 1980–2026 (latest available data through November 2026)
- Variable: Daily mean 2-metre air temperature

## Methodology

1. Retrieve daily mean temperature data using the Open-Meteo Historical Weather API.
2. Convert daily observations into monthly averages.
3. Calculate monthly temperature anomalies using the 1991–2020 climatological baseline.
4. Generate a 3D-style visualization of monthly anomalies.
5. Apply a 12-month moving average to examine temporal variability.
6. Estimate the linear temperature trend using regression.

## Visualizations

### 3D Monthly Temperature Anomalies

Displays monthly temperature anomalies across the study period, highlighting warmer and cooler periods.

### Long-Term Temperature Trend

Shows monthly anomalies, a 12-month moving average, and the estimated linear trend.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Requests
- ERA5 Reanalysis Data

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib requests
```

Run the Python script:

```bash
python temporal_3d_temperaure_karachi.py
```

## Output Files

The script generates:

- `Karachi_temperature_3d.png`
- `Karachi_trend.png`

## Limitations

This analysis represents temperature at a single coordinate near Karachi rather than spatially averaged temperatures across the entire city. ERA5 is a reanalysis dataset, not direct ground-station observations.

## Author

GIS and Spatial Data Researcher  
Karachi, Pakistan

## License

MIT License
