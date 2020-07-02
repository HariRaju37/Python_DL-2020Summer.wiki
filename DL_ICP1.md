### Objective

### Diabetes prediction

### Task 2 and Task 3

### Panopto Recording

### References


**Objective:**

The objective of this ICP is introduction to Deep Learning on keras. we are given with the use case of predicting the diabetes disease with the given dataset and we are required to add more dense layers to the existing code and check the accuracy.

**Task1:**

Add more dense layers to the existing code and check how the accuracy changes.

**Steps:**

For the given code, added one more dense layer with input argument 30.

Could see the increased in mapping parameters value 930.

Loss score became 0.59 and accuracy is 0.72

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q1code.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q1output.PNG)

**Task 2:**

Change the data source to Breast Cancerdataset * available in the source folder and make required changes

**Steps:**

Import the given csv file.

split the data set with target column 'diagnosys' and created data.

split the data into train and test data.

Used label encoder to change the char target column value to numeric.

Now created the Sequential() instance and added hidden layers to it.

Fit the model with trained data.

Found out the summary and evaluation

Loss score is 0.32 and accuracy is 0.91

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q2code.PNG)

Output:

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q2output.PNG)

**Task 3:**

Normalize the data before feeding the data to the model and check how the normalization change your accuracy

**Steps:**

Imported the given csv file.

split the data set with target column 'diagnosys' and created data.

split the data into train and test data.

Used label encoder to change the char target column value to numeric.

Now created the Sequential() instance and added hidden layers to it.

Fit the model with trained data.

Before sending the trained and test data to model created standard scaler object and scaled the data using it.

Observed the loss score is 0.18 and accuracy is 0.96

**code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q3code.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/Documentation/Q3output.PNG)

**Panopto recording:**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e4e9bec7-8431-4c63-8aa3-abec017c5275

**References:**

https://www.youtube.com/watch?v=yX8KuPZCAMo

https://www.linkedin.com/pulse/list-useful-links-videos-slides-articles-deep-farshid-pirahansiah?articleId=6274891035365732352#comments-6274891035365732352&trk=prof-post