_s_mcRenderMultiple_ sends multiple jobs to GCP. 

The script here is very similar to the s_mcRender described in detail in the first example.  Here we present only the parts that create multiple PODS and run the jobs in parallel.

## s_mcRenderMultiple
```
%
gcp = gCloud('configuration','gcp-pbrtv3-central-32');
gcp.targets =[];

% The first target is the stop sign.
fname = fullfile(piRootPath,'data','V3','StopSign','stop.pbrt');
if ~exist(fname,'file'), error('File not found'); end

thisR = piRead(fname,'version',3);  % Some warnings here.
from = thisR.get('from');

% Default is a relatively low resolution (256).
thisR.set('camera','pinhole');
thisR.set('film resolution',256);
thisR.set('rays per pixel',128);

% Set up data for upload
outputDir = fullfile(mcRootPath,'local','stop');
if ~exist(outputDir,'dir'), mkdir(outputDir); end

[p,n,e] = fileparts(fname); 
thisR.outputFile = fullfile(outputDir,sprintf('%s-%d%s',n,1,e));
piWrite(thisR);

% Set parameters for multiple scenes, same geometry and materials
gcp.uploadPBRT(thisR);  
addPBRTTarget(gcp,thisR,'replace',1);
fprintf('Added one target.  Now %d current targets\n',length(gcp.targets));

%% Change the lookAt for the stop sign

% First dimension is right-left; second dimension is towards the object.
% The up direction is specified in lookAt.up
for jj=1:5
    thisR.set('from',from + [0 0 jj]);
    thisR.outputFile = fullfile(outputDir,sprintf('%s-%d%s',n,jj+1,e));   
    piWrite(thisR);   % This lookAt case only modifies the scene file
    
    % Call this upload so all that we add is stop-2.pbrt, we do not upload the
    % geometry and materials and other stuff again.
    gcp.uploadPBRT(thisR,'material',false,'geometry',false,'resources',false);
    addPBRTTarget(gcp,thisR,'replace',jj+1);
    fprintf('Added target.  Now %d current targets\n',length(gcp.targets));
end

gcp.render();

```



