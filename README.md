# nova-statistics

Term project for the Statistical Data Analysis course: *How Well Do Nutrient Profiles Separate NOVA Processing Groups? A Statistical Analysis of Open Food Facts*.

The project uses classical statistical methods to measure how well 8 nutrient values per 100 g separate the 4 NOVA food processing groups.

## Data

The data come from the [Open Food Facts](https://world.openfoodfacts.org/data) CSV export, which is available under the Open Database License (ODbL). The export is regenerated every day, so `data/raw_snapshot.json` records the date and version of the file used here.

The raw export (about 1.6 GB compressed) is not in this repository. The prepared table, `data/processed/prepared.csv`, is.

## Setup

```bash
conda create -n nova-statistics python=3.12
conda activate nova-statistics
pip install -r requirements.txt
```

## Running the notebooks

1. `notebooks/01_data_preparation.ipynb` downloads the raw export and produces `data/processed/prepared.csv` and `reports/preparation_report.csv`. This step is optional, because both outputs are already in the repository. A new download gives a newer export, so the counts will differ from those in the report.
2. `notebooks/02_analysis.ipynb` contains the analysis. It starts from the prepared table and does not need the raw export.
