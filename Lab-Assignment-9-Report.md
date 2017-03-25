# Tensorflow

In this task i have implemented a convolutional neural network that takes in training and test images, convert them into vectors and performs training and testing.

## Dataset description

There are four classes that i am using these classes consist of images of the handwritten first four alphabets "A,B,C,D". The images are divided into two parts training and testing. In each of the directories, there are four folders named "1,2,3,4" mapped for the classes "A,B,C,D". Each folder contains 21 images against each class. The images are read using python's PIL library and converted into linear numpy array. The testing and training is performed using these arrays and parameters like cross_entropy, accuracy are calculated and visualized as tensorflow plots.

## Approach

The program doesn't use mnist data instead it converts the training and testing images at runtime and perform all the computations for training and testing.

## Results and Visualizations

# Google Conversation API