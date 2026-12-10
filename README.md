# Citi Bike Demand Forecasting and Station Rebalancing

**Principles of Data Science — Final Project**  
**Team members:** Rand Brown and Cory Stever  
**Study period:** April 1–July 31, 2025  
**Study area:** 100 high-activity New York City Citi Bike stations, selected using April–May departures only.

## Project overview

This project analyzes historical Citi Bike trip records to understand station usage, forecast hourly bicycle departures and arrivals, estimate net bike flow, and evaluate forecast-guided bicycle redistribution in a simplified operational simulation.

**Research question:** When and where do station bike departures and arrivals create imbalances, how accurately can those flows be forecast, and could a limited rebalancing strategy reduce shortages in a simplified simulation?

The final notebook, `Citi_Bike_Project_Optimized.ipynb`, contains 52 executable code cells. It uses scikit-learn Random Forest regression with systematic randomized hyperparameter selection, not a separately trained static-configuration forest or LightGBM. Two historical forecasting baselines remain for comparison.

## Forecasting methodology

| Method | How it works |
| --- | --- |
| Same Hour Last Week | Uses the observed count for the same station 168 hours earlier. |
| Hour-of-Week Average | Uses historical average counts grouped by station, weekday and hour, estimated from the applicable training period. |
| Optimized Random Forest | Averages predictions from decision trees trained on station identity, calendar variables, historical lags and rolling averages. Hyperparameters are selected independently for arrivals and departures. |

The Random Forest uses 16 raw predictors: station identity, seven calendar/cyclical features, five lags (1, 2, 24, 48 and 168 hours), and three rolling averages (3, 24 and 168 hours). Station identifiers are one-hot encoded; rolling averages exclude the current target hour. Predictions of counts are clipped at zero. Net flow is calculated as predicted arrivals minus predicted departures for each method; no separate net-flow forest is fitted.

### Chronological evaluation

| Period | Purpose | Feature-ready station-hours |
| --- | --- | ---: |
| April–May 2025 | Train candidate configurations | 129,600 |
| June 2025 | Validate candidates and select hyperparameters | 72,000 |
| April–June 2025 | Refit each selected final forest | 201,600 |
| July 2025 | Evaluate final forecasts | 74,400 |

The complete hourly panel contains 292,800 observations; the first 168 hours per station are removed from the feature-ready panel because insufficient history is available. Forecasts are rolling one-hour-ahead predictions: earlier observed July activity may be used as historical input, but July is not used to fit forests or select their hyperparameters. July was examined in a previous project version, so this is a retrospective evaluation rather than an entirely untouched independent benchmark.

### Systematic hyperparameter optimization

Cells 22A and 28A use scikit-learn `ParameterSampler` to evaluate 15 distinct configurations per target from 320 possible combinations. Each candidate is trained on April–May and ranked by June Mean Absolute Error (MAE). The search seed is 42; the forest seed is also 42 and `n_jobs=-1` permits parallel tree fitting.

| Hyperparameter | Search values | Selected departures | Selected arrivals |
| --- | --- | ---: | ---: |
| `n_estimators` | 50, 100, 150, 200 | 200 | 200 |
| `max_depth` | 10, 14, 18, 22, 26 | 18 | 18 |
| `min_samples_leaf` | 2, 4, 6, 8 | 8 | 8 |
| `max_features` | 0.4, 0.6, 0.8, 1.0 | 0.4 | 0.4 |

Both searches selected the same configuration in the recorded run. June MAE was 4.0198 for departures and 3.9070 for arrivals. The recorded search times were approximately 11.1 and 11.0 minutes, respectively (22.1 minutes combined), excluding other notebook stages. Runtime varies with hardware. The finite search does not guarantee a global optimum.

## Key results

### July 2025 forecasting

MAE is measured in bicycles per station-hour; lower is better. The following values are from the final notebook's saved execution outputs.

| Forecasting method | Departure MAE | Arrival MAE | Net flow MAE |
| --- | ---: | ---: | ---: |
| Same Hour Last Week | 5.7159 | 5.5581 | 5.1736 |
| Hour-of-Week Average | 4.4959 | 4.4619 | **3.9315** |
| Optimized Random Forest | **3.9765** | **3.8484** | 4.2878 |

Random Forest reduces departure and arrival MAE by approximately 11.55% and 13.75%, respectively, relative to the Hour-of-Week Average. The seasonal average nevertheless achieves the lowest net-flow MAE. Errors in the two component forecasts can cancel or compound when their difference is calculated.

### Illustrative rebalancing (July 1, 2025)

The simulation assumes 100 docks, 50 initial bicycles per station, a target inventory range of 25–75 bicycles, and a network-wide budget of 60 bicycle transfers per hour. The same assumptions and observed traffic are used for all three scenarios.

| Simulated metric | No rebalancing | Hour-of-Week Average | Optimized Random Forest |
| --- | ---: | ---: | ---: |
| Missed departures | 585 | 184 | 207 |
| Rejected arrivals | 548 | 300 | 309 |
| Empty station-hours | 15 | 2 | 2 |
| Full station-hours | 69 | 36 | 39 |
| Bicycles moved | 0 | 770 | 826 |
| Total service failures | 1,133 | 484 | 516 |
| Total service failure reduction | 0% | 57.28% | 54.46% |
| Failures avoided per bicycle moved | — | 0.8429 | 0.7470 |

Total service failures are missed departures plus rejected arrivals. Transfer efficiency is the number of service failures avoided relative to no rebalancing divided by the number of bicycles moved.

The Hour-of-Week strategy reduces simulated missed departures by 68.55% and rejected arrivals by 45.26%. These are hypothetical differences, not verified real-world trips recovered.

### Final model selection

Cell 46 selects the lowest July MAE for each forecasting target and the lowest total service failures among the simulated scenarios. It saves `final_model_selection.csv`. In the recorded run, Random Forest wins arrivals and departures, and Hour-of-Week Average wins net flow and rebalancing.

**Implementation distinction:** Same Hour Last Week is included in forecasting comparisons but is not simulated as a separate rebalancing policy in this notebook. The largest-imbalance analysis, original two-scenario simulation/chart, and interactive rebalancing map retain the seasonal reference policy; they do not automatically switch to the winner reported by Cell 46. The expanded comparison evaluates both seasonal and optimized Random Forest guidance.

## Repository layout

```text
Citi_Bike_Project/
├── README.md
├── requirements.txt          # If supplied
├── .gitignore
├── .env                      # Local only; never commit
├── .venv/                    # Local virtual environment
├── notebooks/
│   └── Citi_Bike_Project_Optimized.ipynb
├── data/
│   ├── archives/             # Four downloaded monthly ZIPs
│   ├── raw/                  # Extracted CSV files
│   └── processed/            # Generated Parquet datasets
└── results/
    ├── figures/              # PNG figures and interactive HTML maps
    ├── evaluations/          # CSV/JSON experimental results
    └── models/               # Two fitted Random Forest models
```

Use the final notebook, not earlier static-forest or LightGBM versions. If the downloaded notebook has a suffix such as `(1)`, rename it to the canonical filename above or open its actual filename. The notebook can run with its working directory at the project root or `notebooks/`, provided the expected `data/` directory exists.

## Reproduce the project on your own machine

### 1. Prerequisites and obtain the project

- Python 3.12 recommended (Python 3.11 may also work with compatible dependencies).
- Git, or a downloaded repository ZIP.
- JupyterLab or Visual Studio Code with the Python and Jupyter extensions.
- Internet access to obtain the monthly data and install packages.
- Sufficient disk space for compressed archives, several gigabytes of extracted CSVs, generated data and models; allow additional free space for the environment and outputs.
- Sufficient RAM and CPU resources for chunked aggregation and Random Forest training. The notebook uses all available cores for forest fitting.
- Optional personal CARTO API key for complete interactive map reproduction.

Clone the repository using its actual GitHub URL (copy it from the repository's **Code** menu), or extract a downloaded repository ZIP. The repository URL was not provided with this README.

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Citi_Bike_Project
```

Replace the placeholder before running the command. If the directory has a different name, change into that directory instead. The remaining commands must be run from the project root.

### 2. Create the expected folders and virtual environment

**macOS, Ubuntu/Linux or Windows Subsystem for Linux (WSL):**

```bash
mkdir -p notebooks data/archives data/raw data/processed results/figures results/evaluations results/models
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

If necessary, use `python3.12` instead of `python3` to select Python 3.12. On Ubuntu, install the appropriate Python `venv` package if virtual environment creation fails.

**Windows PowerShell (native Windows):**

```powershell
New-Item -ItemType Directory -Force -Path notebooks,data/archives,data/raw,data/processed,results/figures,results/evaluations,results/models
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If PowerShell blocks activation, use the environment's interpreter directly (`.\.venv\Scripts\python.exe`) in place of `python` in subsequent commands. Install Python 3.12 first if the `py -3.12` command is unavailable.

Place the final notebook in `notebooks/` if it is not already there.

### 3. Install the dependencies and register the Jupyter kernel

The final notebook needs the following Python packages, including a Parquet engine. LightGBM is not required. Because the repository's current `requirements.txt` was not supplied for inspection, the following standalone command does not depend on that file:

```bash
python -m pip install numpy pandas pyarrow matplotlib seaborn scikit-learn joblib folium python-dotenv ipython ipykernel jupyterlab
python -m ipykernel install --user --name citibike-project --display-name "Python (Citi Bike Project)"
python -m pip check
```

If a maintained `requirements.txt` is present, verify that it includes these dependencies and use its compatible version pins for closer reproducibility. From an activated environment, `python -m pip install -r requirements.txt` installs that file's dependencies. The supplied notebook does not record exact package versions, so bit-for-bit reproduction across environments is not guaranteed.

Verify the core imports before processing the data:

```bash
python -c "import numpy, pandas, pyarrow, matplotlib, seaborn, sklearn, joblib, folium, dotenv; print('Dependencies available')"
```

Record your resolved environment for future reproduction:

```bash
python -m pip freeze > requirements-reproduced.txt
```

The project maintainer can generate and publish a tested dependency lock from the original successful environment; the newly generated file above describes your own installation.

### 4. Download the original Citi Bike data

Visit the official [Citi Bike System Data page](https://citibikenyc.com/system-data) and download the NYC monthly trip-history archives listed below. Do not substitute Jersey City archives or annual combined datasets.

| Month | Expected archive filename |
| --- | --- |
| April 2025 | `202504-citibike-tripdata.zip` |
| May 2025 | `202505-citibike-tripdata.zip` |
| June 2025 | `202506-citibike-tripdata.zip` |
| July 2025 | `202507-citibike-tripdata.zip` |

Place the four ZIP files directly inside `data/archives/`. Keep their original filenames and do not manually combine their CSV files.

The notebook extracts CSV files into `data/raw/` and validates the source inventory. The recorded run found 19 CSV files (4 April, 5 each for May, June and July). Cell 2 skips matching existing files and rejects conflicting or repeated filenames; if extraction conflicts occur, review the raw directory or move it aside and extract again from the original ZIPs.

The raw and processed datasets are intended to be generated locally, rather than committed to Git.

### 5. Configure maps (optional for the core analysis)

For complete map reproduction, create an untracked `.env` file in the project root using your own authorized CARTO API key:

```dotenv
CARTO_API_KEY=YOUR_OWN_KEY_HERE
```

The final notebook reads this variable using `python-dotenv`. Cells 15 and 16 can run without the key but may display station markers without background tiles. **Cell 45 explicitly raises an error when the key is absent.** To reproduce the full notebook without CARTO access, run through Cell 44, skip Cell 45, and execute Cell 46 manually. All forecasting, model saving, operational comparisons and PNG figures can be reproduced without that key.

Do not commit `.env`, embed credentials in source code, or distribute notebook outputs/exported HTML that contain tile access keys. Clear affected outputs before publishing; rotate any previously exposed credentials.

### 6. Open and execute the notebook

From the project root with the virtual environment active:

```bash
python -m jupyter lab
```

Open `notebooks/Citi_Bike_Project_Optimized.ipynb` and select **Python (Citi Bike Project)** as the kernel. Alternatively, open the project folder in Visual Studio Code, open the notebook, and select the same kernel.

With a configured CARTO key, choose **Restart Kernel and Run All Cells**. Without a key, execute the notebook in order through Cell 44, skip Cell 45, and run Cell 46. Do not run the final summary against stale CSVs from an earlier notebook version. If reusing an existing project, back up older generated artifacts and use a clean results directory for the final run.

The full analysis includes two 15-candidate randomized searches, so allow sufficient time for extraction, aggregation, training and figure generation. Do not interrupt the searches simply because they take several minutes.

For a quick development-only check, `SEARCH_TRIALS` in Cell 22A can be reduced; this changes the experiment and may change the selected parameters. Restore it to **15** and rerun from Cell 22A onward to reproduce the reported search design.

### 7. Notebook execution guide

| Cells | Stage |
| --- | --- |
| 1–7 | Configure paths, validate archives, aggregate records, select stations and create hourly panel |
| 8–16 | Exploratory analysis and station maps |
| 17–20 | Historical departure forecasting baselines and MAE/reliability |
| 21–22A | Departure features, configurable forest pipeline and randomized search |
| 23–26 | June comparison, final departure refit and July evaluation |
| 27–28A | Arrival feature preparation and independent randomized search |
| 29–31 | Arrival validation, final refit and July evaluation |
| 32–34 (including 32A) | Net flow, forecasting summary, reliability and largest predicted imbalances |
| 35–38A | Simulation configuration, seasonal and optimized forest comparisons, operational efficiency |
| 39–44 (including 43A) | Final charts and verification of five PNG figures |
| 45 | Interactive seasonal rebalancing map (requires CARTO key) |
| 46 | Final measured results and automatic summary model selection |

### 8. Inspect the generated outputs

| Directory | Contents |
| --- | --- |
| `data/processed/` | Hourly traffic, station metadata, complete selected-station panel and July net-flow predictions (`.parquet`) |
| `results/models/` | `citibike_departure_random_forest.joblib`, `citibike_arrival_random_forest.joblib` |
| `results/evaluations/` | Search trials, selected settings, validation and July metrics, simulation results and transfer actions |
| `results/figures/` | Exploratory charts, five final presentation PNGs and interactive HTML maps |

Key reproducibility artifacts:

```text
results/evaluations/
├── departures_hyperparameter_search.csv
├── departures_best_hyperparameters.json
├── arrivals_hyperparameter_search.csv
├── arrivals_best_hyperparameters.json
├── selected_random_forest_hyperparameters.csv
├── july_forecasting_summary.csv
├── july2025_final_model_comparison.csv
├── july_arrival_model_comparison.csv
├── july_net_flow_reliability.csv
├── expanded_rebalancing_comparison.csv
├── expanded_rebalancing_benefits.csv
├── optimized_rf_rebalanced_hourly.csv
├── optimized_rf_transfer_actions.csv
└── final_model_selection.csv
```

Final presentation figures (Cell 44 verifies all five):

```text
results/figures/final_hourly_demand.png
results/figures/final_departure_forecasting.png
results/figures/final_arrival_netflow_forecasting.png
results/figures/final_rebalancing_comparison.png
results/figures/expanded_rebalancing_comparison.png
```

The optional final map is `results/figures/citibike_rebalancing_time_slider_july01.html`. Open it locally in a browser; avoid sharing credential-bearing HTML.

### 9. Verify reproduction

Compare your outputs with the tables above and check:

- Cell 3 finds all four months and 19 compatible CSVs.
- Cell 7 produces 292,800 station-hours for 100 stations.
- Cells 22A and 28A each evaluate 15 trials and save CSV/JSON results.
- Cells 24 and 30 each refit on 201,600 rows and reserve 74,400 July rows.
- Cell 32A produces three forecasting rows and the selected hyperparameters.
- Cells 37A and 38A produce three operational scenarios and their benefits.
- Cell 44 reports all five figures exist.
- Cell 46 writes the final model selection.

From the project root, inspect the key files with a cross-platform command:

```bash
python -c "import pandas as pd; from pathlib import Path; p=Path('results/evaluations'); print(pd.read_csv(p/'july_forecasting_summary.csv').to_string(index=False)); print(pd.read_csv(p/'expanded_rebalancing_benefits.csv').to_string(index=False)); print(pd.read_csv(p/'final_model_selection.csv').to_string(index=False))"
```

Use identical source data and compatible dependency versions. Minor numerical differences and different runtimes may occur across environments. If the selected model changes, report the new measured results rather than forcing the recorded winner.

## Methodological notes and limitations

- The 100 stations are selected by April–May activity; they do not represent the entire network.
- Four months cannot establish annual seasonality.
- Historical trip files represent completed rides rather than all attempted trips or real historical stockouts.
- The one-hour-ahead forecasts assume preceding observed activity is available.
- Hyperparameter optimization samples 15 of 320 possible combinations per target; no global optimum or statistical significance is established.
- July is excluded from forest fitting and tuning but was previously examined. The revised evaluation and model/policy rankings are retrospective.
- The simulation covers one historical day and assumes uniform capacity and starting inventory, instantaneous transfers, departures before arrivals, no truck routing or labor costs, and limited coverage of flows outside the selected stations.
- Forecast accuracy and operational performance are distinct objectives. The final summary selects winners separately; the map remains a seasonal reference demonstration.
- Map error scales based on June MAE are not calibrated prediction intervals.

## GitHub publication checklist

Keep local secrets and bulky generated artifacts out of version control. Suggested `.gitignore` entries:

```gitignore
.venv/
.env
.env.*
!.env.example
.ipynb_checkpoints/
__pycache__/
data/archives/
data/raw/
data/processed/
results/models/
results/figures/*.html
```

Consider publishing non-sensitive evaluation CSV/JSON files and the five final PNG figures as evidence. Review notebook source and saved outputs for embedded credentials, especially map HTML. Clear credential-bearing outputs before publishing. Check `git status --short` and `git ls-files`; ignoring a file does not remove it from prior commits.

## Data attribution

- [Citi Bike System Data](https://citibikenyc.com/system-data) — monthly ride history.
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright) and [CARTO attribution](https://carto.com/attribution/) — background map providers.

## Conclusion

This project demonstrates an end-to-end reproducible workflow using real bicycle-sharing trip records, historical forecasting baselines, feature-engineered Random Forest regression, systematic hyperparameter optimization and operational simulation. The selected Random Forest achieves the strongest individual arrival and departure forecasts in the recorded July comparison, while the Hour-of-Week Average achieves the strongest net-flow forecasting and simulated rebalancing outcomes. The findings support objective-specific model selection rather than assuming greater model complexity always yields better operational decisions. Independent future evaluation and real inventory, capacity and transfer data are needed for stronger deployment conclusions.
