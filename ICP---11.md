For our lesson 4 in Deep Learning, we discussed image classification with CNN

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=7bd3127e-993b-4be3-a990-abfb0049a37e

For this ICP we were given source code that would run cnn image classification on image files in from the keras database called CIFAR10.  With a longer build time I only ran it once and received a 60% accuracy.

![img1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.2/DL4-OG-Acc.jpg)

1.	For the first problem we were told to add different layers to the model.  We added more convolutional layers with more feature maps and in the end, we had connected layers with more units as well.  Overall, I believe the purpose of this was to help get rid of components in the data images that were not useful to the overall purpose of the program.  When ran I received a received a similar accuracy of 59%.  

![img3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.2/DL4-1-Acc.jpg)

![img2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.2/DL-4-second.jpg)

2.	I predicted the images for both models that were created.  I saved both of the models and tested the first 4 images of the test data.  In the original model, it predicted the first 2 wrong, but then the second 2 correct.  In the second model it predicted all 4 images correctly.  This is why I believe the second models’ purpose was to get rid of the information in the images that were not useful and caused misrepresentation of the images, this like backgrounds in the images.  When I checked the data probability, I could see in the probability matrix and see how probable all of the classes were to one specific test image.  In the first model, I could see that the correct image was usually a runner up in the probability matrix.  In the second model those roles were reversed and the correct image had the highest probability.

![img4](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.2/DL-4-predictions%20.jpg)

3.	For the third problem of our assignment we were told to use a history object to plot our values out and I had a lot of errors getting the history object assigned so I did not have time to do so.  However, based on watching my epochs run I could image a slight increase in accuracy from 50% to 59% and a decrease in loss as it started at a larger number and worked down into the low 1.10 area.
