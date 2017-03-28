# Tensorflow

In this task i have implemented a convolutional neural network that takes in training and test images, convert them into vectors and performs training and testing.

## Dataset description

There are four classes that i am using these classes consist of images of the handwritten first four alphabets "A,B,C,D". The images are divided into two parts training and testing. In each of the directories, there are four folders named "1,2,3,4" mapped for the classes "A,B,C,D". Each folder contains 21 images against each class. The images are scaled down to 28 X 28 resolution. The images are read using python's PIL library and converted into linear numpy array. The testing and training is performed using these arrays and parameters like cross_entropy, accuracy are calculated and visualized as tensorflow plots.

<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/1.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/2.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/3.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/4.JPG?raw=true)
<br><br>

## Approach

The program doesn't use mnist data instead it converts the training and testing images at runtime to numpy arrays and perform all the computations for training and testing. In this way, the testing and training images can be updated easily without the need to convert them to mnist zipped format. We can scale the dataset for training and testing, also the number of classes can be made generic so that we can just input the number of classes and the rest of the tuning parameters are updated accordingly.  Also in this code the resolution can be increased easily without having to worry about the weights and bias arrays shape.

The training images are split into the sets of 7 images each and intermediate accuracy values are computed for set of 7 images as the total training images set is 84 images and same is the different testing set of 84 images.

## Results and Visualizations

<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/5.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/6.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/7.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/8.JPG?raw=true)
<br><br>
![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/pics/9.JPG?raw=true)
<br><br>

# Google Conversation API

## Heroku Service
Firstly i built a java based web service that is deployed on the heroku cloud platform. The service listens to the web hooks from google conversation api bot and generates an outbound event.In my local machine a NodeJS application listens to the events generated from the heroku service and generates results accordingly.

<br><br>

[https://bilal-service.herokuapp.com/ImageService](https://bilal-service.herokuapp.com/ImageService)

<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/1.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/2.JPG?raw=true)

<br><br>


## Google Conversation Bot
Second part consist of a bot in google conversation platform. the bot consist of transport entities which are planes cars and ships. The bot receives the question commands from user and accordingly hook the web service with appropriate parameters. The heroku service is run and generates an event accordingly. The client application listens to the event and updates UI


<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/3.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/4.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/5.JPG?raw=true)

<br><br>

## Clarifai Part
Whenever the images are loaded, clarifai API is called against each image using it's url inside the client application. The clarifai results are shown as different containers for each of the images.


<br><br>

![](https://github.com/bilaleme/Big_Data_Analytics_And_Apps/blob/master/Lab%20Assignment%209/documentation/gpics/6.JPG?raw=true)

<br><br>