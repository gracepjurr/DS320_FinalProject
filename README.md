# DS320 Final Project: Weather and Arrival Delays at the Atlanta Airport

This project uses 2025 flight records from the U.S. Bureau of Transportation Statistics (BTS) and historical weather data from Open-Meteo to study arrival delays at Hartsfield-Jackson Atlanta International Airport (ATL).

## Overview

Flight delays at ATL can cause passengers to miss connections. We combined flight records with hourly weather data to see which conditions were associated with longer delays and whether weather improved arrival delay predictions. More accurate predictions could give passengers with connections more time to check their options or rebook.

- **Task 1 (Weather Analysis):** Compare average arrival delays across rainy, windy, and calmer conditions and report flight counts for each group.
- **Task 2 (Delay Prediction):** Train a Decision Tree and a CatBoost model to predict arrival delays at ATL. For each model, compare a baseline that uses flight information with versions that add weather, traffic, or both.

## Getting Started

### 1. Installation

#### Clone the Repository

```bash
git clone https://github.com/gracepjurr/DS320_FinalProject.git
cd DS320_FinalProject
```

#### Install Dependencies

**Option A: Google Colab**

Open the notebooks in Colab. Upload `requirements.txt` to your Colab session and run this in a code cell:

```python
!pip install -r /content/requirements.txt
```

**Option B: Local environment**

Use Python 3.10 or later. The project was tested with Python 3.12. From the repository folder, run:

```bash
pip install -r requirements.txt
```

### 2. Obtain the Data

The [Data folder](Data/) contains the cleaned BTS flight records, the original Open-Meteo weather file, and the merged dataset ([`ATL_Flights_and_Weather_2025.zip`](Data/ATL_Flights_and_Weather_2025.zip)). You can use the merged dataset directly for Tasks 1 and 2.

To recreate the merged dataset, open [`Matching_Flights_and_Weather.ipynb`](Notebooks/Matching_Flights_and_Weather.ipynb) in Colab and upload the flight and weather files from `Data/`. The notebook matches each flight’s scheduled arrival hour to the hourly weather data.

### 3. Running the Project

- Run the [Task 1 notebook](Notebooks/Task1_Weather_Analysis.ipynb) to compare arrival delays across weather conditions. The notebook expects the merged ZIP at `../Data/ATL_Flights_and_Weather_2025.zip` relative to its working directory.
- Run the [Task 2 notebook](Notebooks/Task2_ATL_Airport_Decision_Tree_Analysis_CatBoost.ipynb) to compare the prediction models. Place `ATL_Flights_and_Weather_2025.zip` in the notebook’s working directory before running it. If you’re using Colab, upload the ZIP to the session.

## Preliminary Results

### Task 1: Weather Analysis

Flights scheduled to arrive during rainy hours averaged about 12 minutes more delay than flights scheduled during calmer hours. About 26% of flights arrived at least 15 minutes late during rainy hours, compared with 16% during calmer hours.

### Task 2: Delay Prediction

Adding weather to the baseline increased mean absolute error from 26.44 to 26.95 minutes for the Decision Tree and from 26.77 to 26.94 minutes for CatBoost.

## Incomplete Components

Both planned tasks were implemented using the merged dataset.

## Known Limitations

- **Correlation and causation.** The differences in average delays across weather conditions show an association. Other factors, such as airline operations and air traffic control, may also contribute to delays.
- **Single arrival airport.** The analysis covers flights arriving at ATL and uses weather data for ATL. Weather at origin airports and along flight routes is outside the scope of the dataset, and the results may differ at other airports.
- **Single year.** The analysis covers 2025. Weather and flight operations can vary from year to year.
- **Model limitations.** We tested a Decision Tree and CatBoost separately. CatBoost can capture more complex patterns, but it takes more computation to train and is harder to interpret than a single decision tree.

## AI Disclosure

### General
- ChatGPT was used to assist with understanding file compression (ZIP) and extraction
for the larger datasets. (This was primarily in connection to applications with GitHub). 

### Data Integration
- We asked ChatGPT questions when we got stuck on our code for joining the flight and weather data. We checked rows in the output to make sure the flight and weather data lined up.

### Task 1
- ChatGPT was used for debugging purposes after code was created. 

### Task 2
- ChatGPT was referenced for assistance with model selection for this task. 
It helped explain benefits and appropriate usage for different models which impacted final model choice. 

## Data Sources and Acknowledgements

### Weather Data

We used Open-Meteo’s Historical Weather API to obtain hourly temperature, precipitation, wind speed, and wind gusts for ATL in 2025. [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)

### Flight Data

The cleaned dataset from the U.S. Bureau of Transportation Statistics includes 314,439 flights scheduled to arrive at ATL in 2025. Each row represents one flight and includes the airline, origin airport, scheduled arrival time, and arrival delay in minutes. [BTS On-Time Performance Data](https://www.transtats.bts.gov/DL_SelectFields.aspx?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ)

## Authors

- Sneha Arya
- Timi Balogun
- Tara Johnson
- Aidan McGrath
- Megan Oleynick
- Grace Rubio







