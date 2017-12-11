This **matlab2cloud** toolbox simplifies running docker images managed by kubernetes (k8s) from within a Matlab job. This implementation runs only on the Google Cloud Platform (GCP).  We used these methods for the specific case of computer graphics rendering (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). We aim to generalize that work to a broader set of docker containers.

These methods require that you have python installed on your path.  You also need kubectl and gsutil. See the installation instructions.  The instructions apply to GCP.  

We built an implementation for Alibaba Cloud, as well. But there interface did not make it simple to work strictly programmatically - some web pages needed to be clicked.  So for now we decided to focus on GCP.




