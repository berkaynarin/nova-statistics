# nova-statistics

*How Well Do Nutrient Profiles Separate NOVA Processing Groups? A Statistical Analysis of Open Food Facts*

NOVA puts foods into four groups by how much they are processed. It does not look at the nutrients of the food. In this project I use classical statistical methods to see how well the nutrient values on the label can still separate these groups.

## Data

The data come from the [Open Food Facts](https://world.openfoodfacts.org/data) CSV export, which is available under the Open Database License (ODbL). Open Food Facts is an open database where volunteers enter the information on food labels.

- **Products:** products sold in France that have a NOVA group and all 8 nutrient values. Missing values are not filled in.
- **Features:** energy (kcal), fat, saturated fat, carbohydrates, sugars, fiber, protein and salt (g), all per 100 g.
- **Classes:** unprocessed or minimally processed foods (NOVA 1), processed culinary ingredients such as oil, sugar and salt (NOVA 2), processed foods (NOVA 3) and ultra-processed foods (NOVA 4).

The raw export (about 1.6 GB compressed) is not in this repository, but the two tables made from it are:

| Table | Products | Content |
| --- | --- | --- |
| `data/processed/prepared.csv` | 233,710 | The selected products. It still contains wrong values and outliers. |
| `data/processed/clean.csv` | 226,512 | The same table without impossible values and outliers. All analyses after the data cleaning use it. |

The export changes every day. I downloaded it on 17 December 2026, and `data/raw_snapshot.json` records the date and size of the file.

## Analysis

`02_analysis.ipynb` follows the items of the assignment:

1. Boxplots, impossible values and outliers (Isolation Forest)
2. Spearman correlation of the features and the NOVA group
3. Z-score normalization and the Fisher distance of each feature
4. PCA and the Fisher distance of each component
5. Scatter plots of the two most and the two least important components
6. LDA, compared with PCA by using the silhouette score
7. K-Means, DBSCAN, t-SNE and a self-organizing map (SOM)
8. Welch's t-test for the mean sugar content of NOVA 3 and NOVA 4

## Main results

- The nutrient values separate the NOVA groups only weakly. The best feature is fat, but its Fisher distance is only 0.234.
- NOVA 2 is the easiest class to see in the plots, because it contains oils, sugar and salt.
- NOVA 3 and NOVA 4 are mixed in all plots. Their mean sugar content is different, but this is not enough to separate them.

## Folders

```
data/processed/     the two tables described above
data/raw/           the raw export, not in the repository
notebooks/          data preparation (01) and analysis (02)
report/             the report (PDF) and its LaTeX source
reports/figures/    figures made by the analysis notebook
reports/tables/     result tables made by the analysis notebook
```

## Setup

The project uses Python 3.12. The library versions are fixed in `requirements.txt`.

```bash
conda create -n nova-statistics python=3.12
conda activate nova-statistics
pip install -r requirements.txt
```

## Running the notebooks

Open the notebooks with `jupyter lab`. They use relative paths such as `../data`, so keep the folders as they are.

To repeat the analysis, only the second notebook is needed.

1. `notebooks/01_data_preparation.ipynb` (optional) selects the products and columns from the raw export. It produces `data/processed/prepared.csv` and `reports/preparation_report.csv`, which are already in the repository. If the raw export is missing, the notebook downloads it. A new download is a newer export, so it replaces `prepared.csv` and the numbers will differ from those in the report.
2. `notebooks/02_analysis.ipynb` starts from `prepared.csv` and does not need the raw export. It produces `data/processed/clean.csv` and the figures and tables in `reports/`. A full run takes about 12 minutes, mostly because of the silhouette scores and t-SNE.

The random seed is 42 everywhere.

## Report

The report is `report/report.pdf`, in IEEE conference format. Its source is `report/report.tex`, which uses the figures in `reports/figures/`. To build it again with [Tectonic](https://tectonic-typesetting.github.io):

```bash
cd report
tectonic report.tex
```
