# Principal component analysis

## Components and Fisher distance

We applied principal component analysis (PCA) [7] to the z-scores of all 226,512 products. PCA replaces the 8 features with 8 uncorrelated components, ordered by the variance they explain; this variance is the eigenvalue of the component. We then calculated the Fisher distance of each component with the same formula as for the features.

**Table 6.** Eigenvalue, explained variance and Fisher distance of the principal components.

| Component | Eigenvalue | Variance (%) | Fisher distance |
| --- | ---: | ---: | ---: |
| PC1 | 2.562 | 32.0 | 0.151 |
| PC2 | 1.843 | 23.0 | 0.046 |
| PC3 | 1.181 | 14.8 | 0.121 |
| PC4 | 0.981 | 12.3 | 0.033 |
| PC5 | 0.741 | 9.3 | 0.035 |
| PC6 | 0.399 | 5.0 | 0.014 |
| PC7 | 0.281 | 3.5 | 0.034 |
| PC8 | 0.011 | 0.1 | 0.001 |

The first two components explain 55.1% of the variance (Table 6). PC8 explains almost none, which is expected because the energy of a product can almost be calculated from its other nutrients.

PCA did not produce a better separation than the original features. The highest Fisher distance among the components is 0.151 (PC1), which is above energy (0.131) but below fat (0.234), the best single feature in Table 5. PC1 and PC3 are the only components with a score above 0.05. Like the best original features, they mainly separate NOVA 2 from the other classes: the mean of NOVA 2 is 2.62 on PC1 and −1.50 on PC3, while the means of the other classes lie between −0.73 and 0.07 on PC1 and between −0.09 and 0.50 on PC3.

## Eigenvalues and class separation

The eigenvalues and the Fisher distances are only partly related. PC1 ranks first and PC8 last on both measures, but the order between them differs. PC2 explains more variance than PC3, yet its Fisher distance is less than half as high (0.046 and 0.121). PC7 explains only 3.5% of the variance but separates the classes as well as PC4, which explains 12.3%.

This happens because PCA does not use the class labels. It finds the directions in which the products differ most, and part of this variation occurs within the classes. A large eigenvalue therefore does not guarantee good class separation.

## Projections

Figure 5 shows the products on the two components with the largest eigenvalues, and Figure 6 on the two with the smallest. The components were calculated from all products, but only 2,000 randomly selected products per class are drawn, so that the small classes remain visible. Because every class has the same number of points, the plots show the position of the classes and not their size.

**Figure 5.** Projection on PC1 and PC2, with 2,000 random products per class (`reports/figures/pca_pc1_pc2.pdf`).

In Figure 5, NOVA 2 is the most visible class. Its products form three branches: fats at the bottom right, sugars at the top and salt at the bottom left. The branches also explain the low Fisher distance of PC2. Sugars have high values on this component, whereas fats and salt have low values, so the class mean stays close to the overall mean (−0.38). NOVA 1, 3 and 4 overlap in the middle of the plot. NOVA 4 is more common in the upper right part, but there is no clear border between the three classes.

**Figure 6.** Projection on PC7 and PC8, with 2,000 random products per class. The PC8 axis is limited to ±0.5; 66 of the 8,000 selected products lie outside it (`reports/figures/pca_pc7_pc8.pdf`).

In Figure 6, the classes lie almost on top of each other, and only some NOVA 2 products stand out at the two ends of PC7. The variation on PC8 is very small, as its eigenvalue suggests. The classes are thus easier to distinguish on the first two components than on the last two. However, even PC1 and PC2 separate only a part of NOVA 2 and leave the other three classes mixed.

## References

7. Pearson, K. (1901). On lines and planes of closest fit to systems of points in space. *The London, Edinburgh, and Dublin Philosophical Magazine and Journal of Science*, 2(11), 559–572.
