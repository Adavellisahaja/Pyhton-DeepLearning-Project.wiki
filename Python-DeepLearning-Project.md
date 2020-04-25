## **Python-Deep Learning Project Increment-2**


### **Team Members:**

Sahaja Adavelli(01)

Zeal Patel(18)

Sree Valli Tata(23)


### **Objective:** The main objective of increment 2 is to clean the data and find the polarity values. If the polarity value is less than 0 then it is negative, if the value is greater than 0 then it is positive. Then train the model using logistic regression.


### **Implementation:**

Using the twitter API we have collected 20000 tweets using the keywords related to stocks and convert to .csv file.


Import the required libraries and read the data using pandas.

![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img1.PNG)


Drop all the columns except tweets as they are not required and change the name of the column to tweet_text


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img2.PNG)


Data Cleaning: We are cleaning the data by removing all other characters except alphabets, consider all small and capital alphabets.


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img3.PNG)


Textblob: Using textblob we are analyzing the sentiment of by finding polarity values. If polarity value is less than 0 then it is negative if the polarity value is greater than zero then it is positive.


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img4.PNG)


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img5.PNG)


Using the WordCloud we are representing the negative and positive words 


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img6.PNG)


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img7.PNG)


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img8.PNG)


Split the data into train and test data using train_test_split


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img9.PNG)


TfidVectorization: As it is difficult to train using words so we are Vectorize the words to get Unicode  for each word and train the words using unicodes.


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img10.PNG)


Train the model using Logistic regression


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img11.PNG)


Find the words which contribute more for the analysis


![](https://github.com/Adavellisahaja/Pyhton-DeepLearning-Project/blob/master/Documentation/img12.PNG)


### **Contribution:** 


Zeal: Working on Data collection from different sources and collect more tweets for product based companies

Sree Valli: Contributed for data cleaning and find the sentiment using polarity values.

Sahaja: Did the model training using machine learning logistic regression .


