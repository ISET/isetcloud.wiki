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

## matlab2cloud classes

We have the classes.

    gcloud 
    kubernetes   

These are in progress.

We use mc<> for the name space of **matlab2cloud**.

We have these utilities

    mcConfig - What it does ....
    mcKubectlConfig - What it does
    mcDockerConfig 
    mcKubernetesExists
    mcDockerExists
    mcDockerTest




