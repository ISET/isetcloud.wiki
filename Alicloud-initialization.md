Conceptually, these are the steps that happen when we run PBRT on Alicloud

1. Fire up a kubernetes cluster; (k8sCreate)

This will be a command inside a matlab function (k8sCreate.m.).  This starts the k8s cluster on the Alicloud ECS.  The cluster is not completely configured at this point, but it is started.  You can see that the cluster is started by logging in to the console through your web browser.

     python /Library/Frameworks/Python.framework/Versions/2.7/bin/ros --json create-stack --stack-name pbrt-demo --template-url /Users/eugeneliu/git_repo/RenderToolbox4/Alicloud/kube_3master.json --parameters MasterInstanceType=ecs.n4.large,WorkerInstanceType=ecs.n4.xlarge,ImageId=centos_7,NumOfNodes=2,LoginPassword=<you create>

2. Enable local control of the kubernetes cluster (k8sInit):
The master-IP will be read by k8sCreate.  For now, we need to go to the web-page and get the master-IP.  To get the password, ask Zhenyi.
```
scp root@master-IP:/etc/kubernetes/kube.conf $HOME/.kube/config Enter password manually
scp root@47.254.19.47:/etc/kubernetes/kube.conf $HOME/.kube/config EnterPasswordManually
```
You can check that you succeeded in connecting to the cluster by running

    kubetctl get node

3.  This step and the next few are performed on the master node of the k8s cluster. They should not be necessary in the future, as the Alicloud team says they will set up the nodes this way in future releases.

First, you login to the Master node

    ssh root@<master-IP> _(password needed)_

4. Next, install alicloud disk driver. In principle we shouldn't have to this or the next several steps. The Alicloud team said they would fix this for us in the next release. Get Installation package

```
wget http://aliacs-k8s.oss.aliyuncs.com/rpm/1.7.2/alicloud-disk-1.7.2-1.0.x86_64.rpm
```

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

```
fdisk -l
```

An unmounted disk is appeared at bottom, name: /dev/vdb(or vdc or vde) Mount the cloud disk to /tmp folder(default available folder)

    mount /dev/vdb /tmp

