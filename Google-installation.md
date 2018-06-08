The installation process involves

* Setting up a google account
* Adding users
* Installing the gcloud software developers kit
* Running gcloud init
* Using gcloud to install kubectl
* Making sure gcloud and kubectl or on your path (e.g. in .bash_profile)
* Local [install of tensorflow](Setup-TensorFlow); includes tensorboard, python-tk, maybe other things.

The notes in this section explain these steps.

At this time, while it is possible to install these methods on a local machine (e.g., a Mac), we are describing the installation on an Ubuntu system that we have running on a virtual machine on the GCP.  By using this shared system, you do not have to much for installation.  The hard parts are handled by the system manager (us).

The Ubuntu system we are using must be at least version 16.04 LTS.  To check the version of the Ubuntu release you are using run

    lsb_release -a









