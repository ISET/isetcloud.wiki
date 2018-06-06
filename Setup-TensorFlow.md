
Here are the [various things you must do to install tensorflow on your machine](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md).  In this wiki, we are assuming your local machine is a Mac.  (In some cases we indicate what you need to do on a Ubuntu machine.)

There are two main types of actions.  First, we select and train the model with training data.  Once the model is trained, we apply it to new data.

Some of these actions we ask you to do by hand.  For example, if you are downloading a specific data set and converting it to tensorflow format, we give an you an example but not a universal function.

Other things we help you automate with the gCloud class.  For example, creating and executing the command to start training, or the command to evaluate the test data, we do for you.

We also provide some simple utilities of things that we do all the time, like download a tar file locally.  Or upload a tarfile to a specific directory in the cloud and then extract it up there.

It is possible to do these steps locally on your machine.  But since you are reading about the matlab2cloud implementation, we suppose that you would like to learn about how to run this on the cloud.  Just a thought.  We do have flags that allow you to test these steps locally before you start charging your Google account real money.


