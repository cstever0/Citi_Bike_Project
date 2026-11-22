# Citi Bike Demand Forecasting and Station Rebalancing

**Principles of Data Science — Final Project**
**Team members:** Rand Brown and Cory Stever
**Study period:** April 1–July 31, 2025
**Study area:** 100 high-activity Citi Bike stations, selected using April–May 2025 departures.

## Project overview

This project analyzes New York City Citi Bike trip records to understand station usage patterns, predict hourly bike departures and arrivals, and demonstrate a simple forecast-guided station rebalancing strategy.

**Research question:** When and where do station bike departures and arrivals create imbalances, how accurately can those flows be forecast, and could a limited rebalancing strategy reduce shortages in a simplified simulation?

The analysis covers four consecutive months (April–July 2025). It processes monthly trip files in chunks, aggregates trips into hourly station counts, explores rider and temporal patterns, evaluates forecasting models chronologically, and compares two illustrative inventory scenarios. **The simulation is hypothetical:** trip history does not include historical dock capacities, bike inventories, unfulfilled requests, or operator transfers.

## Key results

### Forecasting (held-out July 2025)

| Prediction task | Best method | Mean absolute error (bikes per station-hour) | Comparison |
| --- | --- | ---: | --- |
| Departures | LightGBM regression | 3.957 | Hour-of-week average: 4.496 (11.99% lower error) |
| Arrivals | LightGBM regression | 3.899 | Hour-of-week average: 4.462 (approximately 12.62% lower error) |
| Net bike flow (arrivals minus departures) | Hour-of-week average | 3.932 | LightGBM-derived net flow: 4.333 |

LightGBM performs best for individual arrival and departure counts, while the simpler hour-of-week method performs best for their difference in this evaluation.

### Illustrative rebalancing (July 1, 2025)

For 100 stations, the notebook assumes **100 docks and 50 initial bikes per station**, with a maximum of **60 bikes transferred per hour**, and compares no rebalancing with a forecast-guided rule:

| Simulated outcome | No rebalancing | Forecast-guided rebalancing |
| --- | ---: | ---: |
| Missed departures | 585 | 184 |
| Rejected arrivals | 548 | 300 |
| Empty station-hours | 15 | 2 |
| Full station-hours | 69 | 36 |
| Bikes moved | 0 | 770 |

Under these assumptions, missed departures fall by **68.55%** and rejected arrivals by **45.26%**. These are **simulated differences, not verified real-world trips recovered**. The simplified model assumes instantaneous transfers, no routing constraints, and departures-before-arrivals within each hour.

## Repository layout

The expected local layout is:

```text
Citi_Bike_Project/
├── README.md
├── requirements.txt
├── .gitignore
├── .env                    # Local only; NEVER commit
├── .venv/                  # Local only
├── notebooks/
│   └── Citi_Bike_Project_Final_Organized.ipynb
├── data/
│   ├── archives/           # Downloaded monthly ZIPs; not committed
│   ├── raw/                # Extracted CSVs; not committed
│   └── processed/          # Generated Parquet data; not committed
└── results/
    ├── figures/            # Final PNG figures; optional HTML maps
    ├── evaluations/        # Generated evaluation CSVs
    └── models/             # Saved model files
```

If you name the notebook differently (for example, `Citi_Bike_Project.ipynb`), open that filename instead. The notebook detects the project root when run from either the root directory or `notebooks/`.

## Requirements

- **Python 3.11 or 3.12** recommended (the project was developed with Python 3.12 on Ubuntu under Windows Subsystem for Linux).
- Git (to clone the repository).
- A Jupyter Notebook environment, such as Visual Studio Code with the **Python** and **Jupyter** extensions, or JupyterLab.
- Sufficient available disk space and memory for several months of large CSV files. Processing is chunked but can still be resource-intensive.
- Internet access to download the original Citi Bike monthly archives.
- Optional: a CARTO API key for basemap tiles. **Forecasting and simulation do not require the key.**

The repository's `requirements.txt` contains the main dependencies, including pandas, NumPy, Matplotlib, Seaborn, LightGBM, scikit-learn, Folium, and JupyterLab. **The notebook additionally imports `python-dotenv`, which is not currently listed in the supplied requirements file.** The setup commands below install it separately. For future repository updates, add `python-dotenv` to `requirements.txt`.

## Reproduce the results on another device

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Citi_Bike_Project
```

Replace the placeholder with the actual repository URL. If the cloned directory has a different name, change into that directory instead.

### 2. Create and activate a Python virtual environment

**Ubuntu, macOS, or Windows Subsystem for Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

If Ubuntu reports that `venv` is unavailable, install the appropriate `python3-venv` package first.

**Windows PowerShell:**

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If Python 3.12 is not installed, install it first or replace `-3.12` with the version you have (preferably 3.11 or 3.12).

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
python -m pip install python-dotenv
python -m ipykernel install --user --name citibike-project --display-name "Python (Citi Bike Project)"
```

If a package installation fails, verify you have activated `.venv` and are using a supported Python version.

### 4. Download the raw data

Visit the official [Citi Bike System Data page](https://citibikenyc.com/system-data) and obtain the monthly trip-history ZIP archives for:

- **April 2025** (`202504`)
- **May 2025** (`202505`)
- **June 2025** (`202506`)
- **July 2025** (`202507`)

Place all four archives in `data/archives/`. Keep their original filenames and **do not manually combine the CSVs**. A monthly ZIP may contain multiple numbered CSV files. The notebook's initial sections extract CSV files to `data/raw/` and verify the expected columns and months.

Create the archive folder if needed:

```bash
mkdir -p data/archives data/raw data/processed results/figures results/evaluations results/models
```

On Windows PowerShell, create these directories using File Explorer or the equivalent `New-Item -ItemType Directory -Force` command.

**Data is intentionally excluded from Git:** each reproducing device must download its own copies. Do not add CSVs, ZIP archives, or processed Parquet datasets to the repository.

### 5. Configure the optional basemap securely

The notebook has an optional Folium/CARTO map section. If you wish to use CARTO basemap tiles, create a **local, untracked** `.env` file in the project root containing:

```dotenv
CARTO_API_KEY=YOUR_OWN_KEY_HERE
```

**Security warning:** Before publishing or rerunning a shared notebook, inspect the existing map cell and replace any **hard-coded key in the tile URL** with a value read from `CARTO_API_KEY`. A safe construction pattern is:

```python
CARTO_TILE_URL = (
    f"https://basemaps.cartocdn.com/rastertiles/voyager/"
    f"{{z}}/{{x}}/{{y}}.png?key={CARTO_API_KEY}"
) if CARTO_API_KEY else None
```

Never commit a real `.env`, a hard-coded secret, or notebook outputs and exported HTML that embed a key. If a key was previously exposed, revoke and replace it. The core forecasting and rebalancing analysis is independent of basemap tiles; map rendering may be incomplete without a valid key.

### 6. Open the notebook

From the repository root, either launch JupyterLab:

```bash
python -m jupyter lab
```

Then open `notebooks/Citi_Bike_Project_Final_Organized.ipynb`.

Or open the repository folder in **Visual Studio Code**, open the notebook, and select the **Python (Citi Bike Project)** kernel. Keep the notebook working directory at either the repository root or `notebooks/`; the first setup cell explicitly checks those locations.

### 7. Run every cell in order

Use **Restart Kernel and Run All**. The notebook performs the following stages:

1. Configure local directories and the April–July 2025 period.
2. Extract archives and validate the CSV inventory.
3. Aggregate hourly arrivals/departures, rider summaries, and station coordinates in chunks.
4. Select the top 100 stations **using April–May data only** and build a complete hourly panel.
5. Explore hourly, monthly, rider-category, and geographic patterns.
6. Build departure forecasts: same-hour-last-week, hour-of-week average, and LightGBM.
7. Train on **April–May**, validate on **June**, retrain on **April–June**, and evaluate on **July**.
8. Repeat forecasting for arrivals and calculate predicted net bike flow.
9. Simulate no-rebalancing and forecast-guided rebalancing for **July 1, 2025**.
10. Produce four final figures and summarize limitations and conclusions.

**Forecasting interpretation:** results are from **rolling one-hour-ahead prediction**. Lagged features may use prior observed hours in July; this is not equivalent to predicting all of July before it begins.

### 8. Inspect generated files

The notebook saves outputs to:

| Location | Contents |
| --- | --- |
| `data/processed/` | Aggregated hourly tables and July station-hour predictions (Parquet) |
| `results/models/` | Trained departure and arrival LightGBM models (`.joblib`) |
| `results/evaluations/` | Forecast comparisons, reliability measures, rebalancing results and transfer actions (CSV) |
| `results/figures/` | Exploratory figures, final PNG charts, and optional map HTML |

The **four final presentation figures** are:

```text
results/figures/final_hourly_demand.png
results/figures/final_departure_forecasting.png
results/figures/final_arrival_netflow_forecasting.png
results/figures/final_rebalancing_comparison.png
```

Exact numeric results should be reproducible with the same input files, code, and compatible package versions. Small numerical differences can occur across library versions or platforms; the notebook contains assertions and prints results for inspection.

## Methodological notes and limitations

- **Selected stations:** Only 100 high-activity stations are modeled, selected without looking ahead at June or July demand. These stations do not represent the entire Citi Bike network.
- **Short study window:** Four months are insufficient to characterize full-year seasonality.
- **Demand measurement:** Trip files represent completed recorded trips, not all attempted trips; historical stockouts cannot be directly inferred.
- **Simulation assumptions:** Uniform hypothetical dock capacity and initial inventory, departures processed before arrivals, instantaneous transfers, no geographic routing or truck travel time, and limited representation of bike flows outside selected stations.
- **Model-selection separation:** June supports model development; July provides a future-period evaluation. The project reports simple seasonal net-flow forecasting as preferable to LightGBM-derived net flow for this sample.
- **Responsible interpretation:** Stations without service do not imply absent travel demand, and simulated avoided shortages are not observed operational improvements.

## GitHub upload checklist

Before running `git add` or publishing:

1. Make sure `.gitignore` excludes `.venv/`, `.env` and `.env.*` (except an optional key-free `.env.example`), `data/archives/`, `data/raw/`, `data/processed/`, notebook checkpoints, model files, and sensitive generated HTML.
2. **Search the notebook's source and saved outputs for credentials**; the existing optional map code must be checked for a hard-coded key before uploading.
3. Do not publish a key-bearing notebook, `.env`, or exported map HTML. Clear affected notebook outputs and rotate any exposed key.
4. Consider including the four final PNG plots in GitHub as project evidence, while excluding large datasets and models.
5. Use `git status --short` and `git ls-files` to review what will be committed. `.gitignore` alone cannot remove secrets from files that were previously committed.

## Data attribution

- [Citi Bike System Data](https://citibikenyc.com/system-data) — source of monthly ride history.
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright) and [CARTO attribution](https://carto.com/attribution/) — optional background map providers.

## Project conclusion

The project demonstrates an end-to-end data science workflow using real bike-share trip records: scalable preparation, exploratory analysis, chronological forecasting, and a transparent operational simulation. LightGBM improves predictions of hourly departures and arrivals on the July test period; a simpler historical hour-of-week model better estimates net bike flow. The hypothetical rebalancing scenario illustrates how forecasts could inform operations, while showing why stronger real-world conclusions require observed station inventories, capacities, and operational records.
