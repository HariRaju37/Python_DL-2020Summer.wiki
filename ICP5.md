### ICP5:

ICP5 is all about learning of Linear Model and Regression Model

**Task 1:**

Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).

**Procedure:**

Import the necessary libraries pandas and mat plot

Import train data set and create the data frame.

imported mat plot library for plotting the scatter plot.

Plotted scatter plot with the columns GarageArea and salePrice.

Now removed outlier data considering garage area with greater than 334 and less than 576 and created new dataframe.

Plotted scatter plot with the newly created data frame after removing outlier data.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP5/Documentation/Task1_gaf.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP5/Documentation/gaf_output1.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP5/Documentation/gaf_output2.PNG)

**Question 2:**

Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score. 

**Procedure:**

Import the required libraries pandas, mat plot and numpy

Import the winequality-red.csv dataset and create data frame out of it.

Got the numeric_features from the data frame.

By using the quality column got the correlation.

Deleted null values.

Remove missing values.

Created model for linear regression.

Split the data as train and test data.

Trained the model with the train data.

Got the R2 score and RMSE score.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP5/Documentation/Task2_winequality.PNG)

Output:

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP5/Documentation/wine_op.PNG)




