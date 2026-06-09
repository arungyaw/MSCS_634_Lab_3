# MSCS_634_Lab_3

# Arun Gyawali

## Lab 3: Clustering Analysis using K-Means and K-Medoids Algorithm

### Purpose of the Lab

The purpose of this lab is to explore clustering techniques using the Wine Dataset from the sklearn Python library. In this lab, K-Means and K-Medoids clustering algorithms were applied with k = 3 because the dataset contains three actual wine classes. The goal was to compare how well each algorithm grouped the wine samples based on their chemical features.

### Key Insights from Clustering Results

Both K-Means and K-Medoids were applied after standardizing the dataset using z-score normalization. Standardization was necessary because the Wine dataset contains features with different numeric scales.

The clustering results were:

| Algorithm | Silhouette Score | Adjusted Rand Index |
| --------- | ---------------: | ------------------: |
| K-Means   |           0.2849 |              0.8975 |
| K-Medoids |           0.2676 |              0.7411 |

K-Means produced better clustering results than K-Medoids. It had a higher Silhouette Score, which means its clusters were slightly more compact and better separated. It also had a higher Adjusted Rand Index, showing that the K-Means clusters matched the actual wine classes more closely.

The PCA scatter plots showed that K-Means created more clearly separated clusters, while K-Medoids also formed meaningful groups but showed slightly more overlap. The K-Means centroids were marked with red X symbols, and the K-Medoids medoids were marked with red diamond symbols.

### Challenges and Decisions

One challenge was that K-Medoids is not included in the standard sklearn clustering module, so the `scikit-learn-extra` package was used. Another important decision was to standardize the dataset before clustering to make sure all features contributed fairly to the distance calculations.

PCA was used only for visualization so the high-dimensional Wine dataset could be shown in two dimensions. The clustering models were trained on the full standardized dataset.

### Conclusion

Overall, K-Means performed better for this dataset based on both the Silhouette Score and Adjusted Rand Index. K-Means is preferable when clusters are compact and well separated, while K-Medoids may be more useful when the dataset contains outliers or when actual data points are needed as cluster centers.
