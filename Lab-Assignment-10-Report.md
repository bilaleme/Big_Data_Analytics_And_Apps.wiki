# Introduction

I have trained the google inception model using my own dataset. The dataset i am using is the pictures of the three important means of transport i.e. planes, cars, ships. The model is retrained using at most 10 pictures of each of these classes. The training, testing, validation of the data is performed using all of the data and then the NodeJS web application is used to test the remote images through Tensorflow API. API.AI bot is used as the communication question answering system. It hooks the heroku service for the image number that user inputs. The heroku service generates an event which is consumed by the client NodeJS application which further calls tensorflow API to classify the incoming image.

# Retraining Dataset



# Visualizations training



# Visualizations validation



# SciPy Libraries Download

# Confusion Matrix

# TensorFlow API Application On localhost:5000

# NodeJS React Application Running localhost:3000

# Heroku Service Running at https://bilal-service.herokuapp.com/redirect

# Google Conversation API connnected with Tensorflow API via Heroku

# Visual Question Answering via Google Conversation

