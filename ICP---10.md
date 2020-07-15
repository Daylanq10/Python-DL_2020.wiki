For ICP-10 we learned about different ANNs and Recurrent Neural Network

video - 

1. For the first problem we we're given a python file over sentiment analysis that used a file of 100000 reviews from imdb with the review and if it was a positive rating, negative rating, or neither.  We were told to find 3 things in the code that was not allowing it to preform as it should.  The first mistake I found was that it was missing its input dimensions which was the (2000,) length numeric array that was representing words.  So I passed in 2000 for input dimensions.  The next error was that the outer layer had 5 neurons in it and since the review classifications were out target data I changed that 5 to 3 since it could be positive, negative, or neither.  The third mistake was that the activation for the outer layer was set to 'sigmoid' which is good for binary data but since we were working with 3 neurons in the outer shell I changed that to 'softmax.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q1%20copy.jpg" align="left" width="100%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q1-Graphs%20copy.jpg" align="left" width="100%" ></a>

2. For the second problem we were told to add an embedding layer to the code from the first problem and see if it improved anything.  I feel like I had some sort of error or maybe it was Keras overfitting but in the non embedded version I had great training accuracy and loss results, but terrible testing accuracy and loss results.  In the embedded data, the training and testing accuracy was not as ideal as it was in the non embedded data, but the testing accuracy and loss we're a lot better.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q2%20copy.jpg" align="left" width="100%" ></a>
<a href="url"><img src="hhttps://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q2-Graphs%20copy.jpg" align="left" width="100%" ></a>

3. In the third problem we were to apply the code we were given on the 20_newsgroups we previously used.  The results were decent as the accuracy was decent, but the loss was a little more than I wanted.

<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q3%20copy.jpg" align="left" width="100%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%206.1/10_Q3-Graphs%20copy.jpg" align="left" width="100%" ></a>

B. For the bonus you can see I plotted history and accuracy for most of the above problems and tested a prediction
