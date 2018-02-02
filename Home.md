This **matlab2cloud** toolbox simplifies running docker images managed by kubernetes (k8s) from Matlab. This implementation is designed to use the Google Cloud Engine, which runs on the Google Cloud Platform ([GCP](https://en.wikipedia.org/wiki/Google_Cloud_Platform)).  

Initially we developed these methods for a computer graphics rendering application (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). We were making extensive use of a complex graphics rendering program (PBRT) that we ran in parallel, on many scenes.  To do this, we implemented PBRT in a docker image that could be run in parallel using the **kubernetes** system. 

We are further adding functionality so that if you have a Google Cloud account you can move data to the GCP to run either TensorFlow training or classification models.

The **matlab2cloud** toolbox should have a broad set of use cases.  We expect to use this toolbox for neuroimaging and vision science simulation applications from its origins in rendering.

To use this toolbox, you will need to have the Gcloud SDK installed on your system.  See the [installation instructions](Google-installation).


***


**N.B.** To remember, we include the instructions for the Alibaba Cloud at the bottom of the sidebar. The interface to that system was hard to control strictly programmatically - some web pages needed to be clicked.  So for now we focus on GCP.




