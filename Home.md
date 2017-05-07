# Identification of Energy-Related Projects in GITHUB

### Explanation of project

Nowadays, the attraction to the energy-aware software projects has been increasing. The project idea is to mine the Github data (specifically the commit messages), in order to identify the frequent occurring energy terms and based on these terms classify the commits as energy related or not energy related. An energy related commit is the one in which some change is made to the source code with the intention of saving energy. For example, if the source code is related to some mobile app than a change in the source code like: "putting the screen to sleep when the phone is idle", is considered to be an energy related change as this change is made with the intention of saving battery or energy. so the commit related to this change is Energy-aware commit.

### Goals

* Develop a test and train dataset for this project by extracting the data from the Github.
* To identify top energy-related terms used in energy-aware commits.

### Dataset

For this project, we are extracting train data from the results of  paper “Mining Energy- Aware Commits” and for unlabeled test data we are extracting  the Github data from Githubarchive.org 

### Tools

* R Language-
* RStudio- 
* Microsoft office Excel

### Analysis methods

The steps to obtain the binary classifier are as below

* Data extraction and preprocessing
* Vectorization of commits and mining (term frequency-inverse document frequency (TF-IDF, sparsity, rank, etc.).
* Split the Training data into 80-20 sets
* Train 4 different classifiers (SVM, Naive Bayes, logistic Regression, random forest). K-Fold cross validation will be used for evaluation of classifier on the training set to prevent over and under fitting.
* To calculate ROC, precision, recall, f-score of these classifiers with the test data (labeled data)  to see which one performs better. 
* Based on performance measures (f-score) calculated we make an ensemble of classifiers.
* Prediction with the unlabeled data.

![](https://cloud.githubusercontent.com/assets/4312244/25744249/7204d6f6-31a1-11e7-84f5-1b69cce432f3.png)

### Expected Result

At the end of this project, we expect that the classifier is able to identify a given repository as energy related or unrelated based on its commit messages. And use the classifier to label new data.