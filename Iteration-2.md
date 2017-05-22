# Improvement in the previous code.

In the first iteration, I did not remove the spare terms. so in this iteration, I tried to remove spare terms and the threshold value for spare terms was 0.95. this means that if a term appears in at least 5% of the commits that include that term. As we have approximately 1000 rows of data so there is this challenge of selecting the threshold...if I make the criteria too strict than a lot of words are filter out. 

Also now for the selected terms, we have a final matrix consisting of rank, target and repository names. so for each repository, we calculate the score for that project. 

initial score = sum of ranks for all the terms of a single commit

Score= sum of all initial scores for a repository / No. of commits for that repository.

### What was my goal?


### What is the difference with the previous step?


### What was the input?

### What is the expected output?


### How did we do it?

### What methods have we used?

### What were the challenges?
 
## Result




![](https://cloud.githubusercontent.com/assets/4312244/26300948/4f743092-3ee8-11e7-9a0a-5e2530899709.png)


The AUC result gives us more precise answer over the performance of each algorithm.![AUC](https://cloud.githubusercontent.com/assets/4312244/26301107/cb2cc7e4-3ee8-11e7-8f83-2bc7b30a2258.png)



