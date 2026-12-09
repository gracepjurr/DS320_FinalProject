# DS320 Final Project: Weather and Arrival Delays at the Atlanta Airport
  
  Predicting flight arrival delays into the Hartsfield-Jackson Airport (ATL) airport using BTS flight records 
  and Open-Meteo's historical weather data collected from 2025. 

## Overview
  
  Flight delays at Atlanta's Hartsfield-Jackson Airport (ATL) often cause missed connections.
  We'll combine flight records with hourly weather data to determine which conditions are linked to longer delays and whether weather improves arrival-time predictions. 
  Better predictions would let airlines warn passengers sooner, giving those with connections more time to check their options or rebook.

- **Task 1 (Weather Analysis):** Compare average arrival delays across rainy,
  windy, and calmer conditions, reporting flight counts per group.
- **Task 2 (Delay Prediction):** Train a baseline model (using airline, origin airport, and
  scheduled arrival time) and a second version of the model with added weather features
  (temperature, precipitation, wind speed, and wind gusts). Compare both on the same flights.
  
## Getting Started

### 1. Installation

#### Clone the Repository 

```bash
git clone https://github.com/<yourname>/DS320_FinalProject.git
cd DS320_FinalProject
```

#### Install Dependencies

**Option A: Google Colab**

Open each notebook in Colab. Most required packages (pandas and io) are preinstalled, 
so no setup is needed. Upload or mount the `Data/` files as described in "Obtain the Data."
If a package is missing, run `!pip install -r requirements.txt` in a
cell after uploading `requirements.txt` to the Colab session.

**Option B: Local environment**

Python `[version 3.10+]` is required (tested on 3.12).

    ```bash
    git clone https://github.com/<yourname>/DS320_FinalProject.git
    cd DS320_FinalProject
    pip install -r requirements.txt
    ```
    
### 2. Obtain the Data

The [Data folder](Data/) contains the original flight and weather data files, along with the merged dataset ([`ATL_Flights_and_Weather_2025.zip`](Data/ATL_Flights_and_Weather_2025.zip)). You can use the merged dataset directly for Tasks 1 and 2. To recreate it from the original files, run [`Notebooks/Matching_Flights_and_Weather.ipynb`](Notebooks/Matching_Flights_and_Weather.ipynb).

### 3. Running the Project

Run the [Task 1 notebook](Notebooks/Task1_Weather_Analysis.ipynb) to compare arrival delays across weather conditions. Run the [Task 2 notebook](Notebooks/Task2_Delay_Prediction.ipynb) to test whether adding weather data improves delay predictions.

To recreate the merged dataset, use the flight and weather files in `Data/` as inputs to [Matching_Flights_and_Weather.ipynb](Notebooks/Matching_Flights_and_Weather.ipynb). This notebook matches each flight’s scheduled arrival hour to the hourly weather data.

### 3. Running the Project

 After cloning and making note of any installation dependencies, run the Jupyter notebook files for 
 Task 1 (`Task1_Weather_Analysis.ipynb`) and Task 2 (`Task2_Delay_Prediction.ipynb`) found under the 
 *Notebooks* folder of the repo. 
 
 To recreate combined data, download RAW data files and import them into the `Mathcing_Flights_and_Weather.pynb`
 notebook. This notebook applies the data integration practices to produce the combined data set used to
 complete Task 1 and Task 2. 

## Preliminary Results

### Task 1: Weather Analysis

Flights scheduled to arrive during rainy hours averaged about 12 minutes more delay than those scheduled during calmer hours. 
About 26% arrived at least 15 minutes late during rainy hours, compared with 16% during calmer hours.

### Task 2: Delay Prediction 

Current findings do not show that including weather data improves model performance from baseline.  

## Incomplete Components

All major project components have been implemented at this time. Minor refinements may be made before the final submission.
Including data and predictions surrounding Arrivals in addition to Departures would fall under this condition. 

Further analysis of the overall project results is still needed before the final submission.

## Known Limitations
- **Correlation, not causation.** Delays can be impacted by other factors (airline
  operations, air traffic control, security, etc), which this project does not look at.
- **Single arrival airport.** Weather data is collected and measured only at ATL,
and only the arrival flights are covered, so it may not be scalable to the rest of 
the U.S. Airports. The weather at the origin airport and along the route is not captured.
- **Single year.** Only 2025 is used, and weather patterns change year to year. 
It may be difficult to build efficient reports off of old data.
- **Model limitations:** The Task 2 model is *Decision Tree with CatBoost*. The CataBoost
element of the tree may miss finer details depending on max depth of tree. There is also a 
higher memory and computational cost for training the model, and the resulting trees can be
more challenging to interpret than a single tree model. 

## AI Disclosure

### General
- ChatGPT was used to assist with understanding file compression (ZIP) and extraction
for the larger datasets. (This was primarily in connection to applications with GitHub). 

### Data Integration

### Task 1
- ChatGPT was used for debugging purposes after code was created. 

### Task 2
- ChatGPT was referenced for assistance with model selection for this task. 
It helped explain benefits and appropriate usage for different models which impacted final model choice. 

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









