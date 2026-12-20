# Customer Segmentation with K-Means Clustering

Groups a wine retailer's customers by the promotional offers they responded to, so that future offers can be aimed at groups with similar buying behaviour rather than at the whole customer list.

All work is in [`Clustering Case Study - Customer Segmentation with K-Means - Tier 3.ipynb`](Clustering%20Case%20Study%20-%20Customer%20Segmentation%20with%20K-Means%20-%20Tier%203.ipynb).

## Data

[`WineKMC.xlsx`](WineKMC.xlsx), two sheets:

| Sheet | Contents |
|---|---|
| Offers | 32 promotional offers, each with campaign month, wine variety, minimum quantity, discount, country of origin and whether the wine is past its peak |
| Transactions | 324 records of which customer responded to which offer |

The transactions were reshaped into a 100 customer by 32 offer matrix, with 1 where a customer took up an offer and 0 where they did not.

## Method

1. **Choosing the number of segments.** The elbow method on within cluster sum of squares pointed to K = 4. The silhouette score peaked at K = 5. K = 4 was carried forward as the working segmentation.
2. **K-Means segmentation** of the 100 customers on their offer responses.
3. **Visualisation.** PCA reduced the 32 offer columns to two components so the segments could be plotted and checked by eye.
4. **Segment profiling.** Each customer's segment was mapped back to the offers they took up, to compare which offers each segment responds to.
5. **Comparison with other algorithms:**

| Algorithm | Segments found | Note |
|---|---|---|
| K-Means | 4 | Chosen K from the elbow method |
| Affinity Propagation | 14 | Sets its own number of clusters, too fragmented to act on here |
| Spectral Clustering | 4 | Graph based, run with K = 4 for a like for like comparison |
| Agglomerative (Ward) | 3 | Run with K = 3, compact and easy to interpret |
| DBSCAN | 4 at eps = 1.0 | Very sensitive to eps, labels low density customers as noise |

## Why it matters

Response data of this kind exists in most businesses that send offers: retail promotions, bank product campaigns, loyalty programmes. Segmenting on behaviour rather than on demographics gives a direct answer to "who responds to what", which is the question a campaign budget depends on.

## Tools

Python, pandas, NumPy, scikit-learn (KMeans, PCA, silhouette score, AffinityPropagation, SpectralClustering, AgglomerativeClustering, DBSCAN), Matplotlib, Jupyter

## Author

Michael I. Jumbo · [LinkedIn](https://www.linkedin.com/in/ikechukwu-michael-jumbo-mba-b7340974) · [GitHub](https://github.com/MIJUMBO)
