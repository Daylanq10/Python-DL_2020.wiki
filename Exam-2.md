# REPORT

## INTRODUCTION
This project was a group collaboration over Deep Learning modules in Python.

| Team Members |
| ------------ |
| Anh Nguyen |
| Daylan Quinn |
| Omer Khan |
| Anshit Saxena |
| Srichakradhar Nagireddy |


## OBJECTIVES

The first objective was to implement text classification on a review’s sentiment dataset using a CNN model.  With the addition of embedding in the model and dropout, the model improved accuracy and overcame overfitting. A CNN model was implemented using a Functional model in Keras.

The third Objective was to create an LSTM model on 10 Monkey Species Dataset from kaggle. Comparison needs to be shown between the models trained with scaling of images and without scaling of images. Saving and loading the model to predict the images and check accuracy of the prediction

The fifth objective was to apply the autoencoder technique on the CIFAR-10 dataset and use a convolutional neural network to train a system that predicts the labels for each encoded image. The accuracy of this technique was to be compared with another technique where the model was trained with PCA and then the data was passed into the CNN. 

## APPROACHES/METHODS

The various approaches and methods used in the project involve the use of the deep learning module keras using various models to train/test data.

## WORKFLOW
The workflow of the project was split up between the five members of the group. We all worked over individual problems and shared them between the group. The discussion about each question is below.

# Q1

### Dataset
The data used in this problem was a train tsv file with 156060 lines.  It had columns of PhraseId, Phrase, and Sentiment.  The Phrase column was and Sentiment are the data we are concerned with.  The Phrase data was tokenized and placed into Word2Vec.  The goal was to train the model to use the Phrase data to predict Sentiment values.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/data_info.png)

### Exam Questions

A. Include Embedding layer in the design of your models and report if that leads to a better performance. 

In my original model, I created a cnn using the sequential model without embedding.  When the model ran without embedding, it had a lot higher loss and an accuracy around 60%.  When embedding was added it helped improve the loss and the accuracy to near 67%.  In my final model I created a Functional model that further improved the accuracy to nearly 68%.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/loss:accuracy.png)

B. Plot loss of the model and report if you see any overfitting problem

In the plot of loss and accuracy, you can see that the training accuracy gradually increases each epoch and the training loss decreases each epoch.  In my Sequential model I noticed overfitting in the sense that my training accuracy decreased and my training loss increased.  In the functional model the issue was not as bad, but still present.

C. What techniques you can apply to fix overfitting model

To fix the overfitting I applied a few dropout layers to get rid of the overfitting in the training.  In my functional model graphs you can see that the issue of overfitting has been removed.

![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/Q1_Acc.png)
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/Q1_Loss.png)

MODEL SUMMARY
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/model_summary.png)

PREDICTIONS
![](https://github.com/Daylanq10/Python-DL_2020/blob/master/Exam_2.1/predictions.png
)

Video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ff042cd9-1b2b-4c5c-9ec6-ac0700e41f54

# Q2

# Q3
## Tasks
Report your classification result with and without doing scaling
Save the model and then predict on the test data.
## Code for preparing the dataset with Scaling
![]()



# Q4 
### Video Link for Q4 - https://drive.google.com/file/d/1bdgrsVGONYgja2ItvOTdN2zODVcSxjkt/view?usp=sharing

# Q5 

### Dataset
The dataset used for this model was the CIFAR-10 dataset which consists of 60000 images of size 32x32 pixels. These images are equally divided into 10 category labels which include: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. Of the 60000 total images, there are 50000 training images and 10000 test images. 

### Data analysis and model prediction
Source code for the autoencoder CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_1.ipynb)

Source code for the PCA CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_2.ipynb)


![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_1.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_2.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_3.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_4.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_5.PNG)

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_6.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_7.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_8.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_9.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_10.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_11.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_12.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_13.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_14.PNG)

## Creating scatter plots for the data
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_15.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_16.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_17.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_18.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_19.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_20.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_21.PNG) 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_23.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_24.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_1/Exam1_Q3_25.PNG)
