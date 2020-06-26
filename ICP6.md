* ### Objective
* ### Kmeans Algorithm
* ### silhouette score
* ### Bonus Task
* ### Panopto Recording
* ### References

**Objective:**

The objective of this ICP is about implementing KMeans algorithm and learning the elbow method to find the number of clusters
with KMeans algorithm and then calculating the silhouette score for the above clustering and then apply feature scaling and PCA
on the same dataset.

**Task1:**

Implement KMeans, remove null values and find the number of clusters using elbow method.

**steps:**

Imported CC.csv dataset in to the project

Created data frame using the given data set.

Using isnull() method found the null values.

Deleted the null values using mean() method.

splitted the data into x and y with the required columns.

Passed input data and plotted the graph using elbow method then concluded the number of clusters.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/1.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/2.PNG)

**Task2:**

Calculate the silhouette score for the above clustering.

**steps:**

Created KMeans model and passed the x data.

x data got to fit into the model.

Predictied values passing x values.

found the score.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/3.PNG)

**Task 3,4 and bonus questions:**

Apply scaling,PCA and visualizations

**steps**:

Initialized scaler and passed the x data to fit into the model.

got x_scaler model from transform() method.

Initialized PCA object.

Gotx_pca data and fit into the model.

predicating the data with predict() method.

Now found the score and we can see the reduction in the value of the score.

Plotted the clusters with prediction data.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/4.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/3_1.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP6/Documentation/5.PNG)

### Panopto Recording

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a9a9edd2-3ae6-457c-905c-abe6002e4a85

### References

http://machinelearningmastery.com/machine-learning-in-python-step-by-step/

http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html

https://www.analyticsvidhya.com/blog/2015/08/comprehensive-guide-regression/

http://scikit-learn.org/stable/modules/clustering.html

http://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_digits.html