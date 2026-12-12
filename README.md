# Dhaka AQI Forecasting

## Project Overview

This repository contains the research code and dataset used in the study:

**Incremental Value of Meteorological Predictors for Next-Day Air Quality Index Forecasting in Dhaka from Open CAMS Model Data.**

The study evaluates whether meteorological predictors provide additional predictive value beyond historical pollutant information for next-day daily Air Quality Index (AQI) forecasting in Dhaka, Bangladesh, using daily data from 2023 to 2025.

The analysis uses model-derived air quality and meteorological fields rather than direct ground-monitor or weather-station observations. It focuses on the incremental contribution of meteorological predictors and evaluates forecasting performance through chronological validation, testing, and robustness analyses.

## Research Objectives

- Evaluate the incremental predictive value of meteorological predictors.
- Compare pollutant-only and pollutant-plus-meteorological feature sets.
- Assess forecasting performance using chronological evaluation.
- Examine model robustness, seasonal variation, and changes in the data regime.
- Evaluate the statistical significance and practical relevance of meteorological improvements.

## Feature Scenarios

- **S1:** Historical pollutant features (AQI, PM2.5, and PM10) with lags 0, 1, and 2.
- **S2:** S1 features plus meteorological variables (temperature, rainfall, and maximum wind speed) with lags 0, 1, and 2.

## Models

The study evaluates four forecasting models:

- Random Forest
- XGBoost
- LightGBM
- Linear Autoregressive Model (ARX)

Baseline methods include:

- Persistence
- Mean of the last three days
- Exponentially Weighted Moving Average (EWMA)
- Monthly climatology

## Data Source

The dataset was obtained from:

Karim, R. (2026). *Bangladesh 64 Districts Daily Climate and Air Quality (AQI) Dataset (2023–2025)*, Version 1. Mendeley Data. https://doi.org/10.17632/rd5cdx9shp.1

The original dataset contains daily climate and air quality data for 64 districts in Bangladesh. This study uses the Dhaka district CSV file provided in the `data/` directory.

The air quality fields are derived from Copernicus Atmosphere Monitoring Service (CAMS) model data, while meteorological variables are obtained from reanalysis and model-derived fields provided through Open-Meteo.

These data represent model-derived products rather than direct ground-monitor or weather-station observations.

The dataset is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

## Data and Evaluation

The study uses daily data covering 1 January 2023 to 31 December 2025.

Chronological data splitting:

- **Training:** 4 January 2023 – 30 June 2024 (544 samples)
- **Validation:** 1 July 2024 – 31 December 2024 (184 samples)
- **Testing:** 1 January 2025 – 31 December 2025 (365 samples)

Forecasting performance is evaluated using MAE, RMSE, R², and forecast bias.

Additional statistical evaluations and robustness analyses include:

- Diebold–Mariano (DM) tests.
- Clark–West adjusted MSPE test for nested linear models.
- Paired moving-block bootstrap.
- Random seed stability analysis.
- Identical-hyperparameter feature ablation.
- Expanding-window rolling-origin evaluation.
- Seasonal performance and bootstrap interval analysis.
- Meteorological and pollutant lag sensitivity.
- Grouped permutation importance.
- AQI reconstruction diagnostics.
- AQI category evaluation, including accuracy, Probability of Detection (POD), and False-Alarm Rate (FAR).
- CAMS data-regime sensitivity analysis.
- LightGBM hyperparameter sensitivity analysis.
- Bias correction and recency-weighting experiments.

## Repository Contents

- `Analysis_AQI_Dhaka.ipynb`: Main research notebook containing the complete data processing, feature engineering, model development, hyperparameter tuning, statistical evaluation, robustness analyses, and figure generation workflow.
- `data/Dhaka_Climate_AQI_Data.csv`: Dhaka district dataset used in the analysis.
- `requirements.txt`: Pinned Python package dependencies.
- `README.md`: Project documentation.

## Software Environment

The main Google Colab analysis environment reported:

- Python 3.13.18
- pandas 2.2.3
- NumPy 2.4.6
- scikit-learn 1.6.1
- XGBoost 3.4.1
- LightGBM 4.6.0
- SciPy 1.18.1
- Matplotlib 3.11.2

The `requirements.txt` file specifies the package versions used in the independent local execution environment.

The notebook was also executed in an independent local environment, and the numerical results were consistent with the main analysis.

## How to Run

The analysis notebook can be accessed and executed using Google Colab.

1. Open `Analysis_AQI_Dhaka.ipynb` from this GitHub repository using Google Colab.
2. Ensure that the notebook has internet access.
3. Install the required dependencies using:

   ```python
   %pip install -r https://raw.githubusercontent.com/putriikrima2/Dhaka-AQI-Forecasting/main/requirements.txt
   ```

4. If required, restart the runtime after installing dependencies.
5. Run the notebook cells sequentially, starting from the setup section.

The notebook retrieves the dataset directly from the GitHub repository through its raw file URL:

`https://raw.githubusercontent.com/putriikrima2/Dhaka-AQI-Forecasting/main/data/Dhaka_Climate_AQI_Data.csv`

Therefore, manual dataset uploading is not required when the repository and dataset are publicly accessible.

## Reproducibility

The repository provides the research notebook, source dataset, and pinned package dependencies to support reproducibility.

The notebook includes data preprocessing, feature engineering, model development, hyperparameter tuning, statistical evaluation, robustness checks, additional statistical analyses, and figure generation.

The statistical analyses include DM tests, the Clark–West adjusted MSPE test, paired moving-block bootstrap, rolling-origin evaluation, seasonal analysis, and sensitivity assessments.

An independent execution was performed using a local environment with the dependencies specified in `requirements.txt`. The numerical results were consistent with those obtained from the main analysis environment.

The original dataset is also publicly available through its Mendeley Data source.

A tagged release of the research code will be archived through Zenodo to provide a permanent, version-specific research-code record and DOI.

## Code Availability

The research code and dataset used in this study are publicly available at:

https://github.com/putriikrima2/Dhaka-AQI-Forecasting

**Archived release DOI:** To be added after the Zenodo release is published.
