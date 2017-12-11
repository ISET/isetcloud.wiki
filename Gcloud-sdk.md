The GCP interactions are managed programmatically the gsutil, gcloud and kubectl functions. The suite of tools managed by these command lines are the Gcloud software developers kit (SDK). The Matlab calls we implemented are just wrappers that invoke these tools. 

To run the **matlab2cloud** functions, then, you must have access to the Gcloud SDK. On a Linux machine, these should be installed for everybody by a Sys Admin.

On a Mac, you will have to download them for yourself. The SDK package can be downloaded for different operating systems, and it includes these functions [gcloud, gsutil, kubectl](https://cloud.google.com/sdk/). Once the archive is downloaded and extracted, run

    ./google-cloud-sdk/install.sh

You will need to make an explicit call to install kubernetess tools

    gcloud components install kubectl

Once you download and install, initialization is simply this

    gcloud init

A typical output of the gcloud init is included at the bottom of this page.

