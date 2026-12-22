# Comparative Climate Data Analysis: Turin and Tirana (2015–2024)

## Project Overview

This project investigates historical climate variability in Turin, Italy, and Tirana, Albania, using Python and climate reanalysis data.

The analysis compares temperature, precipitation and reference evapotranspiration (ET₀) over the period 2015–2024.

## Objectives

- Retrieve and process historical climate data.
- Clean and validate environmental datasets.
- Analyse monthly and annual temperature patterns.
- Compare precipitation variability between two cities.
- Investigate relationships between climate variables.
- Develop reproducible data analysis and visualisation workflows.

## Study Areas

- Turin, Italy
- Tirana, Albania

## Data and Tools

**Data source:** Open-Meteo Historical Weather API  
**Climate model:** ERA5-Land (verify and document the actual model used for each variable in the final API request).

**Tools and libraries:**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Open-Meteo Python API client

## Methodology

1. Climate data acquisition.
2. Data processing and quality control.
3. Daily and annual statistical analysis.
4. Monthly and annual trend visualisation.
5. Correlation analysis.
6. Comparative interpretation.

## Main Findings

- Tirana displayed a higher mean temperature than Turin in the analysed dataset.
- Precipitation exhibited substantial interannual variability.
- Reference evapotranspiration was higher on average in Tirana.
- Temperature and reference evapotranspiration showed positive correlations.

## Repository Contents

- `turin_tirana_climate_analysis.ipynb`: Python analysis notebook.
- `turin_tirana_environmental_data_2015_2024.csv`: Processed daily climate dataset.
- `annual_climate_statistics.csv`: Annual climate statistics.

## Limitations

This is an exploratory comparison based on gridded climate reanalysis estimates, not direct weather-station measurements.

The ten-year period is insufficient to establish robust long-term climate change trends.

Correlation does not establish causation.

## Author

Environmental Engineer | Climate & Environmental Data Analysis

## Future Development

- Seasonal drought analysis.
- Standardized Precipitation Index (SPI).
- Statistical trend testing.
- Interactive environmental dashboards.