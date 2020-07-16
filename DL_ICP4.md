### Objective

### Image Classification with CNN

### ICP and Bonus Task

### Panopto Recording

### References


**Objective:**

ICP 4 is about image Classification with CNN by Training the and Evaluating the model.

**Task 1:**

Follow the instructions given(for a)and then report how the performance changed.

**Steps:**

Import required libraries keras, cifar10, numpy

Read the cifar10 data

Split the data into train and test

Change into float type and dividing it by 255to normalize the data.

Change the categorical data to numerical data.

Initializing the deep learning sequential model.

Adding below layers to the existing model

Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3

Adding dropout layer 0.2

Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3

Adding MaxPooling2D layer of pool size (2,2)

Flatting the layer

No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2

No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2

Adding a final layer of softmax to generate the predicted outputs.

No of epochs were given is 2, as per the system configurations constrains. 1.The loss function used is categorical_crossentropy and LR is 0.01, a 

metric used is accuracy

Accuracy is 10.51%

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP4/Documentation/1.PNG)

**Task 2:**

predict the first 4 image of the test data. Then, print the actual label for those 4 images

**Steps:**

Find predicated value using model.predict by passing the test image

Find predict class using model,predict_classes to the same test image

Loop through the above steps for the range of 4

Find the actual value

Finally get the actual prediction and predicted prediction

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP4/Documentation/2.PNG)

**Task 3:**

Visualize Loss and Accuracy using the history object

**Steps:**

Get the history object by passing the train and test object to model.fit()

Take accuracy and value_accuracy and plotted the graph.

For loss, take loss and loss values using the history object from given code to plot object.

Plotted graph for both loss and accuracy

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP4/Documentation/4.PNG)

**Bonus Question:**

Program the question 2 using the saved mode

**Steps:**

Save the model from the question 1

Find predicated value using model.predict by passing the test image

Find predict class using model predict_classes to the same test image

Loop through the above steps for the range of 4

Find the actual value

Finally get the actual prediction and predicted prediction

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP4/Documentation/5.PNG)

### Panopto Recording

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a428ec4a-5730-44ae-86fe-abfa016df0ea

### ### References

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow

https://towardsdatascience.com/a-walkthrough-of-convolutional-neural-network-7f474f91d7bd

http://cs231n.github.io/convolutional-networks/

https://www.youtube.com/watch?v=AgkfIQ4IGaM

https://adeshpande3.github.io/adeshpande3.github.io/A-Beginner's-Guide-To-Understanding-Convolutional-Neural-Networks/
