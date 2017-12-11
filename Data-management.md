**This needs to be re-written - it was just copied from RTB4.**

To run the calculation you will need to move data back and forth to the cluster.  Right now, we generate most of the data locally (e.g., pbrt scene files).  The only thing that we do on the cloud is move the fully configured files to the GCE and then run PBRT remotely.  Of course, we also copy the outputs of the rendering back to the local machine.

The functions that manage the upload and download are rtbCloudUpload() and rtbCloudDownload().

We are implementing utilities to list the files that are on the cloud and to remove them (using the gcloud class that are developing the RenderToolbox).

When you render on the cloud, the rtbBatchRenderer() returns almost immediately; it just submits the jobs to be run. Before downloading, you want to check whether the jobs are completed.  The current logic is that rtbCloudDownload() checks whether the jobs are completed.  If they are not, it returns empty.  You keep polling until the jobs are completed, at which point the downloads are executed.

There is an issue about pbrt-v2-spectral.  Running on GCE we have to move the data from the bucket into the local machine. (This technology is in flux, because it is now possible to mount the same data on multiple machines). For now, however, we handle the data movement using a script that downloads from the storage bucket to the machine.  This is an edit of the pbrt-v2-spectral container that is essential to run on GCE. The script downloads the data from the gcloud bucket, runs PBRT, and uploads the results to bucket. 