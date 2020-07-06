For the second question of the exam we had to use K-means clustering on a dataset

To start we checked the data for null values of which there were none.  After that the data data to be focused on was processed.  From there a graph to visualize the data was created.  Then an elbow graph to determine the number of clusters was created and displayed. The data showed 5 clusters would be optimal so then the data was trained with 5 clusters and then the silhouette score was produced as well as a final scatter plot with the clustered data shown.

a) The elbow method suggested the biggest change in the slope of the data was produced from 5 clusters

b) We produced a silhouette score of about 0.55 and the data did not need to be cleaned up after checking.  A silhouette score of 0.55 tells us that the individual clusters are not too compact or dense as a score of 1 would be interpreted as dense clusters, but a score of 0 would indicate the clusters were too spread and not dense enough. I think around 0.5 indicates a healthy spread of the data in the clusters.

c) The clustering results indicate that the data was split well among 5 clustered groups that could be interpreted later for unsupervised machine learning purposes.  Before the data was trained you could easily see the 5 clustered groups so I think that the end result was success in that the groups were clustered appropriately.

![image_1](https://github.com/Daylanq10/Python-DL_2020/blob/master/Python_Exam-Q2/Exam-1.2.jpg)