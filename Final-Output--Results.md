## Evaluation

Once we are done with training the model, we just need to fit that model in our test numpy array and
then classify the corresponding test images.
For each id in the test set, you can predict at most one landmark and its corresponding confidence
score. Some query images may contain no landmarks. We may decide not to predict any result for a
given query, by submitting an empty prediction. The submission file should contain a header and
have the following format (larger scores denote more confident matches):
The Sample Submission format is

`id,landmarks`

`000088da12d664db,8815 0.03`

`0001623c6d808702,5523 0.85`

`0001bbb682d45002,5328 0.5 `

Out of 1.2 million images, we trained top 0.6 million popular landmark image classes using Residual
Learning.

**Our Final Kaggle Rank is 134 out of 309 participants [as on 27th April 16.00] with a score of**
**0.003**