# How to set up your storage buckets
1. Create a bucket to hold your rendered data. You can do this in the **Storage** tab by clicking on "**Create Bucket**." Remember the name of your bucket, which will now be referred as [YOUR-BUCKET-NAME].
2. Push the docker container into a second container bucket:
   1. Pull the gCloud version of the docker image with `docker pull vistalab/pbrt-v3-spectral:gcloud`
   2. Retag it with `docker tag vistalab/pbrt-v3-spectral:gcloud gcr.io/[YOUR-BUCKET-NAME]/pbrt-v3-spectral-gcloud`
   3. Push the new image up to the docker container with `gcloud docker -- push gcr.io/[YOUR-BUCKET-NAME]/pbrt-v3-spectral-gcloud`. You may have to enable Google Container Registry API by following the link given when you try this command. 

That's all! You should now have two storage buckets, one that will hold all your rendering data and the other which will hold the docker image.

If the docker image is ever updated, you will have to repeat the above steps to get an updated image on the cloud. You can check when you last updated the docker container by going to the **Container Registry** tab and checking the date of the most recent image.


***

Upload, download, ls, rm

```

%% list contents in the default or specified bucket 

gcp.ls  % Tells you which budkets you have

gcp.ls(cloudBucket)  % Lists the bucket contents

%% Creat a new bucket. 

% For more details on make bucket (mb) see
%
%  https://cloud.google.com/storage/docs/gsutil/commands/mb.
%
% The entire Google Cloud Storage has a single namespace, so you will
% not be allowed to create a bucket with a name already in use by
% another user.
%
% Note that bucketnames can contain only lowercase letters, numbers,
% dashes (-), and dots (.)  Further rules
%
% * Bucket names must start and end with a number or letter.
% * Bucket names must contain 3 to 63 characters. Names containing dots can
%   contain up to 222 characters, but each dot-separated component can be
%   no longer than 63 characters.
%
% This command gives you all the rules in selecting names. 
%
%    system('gsutil help naming')

bucket_new = 'gs://vistabucket';
gcp.bucketCreate(bucket_new);
gcp.ls 

%% Upload a file or a folder to vistabucket

% Can we upload a directory?
% Can we upload a cell array of file names

tic
localTestfile = fullfile(mcRootPath,'google','@gCloud','testfile.m');
remoteTestfile = gcp.upload(testfile,bucket_new);

readme = fullfile(mcRootPath,'README.md');
remoteReadme = gcp.upload(readme,bucket_new);

% This should return a cell array of file names
files = gcp.ls(bucket_new);

toc

%% Download the testfile.m from the vistabucket to the local directory

tic
cloudpath = fullfile(bucket_new,'testfile.m');
localpath = fullfile(mcRootPath,'local');
gcp.download(cloudpath, localpath);
dir(localpath)
toc

%% Remove the objects

gcp.rm(files{1}); gcp.ls(bucket_new)
gcp.rm(files{2}); gcp.ls(bucket_new)

%% remove a bucket
gcp.rm(bucket_new)
gcp.ls

%%

```