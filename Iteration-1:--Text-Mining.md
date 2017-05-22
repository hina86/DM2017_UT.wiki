## Text Mining Phase (By Hina Anwar)



### What was my goal?

The goal of this step is to assign a score to each repository based on the average occurrence of energy-related terms in all the commit text messages.

### What was the input?

Input is the commit messages of repositories from the training dataset. 

### What is the expected output?

The output is an integer value, which will be assigned to the rank or score of the terms occurring in different commit messages. Therefore, by the end of this step, we hope to have a new dataset with three features: 
1. Project name 
2. vectorized commit messages with term frequency and scores
3. Boolean Target

![iteration 1- dataset](https://cloud.githubusercontent.com/assets/4312244/26299319/1c6287d0-3ee3-11e7-807a-65183ce6e444.png)


4. A trained classifier based on the dataset

### How did I do it?

Here I am giving steps of what I did in the first iteration of the Text mining step. you can see the implementation in the code file.

* First of all, I selected the commit msgs from the dataset and cleaned them by removing numbers and special characters.
* Then I removed all the stopwords. because the goal here was to convert the commits into vocabulary/ separate terms so that I can count the frequency of each term.
* so next I calculated the frequency of each term  (TF) within a commit. in our dataset on row contains one commit.
* once the TF are calculated than I calculated the inverse document frequency (IDF). The goal here is to rank each term and rule which applies is that "Greater frequency means low rank". IDF gives us the information that how important is a term within a commit and so we give rank to each term accordingly. this sort of assign weights to the terms depending on their importance.

#### What methods have I used?

I tried two methods for removing numbers and special characters. First, i tried something like this

`transform(data, payload_commit_msg=gsub("[^[:alnum:][:blank:]_./]", " ", payload_commit_msg))`

then I also tried the same `tm_mp()` function with "removeNumbers"  parameter. this function is available in the `SnowballC` library. As the result was same for both of the so I decided to use the SnowballC library as it was making the code much simpler. 

I used the same library to remove stopwords. `Corpus(VectorSource(t)) ` command was used to turn the commits into a vectorized format.

Now that we have a clean vectorized commit we can calculate TF-IDF.
for that i used the `DocumentTermMatrix()` function available in the e1071 library. and I set the weighting method to 
 "weightTfIdf". as result of this step I got a matrix that has the rank of each term according to its importance and frequency in the commit.

#### How do I validate the result of each step? 

For validation, I run the code and manually check the result to see if the output is acceptable.

#### What were the challenges? 

1. the first challenge was the selection of a method for cleaning data. as I was trying to remove stopwords but even when I executed the code after day cleaning some of the stopwords were back in the data and it took some time to get the right combination and order of Tm_map() function to finally remove them.

2. second challenge was to select an appropriate method for calculating frequencies and weights of the terms as there are a lot of different libraries to choose from.

3. Understanding the concept of vectorization and term frequencies was also a little confusing.



## What is the final result of this step?

The final results were data frame containing score (calculated as row sums of TF-IDF of all the terms for a single commit), repo_name and target values. 

![ROC curve for classifier ](https://cloud.githubusercontent.com/assets/4312244/26300484/e34d8ec8-3ee6-11e7-819c-875683c64454.png)


## How do I justify the poor output of this step?

The density plot below shows the scores for energy related and non-energy related commits and the data is not properly distributed. Also, just one feature "score" is not good enough to train the classifier. Even if we pass the whole matrix containing the separate terms with frequencies the results are similar because these features are not enough.


![density distribution of scores](https://cloud.githubusercontent.com/assets/4312244/26299977/70030ed0-3ee5-11e7-8b5e-088b2317177f.png)


