# Principal component analysis

## Components and Fisher distance

We applied principal component analysis (PCA) [7] to the z-scores of all 226,512 products. PCA replaces the 8 features with 8 new components that are not correlated with each other. The components are ordered by the variance they explain, and this variance is called the eigenvalue. We then calculated the Fisher distance of each component with the same formula as before.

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

The first two components explain 55.1% of the variance (Table 6). PC8 explains almost nothing. This is expected, because the energy of a product can almost be calculated from its other nutrients.

The components do not separate the classes better than the original features. The best component is PC1 with a Fisher distance of 0.151. This is higher than energy (0.131) but lower than fat (0.234), the best feature in Table 5. Only PC1 and PC3 have a score above 0.05. Like the best original features, they mainly separate NOVA 2 from the other classes. The mean of NOVA 2 is 2.62 on PC1 and −1.50 on PC3. The means of the other classes are between −0.73 and 0.07 on PC1 and between −0.09 and 0.50 on PC3.

## Eigenvalues and class separation

The eigenvalues and the Fisher distances are only partly related. PC1 is first and PC8 is last in both, but the order between them is different. PC2 explains more variance than PC3, but its Fisher distance is less than half as high (0.046 and 0.121). PC7 explains only 3.5% of the variance, but it separates the classes as well as PC4, which explains 12.3%.

The reason is that PCA does not use the class labels. It finds the directions where the products differ most, but products of the same class can also be very different from each other. A large eigenvalue therefore does not always mean good class separation.

## Projections

Figure 5 shows the products on the two components with the largest eigenvalues, and Figure 6 on the two components with the smallest. We used all products to calculate the components, but we drew only 2,000 random products per class, so that the small classes can also be seen. Every class has the same number of points, so the plots show where the classes are and not how large they are.

**Figure 5.** Projection on PC1 and PC2, with 2,000 random products per class (`reports/figures/pca_pc1_pc2.pdf`).

In Figure 5, NOVA 2 is the easiest class to see. Its products form three branches: fats at the bottom right, sugars at the top and salt at the bottom left. These branches also explain why PC2 has a low Fisher distance. Sugars have high values on PC2, but fats and salt have low values, so the mean of the class stays close to the overall mean (−0.38). NOVA 1, 3 and 4 overlap in the middle of the plot. NOVA 4 is more common in the upper right part, but there is no clear border between these three classes.

**Figure 6.** Projection on PC7 and PC8, with 2,000 random products per class. The PC8 axis is limited to ±0.5; 66 of the 8,000 selected products lie outside it (`reports/figures/pca_pc7_pc8.pdf`).

In Figure 6, the classes are almost on top of each other. Only some NOVA 2 products can be seen at the two ends of PC7. The products differ very little on PC8, as its small eigenvalue suggests. So the classes are easier to see on the first two components than on the last two. However, even PC1 and PC2 separate only a part of NOVA 2, and the other three classes stay mixed.

## References

7. Pearson, K. (1901). On lines and planes of closest fit to systems of points in space. *The London, Edinburgh, and Dublin Philosophical Magazine and Journal of Science*, 2(11), 559–572.
