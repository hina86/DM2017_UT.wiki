### What was my goal?

I have changed the text mining strategy now as the result of classification were not good. Now I am making bigrams and trigrams from the text.

### What is the difference with the previous step?

* First, I convert the text into tokens and clean it from all numbers, punctuations and special characters.
* then I remove the stop words.
* then I make combinations of 2 words from the these tokens
* Convert it using dfm() i.e document feature matrix.
* write the matrix into a CSV file named bigram.
* Similarly, I have made a CSV file for Trigrams i.e 3 words combinations.

you can find the new CSV files in the code section. Also, I am uploading the new text mining code in the code section named as iteration_3_TM

## sparse Terms

In the first iteration, I did not remove the spare terms. so in this iteration, I tried to remove spare terms and the threshold value for spare terms was 0.95. this means that if a term appears in at least 5% of the commits that include that term. As we have 934 rows of data so there is this challenge of selecting the threshold...if I make the criteria too strict than a lot of words are filtered out. 

## Result- With Bigrams 

The following results are obtained after feeding the CSV file containing the bigrams into the classifier. And you can see that the result has improved.

![](https://cloud.githubusercontent.com/assets/4312244/26300948/4f743092-3ee8-11e7-9a0a-5e2530899709.png)

The AUC result gives us more precise answer over the performance of each algorithm.

![AUC](https://cloud.githubusercontent.com/assets/4312244/26301107/cb2cc7e4-3ee8-11e7-8f83-2bc7b30a2258.png)

According to the ROC curves above the performance of linear SVM is approximately 0.93 and the average performance over all the classifiers is 0.70.

# Word Cloud

Word cloud extracted from the bigrams is as follows it contains the top 50 most frequently occurring bigrams

![](https://github.com/hina86/DM2017_UT/blob/master/img/bigram_cloud.png)


## Result- With Trigrams 

The following results are obtained after feeding the CSV file containing the trigrams into the classifier. And you can see that the result has not improved. instead, the classifiers are overfitting the models as shown by the AUC of the train datasets.

![](https://github.com/hina86/DM2017_UT/blob/master/img/ite3-test%20with%20train%20data.png)

Results with Test dataset:

![](https://github.com/hina86/DM2017_UT/blob/master/img/ite3-result-roc.png)

The AUC of ROC curve explains the result of each algorithm precisely.

![](https://github.com/hina86/DM2017_UT/blob/master/img/ite3-auc.png)



