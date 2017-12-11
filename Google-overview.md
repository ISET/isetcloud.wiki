##

TODO notes

Make sure gsutil and kubectl are on the user's path as per dockerConfig.  Follow that set of ideas.  Merge the gsutil and kubectl into mcConfig.m

mcConfig - Check which functions work.  Can we do a remote ls to see the files that are there.  Can we do a download and upload of a single file.

Can we take a directory, zip it, and put it up on the cloud.  Can we even unzip it once it is moved up there?

Can we run one docker container up on the cluster.

Can we print out user information about the cluster based on the gcloud object.  What's my name, the cluster, name, stuff like.  It should be easy to figure out.


## Overview
The function rtbBatchRenderer (Render Toolbox Batch Renderer) and related functions manage the call of a docker container (usually pbrt-v2-spectral).  This is a critical container that implements the rendering.  The master version of the container is stored on dockerHub, and the normal control checks whether your local copy matches the master.  If it does, your local copy is used.  Otherwise, the new copy is downloaded to your disk or to a bucket on Google Cloud. 

Whether you run locally or on a Google Cloud Engine (GCE) is determined by how you set up critical slots in the "hints" variable (see below). In many cases we want to render multiple images, and using a kubernetes cluster on the GCE greatly speeds up the rendering. This page describes how to configure your computer and set the parameters so that the Docker container with pbrt is executed on Google Cloud Engine.




## RenderToolbox4 hints settings

To invoke the GCE with a kubernetes cluster, you must set certain slots in the 'hints' variable created by RenderToolbox4. The critical variables are in hints.bathRenderStrategy.renderer.  If these are set properly, then the function rtbCloudInit() will call the relevant system commands to spin up the kubernetes cluster on the GCE.

```
hints.batchRenderStrategy.renderer = RtbPBRTCloudRenderer(hints);  % NOT SURE ABOUT ORDERING BUT THIS WORKS
hints.batchRenderStrategy.renderer.pbrt.dockerImage = 'gcr.io/primal-surfer-140120/pbrt-v2-spectral-gcloud';
hints.batchRenderStrategy.renderer.cloudFolder = ...
    fullfile('gs://primal-surfer-140120.appspot.com',hints.recipeName);

%% Initialize for kubernetes on google cloud
rtbCloudInit(hints);
```





## RenderToolbox4 utilties

We have the classes.

    gcloud 
    kubernetes   

These are in progress.

We have 

    rtbKubectlConfig 
    rtbDockerConfig 
    rtbKubernetesExists
    rtbDockerExists
    rtbDockerTest

to make the paths to these programs right.  The kubectl one is pretty lame, but at least it reminds us of what to do.



