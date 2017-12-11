This **matlab2cloud** toolbox simplifies running docker images managed by kubernetes (k8s) from Matlab. This implementation is designed to use the Google Cloud Engine, which runs on the Google Cloud Platform ([GCP](https://en.wikipedia.org/wiki/Google_Cloud_Platform)).  

We developed these methods for a computer graphics rendering application (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). In that case, we were making extensive use of a complex graphics rendering program (PBRT). We wanted to run PBRT in parallel, on many scenes; so we implemented PBRT in a docker image that could be distributed across many machines, using kubernetes. The **matlab2cloud** toolbox generalizes what we learned in that context to a broader set of use cases.  For example, we expect to use this methodology to for neuroimaging and vision science simulation applications.

To use this toolbox, you will need to have the Gcloud SDK installed on your system.  See the installation instructions.


***


**N.B.** To remember, we include the instructions for the Alibaba Cloud at the bottom of the sidebar. The interface to that system was hard to control strictly programmatically - some web pages needed to be clicked.  So for now we focus on GCP.




