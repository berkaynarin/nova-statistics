# Dataset

## Source

The data come from Open Food Facts [1], an open database in which volunteers record the information printed on food labels. We used the full CSV export generated on 16 December 2026 and downloaded on 17 December 2026. It contains 4,968,751 products.

## Class label

The class label is the NOVA group, which classifies foods by the extent and purpose of their industrial processing rather than by their nutrient content [2]. It has four levels:

| NOVA group | Name |
| --- | --- |
| 1 | Unprocessed or minimally processed foods |
| 2 | Processed culinary ingredients |
| 3 | Processed foods |
| 4 | Ultra-processed foods |

Open Food Facts assigns the group automatically from the ingredient list. For this reason, ingredients and additives are not used as features: they would reveal the label directly.

## Features

The features are 8 numeric values, all given per 100 g of product: energy (kcal), fat, saturated fat, carbohydrates, sugars, fiber, protein and salt (g). In the European Union, all of them except fiber are mandatory on the nutrition label [3]. Sodium is not included because it is a fixed fraction of salt.

## Preparation

Table 1 lists the preparation steps. We kept products sold in France, including those that are also sold in other countries. France has the second largest number of NOVA-labelled products in the database and the largest number of NOVA 2 products, which is the smallest class. When a barcode appeared more than once, only the most recently modified record was kept. Finally, only products with all 8 values were retained; no missing values were imputed.

**Table 1.** Products remaining after each preparation step.

| Step | Products | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| All products in the export | 4,968,751 | – | – | – | – |
| Sold in France | 1,307,666 | – | – | – | – |
| NOVA group available | 350,537 | 46,193 | 31,288 | 74,544 | 198,512 |
| One record per barcode | 350,526 | 46,192 | 31,288 | 74,540 | 198,506 |
| 7 mandatory nutrients available | 309,610 | 40,677 | 16,031 | 68,166 | 184,736 |
| Fiber available | 233,710 | 37,035 | 8,567 | 57,015 | 131,093 |

Requiring a fiber value removed 24.5% of the remaining products, and the loss was uneven: 47% of NOVA 2, 29% of NOVA 4, 16% of NOVA 3 and 9% of NOVA 1. As a result, the share of NOVA 2 fell from 5.2% to 3.7% and the share of NOVA 1 rose from 13.1% to 15.8%. The results therefore describe products that declare fiber, not the whole market.

## Resulting table

The prepared table has 233,710 products, 8 features and 4 classes. The classes are imbalanced (Figure 1): NOVA 4 accounts for 56.1% of the products, NOVA 3 for 24.4%, NOVA 1 for 15.8% and NOVA 2 for 3.7%.

**Figure 1.** Number of products in each NOVA group (`reports/figures/class_distribution.pdf`).

Table 2 gives the median of each nutrient by class. NOVA 2 is dominated by fats and oils. NOVA 3 and NOVA 4 have similar energy, fat and protein, but NOVA 4 has more carbohydrates and sugars.

**Table 2.** Median nutrient content per 100 g by NOVA group, before the removal of invalid values and outliers.

| Nutrient | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| --- | ---: | ---: | ---: | ---: |
| Energy (kcal) | 122 | 725 | 242 | 258 |
| Fat (g) | 1.10 | 80.00 | 10.00 | 8.90 |
| Saturated fat (g) | 0.20 | 9.00 | 2.00 | 2.40 |
| Carbohydrates (g) | 10.60 | 0.50 | 9.10 | 25.00 |
| Sugars (g) | 3.00 | 0.40 | 1.90 | 6.60 |
| Fiber (g) | 1.90 | 0.00 | 1.50 | 1.40 |
| Protein (g) | 5.31 | 0.00 | 7.20 | 6.00 |
| Salt (g) | 0.02 | 0.00 | 0.84 | 0.60 |

Because the values are entered by volunteers, the prepared table still contains errors, such as negative values and amounts above 100 g per 100 g. They are handled together with the outliers in the data cleaning section. In addition, 27.0% of the products share all 8 values with at least one other product. These are different products with different barcodes, so they were kept.

## References

1. Open Food Facts. *Open Food Facts database*. https://world.openfoodfacts.org/data
2. Monteiro, C. A., Cannon, G., Levy, R. B., et al. (2019). Ultra-processed foods: what they are and how to identify them. *Public Health Nutrition*, 22(5), 936–941.
3. Regulation (EU) No 1169/2011 of the European Parliament and of the Council on the provision of food information to consumers.
