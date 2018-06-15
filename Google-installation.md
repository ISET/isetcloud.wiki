We describe the installation of isetcloud and the related Google Cloud Platform (GCP) command line tools here.  The main description is for an Ubuntu system. The Ubuntu system must be at least version 16.04 LTS.  

To check the version of the Ubuntu release you are using run

    lsb_release -a

With a shared system, the installation of the gcloud, gsutil and kubernetes tools are handled by the system manager (us). New lab members must only have the utilities on their path and then run [gcloud init](gcloud-init). 

It is possible, but complicated, to install the GCP tools on a local machine (e.g., a Mac).  We will fill out notes on that another time.

## Google Cloud Platform 

We use isetcloud to manage PBRT rendering (computer graphics) and machine learning (tensorflow).

The installation process for computer graphics rendering involves

* Setting up a google account
* Adding users
* Installing the gcloud software developers kit
* Installing kubectl
* Making sure gcloud, gsutil, and kubectl are on your path
* Running gcloud init

The installation for running tensorflow additionally involves

* Local [install of tensorflow](Setup-TensorFlow); includes tensorboard, python-tk, maybe other things.








