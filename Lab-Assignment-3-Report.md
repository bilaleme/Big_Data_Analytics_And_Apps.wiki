# Question 1(a)
 As for the chimpanzee monitoring problem I have considered two of the parameters which are measurable. The first one is the **speed** (for simplicity, we will scale the speed for **1-100**) and the second being the **body movement** which is on the scala (**1-100** because there’s no standard scale to measure the body movement all we can do is to map whether the movement was quick or lazy). 
**train** method takes** 0 intercept** value by default so that I shows the **0 intercept** after the model calculations with weights adjusted accordingly.

Following dataset was used

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/dataset.PNG?raw=true)

<br>

**Following results were obtained after training and subsequent testing of the model.<br><br>**
**training Mean Squared Error = 1.542626135373711E118<br><br>**
**test Mean Squared Error = 1.7477191106700402E118<br><br>**
**Speed Intercept (Y-Intercept) : -3.6568778152530384E55<br><br>**
**Movement (Slope) : -2.270129834775129E57<br><br>**


# Question 1(b)
same dataset is used as a K-Means algorithm calculation. By my design I have made four clusters for activities (‘sleeping, feeding, grooming, fighting’). Some of the facts that were taken into account before designing the dataset are: if the speed is very low and the body movement is equal to 0 then the chimp must be sleeping, if the speed is so high and the body movement is also way above normal then we can say that the chimps are fighting with each other. Resulting clusters are numbered from 0…3. Following results are obtained by running K-Means for 7 iterations.

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/kmeans.PNG?raw=true)

# Question 2
Video annotation is done in two parts a. Key Frame Detection and b. Image annotation using Clarifai API. Screenshots for both of both the processes are as below.

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/0.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/00.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/1.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/11.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/2.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/22.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/3.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/33.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/4.PNG?raw=true)

<br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%203/Documentation/44.PNG?raw=true)