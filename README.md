# DS320 Final Project: [Descriptive Title]
  One or two sentences: what the repo is.

## Overview
  
  Flight delays at Atlanta's Hartsfield-Jackson Airport (ATL) often cause missed connections. We'll combine flight records with hourly weather data to determine which conditions are linked to longer delays and whether weather improves arrival-time predictions. Better predictions would let airlines warn passengers sooner, giving those with connections more time to check their options or rebook.

- **Task 1 (Weather Analysis):** Compare average arrival delays across rainy,
  windy, and calmer conditions, reporting flight counts per group.
- **Task 2 (Delay Prediction):** Train a baseline model (using airline, origin airport, and
  scheduled arrival time) and a second version of the model with added weather features
  (temperature, precipitation, wind speed, and wind gusts). Compare both on the same flights.
  
## Repo Structure
 .
├── README.md
├── Data/
│   ├── [ATL_Flights_and_Weather_2025].zip  # [description]
│   ├── [ATL_Arrivals_2025_Cleaned].zip     # [description]
│   └── [open_meteo-33.75N84.50W302m].csv   # [description]
└── Notebooks/
    ├── [data_integration].ipynb   # Merges flights and weather into the combined dataset
    ├── [task1_weather_analysis].ipynb   # Task 1: arrival delays across weather conditions
    └── [task2_delay_prediction].ipynb   # Task 2: baseline vs. weather-augmented models

## Getting Started

### 1. Install Dependencies
COMPLETE
[Include platform versions (python, colab, r, etc)]

### 2. Obtain the Data

The combined dataset is included at `[/Data/ATL_Flights_and_Weather_2025.zip]`, so no download is needed to
run the project. 

To recreate it from raw sources:
[COMPLETE]

## Preliminary Results (?)
### Task 1: Delay Prediction
### Task 2: Weather Analysis

## Incomplete Components
[COMPLETE] -  need more info 

## Known Limitations
- **Correlation, not causation.** Delays can be impacted by other factors (airline
  operations, air traffic control, security, etc), which this project does not look at.
- **Single arrival airport.** Weather data is collected and measured only at ATL,
and only the arrival flights are covered, so it may not be scalable to the rest of 
the U.S. Airports. The weather at the origin airport and along the route is not captured.
- **Single year.** Only 2025 is used, and weather patterns change year to year. 
It may be difficult to build efficient reports off of old data. 

## Data Sources and Acknowledgements

### [RAW] Weather Data:
[Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

Data comes from Open-Meteo’s Historical Weather API to get hourly temperature, precipitation, wind speed, and wind gusts at ATL for the same year.

### [RAW] Airport Data
[Atlanta Airport Data Collection](https://www.transtats.bts.gov/DL_SelectFields.aspx?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ&utm_source=chatgpt.com)

Data comes from the U.S. Bureau of Transportation Statistics (BTS). We have access to the cleaned dataset, which includes 314,439 flights scheduled to arrive at ATL in 2025. Each row represents one flight and includes the airline, origin airport, scheduled arrival time, and arrival delay in minutes.

## Authors

Sneha Arya

Timi Balogun

Tara Johnson

Aidan McGrath

Megan Oleynick

Grace Rubio









