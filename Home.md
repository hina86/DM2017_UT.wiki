# Identification of Energy Related Projects in GITHUB

### Explanation of project

Nowadays, the attraction to the energy aware software projects have been increasing. The project idea is to mine the Github data (specifically the commit messages), in order to identify the frequent occurring energy terms and based on these terms classify the commits as energy related or not energy related . 

### Goals

Develop a test and train dataset for this project by extracting the data from the Github.
To identify top energy-related terms used in energy-aware commits.

### Dataset

For this project we are extracting train data from the results of  paper “Mining Energy- Aware Commits” and for unlabeled test data we are extracting  the Github data from Githubarchive.org 

### Tools

R Language-
RStudio- 
Microsoft office Excel

### Analysis methods

The steps to obtain the binary classifier are as below

Data extraction and preprocessing
Vectorization of commits and feature engineering.
Split the Training data into 80-20 sets
Train 4 different  classifiers (SVM, Naive Bayes, logistic Regression, randomforest). K-Fold cross validation will be used for evaluation of classifier on training set to prevent over and under fitting.
To calculate ROC, precision, recall, f-score of these classifiers with the test data (labeled data)  to see which one performs better. 
Based on performance measures (f-score) calculated we make an ensemble of classifiers.
Prediction with the unlabeled data.


### Expected Result

At the end of this project, we expect that the classifier be able to identify a given repository as energy related or unrelated based on its commit messages. And use the classifier to label new data.