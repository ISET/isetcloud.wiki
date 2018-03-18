
HB used this page for finding TF methods for the detection networks.  These were analyzed by Google.

https://github.com/tensorflow/models/tree/master/research/object_detection


## How do we import an existing TF model?

Do we have to specify the network before we read it in?  This was required in TF.  Keras a hd5 and some other set of utilities that it relies on for reading and writing networks.

## The training data that HB used
On gray

/scratch/Datasets

Look for the record files in the PASCAL data sets.

This python method created the records file, which has what is needed for training.  It may be that Keras needs to have the data in this format for TF to run.

https://github.com/tensorflow/models/blob/master/research/object_detection/dataset_tools/create_pascal_tf_record.py

## Additional notes

on /share/wandell/data/Renderings - there are specific city blocks and placements.  The first number is one of 4 blocks.  The second number is one of 5 random placements of objects.

on /share/wandell/data/Assets/city is the whole city scene.

## Useful data sets

Let's make a list here.  KITTI and other links.

* http://suncg.cs.princeton.edu/