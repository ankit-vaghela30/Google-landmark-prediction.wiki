## Tensorflow Object Detection
As discussed earlier, we used Tensorflow Object Detection API. The TensorFlow Object Detection
API is an open source framework built on top of TensorFlow that makes it easy to construct, train and
deploy object detection models. It is based and trained on COCO API dataset. Also, Tensorflow Object
Detection API uses Protobufs to configure model and training parameters. Before the framework can
be used, the Protobuf libraries must be compiled. Although there are a limited number of objects and
classes are available in this pre-trained model, but that suffices ours needs to detect a person and some
other common objects.
There have been such cases where the whole image in train data consists of some random people and
there is not much information about the background landmark. We try to remove such redundant
information from our training dataset thereby removing the redundant information. Also, face detection
algorithm like viola jones face detection was also considered but failed to effectively
implement on such a large dataset in a given amount of time.

<p align="left">
  <img src="https://github.com/dsp-uga/Team-Bulldawgs/blob/master/media/goodimage.jpg">
</p>

Good Image for training

<p align="left">
  <img src="https://github.com/dsp-uga/Team-Bulldawgs/blob/master/media/badimage.jpg">
</p>

Bad Image- Not much relevant Data

## Numpy Array

The whole pipeline in our project involves a tremendous amount of images (1.2 million). Thus
the resulting landmark prediction engine also incorporates a large number of landmarks and model
images.
So, in order simplify that we created a numpy array of images for each channel and another corresponding
array to store the labels. This array was divided into 3 parts for simplistic reasons. The
size of the image in the dataset varied from very small pixelated image to high-quality photographs.
Thus the image resolution was resized to 128*128 pixel per inch. All processing stuff was done on
Google cloud- VM instance using Nvidia GPU. The Data is stored in VM-instance of the machine.
Once, we are done with pre-processing of the data, the next step is to train that in a convolutional
network model.