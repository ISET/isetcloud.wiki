A principal reason we developed _isetcloud_ is to render many synthetic images. To render on the cloud, we wrote a Docker container that encapsulates PBRT (V2 and then V3).  We run this Docker container on the GCP and use kubernetes (k8s) to scale the number of jobs.  We produce these synthetic images for two applications

* testing novel camera designs, and 
* assessing how well the data from different camera designs perform in machine-learning applications.

This portion of the wiki describes how we control the rendering.  This code depends on the [iset3d](https://github.com/iset/iset3d/wiki), which manages the files and data for the PBRT rendering.  The code in _isetcloud_ builds on those functions to control the rendering on the GCP.

The first wiki subsection illustrates the various s_mcRender* scripts, which are similar but do slightly different things.  The second wiki subsection goes into more detail about the isetcloud portion of this scripts, describing various parameters.

**Programming note:**  The namespace for isetcloud programming is defined by prepending 'mc' to most of the functions or 's_mc' to the scripts.  The reason for this choice is we initially called isetcloud by the name matlab2cloud, and thus 'mc' made sense.  When we renamed the repository isetcloud, which is less general and more appropriate to what we are doing, we left the namespace as 'mc'.
