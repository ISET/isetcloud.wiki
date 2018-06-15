We describe the installation of isetcloud for the Google Cloud Platform (GCP) on an Ubuntu system. 

The Ubuntu system must be at least version 16.04 LTS.  To check the version of the Ubuntu release you are using run

    lsb_release -a

By setting up on a shared system, new lab members do not have to do much for installation. They only need run the `gcloud init` method described in the installation part of the wiki. The installation of the gcloud, gsutil and kubernetes tools are handled by the system manager (us).

It is possible, but complicated, to install the GCP tools on a local machine (e.g., a Mac).  We will fill out notes on that another time.

## Google Cloud Platform 

We use isetcloud to manage PBRT rendering (computer graphics) and machine learning (tensorflow).

The installation process for computer graphics rendering involves

* Setting up a google account
* Adding users
* Installing the gcloud software developers kit
* Running gcloud init
* Installing kubectl
* Making sure gcloud, gsutil, and kubectl are on your path

The installation for running tensorflow additionally involves

* Local [install of tensorflow](Setup-TensorFlow); includes tensorboard, python-tk, maybe other things.








