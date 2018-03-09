This **isetcloud** toolbox simplifies running docker images managed by kubernetes (k8s) from Matlab. This implementation is designed to for the Google Cloud Engine on the Google Cloud Platform ([GCP](https://en.wikipedia.org/wiki/Google_Cloud_Platform)). To use this toolbox, you will need to have the Gcloud SDK installed on your system.  See the [installation instructions](Google-installation).

We developed these methods for a computer graphics rendering application (see [iset3d](https://github.com/isetcam/iset3d/wiki)). In that case, we implemented PBRT in a docker image that could be run in parallel using the **kubernetes** system. We extended the functionality to run certain machine learning cases in which we moved data to the GCP to run TensorFlow models. (Henryk Blasinski, Zhenyi Liu).

The **isetcloud** toolbox may have a broad set of use cases.  We expect to use this toolbox for neuroimaging and vision science simulation applications from its origins in rendering.

***

**N.B.** We started an implementation for the Alibaba Cloud, but the interface to that system was hard to control strictly programmatically - some web pages needed to be clicked.  So for now we focus on GCP. See the Alibaba instructions at the bottom of the sidebar.




