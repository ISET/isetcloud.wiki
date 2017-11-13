Conceptually, these are the steps that happen when we run PBRT on Alicloud

1. Fire up a kubernetes cluster; (k8sCreate)

This will be a command inside a matlab function (k8sCreate.m.).  This starts the k8s cluster on the Alicloud ECS.  The cluster is not completely configured at this point, but it is started.  You can see that the cluster is started by logging in to the console through your web browser.

     python /Library/Frameworks/Python.framework/Versions/2.7/bin/ros --json create-stack --stack-name pbrt-demo --template-url /Users/eugeneliu/git_repo/RenderToolbox4/Alicloud/kube_3master.json --parameters MasterInstanceType=ecs.n4.large,WorkerInstanceType=ecs.n4.xlarge,ImageId=centos_7,NumOfNodes=2,LoginPassword=<you create>

2. Enable local control of the kubernetes cluster (k8sInit):
The master-IP will be read by k8sCreate.  For now, we need to go to the web-page and get the master-IP.  To get the password, ask Zhenyi.

     scp root@master-IP:/etc/kubernetes/kube.conf $HOME/.kube/config Enter password manually

     scp root@47.254.19.47:/etc/kubernetes/kube.conf $HOME/.kube/config EnterPasswordManually

You can check that you succeeded in connecting to the cluster by running

    kubetctl get node

3.  This step and the next few are performed on the master node of the k8s cluster. They should not be necessary in the future, as the Alicloud team says they will set up the nodes this way in future releases.

First, you login to the Master node

    ssh root@<master-IP> _(password needed)_

4. Next, install alicloud disk driver. In principle we shouldn't have to this or the next several steps. The Alicloud team said they would fix this for us in the next release. Get Installation package

    wget http://aliacs-k8s.oss.aliyuncs.com/rpm/1.7.2/alicloud-disk-1.7.2-1.0.x86_64.rpm

Install drive package 

    sudo rpm -i alicloud-disk-1.7.2-1.0.x86_64.rpm

Restart kubelet service.
    sudo systemctl restart kubelet.service

5. Modify 

    /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

on every master and worker node. Add one line 

    --enable-controller-attach-detach=false

after  

    Environment="KUBELET_DNS_ARGS=--cluster-dns=172.19.0.10

And restart kubelet service again on every master and worker node.

    systemctl daemon-reload
    sudo systemctl restart kubelet.service

Now, flexVolume can be mounted on kubernetes cluster.

6. Go to [Alicloud ECS US-West-1](https://ecs.console.aliyun.com/#/disk/region/us-west-1), manually mount the cloud disk to master ECS instance.  This should be fixed, but we aren't sure what they will do.

7. Check on master ECS instance

     fdisk -l

An unmounted disk is appeared at bottom, name: /dev/vdb(or vdc or vde) Mount the cloud disk to /tmp folder(default available folder)

    mount /dev/vdb /tmp

To copy the local data to cloud disk

    scp -r /path/to/local/data root@<master-IP>:/tmp _(password needed)_, 

and the data will stay there even though the cluster is released later.

8.  Back to local console, and create a pv and pv-claim.

    kubectl create -f /path/to/pv.yaml
    kubectl create -f /path/to/pvc.yaml

9. Then ready to roll
    
    kubectl create a /path/to/job.yaml` (the directory issue really gave me a hard time)

10. Define your `job.yaml`

```
apiVersion: batch/v1
kind: Job
metadata:
  name: job-pbrt #choose a Job name
spec:
  template:
    metadata:
      labels:
        name: pbrt
    spec:
      containers:
      - name: pbrt #choose a container name
        image: rendertoolbox/pbrt-v2-spectral #Define your docker image
        workingDir: "/tmp/pbrt" #Working directory where your pbrt and related files are saved.
        command: ["pbrt"] 
        args: ["scene.pbrt"] #Choose a file to render.
        volumeMounts: 
          - name: pv-storage
            mountPath: "/tmp" #Alicloud disk mounted directory
      volumes:
      - name: pv-storage
        persistentVolumeClaim:
          claimName: pv-claim
      restartPolicy: OnFailure
```

11, Check your render process
    kubectl logs -f pod-name

Output like this: 
```
sr17-673b6f21e5:Downloads eugeneliu$ kubectl logs -f job-pbrt-nwt6w
pbrt version 2.0.0 of Sep  7 2017 at 22:05:36 [Detected 2 core(s)]
Copyright (c)1998-2010 Matt Pharr and Greg Humphreys.
The source code to pbrt (but *not* the book contents) is covered by the GNU GPL.
See the file COPYING.txt for the conditions of the license.
Warning: No metadata written out.
Rendering: [+++++++++++++++++++++++++++++++++++++++++++]  (14.6s)       
Error in ioctl() in TerminalWidth(): 25
```

12, Download file from alicloud disk
Redo step 6 and 

    mount /dev/vdb /tmp

then you will be able to copy file from cloud to local.