# Linear discriminant analysis

## Method

PCA finds the directions with the largest variance and does not use the class labels. Linear discriminant analysis (LDA) [6] uses the labels. It finds the directions where the class means are far apart compared with the variance within the classes. We applied LDA to the z-scores of all 226,512 products and reduced the 8 features to two dimensions, LD1 and LD2. With four classes, LDA can give at most three dimensions. The first two contain 94.0% of the variance between the classes (LD1 83.1%, LD2 10.9%).

## Comparison with PCA

Figure 7 shows the LDA projection. The products are the same as in the PCA plot (Figure 5).

**Figure 7.** Projection on LD1 and LD2, with 2,000 random products per class (`reports/figures/lda_ld1_ld2.pdf`).

LD1 mainly separates NOVA 2 from the other classes. The mean of NOVA 2 is 3.11, and the means of the other classes are between −0.79 and 0.06. Fats and salt were on opposite sides of the PCA plot, but in Figure 7 both are on the right side, away from most other products. Sugars form a separate branch at the bottom, where they mix with some NOVA 4 products.

The other three classes are a bit better ordered than in the PCA plot. NOVA 1 is more to the left, NOVA 3 is in the upper part and NOVA 4 is lower. However, they still overlap a lot, and there is no clear border between them.

## Silhouette score

We used the silhouette score [8] to measure the separation in both plots. For each product, this score compares the mean distance to its own class with the mean distance to the nearest other class. It goes from −1 to 1. Values near 0 mean that the classes overlap. Negative values mean that products are on average closer to another class. We calculated the scores from all products, not only from the ones in the figures.

**Table 7.** Mean silhouette score of the two projections.

| | PC1–PC2 | LD1–LD2 |
| --- | ---: | ---: |
| NOVA 1 | 0.158 | 0.070 |
| NOVA 2 | −0.053 | 0.013 |
| NOVA 3 | −0.110 | 0.008 |
| NOVA 4 | −0.098 | −0.101 |
| All products | −0.059 | −0.043 |

LDA separates the classes better than PCA, but the difference is small (Table 7). NOVA 2 and NOVA 3 get better scores, NOVA 4 stays almost the same and NOVA 1 gets a worse score. Both overall scores are negative, so the classes overlap in both plots.

So using the class labels helps only a little. This agrees with the Fisher distances in Table 5. Except for NOVA 2, the class means are close to each other in most features, and LDA can only use the differences between the means.

## References

8. Rousseeuw, P. J. (1987). Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics*, 20, 53–65.
