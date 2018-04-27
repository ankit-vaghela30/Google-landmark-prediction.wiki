## Overall framework:

A basic simple approach is to run a large scale model that can efficiently classify various landmarks.
However, the size of the dataset huge is which are further associated with the variety of unique classes.
Thus we try to develop a model that filters out unwanted data like a face or some random objects
like a dog or a car. This can be achieved by using some basic object detection models like YOLO
or Tensorflow Object Detection API. 

For both the object detection algorithm there is a pre-trained
model which is able to distinguish between some basic objects like a person, animal, cup etc.
After preprocessing the above data, we pass that into some basic convolutional network or some
advance Deep Residual Networks. Once the model is trained efficiently we fit that in our test image
dataset to retrieve the image landmark class along with confidence score.

<p align="left">
  <img src="https://github.com/dsp-uga/Team-Bulldawgs/blob/master/media/architecture.jpg">
</p>
