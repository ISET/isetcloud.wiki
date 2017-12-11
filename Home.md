We are developing a toolbox to simplify running docker images on the Google Cloud Platform (GCP) with kubernetes from within a Matlab job.  We have used these methods for PBRT rendering applications (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). We hope to generalize that experience so that we can interact with GCP with other docker containers.

These methods require that you have python installed on your path.  You also need kubectl and gsutil. See the installation instructions.

Move this site and nearby ones here

https://github.com/RenderToolbox/RenderToolbox4/wiki/Google-setup

TODO

Make sure gsutil and kubectl are on the user's path as per dockerConfig.  Follow that set of ideas.  Merge the gsutil and kubectl into mcConfig.m

Check which functions work.  Can we do a remote ls to see the files that are there.  Can we do a download and upload of a single file.

Can we take a directory, zip it, and put it up on the cloud.  Can we even unzip it once it is moved up there?

Can we run one docker container up on the cluster.

Can we print out user information about the cluster based on the gcloud object.  What's my name, the cluster, name, stuff like.  It should be easy to figure out.


### NOTES

The GCP platform is more mature at present.  The Alicloud platform is being upgraded regularly.  We think it will simplify.  At this time, we have more funds to run on Alicloud than GCP.

