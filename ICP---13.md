For this lesson we learned about the types and applications of Autoencoder

video - 

We were given a py file that implemented auto encoder on a file of images of clothes, throughout the entire ICP I used the same image for comparison

1. For the first problem we were told to add one layer to the auto encoder. With the hidden layer added, the accuracy improved a little and the loss was a little lower.

2. For the second problem we were to conduct a prediction on the test data and then visualize, then visualize the reconstructed data, all using Matplotlib.  Once done I could see that the reconstructed image data was a little more generalized and more usable for the system than the original test data.

3. For the third problem we had to repeat the same thing we did in the second problem, but on another auto encoder file that denoises.  Like before, you can see the more generalized image data in the reconstructed data.  With the data being denoised, it appeared to be even more clear and ready for the machine to process.

4. For the fourth problem we were to plot the loss and accuracy.  I did it on both py files and they both seemed to look decent.  The only thing was the denoised one had its validation data set to 0 as it was not able to show since it was denoised.

BONUS. For the bonus I compressed the input data from the middle layer.  The results are interesting and neat to look at knowing that it had been compressed from the original image data. 