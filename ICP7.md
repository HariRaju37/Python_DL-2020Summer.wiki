### Objective

### Tokeneization, POS
 
### Entity Extraction

### Bigram, Tigram

### Panopto Recording

### References

**Objective:**

The objective of this ICP is learning NLP algorithms like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model and working on those algorithms.

**Task1:**

**a) Use SVM and see accuracy changes**

**Steps:**

Creates train and test data from fetch_20newsgroups dataset by importing sklearn datasets.

Created SVM model.

Passed the trained data to fit in to the model.

Found predicated data with the test data.

Calculated accuracy score

**b) Change the tfidfvectorizer to use bigram**

**Steps:**

Changed the trained data with nggram range(1,2).

Created MultinomialNB model

Passed the trained data to fit into the created model.

Found predicated score on the test data

Calculated score.

**c) Setargument stop_words='english'**

**Steps:**

Changed the trained data with stop words english.

Created MultinomialNB model

Passed the trained data to fit into the created model.

Found predicated score on the test data

Calculated score.

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task1_1.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task1_output.PNG)

**Task 2:**

Extract google wiki page content to a text file using BeautifulSoup

**Steps:**

Hit the google wiki url with urllib.request.urlopen() method.

Modify the source content with html parser using BeautifulSoup library.

**Task 3:**

Save the wiki page content into a text file

Created a file called 'input.txt' and written the content of the wiki page got from 2nd question into it.

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task2.PNG)

**Output:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task2_output.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task2_inputfile.PNG)

**Task 4:**

Apply different word algorithms on the created file input.txt

**Steps:**

Imported nltk library and required packages.

Applied word_tokenization and sentence_tokenization on the file.

Applied POS using nltk.pos_tag() method after tokenization.

Applied PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.

Applied Lemmatization on the tokenized content.

Applied ngrams with count 3 on the tokenized content.

Applied Name Entity Recognization.

**Code:**

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task3.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task3_1.PNG)

Output:

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task3_worktokeneizer.PNG)

![](https://github.com/HariRaju37/Python_DL-2020Summer/blob/master/Python/ICP7/Documentation/Task3_stem_lemma_trigram.PNG)

**Panopto Recording**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=604b16ff-3b01-4564-899d-abeb003bb36c

**References:**

https://www.learnpython.org/

http://www.w3resource.com/python-exercises/

