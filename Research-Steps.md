This research can be done in several iterations. In each iteration, we will take the following steps:

1.Text mining of the commit messages in 

2.Train the classifier using different algorithm. The final result would be based on majority of votes. 

3.Check to see if we have signs of overfitting result

4.Evaluate the classifier with the F-score

5. If the F-Score is not good enough, we should feed the train part with more data. Therefore, we go throw some unlabeled repositories, and try to label them based on the **commit messages, and their wikies**.

6.Back to 1 in order to obtain better F-score

7.We can ask the classifier to label all unlabeled repositories.

8.Among those repositories which identified as energy related, we can perform some clustering(Kmeans) algorithm to obtain all different aspects of energy. 

![steps](https://cloud.githubusercontent.com/assets/4312244/25716617/5404f2a6-3108-11e7-9316-89309d144233.png)