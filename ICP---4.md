For ICP-4 we learned the basics of machine learning and looked at different supervised classification algorithms

VIDEO - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=038d3715-bafa-462b-99a4-abdf003232c3

1. For the first problem we looked at data from passengers on the Titanic.  With the information we were given a preprocessed file that took care of null values in the csv file and mapped women in the csv to 1 and men to 0.  From that we were to create a py file that checked the correlation of the columns of 'Survived' and 'Sex'.  My correlation came out to 0.54 which indicates high correlation between the 'Survived' and 'Sex' columns.  It indicated that women were more likely to survive than men.

![image_1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%202.2/TITANIC.jpg)

2.  For the second problem we had to implement the Naive Bayes method to a preprocessed file of contents in glass that determined the type.  Using the nb method in python we had to import from sklearn and pandas.  We used pandas to read data from the csv file, then we split the data where I chose to use 80% for the training portion to ensure more accurate results.  From that I trained the train file which statistically calculated the probabilities and created the overall probabilities with the type as the target.  From there I gave the results and it was 56.14% accurate and printed the classification report.

![image_3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%202.2/NB.jpg)

3.  For the third problem we implemented the support vector machine method to process the same file of glass contents with the type as the target.  I repeated the same thing as above until training.  To train I trained the train data with the SVM method and got 35.67% accuracy.  Overall the NB method preformed better and seems to offer more promising results.  I think it is due to working with very precise numeric values that allowed the NB algorithm to work better due to it calculating the marginal probabilities and gathering the overall probability from there instead of working from points around a linear line that offers less flexibility. 

![image_2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%202.2/SVC.jpg)