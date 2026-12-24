# Z-score normalization and Fisher distance

## Normalization

The features have different units and ranges. Energy goes up to 900 kcal, but most products have less than 2 g of salt. We therefore converted each feature to z-scores: we subtracted the mean and divided by the standard deviation of the clean data. After this step, each feature has mean 0 and standard deviation 1. The z-score only changes the scale and not the shape of the distribution, so the features are still right-skewed.

## Fisher distance

The Fisher distance [6] shows how well one feature separates the classes. We calculated one score for all four classes. It is the variance between the classes divided by the variance within the classes. For feature $j$,

$$F_j = \frac{\sum_{k=1}^{4} n_k (\mu_{kj} - \mu_j)^2}{\sum_{k=1}^{4} n_k \sigma_{kj}^2}$$

where $n_k$ is the number of products in class $k$, $\mu_{kj}$ and $\sigma_{kj}^2$ are the mean and variance of the feature in that class, and $\mu_j$ is the mean of all products. The score is 0 if all class means are equal, and it gets larger when the class means are further apart. Normalization does not change the score, because it is a ratio of two variances.

**Table 5.** Features ranked by Fisher distance, with the mean z-score of each class.

| Rank | Feature | Fisher distance | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Fat | 0.234 | −0.42 | 2.10 | 0.07 | −0.05 |
| 2 | Energy | 0.131 | −0.39 | 1.59 | −0.05 | 0.03 |
| 3 | Saturated fat | 0.110 | −0.48 | 1.29 | 0.09 | 0.01 |
| 4 | Sugars | 0.088 | −0.38 | 0.71 | −0.28 | 0.19 |
| 5 | Protein | 0.042 | 0.04 | −0.88 | 0.21 | −0.05 |
| 6 | Fiber | 0.040 | 0.39 | −0.58 | 0.00 | −0.07 |
| 7 | Carbohydrates | 0.033 | −0.11 | 0.04 | −0.27 | 0.15 |
| 8 | Salt | 0.022 | −0.22 | 0.59 | 0.08 | −0.01 |

Fat separates the classes best, followed by energy, saturated fat and sugars (Table 5). The other four features have scores below 0.05. However, all scores are low. Even for fat, the variance within the classes is more than four times the variance between them. This means that one nutrient alone cannot separate the NOVA groups.

The class means show that the three highest scores come mainly from NOVA 2. The mean fat of NOVA 2 is 2.1 standard deviations above the overall mean, and the means of the other three classes are between −0.42 and 0.07. NOVA 3 and NOVA 4 are close to each other in every feature. Their largest differences are in sugars (0.47 standard deviations) and carbohydrates (0.42).

This ranking is different from the correlations with the NOVA group (Figure 4), because the two methods measure different things. Energy has a correlation of only 0.12, but it has the second highest Fisher distance. Its mean is highest in NOVA 2, which is not at the end of the NOVA scale, and the Fisher distance does not depend on the order of the classes.

Salt is the opposite case. It has the highest correlation (0.30) but the lowest Fisher distance. NOVA 2 includes table salt, with about 100 g of salt per 100 g, but also oils and butters with almost no salt. The variance of salt within this class is therefore 17 times its overall variance. These extreme values have a strong effect on the Fisher distance, because it uses means and variances. They have less effect on Spearman correlation, because it uses ranks.

## References

6. Fisher, R. A. (1936). The use of multiple measurements in taxonomic problems. *Annals of Eugenics*, 7(2), 179–188.
