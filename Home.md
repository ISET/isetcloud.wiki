We are developing a toolbox to simplify running docker images managed by kubernetes (k8s) from within a Matlab job. We are building this implementation to run on the Google Cloud Platform (GCP).  We used these methods for the specific case of computer graphics rendering (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). We aim to generalize that work to a broader set of docker containers.

These methods require that you have python installed on your path.  You also need kubectl and gsutil. See the installation instructions.  The instructions apply to GCP.  We built an implementation for Alibaba Cloud, as well, but that was sufficiently clunky that we decided to focus on GCP for now.

TODO

Make sure gsutil and kubectl are on the user's path as per dockerConfig.  Follow that set of ideas.  Merge the gsutil and kubectl into mcConfig.m

mcConfig - Check which functions work.  Can we do a remote ls to see the files that are there.  Can we do a download and upload of a single file.

Can we take a directory, zip it, and put it up on the cloud.  Can we even unzip it once it is moved up there?

Can we run one docker container up on the cluster.

Can we print out user information about the cluster based on the gcloud object.  What's my name, the cluster, name, stuff like.  It should be easy to figure out.


