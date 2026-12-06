# Predicting Chronic Disease Risk from Social and Environmental Factors

**By:** Maruah Abedin and Steven Gaitan

## Research questions:
- **Question 1:** Which social and environmental factors best predict diabetes and asthma rates across U.S. census tracts (neighborhoods of about 4,000 people)?
- **Question 2:** Do the drivers differ between the two diseases?
- **Question 3:** Which tracts should be prioritized for help?

## Data sources:

| Source | What we use | Geography |
|---|---|---|
| CDC PLACES (2025 release, 2023 BRFSS) | Adult diabetes and current asthma rates | 2020 census tract |
| Census ACS 5-year (2020-2024) | Income, poverty, insurance, unemployment, car access, housing costs, education, age, race | 2020 census tract |
| USDA Food Access Research Atlas (2025 SRAM) | Driving distance to SNAP stores, low-access flag | 2020 census tract |
| HRSA Health Professional Shortage Areas | Primary care shortage areas | County, tract or service area |
| EPA Smart Location Database | Walkability, transit access | 2010 block group |
| EPA air quality | PM2.5 and ozone | Census tract |

## Pipeline:

Run the notebooks in order. Each one saves its output to `data/` for the next one.

| Notebook | What it does |
|---|---|
| `01_download_places.ipynb` | Pulls diabetes and asthma rates for every tract from the CDC API |
| `02_download_census.ipynb` | Pulls Census data and turns the counts into percentages |
| `03a_food_access.ipynb` | Food access (USDA) |
| `03b_hrsa.ipynb` | Doctor shortage areas (HRSA) |
| `03c_smart_location.ipynb` | Walkability (EPA) |
| `03d_air_quality.ipynb` | Air quality (EPA) |
| `04_clean_and_merge.ipynb` | Fixes ID mismatches, merges everything into one table, loads it into PostgreSQL |
| `05_explore.ipynb` | Charts and correlations |
| `06_train_models.ipynb` | Linear regression, random forest and XGBoost, tested on states the model hasn't seen |
| `07_shap_and_priority.ipynb` | Which factors matter most, diabetes vs asthma, and which tracts to prioritize |

Data files aren't in the repo (see `.gitignore`). Running the notebooks downloads everything again.

## How to set up and run:

We used Python 3.14.

    python3.14 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

On a Mac, if `pyproj` or `xgboost` won't install, run `brew install proj libomp` first.

A couple of notebooks need extra setup:
- **02 (Census):** get a free API key at https://api.census.gov/data/key_signup.html, then make a file called `.env` in the main project folder with one line: `CENSUS_API_KEY=your_key_here`
- **03a (food access):** download the "2025 SNAP-authorized Retailer Access Map (SRAM) Data" ZIP from the USDA Food Access Research Atlas page, unzip it, and put `SRAM Driving Distance Data.csv` and `SRAM General Tract Characteristics Data.csv` in `data/raw/food_access/`