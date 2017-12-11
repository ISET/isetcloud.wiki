This **matlab2cloud** toolbox simplifies running docker images managed by kubernetes (k8s) from Matlab. This implementation runs only on the Google Cloud Platform (GCP).  

We developed these methods for a computer graphics rendering application (see [pbrt2ISET](https://github.com/RenderToolbox/pbrt2ISET/wiki)). In that case, we had a complex graphics program (PBRT).  We often wanted to run PBRT on many scenes, so we implemented PBRT in a docker image that could be distributed across many machines, using kubernetes. This toolbox generalizes what we learned in that context to a broader set of use cases.

To use this toolbox, you will need to have the Gcloud SDK installed on your system.  See the installation instructions.


***


**N.B.** To remember, we include the instructions for the Alibaba Cloud at the bottom of the sidebar. The interface to that system was hard to control strictly programmatically - some web pages needed to be clicked.  So for now we focus on GCP.




