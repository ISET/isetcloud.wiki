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