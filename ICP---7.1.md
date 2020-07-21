In this lesson we learned about the basics of LSTM and types of RNN

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1d6f209c-1ae3-48c3-9c6c-abff01311264

For the ICP we were given a sentiment analysis file that took data from a csv file that used information from twitter and gave predictions of the impact of the tweet being positive, negative, or neutral.

1. For the first problem we were to save the model that was trained from the twitter data and predict the result of a tweet given to us.  Once the file was saved I created a new file to run it in. With the given text of the tweet, I used the same preprocessing given to us in the original sentiment analysis and then ran the prediction. The prediction told me that the text given to us was a positive result.  Upon reading the given text it did in fact seem positive.

![img1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.1/7.1-3%20copy.jpg)

2. For the second problem we were to apply GridSearchCV on the original code we were given. At the bottom of the file I created a new model using Keras Classifier and used that model to be able to then use GridSearchCV.  From what I understand the results I received are the optimal hyperparameters that the model could use. It told me that a batch size of 20 and epochs of 1 were the results.

![img2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.1/7.1-1%20copy.jpg)

3. For the third problem we were to use the original sentiment analysis code on a new csv file that determined spam of emails. In order to do that I replaced the pandas csv receiver and then had to replace 'sentiment' with 'v1' and 'text' with 'v2'.  I also had to alter the neurons of the dense layer from 3 to 2.  Once that ran it gave me a decently low loss and high accuracy.  Overall I think the code transitioned well to the new csv file.

![img3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.1/7.1-2%20copy.jpg)