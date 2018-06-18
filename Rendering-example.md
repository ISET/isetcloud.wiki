The basic gcloud interactions are described here.  We provide more details about the functions and their use in the following pages.

This page walks through an overview script s_mcTrain_and_Eval which is in isetcloud/scripts.

### Initializing
```
% Initialize ISET and verify that the 
ieInit;
if ~mcDockerExists, mcDockerConfig; end % check whether we can use docker
if ~mcGcloudExists, mcGcloudConfig; end % check whether we can use google cloud sdk;
```

