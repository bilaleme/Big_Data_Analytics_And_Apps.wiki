So I have chosen the **means of transport** and have initially selected three classes **e.g. cars, planes, ships**. Then I collected the corresponding images regarding each category. And overall made two sets of folders containing these three categories each. One is for training data and the other is for testing. Both the folders contain different set of images. So the system is trained using the training data with the algorithm being used is **“Decision Tree Training and Classification”**. The resulting Decision Tree Model was saved and then loaded for testing. The testing was done using the testing images and following results were obtained.


![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%204/Documentation/2.png?raw=true)


As a result of the classification using the testing data, following confusion matrix was obtained.

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%204/Documentation/3.png?raw=true)

By using the Accuracy formula, accuracy is calculated to be.<br><br>
**Accuracy = 11/(3+6+3+2+2+5) = 0.52**

The purpose behind using this kind of dataset was that I wanted to classify different means of transport by using a picture containing any one of a certain type so that I can do it on a large scale with larger number of pictures automatically.
For classification created a new function to do it using “Decision Trees”. Redefined the three categories and modified configurational parameters related to number of categories. Following function I’ve added for “Decision Tree” classification. The dataset is attached with code in Data folder.


![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%204/Documentation/1.png?raw=true)