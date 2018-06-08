
Here are the [various things you must do to install tensorflow on your machine](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md).  In this wiki, we are assuming your local machine is a Mac.  (In some cases we indicate what you need to do on a Ubuntu machine.)

## General installation

You may need to install the Mac xcode command line tools.  Also, if you did not install python with tk, you will need to uninstall and reinstall.

    xcode-select --install

## Pip install requirements

Here are the basic pip installs we needed on a Mac

```
pip install Cython
pip install pillow
pip install lxml
pip install jupyter
pip install matplotlib
```
We had trouble upgrading the jupyter install because an error with distutils 'traitlets'.  So we did the jupyter upgrade using

    conda install jupyter

This solved the problem, which we verified by then running the `pip install jupyter` again, and it was satisfied with us.

We have not yet figured out how to do this equivalent on the mac

    sudo apt-get install protobuf-compiler python-pil python-lxml python-tk

## Adding the cocoapi calls

For tensorflow v1.8, you need pycocotools to utilize coco metrics on your evaluation process. This should not be needed in the future, but at this time there are known issues caused by tensorflow(v1.8).

To solve this for now, we manually include pycocotools when submitting an evaluation job to cloud. This is down by download ing [pycocotools-2.0.tar.gz](https://drive.google.com/file/d/1RvJLThYSs7LnOSBN5YyyKo1UhJBrZVOf/view?usp=sharing).

Put the tar.gz in ./models/research/object_detection.  It will be copied to the GCP and dealt with as part of the isetcloud process.

### Something else

There are two main types of actions.  First, we select and train the model with training data.  Once the model is trained, we apply it to new data.

Some of these actions we ask you to do by hand.  For example, if you are downloading a specific data set and converting it to tensorflow format, we give an you an example but not a universal function.

Other things we help you automate with the gCloud class.  For example, creating and executing the command to start training, or the command to evaluate the test data, we do for you.

We also provide some simple utilities of things that we do all the time, like download a tar file locally.  Or upload a tarfile to a specific directory in the cloud and then extract it up there.

It is possible to do these steps locally on your machine.  But since you are reading about the matlab2cloud implementation, we suppose that you would like to learn about how to run this on the cloud.  Just a thought.  We do have flags that allow you to test these steps locally before you start charging your Google account real money.


