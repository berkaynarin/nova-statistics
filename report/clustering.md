# Clustering and visualization

## Method

We used four methods that do not see the class labels. We applied K-Means [9] and DBSCAN [10] to the PC1–PC2 projection, and t-SNE [11] and a self-organizing map (SOM) [12] to the original 8 features without normalization. Energy has much larger values than the other features, so it has the largest effect on the results of t-SNE and SOM.

All methods used all 226,512 products. The figures show the same 2,000 random products per class as Figure 5. We used the NOVA groups only to color the points.

## K-Means

We used four clusters because there are four NOVA groups.

**Figure 8.** K-Means clusters (left) and NOVA groups (right) on PC1 and PC2 (`reports/figures/kmeans.pdf`).

**Table 8.** Number of products of each class in the K-Means clusters.

| | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| --- | ---: | ---: | ---: | ---: |
| Cluster 0 | 22,349 | 1,083 | 31,320 | 67,156 |
| Cluster 1 | 9,560 | 25 | 10,325 | 39,494 |
| Cluster 2 | 2,684 | 4,414 | 11,268 | 8,493 |
| Cluster 3 | 1,321 | 2,629 | 2,291 | 12,100 |

The clusters show types of food and not NOVA groups. We looked at the median nutrients of each cluster. Cluster 0 has products with low energy, cluster 1 has products with high energy and many carbohydrates, cluster 2 has fatty products and cluster 3 has sugary products. Every cluster contains products from all four classes (Table 8). More than half of NOVA 1, NOVA 3 and NOVA 4 is in cluster 0, and NOVA 2 is mainly split between the fatty and the sugary cluster.

## DBSCAN

DBSCAN connects products in dense regions and marks the other products as noise. In our setting, a region is dense if a product has at least 50 products within a radius of 0.15. We also tried radii of 0.05 and 0.10. They gave more small clusters (59 and 10 clusters in total) and more noise, but most products were still in one large cluster.

**Figure 9.** DBSCAN clusters (left) and NOVA groups (right) on PC1 and PC2 (`reports/figures/dbscan.pdf`).

**Table 9.** Number of products of each class in the DBSCAN clusters.

| | NOVA 1 | NOVA 2 | NOVA 3 | NOVA 4 |
| --- | ---: | ---: | ---: | ---: |
| Cluster 0 | 35,831 | 3,540 | 54,815 | 126,569 |
| Cluster 1 | 36 | 3,014 | 23 | 0 |
| Cluster 2 | 0 | 237 | 0 | 10 |
| Cluster 3 | 0 | 875 | 0 | 0 |
| Cluster 4 | 0 | 107 | 0 | 0 |
| Noise | 47 | 378 | 366 | 664 |

One cluster contains 97.5% of the products, including almost all of NOVA 1, 3 and 4 (Table 9). There is no empty space between these classes, so DBSCAN cannot separate them. The four small clusters contain almost only NOVA 2 products. Clusters 1, 3 and 4 are fats, with more saturated fat in each one, and cluster 2 is salt. The sugars of NOVA 2 stay in the large cluster, because other sweet products connect them to the center.

## t-SNE

t-SNE makes a two-dimensional map where similar products are close to each other. We can only interpret small distances. The size of the groups and the distances between them do not have a clear meaning. We used a perplexity of 30.

**Figure 10.** t-SNE map of the original features (`reports/figures/tsne.pdf`).

NOVA 2 forms small, clear groups, mostly at the edge of the map (Figure 10). The largest one, on the right, contains fats. NOVA 1 also has its own regions, for example cereals at the top and fruit juices on the left. Cheese, which is mostly NOVA 3, lies at the bottom. In the rest of the map, NOVA 3 and NOVA 4 are mixed.

## Self-organizing map

A SOM is a grid of nodes. Each node learns a typical nutrient profile, and nodes next to each other learn similar profiles. We trained a grid of 20 × 20 nodes and placed each product on the node that is most similar to it.

**Figure 11.** Products on the nodes of the SOM. Points are moved slightly at random so that products of the same node do not cover each other (`reports/figures/som.pdf`).

NOVA 2 is again the clearest class: 72.9% of its products lie in the 7 nodes where it is the largest class, at the corners and the top edge of the map (Figure 11). These nodes contain mainly fats, sugars and salt. NOVA 1 forms one group of cereal products such as pasta and rice, and one of fruit and juices. NOVA 4 is the largest class in 323 of the 400 nodes, partly because it has the most products. NOVA 3 is mixed with it: only 25.1% of NOVA 3 lies in nodes where it is the largest class.

## Comparison

All four methods give a similar result. They group the products by type of food, such as fats, sugars, cereals or cheese, and not by how much they are processed. A type of food matches a NOVA group only in some cases, mainly the fats and salt of NOVA 2. t-SNE and SOM show more detail than the clusters on PC1–PC2, because they use all 8 features and not only two components. However, NOVA 3 and NOVA 4 are mixed in all four results.

## References

9. MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability*, 1, 281–297.
10. Ester, M., Kriegel, H.-P., Sander, J., & Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. *Proceedings of the Second International Conference on Knowledge Discovery and Data Mining (KDD-96)*, 226–231.
11. van der Maaten, L., & Hinton, G. (2008). Visualizing data using t-SNE. *Journal of Machine Learning Research*, 9, 2579–2605.
12. Kohonen, T. (1982). Self-organized formation of topologically correct feature maps. *Biological Cybernetics*, 43, 59–69.
