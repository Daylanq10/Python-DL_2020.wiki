For ICP-5 we focussed on Regression Models and corresponding data to help further understand what is happening.

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=fc2b59d8-ce13-4cd1-a9be-abe4003fc4d7

1. For the first problem we were asked to get rid of outlier data in the GarageArea field of our data. To start I read the data from the csv file using Pandas and then ensured there was no null data.  From there I created a scatter plot with the GarageArea and SalePrice and determined which values were classified as outliers.  The main problems were the values at 0 and the values larger than 1100 on the x-axis.  I then used the z-score function from scypy??? to determine which values strayed away too far.  I then recreated the scatter plot with the updated data.  To ensure It was a good decision I created two box plots to compare the old data and the new data to determine that removing the outlier data added precision to the data.

![image_1](https://github.com/Daylanq10/Python-DL_2020/blob/8bd461d13540f96d13d1d082a42fe9102a27a346/ICP%20-%203.1/trainGarage%20copy.jpg)

![image_2](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%203.1/UpdatedGarage%20copy.jpg)

![image_3](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%203.1/Boxes%20copy.jpg)

2. For problem 2 we had to create multiple regression for the 'Wine Quality' dataset with 'quality' as the target.  I began by checking for NULL values and getting rid of them. After that I determined the top 3 most correlated data with the 'quality' data.  From there I dropped the rest of the data that was determined not as useful as the top 3 and proceeded to train the data with 'quality'.  Once trained I found the coefficients and r^2 value along with the RSME and determined that the variance in the target was not meaningfully expressed by the chosen data.

![image_4](https://github.com/Daylanq10/Python-DL_2020/blob/master/ICP%20-%203.1/regression%20copy.jpg)