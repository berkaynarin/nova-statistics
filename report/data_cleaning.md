# Distributions and data cleaning

## Distributions

Figure 2 shows a boxplot of each feature before cleaning. Energy is the most balanced feature. Its median is 251 kcal, close to the middle of the box. Carbohydrates have the widest box: half of the products are between 3.9 g and 53 g. The other six features are strongly right-skewed. Most products have a small amount of the nutrient, but a few have very large amounts, up to the limit of 100 g. Many of these extreme values are real foods, such as oils, sugar and table salt.

**Figure 2.** Boxplots of the 8 features before cleaning. The axes stop at 900 kcal and 100 g; 263 products have at least one value outside these limits (`reports/figures/boxplots_before_cleaning.pdf`).

## Impossible values

First, we removed the products with values that are not possible. These are negative values, a single nutrient above 100 g, a sum of nutrients above 100 g, energy above 900 kcal (the energy of pure fat), more saturated fat than fat, and more sugars than carbohydrates. The sum includes fat, carbohydrates, fiber, protein and salt. Saturated fat and sugars are not added, because they are already part of fat and carbohydrates. In the rules that compare grams, we allowed a difference of 0.5 g for rounding. In total, these rules removed 4,908 products (2.10%).

**Table 3.** Products breaking each rule. A product can break more than one rule.

| Rule | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Negative value | 0 | 0 | 4 | 12 | 16 |
| Single nutrient above 100 g | 14 | 5 | 14 | 50 | 83 |
| Sum of nutrients above 100 g | 680 | 272 | 1,089 | 2,316 | 4,357 |
| Energy above 900 kcal | 9 | 63 | 18 | 96 | 186 |
| Saturated fat above fat | 36 | 2 | 28 | 68 | 134 |
| Sugars above carbohydrates | 36 | 15 | 122 | 110 | 283 |

Most of these products break the sum rule. In 3,664 of the 4,357 cases, the sum is above 100 g only when we add fiber. This can happen when a label counts fiber as part of the carbohydrates, as in the United States. European labels list them separately. By removing these products, we also make sure that carbohydrates mean the same thing for all products.

## Outliers

A common way to find outliers is the interquartile range (IQR) rule. On our data, this rule would remove 88.4% of NOVA 2, because oils, sugar and salt are very different from other foods. We therefore used Isolation Forest [4]. This method splits the data at random and looks at all 8 features together. A product that is separated from the others after only a few splits is marked as an outlier. We applied the method to each NOVA group separately, so each product was compared only with its own class. We set the share of outliers to 1% in each class. This number is our choice and does not tell us how many errors there are.

Most of the 2,290 outliers are unusual foods and not data entry errors. Their medians are 588 kcal, 49 g of fat and 6.3 g of fiber per 100 g. For the products that we kept, they are 244 kcal, 6.7 g and 1.3 g. Among the outliers of NOVA 3 and NOVA 4 with a known category, chocolate products are the most common. The clean data therefore show the typical products of each class.

## Result

Cleaning removed 7,198 products (3.08%), and 226,512 products are left (Table 4). The class shares are almost the same as before.

**Table 4.** Products removed in each cleaning step.

| | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Before cleaning | 37,035 | 8,567 | 57,015 | 131,093 | 233,710 |
| Impossible values | 758 | 333 | 1,253 | 2,564 | 4,908 |
| Outliers | 363 | 83 | 558 | 1,286 | 2,290 |
| Clean data | 35,914 | 8,151 | 55,204 | 127,243 | 226,512 |
| Removed (%) | 3.03 | 4.86 | 3.18 | 2.94 | 3.08 |

Figure 3 shows the boxplots after cleaning. The boxes are almost the same, because a few wrong values do not change the median and the quartiles much. The median energy goes from 251 to 244 kcal and the median fat from 7.1 to 6.7 g. The means and standard deviations change much more. For example, the standard deviation of protein falls from 85.2 g to 8.5 g. The features are still right-skewed, mostly salt (skewness 17.7) and fiber (5.8), and many products are still outside the whiskers. We kept them because they are real foods.

**Figure 3.** Boxplots of the 8 features after cleaning (`reports/figures/boxplots_after_cleaning.pdf`).

## References

4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *Proceedings of the 8th IEEE International Conference on Data Mining*, 413–422.
