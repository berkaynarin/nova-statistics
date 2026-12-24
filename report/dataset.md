# Dataset

## Source

We used the Open Food Facts database [1]. In this open database, volunteers enter the information printed on food labels. We downloaded the full CSV export on 17 December 2026. The file was created on 16 December 2026 and contains 4,968,751 products.

## Class label

The class label is the NOVA group. NOVA classifies foods by how much and why they are processed, not by their nutrients [2]. It has four groups:

| NOVA group | Name |
| --- | --- |
| 1 | Unprocessed or minimally processed foods |
| 2 | Processed culinary ingredients |
| 3 | Processed foods |
| 4 | Ultra-processed foods |

Open Food Facts calculates this group automatically from the ingredient list. We therefore do not use ingredients or additives as features, because they would give away the label.

## Features

We use 8 numeric features, all per 100 g of product: energy (kcal), fat, saturated fat, carbohydrates, sugars, fiber, protein and salt (g). In the European Union, all of them except fiber must be on the nutrition label [3]. We do not use sodium, because it is a fixed part of salt.

## Preparation

Table 1 shows the preparation steps. We kept the products sold in France, even if they are also sold in other countries. We chose France because it has the second largest number of products with a NOVA group, and the most products in NOVA 2, the smallest class. If a barcode appeared more than once, we kept only the record that was changed last. Finally, we kept only the products that have all 8 values. We did not fill in any missing values.

**Table 1.** Products remaining after each preparation step.

| Step | Products | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| All products in the export | 4,968,751 | – | – | – | – |
| Sold in France | 1,307,666 | – | – | – | – |
| NOVA group available | 350,537 | 46,193 | 31,288 | 74,544 | 198,512 |
| One record per barcode | 350,526 | 46,192 | 31,288 | 74,540 | 198,506 |
| 7 mandatory nutrients available | 309,610 | 40,677 | 16,031 | 68,166 | 184,736 |
| Fiber available | 233,710 | 37,035 | 8,567 | 57,015 | 131,093 |

The fiber step removed 24.5% of the remaining products, and it did not affect all classes equally. We lost 47% of NOVA 2, 29% of NOVA 4, 16% of NOVA 3 and 9% of NOVA 1. Because of this, the share of NOVA 2 went down from 5.2% to 3.7%, and the share of NOVA 1 went up from 13.1% to 15.8%. Our results are therefore about products that report fiber, not about all products on the market.

## Resulting table

The prepared table has 233,710 products, 8 features and 4 classes. The classes do not have the same size (Figure 1). NOVA 4 has 56.1% of the products, NOVA 3 has 24.4%, NOVA 1 has 15.8% and NOVA 2 has only 3.7%.

**Figure 1.** Number of products in each NOVA group (`reports/figures/class_distribution.pdf`).

Table 2 shows the median of each nutrient in each class. NOVA 2 contains mostly fats and oils. NOVA 3 and NOVA 4 have similar energy, fat and protein, but NOVA 4 has more carbohydrates and sugars.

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

The values are entered by volunteers, so the table still contains errors, such as negative values or more than 100 g of a nutrient in 100 g of product. We remove them in the data cleaning section, together with the outliers. We also found that 27.0% of the products have the same 8 values as at least one other product. We kept them, because they are different products with different barcodes.

## References

1. Open Food Facts. *Open Food Facts database*. https://world.openfoodfacts.org/data
2. Monteiro, C. A., Cannon, G., Levy, R. B., et al. (2019). Ultra-processed foods: what they are and how to identify them. *Public Health Nutrition*, 22(5), 936–941.
3. Regulation (EU) No 1169/2011 of the European Parliament and of the Council on the provision of food information to consumers.
