### Objective

### Reconstructing the Image

### Bonus Question

### Panopto Recording

### References


**Objective:**

This ICP is about Simple autoencoder-Reconstructing and Stacked autoencoder

**Task 1:**

Add one more hidden layer to autoencoder to the given source code.

**Task 2:**
Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

**Steps:**

Import the required libraries.

Create the encoding model.

Add one more hidden layer with relu activation

Create the decoder model.

compile the auto encoder model.

Create train and test data and split it.

fit the autoencoder model and create the history object with 5 epochs.

Now use autoencoder to predict the data on test data.

Plotted 10 figures for original and reconstruction model figures.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP6/Documentation/1.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP6/Documentation/2.PNG)

**Task 3:**

Repeat the question 2 on the denoisening autoencoder.

**Steps:**

Utilized question 1 code and added noise factor 0.5 to the train and test data.

Create the decoder model.

compile the auto encoder model.

Create train and test data and split it.

fit the autoencoder model and create the history object with 5 epochs.

Now use autoencoder to predict the data on test data.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP6/Documentation/2_1.PNG)

**Task 4:**

plot loss and accuracy using the history object.

**Steps:**

Plotted the loss and accuracy plots for both question 1 and 2.

Get the history object by passing the train and test object to model.fit()

Take accuracy and value_accuracy and plotted the graph.

For loss, take loss and loss values using the history object from given code to plot object.

Plotted graph for both loss and accuracy.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP6/Documentation/3.PNG)

**Bonus question:**

Visualize the compressed version of the input data in the middle layer

Steps:

Created encoder images using test data with predict method.

Using matplot, plotted the images for test data and encoded image data.

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP6/Documentation/4.PNG)

**Panopto recording**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b0b00224-2c1b-44e1-b0d5-ac02004247f9

**References:**

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

https://towardsdatascience.com/a-walkthrough-of-convolutional-neural-network-7f474f91d7bd



