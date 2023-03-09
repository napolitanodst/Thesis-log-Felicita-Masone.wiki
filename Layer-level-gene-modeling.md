Differential expression analyses are stored in modeling_results. Three strategies have been used to perform differential expression (DE) analyses using the layer-enriched expression profiles: "ANOVA", "pairwise" and "enrichment".
1. ANOVA: for this model has been tested for each gene whether the log normalized gene expression counts are variable between the layers by computing F-statistics.
2. Pairwise: for this model have been computed t-statistics for each pair of layers resulting in t-statistics with double-sided P-values.
3. Enrichment: for this model have been computed t-statistics comparing one layer against the other six using the layer-level data

<img width="660" alt="colnames modeling results" src="https://user-images.githubusercontent.com/125889235/224093234-4afab8e6-b2ed-4f74-b905-4050c4887360.png">

The values of the statistics of the performed DE analyses, stored in modeling_results, can be obtained for each gene of interest. In the following example, I printed the row representing the FREM3 gene from the ANOVA analysis

<img width="784" alt="Screenshot 2023-03-09 161100" src="https://user-images.githubusercontent.com/125889235/224096476-e7ce5367-dcac-4cc2-bce1-1d98dd06d578.png">
