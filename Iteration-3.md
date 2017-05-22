# Bigrams and Trigrams

I have changed the text mining strategy now as result from classification where not good. Now I am making bigrams and trigrams of from the text.

* First, I convert the text into tokens and clean it from all numbers, punctuations and special characters. 
* then I remove the stop words. 
* then I make combinations of 2 words from the these tokens 
* Convert it using dfm() i.e document feature matrix.
* write the matrix into a CSV file named bigram.

Similarly, I have made a CSV file for Trigrams i.e 3 words combinations.

I have uploaded these files. Now let's see it the classification improves. Here I would also like to suggest that the feature selection mechanism http://scikit-learn.org/stable/modules/feature_selection.html  as mentioned here be used to further improve the classification process.

you can find the new CSV files in the code section. Also, I am uploading the new text mining code in the code section named as iteration_3_TM

# Word Cloud for Bigrams is as follows 
![](https://github.com/hina86/DM2017_UT/blob/master/img/bigram_cloud.png)

### What was my goal?


### What is the difference with the previous step?


### What was the input?

### What is the expected output?


### How did we do it?

### What methods have we used?

### What were the challenges?

### Overfit 

The result of test with train data:
![](https://cloud.githubusercontent.com/assets/4312244/26301424/e2885d4e-3ee9-11e7-9354-2ba11cbab528.png)

The result of test with test data

![](https://cloud.githubusercontent.com/assets/4312244/26301629/6be6867e-3eea-11e7-838a-95526db0a8b1.png)

The AUC of ROC curve explains the result of each algorithm precisely.![](https://cloud.githubusercontent.com/assets/4312244/26301708/a46a585e-3eea-11e7-9cae-de8385130645.png)



