### Objective

### Sentiment Analysis on imdb dataset

### Panopto Recording

### References



**Objective:**

The Objective of this ICP is to learn the types of ANNs and Recurrent Neural Network.


**Sentiment Analysis on the imdb dataset**:

Three tasks were given for the given use case

**Task1:**

In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.

**Steps:**

There are three mistakes which needs to be corrected to execute the code properly.

Give the vale for input_dim variable. The input dimension should be 2000.

The output neurons should be 3 as there are three values in the target column of the dataset

The activation function should be softmax instead of sigmoid

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task1code.PNG)

Output:

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task1output.PNG)


**Task2:**

Add embedding layer to the model, did you experience any improvement?

**Steps:**

Imported Embedding from keras layers.

Added Embedding hidden layer

plotted the accuracy

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task2code.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task2output.PNG)


**Task3:**

Apply the code on 20_newsgroup data set we worked in the previous classes

Imported the fetch_20newsgroups dataset

Run the given code on the fetch_20newsgroups dataset.

Found the accuracy.

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task3code.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/DeepLearning/DL_ICP3/Documentation/Task3output.PNG)


**Panopto recording:**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=48bb9b33-af7b-4985-a1fd-abfa002dabfd


**References:**

https://towardsdatascience.com/tagged/word2vec

https://medium.com/@Aj.Cheng/word2vec-3b2cc79d674

https://medium.com/tag/word2vec

https://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/
