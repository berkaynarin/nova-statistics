# nova-statistics

*How Well Do Nutrient Profiles Separate NOVA Processing Groups? A Statistical Analysis of Open Food Facts*.

The project uses classical statistical methods to measure how well 8 nutrient values per 100 g separate the 4 NOVA food processing groups.

## Data

The data come from the [Open Food Facts](https://world.openfoodfacts.org/data) CSV export, which is available under the Open Database License (ODbL). The export is regenerated every day, so `data/raw_snapshot.json` records the date and version of the file used here.

The raw export (about 1.6 GB compressed) is not in this repository, but the two tables made from it are:

- `data/processed/prepared.csv`: products sold in France that have a NOVA group and all 8 nutrient values. It still contains wrong values and outliers.
- `data/processed/clean.csv`: the same table without impossible values and outliers. All analyses after the data cleaning use this table.

## Setup

```bash
conda create -n nova-statistics python=3.12
conda activate nova-statistics
pip install -r requirements.txt
```

## Running the notebooks

1. `notebooks/01_data_preparation.ipynb` downloads the raw export and produces `data/processed/prepared.csv` and `reports/preparation_report.csv`. This step is optional, because both outputs are already in the repository. A new download gives a newer export, so the counts will differ from those in the report.
2. `notebooks/02_analysis.ipynb` contains the analysis. It starts from the prepared table and does not need the raw export. It also produces `data/processed/clean.csv` and the figures and tables in `reports/`. A full run takes about 12 minutes.

## Report

The report is `report/report.pdf`, in IEEE conference format. Its source is `report/report.tex`, which uses the figures in `reports/figures/`. To build it again with [Tectonic](https://tectonic-typesetting.github.io):

```bash
cd report
tectonic report.tex
```
