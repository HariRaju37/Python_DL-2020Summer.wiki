### Objective
### Sentiment Analysis on Twitter data
### Grid Search
### Bonus Question
### Panopto recording
### References


**Objective**:

The objective of this ICP is about sentimental analysis on twitter data using Artificial Neural Network and Recurrent Neural Network

**Sentiment Analysis on Twitter Data:**

**Task1:** 

Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

Steps:
Import the required libraries.

Read the CSV file using pandas data frame.

Take only necessary two columns in the data frame.

Replace the special characters in the text data.

Convert the text data into lower case.

Maximum features taken is 2000.

Use tokenizer and perform fit to text and text to sequence methods on the text data.

Initialized the sequential layer

Added the embedded layer, dropout is 0.2 and output layer is softmax

Loss used is categorical_crossentropy, the optimizer is Adam and Metics is accuracy.

Converting the categorical Y data to the numerical format and split it into test and train data.

Called the model Fit on the train data to calculate accuracy and loss values.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP5/Documentation/1.PNG)


**Grid Search:**

**Task 2:**

**Apply GridSearchCV on the source code provided in the class**

**Steps:**

Same steps were followed as Task1 but the model used here is KerasClassifier.

Used the grid search CV to find out the best hyper parameters to train the model.

Initialized the Grid Search Model with the above parameters while fitting the model on the train data.

found the accuracy for the tuned parameters.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP5/Documentation/2.PNG)

**Task 3:**

Apply the code on spam data set available in the source code.

**Steps:**

Used spam data set to create data frame.

Removed unnecessary columns.

Removed special characters from text data.

Converted text data into integer using Label Encoder.

Split the data into train and test data.

Initialized model and compiled.

Found the accuracy and loss.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP5/Documentation/3.PNG)


**Bonus Question:**

Visualize Loss and Accuracy

**Steps:**

Plotted loss and accuracy plots for both question 1 and 3.

Get the history object by passing the train and test object to model.fit()

Take accuracy and value_accuracy and plotted the graph.

For loss, take loss and loss values using the history object from given code to plot object.

Plotted graph for both loss and accuracy.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP5/Documentation/bonus.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP5/Documentation/bonus_1.PNG)

**Panopto Recording:**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a428ec4a-5730-44ae-86fe-abfa016df0ea


**References:**

https://stackoverflow.com/questions/47788799/grid-search-the-number-of-hidden-layers-with-keras

https://medium.com/@erikhallstrm/hello-world-rnn-83cd7105b767

https://towardsdatascience.com/exploring-activation-functions-for-neural-networks-73498da59b02

https://medium.com/lingvo-masino/introduction-to-recurrent-neural-network-d77a3fe2c56c