Once you've got yourself a dataset, you can start playing around with it. For example, try to train a Support Vector Machine on it. This machine learning algorithm is also called a "large margin classifier". Check out [this interactive SVM demo](http://cs.stanford.edu/people/karpathy/svmjs/demo/) to get a feeling of how it behaves. If you want to delve into the details of how the algorithm works, Google it.

You can find an example script for getting started here:

[/backend/train_model.py](https://github.com/iver56/indoor-nav/blob/master/backend/train_model.py)

This script assumes that you've placed your `beacon-dataset.json` file in the `data` folder.

When you have successfully trained a model, this model can be used for prediction. E.g. feed it beacon signal strengths, and it'll try to predict the area id.

Things to try:
* Split the dataset into two groups: Training and validation. Train the model on the training data, then check how well it performs on the validation data.
* Represent the signal strengths in numbers that are close to zero when the signal is weak and close to 1 when the signal is strong. E.g. search for "convert decibel to amplitude" online
* In the real world, new obstacles can appear and block signals in new ways. Can the model handle this? You can augment your dataset by creating examples where one of the beacons has slightly weaker signal than in the original example. Essentially, you're adding a bit of noise to one of the signal strengths.
* In the real world, beacons can stop working. Augment your dataset by creating examples where the signal from one of the beacons is infinitely weak. Another way to simulate missing beacons is training a neural network with dropout on the input layer.
