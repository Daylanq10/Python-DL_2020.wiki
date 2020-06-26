For ICP-3 we learned about the clustering method of machine learning

1.	 For the first part of the problem we had to prepare the data by removing null values and replacing them with the mean values of the column it belonged to.  After that I used the elbow method to find the biggest change in the slope to determine how many clusters would be required for the best reading of the data.  After that the data was trained with three clusters in the KMeans algorithm.

2.	For part two I calculated the score for the previous clustering and had a rather high value of 79%.  I played around with the data and tried to determine what would give me the best silhouette score and decided purchases and one-off purchases worked the best.  

3.	I applied feature scaling and further improved my score to 80% which makes sense when thinking about how scaling allows the data to not allow a certain feature to dominate over another.

4.	I applied PCA to the dataset and that further improved my score.

Bonus – 1.	I applied the kmeans algorithm to the dataset and then calculated my silhouette score which was further improved to 81%.

Bonus – 2.	In the application of graphing the pca data It looked similar to the graph of my scaled value.  However, the data was skewed more into the negative area and more rounded and less linear.

![image_1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%203.2/Graphs.png)

![image_2](https://github.com/Daylanq10/Python-DL_2020/blob/a3b972df2b435318e7d76b73a64261a0a6da2bc7/ICP%20-%203.2/Output-3.2.png)