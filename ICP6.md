* ### Objective
* ### Kmeans Algorithm
* ### silhouette score
* ### Issues
* ### Panopto Recording
* ### References

**Objective:**

The objective of this ICP is about implementing KMeans algorithm and learning the elbow method to find the number of clusters
with KMeans algorithm and then calculating the silhouette score for the above clustering and then apply feature scaling and PCA
on the same dataset.

Question 1:
Implement KMeans, remove null values and find the number of clusters using elbow method.

solution steps:
Created data frame using the given data set.
Found null values in the columns using isnull() method.
removed the null values using mean() method.
Now splitted the data into x and y with the required columns.
Passed input data and plotted the graph using elbow method then concluded the number of clusters.
