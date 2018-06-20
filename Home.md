This **isetcloud** toolbox simplifies running docker images managed by kubernetes (k8s) from Matlab. This implementation is designed to for the Google Cloud Engine on the Google Cloud Platform ([GCP](https://en.wikipedia.org/wiki/Google_Cloud_Platform)). To use this toolbox, you will need to have the Gcloud SDK installed on your system.  See the [installation instructions](Google-installation).

We developed these methods for a computer graphics rendering application (see [iset3d](https://github.com/isetcam/iset3d/wiki)). In that case, we implemented PBRT in a docker image that could be run in parallel using the **kubernetes** system. We extended the functionality to run certain machine learning cases in which we moved data to the GCP to run TensorFlow models. (Henryk Blasinski, Zhenyi Liu).

<p align="center">
<img src="https://github.com/iset/isetcloud/wiki/images/isetcloudOverview.png" width="540" height="192">
</p>

The **isetcloud** toolbox may have a broad set of use cases.  We expect to use this toolbox for neuroimaging and vision science simulation applications from its origins in rendering.

**Programming note:**  The namespace for isetcloud programming is defined by prepending 'mc' to most of the functions or 's_mc' to the scripts.  The reason for this choice is we initially called isetcloud by the name matlab2cloud, and thus 'mc' made sense.  When we renamed the repository isetcloud, which is less general and more appropriate to what we are doing, we left the namespace as 'mc'.


