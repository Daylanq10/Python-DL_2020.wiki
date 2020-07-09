For ICP-9 we focused on the basics of deep learning neural networks information.

1. For the first problem of we had to use the history object to plot the loss and accuracy for both our training data and testing data where we can see that the training data in the accuracy scenario looks like it follows a large upward trend to start until it begins to flatten out near the end of the epochs showing it has an overall positive trend while the training data seems to have a slight increase, but the main focus for me is the training data so we can see that the data is being properly trained.  In the loss data we can see the the training data seems to start rather high but then trends down very low by the end of the epochs showing that the tend for data lost was declining.

2. For the second problem we were to plot an image of the test data and then check the prediction of the image based on the trained data.  I found a random image at index 100 of the image data, rescaled it to the appropriate size, then passed it into the trained data.  For the output the program classified it as a 6 which was correct based upon the image.

![image-2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%205.1/DL-2.1_2.jpg)

![image-1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%205.1/DL-2-images.jpg)

3. For the third problem we had to add another hidden layer for the data to be trained through and also change the activation from 'relu' to 'sigmoid' or 'tanh'.  For both 'sigmoid' and 'tanh', even with another layer added, the results of the accuracy were both lower than when trained with 'relu' and the loss was also significantly higher.  Once ran with 'relu' having another layer added the program took longer to execute and the results had a slightly higher accuracy but also a significant increase in loss.

![image-3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%205.1/DL-2.3.jpg)  

4. For the fourth problem we had to get rid of the scaling of the image data being tested an see how if affected the results.  Without scaling the results showed that the accuracy was slightly lower (by about 0.01), however the data loss was significantly increased indicating that having the data scaled would provide better results for the trained data.

![image-4](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%205.1/DL-2.4.jpg)