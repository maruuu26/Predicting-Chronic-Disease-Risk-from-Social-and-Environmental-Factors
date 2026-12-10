# Predicting Chronic Disease Risk from Social and Environmental Factors

**By:** Maruah Abedin and Steven Gaitan

CS 439 Introduction to Data Science, Fall 2026

## Research questions
- **Question 1:** Which social and environmental factors best predict diabetes and asthma rates across U.S. census tracts (neighborhoods of about 4,000 people)?
- **Question 2:** Do the drivers differ between the two diseases?
- **Question 3:** Which tracts have higher rates than their conditions would predict, and so deserve a closer look?

**Scope:** the 50 states and DC, minus Alaska and Hawaii (which are not in the final table). The final modeling table has 78,199 tracts.

## Data sources

| Source | What we use | Geography |
|---|---|---|
| CDC PLACES (2025 release, 2023 BRFSS) | Adult diabetes and current asthma rates | 2020 census tract |
| Census ACS 5-year (2020-2024) | Income, poverty, insurance, unemployment, car access, housing costs, education, age, race | 2020 census tract |
| USDA Food Access Research Atlas (2025 SRAM) | Driving distance to SNAP stores, low-access flag | 2020 census tract |
| HRSA Health Professional Shortage Areas | Primary care shortage areas active in 2023 (strict and broad definitions) | Tract and whole-county designations |
| EPA Smart Location Database | Walkability index (population-weighted from block groups) | 2010 block groups, aggregated to 2010 tracts, then converted to 2020 tracts |
| CDC Tracking Network (EPA-based estimates) | Annual average PM2.5 and ozone for 2022 | 2020 census tract |

## Pipeline

Each notebook saves its output to `data/processed/` or `results/` for the next one.

| Notebook | What it does |
|---|---|
| `01_download_places.ipynb` | Pulls diabetes and asthma rates for every tract from the CDC API |
| `02_download_census.ipynb` | Pulls Census data and turns the counts into percentages |
| `03a_food_access.ipynb` | Cleans USDA food access data and tests alternative ways to measure it |
| `03b_hrsa.ipynb` | Builds doctor shortage area flags (HRSA) and tests alternative definitions |
| `03c_smart_location.ipynb` | Builds the walkability index (EPA) and tests alternative versions |
| `03d_air_quality.ipynb` | Cleans air quality data (CDC Tracking Network) and tests alternative versions |
| `04_clean_and_merge.ipynb` | Fixes ID mismatches, converts 2010 tracts to 2020, and merges all six sources into `merged_tracts.csv` |
| `05_explore.ipynb` | Charts and correlations |
| `06_train_models.ipynb` | Linear regression, Lasso, random forest and XGBoost, tested on states the model has not seen. Also compares random and state-grouped splits, feature sets and tuning |
| `07_ablation_shap.ipynb` | Mean baseline, ablation of the CDC's own inputs, feature groups on their own, SHAP and SHAP stability, priority tracts, and error analysis |
| `08_classify_high_risk.ipynb` | Classifies the top 20% of tracts as high risk (logistic regression, Naive Bayes, random forest) |

## Quick start (no API key needed)

The processed data files in `data/processed/` are included in the repo. To reproduce the results without downloading anything, run notebooks `05`, `06`, `07` and `08` in order. Notebook `04` rebuilds the merged table from the processed files, but it needs an internet connection the first time, to download a Census file that links 2010 tracts to 2020 tracts. Notebooks 06 and 07 take several minutes to run.

Notebooks 01 to 03d download and clean the raw data. You only need them to rebuild the processed files from scratch.

The "Alternatives tried" sections at the bottom of 03a to 03d use the merged table from notebook 04, so run 04 before rerunning those sections.

Tables and figures are saved to `results/` and `figures/`.

## How to set up and run

We tested this on Python 3.11 and 3.14. Download the repo (green **Code** button > **Download ZIP**, then unzip) or clone it:

    git clone https://github.com/maruuu26/Predicting-Chronic-Disease-Risk-from-Social-and-Environmental-Factors.git
    cd Predicting-Chronic-Disease-Risk-from-Social-and-Environmental-Factors

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

The notebooks use relative paths, so start Jupyter from the main project folder and run each notebook from inside `notebooks/`.

Then open the `notebooks/` folder and run 05, 06, 07 and 08 in order (see Quick start).

## Rebuilding the data from scratch

- **01 (PLACES) and 03d (air quality):** no setup needed. Both download their data automatically from the CDC's open data portal.
- **02 (Census):** get a free API key at https://api.census.gov/data/key_signup.html, then make a file called `.env` in the main project folder with one line: `CENSUS_API_KEY=your_key_here`
- **03a (food access):** download the "2025 SNAP-authorized Retailer Access Map (SRAM) Data" ZIP from the USDA Food Access Research Atlas page, unzip it, and put the CSV files (`SRAM Driving Distance Data.csv`, `SRAM Straight Line Distance Data.csv` and `SRAM General Tract Characteristics Data.csv`) in `data/raw/food_access/`
- **03b (HRSA):** go to the HRSA Data Warehouse download page (https://data.hrsa.gov/data/download), download the "Primary Care Health Professional Shortage Areas" CSV (`BCD_HPSA_FCT_DET_PC.csv`) and put it in `data/raw/hrsa/`. The metadata file `HPSA_DATAMART_METADATA.XLSX` goes in `data/raw/hrsa/docs/` (optional, for reference).
- **03c (Smart Location):** download the EPA Smart Location Database Version 3.0 CSV (`EPA_SmartLocationDatabase_V3_Jan_2021_Final.csv`) from the EPA Smart Location Database page (https://www.epa.gov/smartgrowth/smart-location-database-technical-documentation-and-user-guide) and put it in `data/raw/smart_location/`. The user guide PDF goes in `data/raw/smart_location/docs/` (optional).
- **04:** the file `data/raw/tract_2010_to_2020.txt` is downloaded automatically from the Census Bureau.

## Notes
- The CDC PLACES rates are model-based estimates, built partly from age, race and education. Notebook 07 tests how much our scores depend on those inputs.
- Do not commit the `.env` file. It is listed in `.gitignore`.