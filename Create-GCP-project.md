
These steps are all managed through the google cloud platform website.  You can go that web site using a URL like this one.

    https://console.cloud.google.com

If you already have an account, and you are logged into your chrome browser, this will bring you to your dashboard.  If you don't have an account, you will be taken to a site will get you started in creating one.

## Create an account
To run on the Google cloud you need an account; to set up an account, you (or your lab) needs to provide a credit card and fill out some information on the web page. Setup is fairly straightforward and you can follow the instructions given on the [Google Cloud webpage](https://cloud.google.com/sdk/gcloud/).

(Say MORE HERE.  Can this happen from the console?  How did we do it?)

## Create project

Once you have an account, you create a project from the [cloud console web page](https://console.cloud.google.com).  Click on the project pull down at the upper left of the web page and add a project, giving it a reasonable name. (Google adds some numbers to insure uniqueness).  You will have to configure the project resources, mainly the properties of the storage bucket. You can find more instructions on how to set this up on the [[Data-management]] page. The compute cluster used for running kubernetes (k8s) will be created using isetcloud functions. You don't have to worry about that just now.

## Add user to the project

You control who has access to your project from the console page.  Select the IAM & admin tab on the left. Choose the 'Add' button at the top of the screen and fill out the forms.  You will have to assign a role. Typically, lab members are Project -> Editors.  One person is the Project -> Owner.

