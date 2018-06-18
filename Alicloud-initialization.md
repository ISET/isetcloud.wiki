
Zhenyi started an implementation for the Alibaba Cloud, but the interface to that system was hard to control strictly programmatically - some web pages needed to be clicked.  So for now we focus on GCP.

Conceptually, these are the steps that happen when we run PBRT on Alicloud

1. Fire up a kubernetes cluster; (k8sCreate)

This will be a command inside a matlab function (k8sCreate.m.).  This starts the k8s cluster on the Alicloud ECS.  The cluster is not completely configured at this point, but it is started and the master-IP node is running.

     python /Library/Frameworks/Python.framework/Versions/2.7/bin/ros --json create-stack --stack-name pbrt-demo --template-url /Users/eugeneliu/git_repo/RenderToolbox4/Alicloud/kube_3master.json --parameters MasterInstanceType=ecs.n4.large,WorkerInstanceType=ecs.n4.xlarge,ImageId=centos_7,NumOfNodes=2,LoginPassword=<**you choose**>

You can see that the cluster is started by logging in to the console through your web browser.

This command takes far too long on Alicloud.  It seems to take about 40 minutes, which is ridiculous.  We have asked them to help.

2. Enable local control of the k8s cluster (k8sInit):

In the future, the master-IP will be returned by k8sCreate.  For now, we need to go to the web-page and get the master-IP.  The password is the one specified in k8sCreate.

This step copies the kube.conf (configuration) to your home directory.  This iss used by kubectl when you interact.
```
scp root@master-IP:/etc/kubernetes/kube.conf $HOME/.kube/config Enter password manually
scp root@47.254.19.47:/etc/kubernetes/kube.conf $HOME/.kube/config EnterPasswordManually
```
You can check that you succeeded in connecting to the cluster by running

    kubetctl get node

3.  This step and the next few are performed on the master node of the k8s cluster. These steps should not be necessary in the future, as the Alicloud team says they will set up the master node this way in future releases.

First, login to the Master node

    ssh root@<master-IP> _(password needed)_

4. Second, install alicloud disk driver by getting the Installation package

```
wget http://aliacs-k8s.oss.aliyuncs.com/rpm/1.7.2/alicloud-disk-1.7.2-1.0.x86_64.rpm
```

and run this command to install the disk drive package 

    sudo rpm -i alicloud-disk-1.7.2-1.0.x86_64.rpm

Restart kubelet service.
    sudo systemctl restart kubelet.service

5. Third, we have to modify the system configuration file on every one of the nodes (master and worker).  Clearly, Alibaba should be handling this.  The file is

    /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

And in each case we need to add this line

    --enable-controller-attach-detach=false

after the line

    Environment="KUBELET_DNS_ARGS=--cluster-dns=172.19.0.10

After making the change, we have to restart kubelet service (on every master and worker node).

    systemctl daemon-reload
    sudo systemctl restart kubelet.service


6. Alibaba uses a cloud disk format they call flexVolume.  This can be mounted on the kubernetes master-node. To do this you go to [Alicloud ECS US-West-1](https://ecs.console.aliyun.com/#/disk/region/us-west-1), manually mount the cloud disk to master ECS instance.  Again, this should be automated.

For now, you from the master node you run 

```
fdisk -l
```

An unmounted disk is appeared at bottom.  Its name is something like: /dev/vdb (or vdc or vde). You should manually mount the cloud disk to the /tmp folder (default available folder).  We haven't tried attaching to another folder.

    mount /dev/vdb /tmp

After all these manual steps, the k8s cluster is set up.  The next page describes how to copy your data to the flexVolume mounted on /tmp of the master node.  You must then copy YAML files that describe your job, which we will do through a Matlab command.

