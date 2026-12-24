# Correlation

We measured the relationships between the 8 features, and between each feature and the NOVA group, with Spearman rank correlation [5]. Two properties of the data led to this choice. The features remain right-skewed after cleaning, and ranks are not dominated by long tails. In addition, the NOVA group is an ordered label rather than a measured quantity, and Spearman correlation only uses its order. All 226,512 products of the clean data were used. With a sample of this size, even a correlation of 0.01 would be statistically significant, so we interpret the size of the coefficients and not their significance.

**Figure 4.** Spearman correlations between the 8 features and the NOVA group (`reports/figures/correlation_matrix.pdf`).

## Correlation between the features

Four pairs of features are strongly correlated, and all other pairs stay below 0.5 (Figure 4). Two of the four pairs follow from the definition of the nutrients: saturated fat is part of fat (0.92), and sugars are part of carbohydrates (0.69). The second link is weaker because starchy foods contain many carbohydrates but little sugar. The other two pairs connect energy with fat (0.76) and with saturated fat (0.67). Fat provides about 9 kcal per gram, compared with 4 kcal for carbohydrates and protein, and the correlation of energy with carbohydrates is accordingly lower (0.49).

Fat and carbohydrates are unrelated (−0.01). The negative correlations are all weak; the largest are between sugars and salt (−0.28) and between sugars and protein (−0.25). The features therefore carry overlapping information, mainly about fat and carbohydrates, which motivates the use of PCA.

## Correlation with the NOVA group

No single nutrient follows the NOVA scale closely. Salt (0.30) and sugars (0.28) have the highest correlations, followed by saturated fat (0.23), carbohydrates (0.20), fat (0.18) and energy (0.12). Protein (0.03) and fiber (0.00) show no trend. More processed products thus tend to contain more salt and more sugars, but the tendency is weak.

A low correlation does not mean that a feature cannot separate the classes. Spearman correlation only detects a steady increase or decrease from NOVA 1 to NOVA 4, and the class medians in Table 2 do not follow such a pattern. The median energy, for example, is 122, 725, 242 and 258 kcal: it is far higher in NOVA 2 than in the other classes, but its correlation with the NOVA group is only 0.12. The Fisher distance, used in the next section, does not depend on the order of the classes and can capture this kind of separation.

## References

5. Spearman, C. (1904). The proof and measurement of association between two things. *The American Journal of Psychology*, 15(1), 72–101.
