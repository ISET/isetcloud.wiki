The basic gcloud interactions are described here.  We provide more details about the functions and their use in SOME OTHER PAGE.

### Initializing
```
% Initialize ISET and verify that the 
ieInit;
if ~mcDockerExists, mcDockerConfig; end % check whether we can use docker
if ~mcGcloudExists, mcGcloudConfig; end % check whether we can use google cloud sdk;
```
