# Predicting Chronic Disease Risk from Social and Environmental Factors

**By:** Maruah Abedin and Steven Gaitan

## Research questions:
- **Question 1:** Which social and environmental factors best predict diabetes and asthma rates across U.S. census tracts (neighborhoods of about 4,000 people)?
- **Question 2:** Do the drivers differ between the two diseases?
- **Question 3:** Which tracts should be prioritized for help? / Which tracts have higher diabetes rates than their conditions would predict?

## Data sources:

| Source | What we use | Geography |
|---|---|---|
| CDC PLACES (2025 release, 2023 BRFSS) | Adult diabetes and current asthma rates | 2020 census tract |
| Census ACS 5-year (2020-2024) | Income, poverty, insurance, unemployment, car access, housing costs, education, age, race | 2020 census tract |
| USDA Food Access Research Atlas (2025 SRAM) | Driving distance to SNAP stores, low-access flag | 2020 census tract |
| HRSA Health Professional Shortage Areas | Primary care shortage areas | County, tract or service area |
| EPA Smart Location Database | Walkability, transit access | 2010 block group |
| EPA air quality | PM2.5 and ozone | Census tract |

### Updated data sources:
| Source | What we use | Geography |
|---|---|---|
| CDC PLACES (2025 release, 2023 BRFSS) | Adult diabetes and current asthma rates | 2020 census tract |
| Census ACS 5-year (2020-2024) | Income, poverty, insurance, unemployment, car access, housing costs, education, age, race | 2020 census tract |
| USDA Food Access Research Atlas (2025 SRAM) | Driving distance to SNAP stores, low-access flag | 2020 census tract |
| HRSA Health Professional Shortage Areas | Primary care shortage areas active in 2023 (strict and broad definitions) | Tract and whole-county designations |
| EPA Smart Location Database | Walkability index (population-weighted from block groups) | 2010 block groups, aggregated to 2010 tracts |
| CDC Tracking Network (EPA-based estimates) | Annual average PM2.5 and ozone for 2022 | 2020 census tract |

## Pipeline:

Run the notebooks in order. Each one saves its output to `data/processed/` for the next one.

| Notebook | What it does |
|---|---|
| `01_download_places.ipynb` | Pulls diabetes and asthma rates for every tract from the CDC API |
| `02_download_census.ipynb` | Pulls Census data and turns the counts into percentages |
| `03a_food_access.ipynb` | Food access (USDA) |
| `03b_hrsa.ipynb` | Doctor shortage areas (HRSA) |
| `03c_smart_location.ipynb` | Walkability (EPA) |
| `03d_air_quality.ipynb` | Air quality (CDC Tracking Network, from EPA data) |
| `04_clean_and_merge.ipynb` | Fixes ID mismatches and merges PLACES, Census and food access into `merged_tracts.csv` |
| `04b_add_sources.ipynb` | Adds air quality, HRSA and walkability to make `merged_tracts_full.csv` |
| `05_explore.ipynb` | Charts and correlations |
| `06_train_models.ipynb` | Mean baseline, linear regression and random forest, tested on states the model hasn't seen |
| `07_ablation_shap.ipynb` | Three feature sets, SHAP for both diseases, priority tracts, and the HPSA, walkability, food access and gradient boosting experiments |

## Quick start (no API key needed):

The processed data files in `data/processed/` are included in the repo. To reproduce the results without downloading anything, run notebooks `04b`, `05`, `06` and `07`.

Notebooks 01 to 03d download and clean the raw data. You only need them to rebuild the processed files from scratch.

Outputs (tables and figures) are saved to `results/`.

## How to set up and run:

We tested this on Python 3.11 and 3.14.

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

## Rebuilding the data from scratch:

- **01 (PLACES) and 03d (air quality):** no setup needed. Both use public APIs.
- **02 (Census):** get a free API key at https://api.census.gov/data/key_signup.html, then make a file called `.env` in the main project folder with one line: `CENSUS_API_KEY=your_key_here`
- **03a (food access):** download the "2025 SNAP-authorized Retailer Access Map (SRAM) Data" ZIP from the USDA Food Access Research Atlas page, unzip it, and put `SRAM Driving Distance Data.csv` and `SRAM General Tract Characteristics Data.csv` in `data/raw/food_access/`
- **03b (HRSA) and 03c (Smart Location):** [fill in: which files you downloaded, from where, and which folder under `data/raw/` they go in]