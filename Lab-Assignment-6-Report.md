# Question 1
Random Forest
Data Set: I have chosen three classes of images i.e. planes, cars, ships. First I took some photos as the training data and build a classification model based upon Random Forest with impurity ‘entropy’. Then in the second part, I classified some of the test images randomly taken from each of these classes and obtained confusion matrix along with the accuracy which are as follows.

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%206/Documentation/question%201%20screenshots/1.JPG?raw=true)
 
Accuracy obtained : 11/25 = 0.44
The test results obtained are as follows
 
![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%206/Documentation/question%201%20screenshots/2.JPG?raw=true)

Decision Tree
	Data Set : Same data set I have used but this time I have used the decision tree algorithm. The approach is similar. In the first part we build the model using the training data and then in the second part classified the same test data using the model built using decision tree approach with impurity ‘entropy’. The confusion matrix obtained is as follows.

 ![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%206/Documentation/question%201%20screenshots/3.JPG?raw=true)

Accracy obtained = 12/25 = 0.48
 
![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%206/Documentation/question%201%20screenshots/4.JPG?raw=true)

# Question 2

As for this part the data set is the same as used in the above question. There are three categories of data i.e. planes, cars, ships. At first part, the clarifai API is used in the android app which uploads an image to the clarifai server and get the clarified results.


![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%206/Documentation/Question%202%20screenshots/1.jpeg?raw=true)

The second part is fuzzy classification. The image is uploaded as BASE64 string to the SPARK API server after that the fuzzy classification algorithm is used which compares the current image features with the already labelled RANDOM_DECISION_FOREST. The code for the implementation is as below.

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%206/Documentation/Question%202%20screenshots/2.jpeg?raw=true)


![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%206/Documentation/Question%202%20screenshots/3.jpeg?raw=true)
