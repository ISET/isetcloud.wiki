A principal reason we developed _isetcloud_ is to render many synthetic in parallel images. To render on the cloud, we wrote a Docker container that encapsulates PBRT (V2 and then V3).  We run this Docker container on the GCP and use kubernetes (k8s) to scale the number of jobs.  We create these synthetic images for two applications

* testing the image quality of novel camera designs, and 
* assessing how well the data from different camera designs perform in machine-learning applications.

This _isetcloud_ rendering code depends on the [iset3d](https://github.com/iset/iset3d/wiki), which manages the files and data for the PBRT rendering. The _isetcloud_ code uses _iset3d_ functions and controls rendering on the GCP.

The first wiki subsection illustrates the s_mcRender script. The second wiki subsection goes into more detail and contains additional examples. 

**Programming note:**  The namespace for isetcloud programming is defined by prepending 'mc' to most of the functions or 's_mc' to the scripts.  The reason for this choice is we initially called isetcloud by the name matlab2cloud, and thus 'mc' made sense.  When we renamed the repository isetcloud, which is less general and more appropriate to what we are doing, we left the namespace as 'mc'.

## Installing the Docker container

The PBRT Docker container is created from GitHub code that is stored in vistalab/docker.
The most recent branch is flywheel-dev, which is [here](https://github.com/vistalab/docker/tree/flywheel-dev).  This will become the flywheel branch when it stabilizes.

Instructions for building the PBRT Docker container should be found and linked to from here.



