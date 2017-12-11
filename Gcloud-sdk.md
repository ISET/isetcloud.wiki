## Gcloud command line tools 

The RenderToolbox4 functions address the GCE using a set of command line tools.  The Matlab calls are just wrappers that invoke these tools. For the tools to run, the user must have access to the gcloud SDK. On a Linux machine, these should be installed for everybody.  

On a Mac, you will have to download them for yourself. The SDK package can be downloaded for different operating systems, and it includes these functions [gcloud, gsutil, kubectl](https://cloud.google.com/sdk/). Once the archive is downloaded and extracted, run

    ./google-cloud-sdk/install.sh

Note that you will need to make an explicit call to install kubernetess tools

    gcloud components install kubectl

Once you download and install, initialization is simply this

    gcloud init

A typical output of the gcloud init is included at the bottom of this page.

(BW note) I have not yet set up the port and am getting a port 8080 error.  I am reading [these issues pages](https://github.com/kubernetes/kubernetes/issues/23726).
