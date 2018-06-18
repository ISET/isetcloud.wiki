This page is an overview of the s_mcRender* scripts.  These initialize the rendering and then send the jobs up to the GCP to run in parallel.

### Initializing
```
% Initialize ISET and verify that the 
ieInit;
if ~mcDockerExists, mcDockerConfig; end % check whether we can use docker
if ~mcGcloudExists, mcGcloudConfig; end % check whether we can use google cloud sdk;
```
gCloud
Configlist
clusterRm
setDockerImage

### Starting k8s
```
% We are initializing a k8s cluster up on our account.  Also, we are
% setting the bucket where we store stuff.
%
% If the cluster named 'happyrendering' already exists, this will
% return in about 10 sec.  If the cluster is being created, then the
% startup is about 5 minutes.
tic;
dockerAccount= 'hblasins';
dockerImage = 'gcr.io/primal-surfer-140120/pbrt-v2-spectral-gcloud';
cloudBucket = 'gs://primal-surfer-140120.appspot.com';
clusterName = 'happyrendering';

gcp = gCloud('dockerAccount',dockerAccount,...
    'dockerImage',dockerImage,...
    'cloudBucket',cloudBucket,...
    'clusterName',clusterName);
toc;

%% View google cloud configuration

gcp.Configlist;   % TODO - make the return format look a little nicer
```
More words
```
%% Remove an existing cluster

gcp.clusterRm(clusterName);
gcp.Configlist;

%% Push one docker image from docker hub
% gcp.setDockerImage

%%  How do we shut down the k8s?

% This may be important for saving money!
% Something like cluster delete
```
