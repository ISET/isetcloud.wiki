A main reason we developed isetcloud is to render many images for camera-design testing. 

To implement rendering on the cloud, we wrote a Docker container that encapsulates PBRT (V2 and then V3).  We use this container to run multiple PBRT rendering jobs on the GCP, managed by kubernetes (k8s).  In this way, we produce synthetic images for (a) testing camera designs, and (b) assessing how well the data from different types of cameras perform in machine-learning applications.



