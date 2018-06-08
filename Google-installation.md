It is possible, but complicated, to install the GCP tools on a local machine (e.g., a Mac).  The main path we describe here is the installation on an Ubuntu system.  In our lab we are running on a virtual machine, also on the GCP.  By using this shared system, new lab members do not have to do much for installation, only initialize their access with `gcloud init`. The main installation parts are handled by the system manager (us).

The Ubuntu system must be at least version 16.04 LTS.  To check the version of the Ubuntu release you are using run

    lsb_release -a

## Google Cloud Platform 

The installation process involves

* Setting up a google account
* Adding users
* Installing the gcloud software developers kit
* Running gcloud init
* Installing kubectl
* Making sure gcloud, gsutil, and kubectl are on your path

The notes in this section explain these steps.


* Local [install of tensorflow](Setup-TensorFlow); includes tensorboard, python-tk, maybe other things.








