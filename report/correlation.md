# Correlation

We used Spearman rank correlation [5] to measure the relationship between the 8 features, and between each feature and the NOVA group. We had two reasons for this choice. First, the features are still right-skewed after cleaning, and extreme values have less effect on ranks. Second, the NOVA group is an ordered label and not a measured value, and Spearman correlation only uses the order. We used all 226,512 products of the clean data. With so many products, even a correlation of 0.01 would be statistically significant. For this reason, we look at how large the correlations are and not at their significance.

**Figure 4.** Spearman correlations between the 8 features and the NOVA group (`reports/figures/correlation_matrix.pdf`).

## Correlation between the features

Four pairs of features have a strong correlation, and all other pairs are below 0.5 (Figure 4). Two of these pairs are expected, because saturated fat is a part of fat (0.92) and sugars are a part of carbohydrates (0.69). The second correlation is lower because starchy foods have many carbohydrates but little sugar. The other two pairs are energy with fat (0.76) and energy with saturated fat (0.67). One gram of fat has about 9 kcal, but one gram of carbohydrates or protein has only 4 kcal. This is why the correlation between energy and carbohydrates is lower (0.49).

Fat and carbohydrates are not correlated (−0.01). All negative correlations are weak. The largest ones are between sugars and salt (−0.28) and between sugars and protein (−0.25). In summary, some features contain partly the same information, mainly about fat and carbohydrates. This is a good reason to use PCA later.

## Correlation with the NOVA group

No nutrient has a strong correlation with the NOVA group. Salt (0.30) and sugars (0.28) have the highest values, followed by saturated fat (0.23), carbohydrates (0.20), fat (0.18) and energy (0.12). Protein (0.03) and fiber (0.00) have almost no correlation. This means that more processed products usually have more salt and sugars, but the relationship is weak.

A low correlation does not mean that a feature cannot separate the classes. Spearman correlation only finds a steady increase or decrease from NOVA 1 to NOVA 4, but the medians in Table 2 do not change in this way. For example, the median energy is 122, 725, 242 and 258 kcal. It is much higher in NOVA 2 than in the other classes, but the correlation of energy with the NOVA group is only 0.12. In the next section we use the Fisher distance. It does not depend on the order of the classes, so it can find this kind of difference.

## References

5. Spearman, C. (1904). The proof and measurement of association between two things. *The American Journal of Psychology*, 15(1), 72–101.
