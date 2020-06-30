For ICP-6 we learned basic NLP techniques in Python.

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8fef2cec-9070-4836-8133-abea014f0947#

1.  The first problem wanted us to change classifiers in a given piece of code that uses the multinomialNB method with many lines of text and then checks the accuracy.  To start I added SVC from the SVM model and compared the accuracy between the two methods.  The accuracy of the SVM method was higher than that of the NB method.  After that I changed the vectorizer to use bigram of range 2 and that slightly regressed both methods accuracy's.  To end I set up the argument to get rid of the words 'English' and that improved the NB methods accuracy significantly and only slightly increased the SVM methods accuracy.  I believe this is due to there being less words of little significance in the data being trained and tested.  

below is given vectorization
![image_1](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%204.1/vectoriztion%20copy.jpg)

below is bigram
![image_2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%204.1/bigram%20copy.jpg)

below is with 'English' not significant 
![image_3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%204.1/stop-eng%20copy.jpg)

2.  The second problem involves us using beautiful soup to extract the text from a wiki page.  From that I saved its contents to 'input.txt' and then used the text file to create a string of its contents.  I then tokenized the string (separated each word), then used Part of Speech to look at the structure, used stemming and lemmatization to find like words (lemmatization was more effective), found the trigram which places a word with its surrounding words, then used Name Entity Recognition which basically finds all nouns of the string.

![image_4](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%204.1/Wiki_1%20copy.jpg)

![image_5](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%204.1/Wiki_2%20copy.jpg)