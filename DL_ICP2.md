**Objective:**

The objective of this ICP is to determine the Image Classification on the hand written digit data set.


**Task 1:**

using the history object in the source code, plot the loss and accuracy for both training data and validation data.

**Steps:**

Take accuracy and value_accuracy and plotted the graph.

For loss, take loss and loss values using the history object from given code to plot object.

Plotted graph for both loss and accuracy

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP2/Documentation/2.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP2/Documentation/2_2.PNG)


**Question 2:**

plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data

**Steps:**

Took 20th index value of the test data to find out the predictions.

Applied predict_classes on the 20th index value of test data

Plotted graph on that value which is 9th value in the class.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP2/Documentation/1.PNG)


**Question 3:**

Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

**Steps:**

Added two hidden layers with activation tanh and sigmoid

Found the loss has been reduced on large extent.


**Question 4:**

Removed the scaling values from the given code

After removing the scaling, loss has been increased and the accuracy got reduced.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP2/Documentation/3.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP2/Documentation/4.PNG)