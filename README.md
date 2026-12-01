# Predicting-Chronic-Disease-Risk-from-Social-and-Environmental-Factors

**By:** Maruah Abedin and Steven Gaitan 

## Research questions: 
- **Question 1:** Which social and environmental factors best predict diabetes and asthma rates across U.S. census tracts (neighborhoods of about 4,000 people)? 
- **Question 2:** Do the drivers differ between the two diseases? 
- **Question 3:** Which tracts should be prioritized for help?

## Data sources:

| Source | What we use | Geography |
|---|---|---|
| CDC PLACES (2025 release, 2023 BRFSS) | Adult diabetes and current asthma prevalence | 2020 census tract |
| Census ACS 5-year | Income, poverty, insurance, unemployment, housing | 2020 census tract |
| EPA air quality | Average PM2.5 and ozone | Census tract |
| USDA Food Access Research Atlas | Supermarket access, low-income/low-access flags | 2010 census tract |
| HRSA Health Professional Shortage Areas | Primary care shortage designation | County, tract or service area |
| EPA Smart Location Database | Walkability, transit access | 2010 block group |

## Pipeline:

Run the notebooks in order. Each one saves its output to `data/` for the next.

| Notebook | Purpose |
|---|---|
| `01_download_places.ipynb` | Download diabetes and asthma rates for every census tract from the CDC API |
| `02_download_census.ipynb` | Download ACS social and economic features |
| `03_download_other_sources.ipynb` | Download food access, doctor shortage, air quality and walkability data |
| `04_clean_and_merge.ipynb` | Convert boundaries to 2020 tracts, handle missing values, merge, load into PostgreSQL |
| `05_explore.ipynb` | Distributions and correlations |
| `06_train_models.ipynb` | Linear regression, random forest, XGBoost with state-grouped cross-validation |
| `07_shap_and_priority.ipynb` | SHAP feature importance, diabetes vs asthma comparison, priority tracts |

Data files are not committed (see `.gitignore`); running the notebooks recreates them.

## How to set up and run:

Requires Python 3.14.

    python3.14 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

macOS: if `pyproj` or `xgboost` fails to install, run `brew install proj libomp` first.
