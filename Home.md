There are instructions for running PBRT on the Google Cloud Platform (GCP) and the Alicloud ECS (elastic compute services).

The GCP platform is more mature at present.  The Alicloud platform is being upgraded regularly.  We think it will simplify.  At this time, we have more funds to run on Alicloud than GCP.

You must have python installed on your path.  You also need kubectl and some other stuff.  This is currently defined on the RenderToolbox4 cloud computing pages, which will be moved here.

Move this site and nearby ones here

https://github.com/RenderToolbox/RenderToolbox4/wiki/Google-setup

TODO

Make sure gsutil and kubectl are on the user's path as per dockerConfig.  Follow that set of ideas.  Merge the gsutil and kubectl into mcConfig.m

Check which functions work.  Can we do a remote ls to see the files that are there.  Can we do a download and upload of a single file.

Can we take a directory, zip it, and put it up on the cloud.  Can we even unzip it once it is moved up there?

Can we run one docker container up on the cluster.

Can we print out user information about the cluster based on the gcloud object.  What's my name, the cluster, name, stuff like.  It should be easy to figure out.





