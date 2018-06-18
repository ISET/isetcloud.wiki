A principal reason we developed _isetcloud_ is to render many synthetic images. To render on the cloud, we wrote a Docker container that encapsulates PBRT (V2 and then V3).  We run this Docker container on the GCP and use kubernetes (k8s) to scale the number of jobs.  We produce these synthetic images for two applications

* testing novel camera designs, and 
* assessing how well the data from different camera designs perform in machine-learning applications.



