The basic gcloud interactions are described here.  We provide more details about the functions and their use in the following pages.

This page walks through an overview script s_mcTrain_and_Eval which is in isetcloud/scripts.

### Initializing
```
% Initialize ISET and verify that the 
ieInit;
if ~mcDockerExists, mcDockerConfig; end % check whether we can use docker
if ~mcGcloudExists, mcGcloudConfig; end % check whether we can use google cloud sdk;
```

## Useful GCP commands

Useful GCE and kubectl commands include finding the status of your running jobs

    'kubectl get jobs --all-namespaces' - to check the running jobs
    `gcloud --help`  - to see the Cloud Platform services you can interact with. 
    `gcloud help COMMAND` to get help on any gcloud command
     gcloud topic -h` - to learn about advanced features of the SDK like arg files and output formatting