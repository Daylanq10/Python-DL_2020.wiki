For this lesson we learned about the types and applications of Autoencoder

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e32d2269-8fc1-451e-8fe5-ac0101216fa0

We were given a py file that implemented auto encoder on a file of images of clothes, throughout the entire ICP I used the same image for comparison

1. For the first problem we were told to add one layer to the auto encoder. With the hidden layer added, the accuracy improved a little and the loss was a little lower.

![img1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/1.w_layers%20copy.jpg)

For comparison of accuracy and loss, here is the denoised files information below

![img 19](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/2.denoise%20copy.jpg)

2. For the second problem we were to conduct a prediction on the test data and then visualize, then visualize the reconstructed data, all using Matplotlib.  Once done I could see that the reconstructed image data was a little more generalized and more usable for the system than the original test data.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_1.1%20copy.jpg" width="45%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_1.2%20copy.jpg" width="45%" ></a>

3. For the third problem we had to repeat the same thing we did in the second problem, but on another auto encoder file that denoises.  Like before, you can see the more generalized image data in the reconstructed data.  With the data being denoised, it appeared to be even more clear and ready for the machine to process.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_2.1%20copy.jpg" width="45%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_2.2%20copy.jpg" width="45%" ></a>

4. For the fourth problem we were to plot the loss and accuracy.  I did it on both py files and they both seemed to look decent.  The only thing was the denoised one had its validation data set to 0 as it was not able to show since it was denoised.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_1.3%20copy.jpg" width="45%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_2.3%20copy.jpg" width="45%" ></a>

BONUS. For the bonus I compressed the input data from the middle layer.  The results are interesting and neat to look at knowing that it had been compressed from the original image data. 

![img8](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%207.2/Figure_1.4%20copy.jpg)