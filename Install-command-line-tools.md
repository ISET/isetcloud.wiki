The GCP interactions are managed programmatically using the gsutil, gcloud and kubectl functions. The suite of tools managed by these command lines are the Gcloud software developers kit (SDK). The Matlab calls we implemented are just wrappers that invoke these tools. 

To run the **isetcloud** functions you must have access to the gcloud SDK. 

## Linux (Ubuntu) platform

The critical utilities are gsutil and gcloud.  These should be installed for everybody on the Ubuntu system by a sysadmin.  You can see if they are on your path by typing

    which gsutil
    which gcloud

Your sysadmin should also install the google command line tools and kubernetes as described on [this site](https://cloud.google.com/sdk/).  Here were the critical instructions (you can copy and paste from this)
```
# Create environment variable for correct distribution
export CLOUD_SDK_REPO="cloud-sdk-$(lsb_release -c -s)"

# Add the Cloud SDK distribution URI as a package source
echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

# Import the Google Cloud Platform public key
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# Update the package list and install the Cloud SDK
sudo apt-get update && sudo apt-get install google-cloud-sdk
```

Finally, make sure you have kubectl installed.  Do this

    sudo apt-get install kubectl

## Mac

On a Mac, you download and install for yourself. The SDK package can be downloaded for different operating systems, and it includes these functions [gcloud, gsutil, kubectl](https://cloud.google.com/sdk/). Once the archive is downloaded and extracted, run

    ./google-cloud-sdk/install.sh

You will need to make an explicit call to install kubernetes tools

    gcloud components install kubectl


