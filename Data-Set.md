## Google Landmark Prediction Data

The dataset for this Kaggle competition is available on the following website:
https://www.kaggle.com/c/landmark-recognition-challenge/data
The list of train images can be found in train.csv file which includes a large number of labeled
landmark images along with their web-links. In training dataset, each image represents exactly one
landmark.
Similarly, test images are found in test.csv. Test image may have no landmark, one landmark
or sometimes more than one landmark prediction. Each image has a unique id (a hash) and each
landmark has a unique id (an integer).

## File Description

File descriptions:
*   train.csv - the training image set
*  test.csv - the test set containing the test images for which we may predict landmarks
*  sample submission.csv - a sample submission file in the correct format

There are overall approximately 1.2 million train images with 15,000 unique classes, whereas 0.1
million testing images for labeling and classification.
<p align="left">
  <img src="https://github.com/dsp-uga/Team-Bulldawgs/blob/master/media/analysis.jpg">
</p>

Above image shows most popular Landmarks

Aapproach was to train the landmark based on most popular classes count and then later
(if time permits before the competition deadline) we can train less famous class and combine the
weights into one model.
One can also use the Python Script(available on the above-mentioned website,[3]) to download the
image dataset into your local storage or VM instances.