# Distributions and data cleaning

## Distributions

Figure 2 shows a boxplot of each feature before cleaning. Energy is the most balanced feature, with a median of 251 kcal near the middle of the box. Carbohydrates have the widest spread: the middle half of the products lies between 3.9 g and 53 g. The other six features are strongly right-skewed. Most products contain little of the nutrient, and a long tail reaches the physical limit. Many of these extreme values belong to real foods, such as oils, sugar and table salt.

**Figure 2.** Boxplots of the 8 features before cleaning. The axes stop at 900 kcal and 100 g; 263 products have at least one value outside these limits (`reports/figures/boxplots_before_cleaning.pdf`).

## Impossible values

We first removed records that cannot be correct for any product: negative values, a single nutrient above 100 g, a sum of nutrients above 100 g, energy above 900 kcal (the energy of pure fat), saturated fat above total fat, and sugars above total carbohydrates. The sum covers fat, carbohydrates, fiber, protein and salt; saturated fat and sugars are already part of fat and carbohydrates. A tolerance of 0.5 g was allowed for rounding in all rules that compare grams. These rules removed 4,908 products (2.10%).

**Table 3.** Products breaking each rule. A product can break more than one rule.

| Rule | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Negative value | 0 | 0 | 4 | 12 | 16 |
| Single nutrient above 100 g | 14 | 5 | 14 | 50 | 83 |
| Sum of nutrients above 100 g | 680 | 272 | 1,089 | 2,316 | 4,357 |
| Energy above 900 kcal | 9 | 63 | 18 | 96 | 186 |
| Saturated fat above fat | 36 | 2 | 28 | 68 | 134 |
| Sugars above carbohydrates | 36 | 15 | 122 | 110 | 283 |

Most of these products break the sum rule, and 3,664 of the 4,357 exceed 100 g only when fiber is added. This pattern is expected when a label counts fiber as part of carbohydrates, as in the United States, whereas European labels list the two separately. Removing these products also keeps the definition of carbohydrates consistent.

## Outliers

The common interquartile range (IQR) rule, applied to the whole data set, would remove 88.4% of NOVA 2, because culinary ingredients such as oils, sugar and salt are extreme compared with other foods. We used Isolation Forest [4] instead. This method splits the data at random and flags the observations that are isolated after few splits, taking all 8 features into account together. It was applied separately within each NOVA group, so that each product was compared only with products of its own class. The proportion of outliers was set to 1% per class; it is a choice, not an estimate of the number of errors.

The 2,290 flagged products are mostly unusual foods rather than data entry errors. Their median is 588 kcal, 49 g of fat and 6.3 g of fiber per 100 g, compared with 244 kcal, 6.7 g and 1.3 g among the products that were kept. Chocolate products are the most frequent known category among the outliers of NOVA 3 and NOVA 4. The clean data therefore describe typical products of each class.

## Result

Cleaning removed 7,198 products (3.08%) and left 226,512 (Table 4). The class proportions barely changed.

**Table 4.** Products removed in each cleaning step.

| | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Before cleaning | 37,035 | 8,567 | 57,015 | 131,093 | 233,710 |
| Impossible values | 758 | 333 | 1,253 | 2,564 | 4,908 |
| Outliers | 363 | 83 | 558 | 1,286 | 2,290 |
| Clean data | 35,914 | 8,151 | 55,204 | 127,243 | 226,512 |
| Removed (%) | 3.03 | 4.86 | 3.18 | 2.94 | 3.08 |

Figure 3 shows the boxplots after cleaning. The boxes hardly move, because medians and quartiles are not sensitive to a few wrong values: the median energy changes from 251 to 244 kcal and the median fat from 7.1 to 6.7 g. The means and standard deviations, however, become usable; the standard deviation of protein, for example, falls from 85.2 g to 8.5 g. The distributions remain right-skewed, most strongly for salt (skewness 17.7) and fiber (5.8), and many products still lie beyond the whiskers. These are real foods, and they are kept.

**Figure 3.** Boxplots of the 8 features after cleaning (`reports/figures/boxplots_after_cleaning.pdf`).

## References

4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *Proceedings of the 8th IEEE International Conference on Data Mining*, 413–422.
