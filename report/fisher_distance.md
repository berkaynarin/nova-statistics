# Z-score normalization and Fisher distance

## Normalization

The features have different units and ranges: energy reaches 900 kcal, while most products contain less than 2 g of salt. We therefore converted every feature to z-scores by subtracting its mean and dividing by its standard deviation, both computed from the clean data. After this step, every feature has mean 0 and standard deviation 1. The z-score changes the scale of a feature but not the shape of its distribution, so the features remain right-skewed.

## Fisher distance

The Fisher distance [6] measures how well a single feature separates the classes. We used one score for all four classes, defined as the ratio of the variance between the classes to the variance within them. For feature $j$,

$$F_j = \frac{\sum_{k=1}^{4} n_k (\mu_{kj} - \mu_j)^2}{\sum_{k=1}^{4} n_k \sigma_{kj}^2}$$

where $n_k$ is the number of products in class $k$, $\mu_{kj}$ and $\sigma_{kj}^2$ are the mean and variance of the feature in that class, and $\mu_j$ is its overall mean. The score is 0 when all class means are equal and grows as the classes move apart. Because it is a ratio of variances, it has the same value before and after normalization.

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

Fat separates the classes best, followed by energy, saturated fat and sugars (Table 5). The other four features score below 0.05. All scores are low: even for fat, the variance within the classes is more than four times the variance between them. No single nutrient is therefore enough to separate the NOVA groups.

The class means show that the three highest scores come mainly from NOVA 2. Its mean fat content lies 2.1 standard deviations above the overall mean, whereas the means of the other three classes lie between −0.42 and 0.07. NOVA 3 and NOVA 4 are close on every feature; they differ most in sugars (0.47 standard deviations) and carbohydrates (0.42).

The ranking differs from that of the correlations with the NOVA group (Figure 4), because the two measures capture different things. Energy has a correlation of only 0.12 but the second highest Fisher distance: its mean is highest in NOVA 2, in the middle of the scale, and the Fisher distance does not depend on the order of the classes. Salt shows the opposite pattern, with the highest correlation (0.30) and the lowest Fisher distance. NOVA 2 includes both table salt, with about 100 g of salt per 100 g, and oils and butters with almost none, so the variance of salt within this class is 17 times its overall variance. Such extreme values strongly affect the Fisher distance, which is based on means and variances, but not Spearman correlation, which is based on ranks.

## References

6. Fisher, R. A. (1936). The use of multiple measurements in taxonomic problems. *Annals of Eugenics*, 7(2), 179–188.
