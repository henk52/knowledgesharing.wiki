# Kubernetes administrator

## Introduction

### Purpose

Describe the administration aspects of Kubernetes.

### References

* [Kubernetes documentation](https://kubernetes.io/docs/home/)
* [Kubernetes source code](https://github.com/kubernetes/kubernetes)
* [Yaml references?](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/daemon-set-v1/)
* Nan20: k8s admin course.
* Lig21: [Kubernetes Multi Master Setup with LoadBalancer on Ubuntu](https://www.youtube.com/watch?v=Zxozz8P_l5M)
* Say20 - Mastering kubernetes third edition by Gigi Sayfan, 2020
* [KVM k8s the hard way](https://github.com/Pick1a1username/kubernetes-the-hard-way-on-kvm)
* [k8s the hard way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

### Vocabulary

* CNI - Container Networking Interface
* Container run-time - containerd,
* CRD - Custom Resource Definitions[Kubernetes Operator simply explained in 10 mins](https://youtu.be/ha3LjlD6g7g?t=418)
  * Extend the k8s API
* CRI - Container Runtime Interface.
  * An interface that allows k8s to talk to the container run-time, like docker or (Nan20,2.7)
* dockershim - a layer that talks to docker runtime and presents as a CRI to kubelet(no longer available as of 1.23)
* pki - public key infrastructure
* RBAC - Role Based Access Control
* storage class - a designation that a can apply to a persistent volume to indicate to the user the type/speed/quality of the storage [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/). k8s does not have an opinion on what classes mean.

### Overview

#### PODs

TODO do drawing

Pods are there to abstract containers

if you had to keep track of all ports allocated for containers, you would have a mess(Nan20, 2.16)

* One IP address per pod(Nan20, 2.16)
  * you only have to worry about the port allocation inside the pod.
  * All your mysql pod would be available on 5342, because each pad has a different IP address.
* Configuration is on the pod level(Nan20, 2.16)

How the network works inside

Sandbok container TODO

#### Pod to Pod communications(cni)

See: [AddOns](https://kubernetes.io/docs/concepts/cluster-administration/addons/)

* k8s does not come with a default communications solution(Nan20, 2.17)
* k8s Expects you to implement the networking solution, but imposes fundamental requirements on any implementation to be pluggable into kubernets(Nan20, 2.17)
  * CNI - Container Networking Interface

k8s requirements for CNI plugins(Nan20, 2.17)

* every pod gets its own unique IP address
* Pods on the same node can communicate with that IP address.
* Pods must be able to communicate with each other accross nodes, without using NAT.

Modules:

* flannel
* cilium
* weaveworks
* vmware NSX

How it works

* Each node gets an IP address from the IP range of our VPC(Nan20, 2.17)
* On each node a private network with a different IP range is created(Nan20, 2.17)
  * The IP address range of the Nodes and the PODs should not overlap(Nan20, 2.17)
  * The POD network is provided by a bridge
* How are the IPs allocate accross the nodes?
  * The CNI desides on a CIDR block for the cluster(Nan20, 2.17)
    * e.g. 10.32.0.0/12
  * Each Node gets and equal subset of this IP range(Nan20, 2.17)
* Pod-A on node 1 talk to Pod-C on node 3 using network gateway set-ups.
  * Each node has a network gateway definition for all the other nodes, mapping the POD subnet to the Nodes IP address
* weave has a pod on each node and all of these Pods talk directly to eachother(Nan20, 2.17)
  * A pod on node-1 will ask all weave pods which of them knows the target Pod and that way find out how to route the message(Nan20, 2.17)

#### Secure communications

Who talks to who

#### DNS

* Default use CoreDNS
* kubelet automatically creates /etc/resolve.conf in each pod(Nan20, 3.9)
* For each namespace a subdomain is created.
  * `<servicename>.<namespace>`
    * e.g. test-nginx-svc.test-ns(Nan20, 3.9)
  * `<servicename>.<namespace>.svc`
  * FQDN `<servicename>.<namespace>.svc.cluster.local`
  * Shorter names are supported due to the 'search' entry in the /etc/resolv.conf
    * `search test-ns.svc.cluster.local svc.cluster.local cluster.local`
* If you have a problem accessing t/media/hck/3D_PRINTS/he service via the name and the name-space but the fully qualified name works, it means your cluster has an issue resolving the service name, e.g. look at the 'search' entry in /etc/resolv.conf

#### Service IP address

* ClusterIP Type
  * Default service type
  * Exposes the service on a cluster-internal IP
  * Service only reachable from with the cluster
  * IP address range is defined in the Kube API Server configuration
    * /etc/kubernetes/manifests/kube-apiserver.yaml(Nan20, 3.10)
      * `--service-cluster-ip-range=10.96.0.0/12`
  * kubeadm config print init-defaults
    * This show the default values kubeadm will use to initialize your cluster with(Nan20, 3.10).
  * You can change the CIDR after installation
    * Just change it in /etc/kubernetes/manifests/kube-apiserver.yaml
    * kubelet will automatically detect the change and re-load it.

## Setting up the VMs for use as k8s nodes

* [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

### AWS - creating instances

* t3.small

* Select your Region, on the top right corner
* You need a VPC
* EC2 > Instances > Launch an instance
  * Name: k8s_master
  * OS: Ubuntu
  * Key pair(login) create new key pair
    * name: aws_admin
    * click 'create key pair'
  * Network settings
    * allow ssh traffic from: My IP
* click 'Launch instance'

#### Using the .pem key

* mv ~/Downloads/MY_KEY.pem ~/.ssh/(Nan20, 2.3)
* chmod 400 ~/.ssh/MY_KEY.pem
* Grab the public key for the instances
* ssh -i ~/.ssh/MY_KEY.pem DEFAULT_USER@PUBLIC_IP
  * the user 'ubuntu' is the default for ubuntu, see the documentation(TODO Link)

### KVM - creating instances

During installation select:

* Ubnuntu Server minimized
* diasble LVM ?
* user name: ubuntu
  * just like AWS
* enable: Install OpenSSH server

* virt-install --name master --memory 2048 --vcpus 2 --disk size=10 --cdrom $HOME/Downloads/ubuntu-22.04.2-live-server-amd64.iso --os-variant ubuntu-lts-latest --network default --virt-type=kvm
* virt-install --name worker1 --memory 2048 --vcpus 2 --disk size=10 --cdrom $HOME/Downloads/ubuntu-22.04.2-live-server-amd64.iso --os-variant ubuntu-lts-latest --network default --virt-type=kvm
* virt-install --name worker2 --memory 2048 --vcpus 2 --disk size=10 --cdrom $HOME/Downloads/ubuntu-22.04.2-live-server-amd64.iso --os-variant ubuntu-lts-latest --network default --virt-type=kvm

or use virt-clone

Put the virtual images on a bigger disk

* sudo mkdir /hdd1/virt_image
* Follow #### Create a directory based storage pool
* sudo mkdir /hdd1/isos
* sudo chown libvirt-qemu /hdd1
* virt-install --name base_ubuntu_2204 --memory 2048 --vcpus 4 --disk size=20 --cdrom /hdd1/isos/ubuntu-22.04.2-live-server-amd64.iso --os-variant ubuntu-lts-latest --network default --virt-type=kvm
* virt-clone  --connect qemu:///system --original base_ubuntu_2204 --name alpha_master --file /hdd1/virt_images/alpha_master.qcow2
* virt-sysprep --hostname alphamaster -a /hdd1/virt_images/alpha_master.qcow2
* sudo virt-sysprep -d alpha_master --hostname alphamaster
* boot
* login
* sudo ssh-keygen -A
* sudo systemctl restart ssh
* systemctl status ssh
* exit
* ssh cadm@IP_ADDR
* sudo apt update
* sudo apt install -y vim htop
* sudo vi /etc/fstab
  * remove the swap entry
* sudo reboot
* wait a few secods
* ssh cadm@IP_ADDR
* sudo kubeadm init
  * for a single node control plane

For each VM

* on the console for the VM; login as ubuntu
* run `ip a`
* from the host terminal run: ssh-copy-id ubuntu@VM_IP

## Deploying k8s

* First step: Generate static pod manifests for(Nan20, 2.5)
  * api server/container
  * sched server
  * c-m (Control)
  * etcd
  * Put the manifests into /etc/kubernetes/manifests/
* Certificates
  * Generate self-signed CA certificate for k8s("Cluster root CA")(Nan20, 2.5)
  * Sign all client and server certificates with it
    * Certificates are stored in /etc/kubernetes/pki/
    * Server certificate for API server endpoint
    * Client certificate for Scheduler and Controller Manager
    * Server certificate for etcd and kubelet
    * client certificate for API server to talk to kubelets and etcd
    * client certificates for k8s/media/hck/3D_PRINTS/ admins
* Install CNI

* Follow the steps from: [kubeadm installation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

* In the dashboard open the ports(Nan20,2.6)
  * [required ports](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)
  * Find the node network(of the VPC)
    * click on the instance
    * select the 'Networking' tab
    * click the VPC ID link
    * Look at the IPv4 CIDR, e.g. 172.31.0.0/16
  * click the master instance
    * choose the 'Security' tab
    * click the security groups link
    * click 'edit inbound rules'
    * 6443 - external/media/hck/3D_PRINTS/
    * 10250-10252 - internal
  * security group for workers
    * 10250 - internal
    * 30000-32767 - external
* ssh into each server
  * sudo swapoff -a
  * if you need to be able to reboot the machine:
    * sudo vi /etc/fstab
      * comment out the 'swap' line.
    * sudo reboot
    * sudo swapon --show
  * sudo apt install -y vim
  * update /etc/hosts with the internal IP addresses and the hostnames
    * clusterssh --options '-i ~/.ssh/AWS_KEY_PAIR.pem' --username ubuntu IP_ADDR_1 IP_ADDR_2 IP_ADDR_3
    * ip a
    * sudo vi /etc/hosts
  * Change the hostname on each VM
    * sudo hostnamectl set-hostname XXX
* Install the container runtime, on each server
  * [container-runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
    * sudo apt install containerd
    * sudo mkdir -p /etc/containerd/
    * containerd config default | sudo tee /etc/containerd/config.toml
      * [config.toml](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)
    * sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml
      * [update containerd](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#containerd)
  * or:
    * scp [install-containerd.sh](https://gitlab.com/nanuchi/k8s-administrator-course/-/blob/master/02.%20Install%20Cluster/install-containerd.sh) ubuntu@VM_IP:/tmp
    * ssh ubuntu@VM_IP
    * sudo bash /tmp/install-containerd.sh
* set-up basic k8s tools on each node [install-kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
  * sudo apt-get update
  * sudo apt-get install -y apt-transport-https ca-certificates curl
  * `sudo curl -fsSLo /etc/apt/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg`
  * `echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list`
  * sudo apt-get update
  * sudo apt-get install -y kubelet kubeadm kubectl
  * sudo apt-mark hold kubelet kubeadm kubectl
* set-up master server
  * sudo kubeadm init
  * kubectl get node --kubeconfig /etc/kubernetes/admin.conf
  * mkdir -p ~/.kube
  * sudo cp -i /etc/kubernetes/admin.conf ~/.kube/config
  * sudo chown ubuntu:ubuntu ~/.kube/config
  * kubectl get node
  * kubectl get namespaces
  * Install CNI(Nan20, 2.18)
    * Find [Weavenet](https://www.weave.works/docs/net/latest/kubernetes/kube-addon/) on [install addons](https://kubernetes.io/docs/concepts/cluster-administration/addons/)
    * `wget https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml`
      * You can change the cidr block in the yaml find 'launch.sh' and add '--ipalloc-range=x.x.x.x/bits'
    * kubectl apply -f weave-daemonset-k8s.yaml
    * Verify that the coredns is working: `kubectl get pod -n kube-system`
    * : `kubectl describe pod coredns-787d4945fb-8scbm -n kube-system`
      * This seems to be standard: `Warning  Unhealthy               3m40s                  kubelet            Readiness probe failed: Get "http://100.32.0.2:8181/ready": dial tcp 100.32.0.2:8181: connect: connection refused`
    * Show IP addresses: `kubectl get pod -n kube-system -o wide`
    * Show node IP address: `kubectl get node -o wide`
* join worker nodes
  * on the master run: `kubeadm token create --print-join-command`
  * on worker1 run the kubadm join output from above, with sudo.
  * Verify that kublet and weave is started on the new worker: `kubectl get pod -A -o wide`
  * also join worker2
* verify weave-net
  * kubectl get pod -A | grep weave-net
  * kubectl logs weave-net-br5ns -n kube-system -c weave
  * If you get connection problems, it is probably due to the port not having the port opened in the network security group?
* check weave-net status
  * kubectl get pod -n kube-system -o wide | grep weave
  * kubectl exec -n kube-system weave-net-zhrgv -c weave -- /home/weave/weave --local status
    * master have 0 targets, worker1 1 targer and worker2 2 targets.
    * The important is that it has two connections and two connected.
* test deployment(Nan20, 2.19)
  * on master:
    * `kubectl run test --image=nginx`
    * kubectl get pod -w
    * kubectl get pod -o wide
    * kubectl run test2 --image=nginx
    * you should see the second test comming up on the other worker.
* Copy the cluster and user informatio to your laptop
* run the diagnostic tool [Sonobuoy](https://github.com/vmware-tanzu/sonobuoy)
  * `git clone https://github.com/vmware-tanzu/sonobuoy.git`
  * cd sonobuoy
  * sudo apt install make golang-go
  * make build
  * ./sonobuoy version
  * ./sonobuoy run --mode quick --wait
    * This takes about 10 minutes.
    * ./sonobuoy logs
  * ./sonobuoy retrieve
    * retrieves a .tar.gz of the logs
    * ./sonobuoy results 202305191219_sonobuoy_cb9dd66e-0d22-4103-b881-04f4e6b6badf.tar.gz
  * ./sonobuoy status
  * ./sonobuoy delete --wait
  * ./sonobuoy run --wait
* Add loadbalancer and external access

### kubeadm init output

```text
sudo apt-mark hold kubelet kubeadm kubectl
kubelet set on hold.
kubeadm set on hold.
kubectl set on hold.
root@master:/tmp# sudo kubeadm init
[init] Using Kubernetes version: v1.26.3
[preflight] Running pre-flight checks
[preflight] Pulling images required for setting up a Kubernetes cluster
[preflight] This might take a minute or two, depending on the speed of your internet connection
[preflight] You can also perform this action in beforehand using 'kubeadm config images pull'
[certs] Using certificateDir folder "/etc/kubernetes/pki"
[certs] Generating "ca" certificate and key
[certs] Generating "apiserver" certificate and key
[certs] apiserver serving cert is signed for DNS names [kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local master] and IPs [10.96.0.1 192.168.122.205]
[certs] Generating "apiserver-kubelet-client" certificate and key
[certs] Generating "front-proxy-ca" certificate and key
[certs] Generating "front-proxy-client" certificate and key
[certs] Generating "etcd/ca" certificate and key
[certs] Generating "etcd/server" certificate and key
[certs] etcd/server serving cert is signed for DNS names [localhost master] and IPs [192.168.122.205 127.0.0.1 ::1]
[certs] Generating "etcd/peer" certificate and key
[certs] etcd/peer serving cert is signed for DNS names [localhost master] and IPs [192.168.122.205 127.0.0.1 ::1]
[certs] Generating "etcd/healthcheck-client" certificate and key
[certs] Generating "apiserver-etcd-client" certificate and key
[certs] Generating "sa" key and public key
[kubeconfig] Using kubeconfig folder "/etc/kubernetes"
[kubeconfig] Writing "admin.conf" kubeconfig file
[kubeconfig] Writing "kubelet.conf" kubeconfig file
[kubeconfig] Writing "controller-manager.conf" kubeconfig file
[kubeconfig] Writing "scheduler.conf" kubeconfig file
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Starting the kubelet
[control-plane] Using manifest folder "/etc/kubernetes/manifests"
[control-plane] Creating static Pod manifest for "kube-apiserver"
[control-plane] Creating static Pod manifest for "kube-controller-manager"
[control-plane] Creating static Pod manifest for "kube-scheduler"
[etcd] Creating static Pod manifest for local etcd in "/etc/kubernetes/manifests"
[wait-control-plane] Waiting for the kubelet to boot up the control plane as static Pods from directory "/etc/kubernetes/manifests". This can take up to 4m0s
[apiclient] All control plane components are healthy after 14.002184 seconds
[upload-config] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
[kubelet] Creating a ConfigMap "kubelet-config" in namespace kube-system with the configuration for the kubelets in the cluster
[upload-certs] Skipping phase. Please see --upload-certs
[mark-control-plane] Marking the node master as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
[mark-control-plane] Marking the node master as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
[bootstrap-token] Using token: 2c1qmz.cch9oh64eaprproo
[bootstrap-token] Configuring bootstrap tokens, cluster-info ConfigMap, RBAC Roles
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to get nodes
[bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
[bootstrap-token] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
[bootstrap-token] Configured RBAC rules to allow certificate rotation for all node client certificates in the cluster
[bootstrap-token] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
[kubelet-finalize] Updating "/etc/kubernetes/kubelet.conf" to point to a rotatable kubelet client certificate and key
[addons] Applied essential addon: CoreDNS
[addons] Applied essential addon: kube-proxy

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.122.205:6443 --token 2c1qmz.cch9oh64eaprproo \
  --discovery-token-ca-cert-hash sha256:2a38d29b4d63a7d54e3095d219a7cecc6e7f8e01bd9ac951e49f9e17a26326de 
```

#### kubeadm join output

```text
ubuntu@worker1:~$ sudo kubeadm join 192.168.122.205:6443 --token ou8rw7.4w18xqujagv4va5g --discovery-token-ca-cert-hash sha256:2a38d29b4d63a7d54e3095d219a7cecc6e7f8e01bd9ac951e49f9e17a26326de
[preflight] Running pre-flight checks
[preflight] Reading configuration from the cluster...
[preflight] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap...

This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

#### kubctl get node output

```text
NAME     STATUS     ROLES           AGE   VERSION
master   NotReady   control-plane   21m   v1.26.3
```

### Installing k8s the hard way

* [Kubernetes The Hard Way on KVM](https://github.com/Pick1a1username/kubernetes-the-hard-way-on-kvm)

## Upgrade

### Updating certificates

(Nan20, 18.2)

* ca.crt - generated by kubeadm

* Notes renewing certificates
  * kubeadm renews certrificates during the cluster upgrade(Nan20, 18.2)
* `sudo kubeadm certs check-expiration`
  * (Nan20, 18.2)
  * alternative command showing more details: `openssl x509  -text -noout -in /etc/kubernetes/pki/ca.crt`
  * openssl x509 -text -noout -in /etc/kubernetes/pki/ca.crt  | grep Validity -A2

#### Manually renewing k8s certificates

* sudo kubeadm certs renew apiserver
  * (Nan20, 18.3)
  * What affect does this have? Does it affect all kubectl clients???

### Updating k8s

* When or how often should you upgrade(Nan20, 16.2)
  * Fix in later version, which affect your cluster
  * Keep your cluster up-to date.
    * k8s only support the last 3 versions
      * v1.21 can upgrade v1.20 and v1.19 but NOT version v1.18
    * You should upgrade one version at a time

Process

* First upgrade all the Control plane node(s)(Nan20, 16.2)
  * Upgrade the kubeadm tool
  * run kubeadm upgrade
  * kubectl drain master
    * evict all pods safely
    * mark the node as unscheduable
  * upgrade kubelet
  * upgrade kubectl
  * kubectl uncordon master
    * change master back to schedulable
* Upgrade each worker node one by one
  * Upgrade the kubeadm tool
  * run kubeadm upgrade
  * drain the node
  * upgrade kubelet
  * change worker node back to schedulable

* What are we upgrading
  * standard components
    * kube-apiserver(must be newest)
    * controller-manager(can be one version earlier)
    * kube-scheduler(can be one version earlier)
    * kubelet(can be two versions earlier)
    * kube-proxy(can be two versions earlier)
    * kubectl(can be same, one lower or one higher)
  * adittional components, upgradede by kubeadm
    * etcd
    * coredns
  * components installed seperately
    * weave-net

* kubectl cordon XXX
  * only marks the node as unschedulable
  * existing pods will stay on the node

#### Upgrade the control-plane nodes

[upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)

* login to the control plane node
* sudo -i
* apt update
* `apt upgrade`
* `apt-cache madison kubeadm`
* `kubeadm version`
* `apt-mark unhold kubeadm`
* `apt-get update && apt-get install -y kubeadm=1.27.1-00`
  * Why aren't we taking .1 instead of .0?
    * Oh it seems to pick that automatically
* `apt-mark hold kubeadm`
* `kubeadm version`
* `kubeadm upgrade apply v1.27.1`
  * for some reason she is forcing the .0 instead of .1
  * and that failed.
  * on any aditional masters you must use: `sudo kubeadm upgrade node`
* `exit`
* `kubectl get pod -n kube-system`
  * shows coredns, apiserver and controlle have been updated
* `kubectl get node`
  * still shows no upgrade, because the kubelet haven't been updated yet.
* `kubectl drain master --ignore-daemonsets`
* `kubectl get nodes`
* `sudo apt-mark unhold kubelet kubectl`
* `sudo apt-get update && sudo apt-get install -y kubelet=1.27.1-00 kubectl=1.27.1-00`
* `sudo apt-mark hold kubelet kubectl`
* `sudo systemctl daemon-reload`
* `sudo systemctl restart kubelet`
* `kubectl uncordon`
* `kubectl get nodes`

```text
root@master:~# kubeadm upgrade apply v1.27.0
[upgrade/config] Making sure the configuration is correct:
[upgrade/config] Reading configuration from the cluster...
[upgrade/config] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[preflight] Running pre-flight checks.
[upgrade] Running cluster health checks
[upgrade/version] You have chosen to change the cluster version to "v1.27.0"
[upgrade/versions] Cluster version: v1.26.3
[upgrade/versions] kubeadm version: v1.27.0
[upgrade] Are you sure you want to proceed? [y/N]: y
[upgrade/prepull] Pulling images required for setting up a Kubernetes cluster
[upgrade/prepull] This might take a minute or two, depending on the speed of your internet connection
[upgrade/prepull] You can also perform this action in beforehand using 'kubeadm config images pull'
W0418 11:57:01.216529  176103 images.go:80] could not find officially supported version of etcd for Kubernetes v1.27.0, falling back to the nearest etcd version (3.5.7-0)
W0418 11:57:40.137442  176103 checks.go:835] detected that the sandbox image "registry.k8s.io/pause:3.6" of the container runtime is inconsistent with that used by kubeadm. It is recommended that using "registry.k8s.io/pause:3.9" as the CRI sandbox image.
[upgrade/apply] Upgrading your Static Pod-hosted control plane to version "v1.27.0" (timeout: 5m0s)...
[upgrade/etcd] Upgrading to TLS for etcd
W0418 11:58:11.384671  176103 staticpods.go:305] [upgrade/etcd] could not find officially supported version of etcd for Kubernetes v1.27.0, falling back to the nearest etcd version (3.5.7-0)
W0418 11:58:11.465273  176103 images.go:80] could not find officially supported version of etcd for Kubernetes v1.27.0, falling back to the nearest etcd version (3.5.7-0)
[upgrade/staticpods] Preparing for "etcd" upgrade
[upgrade/staticpods] Renewing etcd-server certificate
[upgrade/staticpods] Renewing etcd-peer certificate
[upgrade/staticpods] Renewing etcd-healthcheck-client certificate
[upgrade/staticpods] Moved new manifest to "/etc/kubernetes/manifests/etcd.yaml" and backed up old manifest to "/etc/kubernetes/tmp/kubeadm-backup-manifests-2023-04-18-11-57-58/etcd.yaml"
[upgrade/staticpods] Waiting for the kubelet to restart the component
[upgrade/staticpods] This might take a minute or longer depending on the component/version gap (timeout 5m0s)
[apiclient] Found 1 Pods for label selector component=etcd
[upgrade/staticpods] Component "etcd" upgraded successfully!
[upgrade/etcd] Waiting for etcd to become available
[upgrade/staticpods] Writing new Static Pod manifests to "/etc/kubernetes/tmp/kubeadm-upgraded-manifests2697268188"
[upgrade/staticpods] Preparing for "kube-apiserver" upgrade
[upgrade/staticpods] Renewing apiserver certificate
[upgrade/staticpods] Renewing apiserver-kubelet-client certificate
[upgrade/staticpods] Renewing front-proxy-client certificate
[upgrade/staticpods] Renewing apiserver-etcd-client certificate
[upgrade/staticpods] Moved new manifest to "/etc/kubernetes/manifests/kube-apiserver.yaml" and backed up old manifest to "/etc/kubernetes/tmp/kubeadm-backup-manifests-2023-04-18-11-57-58/kube-apiserver.yaml"
[upgrade/staticpods] Waiting for the kubelet to restart the component
[upgrade/staticpods] This might take a minute or longer depending on the component/version gap (timeout 5m0s)
[apiclient] Found 1 Pods for label selector component=kube-apiserver
[upgrade/apply] FATAL: couldn't upgrade control plane. kubeadm has tried to recover everything into the earlier state. Errors faced: timed out waiting for the condition
To see the stack trace of this error execute with --v=5 or higher
```

#### Upgrade the worker nodes

[upgrading worker nodes](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/#upgrade-worker-nodes)

* login to the worker node
* `sudo -i`
* `apt update`
* `apt upgrade`
* `apt-mark unhold kubeadm`
* `apt-get update && apt-get install -y kubeadm=1.27.1-00`
* `apt-mark hold kubeadm`
* `kubeadm version`
* `kubeadm upgrade node`
* On the controle-plane node run: `kubectl drain <WORKER_NODE> --ignore-daemonsets`
  * This might fail if there are pods running without deployment or replicasets, see below
  * `kubectl get pods -o wide`
* Back on the worker node
* `apt-mark unhold kubelet kubectl`
* `apt-get update && apt-get install -y kubelet=1.27.1-00 kubectl=1.27.1-00`
* `apt-mark hold kubelet kubectl`
* `systemctl daemon-reload`
* `systemctl restart kubelet`
* exit
* exit
* back on master/kubectl machine
* `kubectl uncordon <NODE_NAME>`
* `kubectl get nodes`

#### error: unable to drain node "worker1" due to error:cannot delete Pods declare no controller

To fix this you need to run `kubectl drain worker1 --ignore-daemonsets --force`

These pods wont be restarted

```text
ubuntu@master:~$ kubectl drain worker1 --ignore-daemonsets
node/worker1 cordoned
error: unable to drain node "worker1" due to error:cannot delete Pods declare no controller (use --force to override): default/debug-pod, continuing command...
There are pending nodes to be drained:
 worker1
cannot delete Pods declare no controller (use --force to override): default/debug-pod
```

## Backup and restore

(Nan20, 14)

* What is stored inside etcd(Nan20, 14.2)
  * deployments information
  * pods information
  * service information
  * configmaps
  * secrets
* NOT in the store
  * Application data is not stored in etcd(Nan20, 14.2).

* etcd data storage is defined in the hostPath section of /etc/kubernetes/manifests/etcd.yaml(Nan20, 14.4)

* Other options to backup/restore
  * Use remote storage outside the k8s cluster(Nan20, 14.4)
    * AWS, Google cloud etc.
    * On-Premises Storage
    * Instead of hostPath, use remote volume storage configuration
  * Run etcd outside k8s cluster(Nan20, 14.4)
    * instead of running etcd on the master nodes, run them outside the cluster(Nan20, 14.4)

### Install ectdctl

* sudo apt  install etcd-client
  * (Nan20, 14.2)

### Backup

#### snapshot backup with authentication

* sudo ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-backup.db \
    --cacert /etc/kubernetes/pki/etcd/ca.crt \
    --cert /etc/kubernetes/pki/etcd/server.crt \
    --key /etc/kubernetes/pki/etcd/server.key
  * the --cacert etc is to provice authentication for accessing the etcd server.(Nan20, 14.3)
  * you can find the file paths in /etc/kubernetes/manifests/kube-apiserver.yaml(Nan20, 14.3)
    * --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
    * --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    * --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
  * or /etc/kubernetes/manifests/etcd.yaml
    * --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
    * --cert-file=/etc/kubernetes/pki/etcd/server.crt
    * --key-file=/etc/kubernetes/pki/etcd/server.key
* check the status of the file(Nan20, 14.3)
  * sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/etcd-backup.db
* encrypt the file(Nan20, 14.3)
* copy the .db file to the safe place(Nan20, 14.3)

#### check snapshot status

* sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/etcd-backup.db

### Restore

#### create restore point from the backup

* sudo ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-backup.db --data-dir /var/lib/etcd-backup
* sudo vim /etc/kubernetes/manifests/etcd.yaml
  * replace the 'path: /var/lib/etcd' with 'path: /var/lib/etcd-backup'
  * do not change the 'mountPath' in 'volumenMounts' because it references the hostPath via the name
* kubectl get pod -n kube-system
  * this can take a minute or two.
* restart componments to ensure they are not using stale data
  * kube-scheduler
  * kube-controller-manager
  * kubelet

## Granting users access

* The API server handles authentication of all the requests(Nan20, 5.2)
* k8s does not manage users, but simply provides ways to provide users(Nan20, 5.2)
* the admin has to manage the users.(Nan20, 5.2)

* Rolebinding - link/bind a role to a user or group(Nan20, 5.2)

* Roles - bound to a namespace(Nan20, 5.2)
  * Developers
* Cluster roles - defines resoures and permissions cluster wide(Nan20, 5.2)
  * k8s admins
    * managing namespaces in a cluster
    * configuring cluster-wide volumes
    * can view nodes
    * can create nodes
    * can delete nodes
* ServiceAccount
  * Applications - there is a k8s component that represents an application user
  * Internal (to cluster)
    * You can link a ServiceAccount ClusterRole with ClusterRolbinding
    * Monitorint apps, which collect metrics from other apps within the cluster
    * Microservices needing access only within their namespaces
  * External apps
    * You can link a ServiceAccount to a Role with RoleBinding.
    * Jenkins
    * terraform???

* Set-up for dev team(Nan20, 5.2)
  * Create the role
  * add rights
  * create group with dev users in it
  * link the role to the group
* Create users and groups(Nan20, 5.2)
  * external files for authentications
    * static token file
    * certificates
    * 3rd party identity service(e.g. LDAP)
    * Admin configures an external source

For each dev team, create a role in their Namespace

* kube-apiserver --token-auth-file=/users.csv [other_options](Nan20, 5.2)

### Create users and groups

#### Creating user access via static token file

users.csv

```csv
euyioeuuoihfgdsjldhgfjksaaguye, user_1, u1001, group1
HeuhfkldjhfklgwueHJKHHkjHlkjhL, user_2, u1002, group2
djjhfkjsklusaioulkGLjhgjlghkjh, user_3, u1005, group2
```

Don't know which of these to use:

* kubectl config get-users
* kubectl get serviceaccounts -A

#### Creating a clusterrole

* `kubectl create clusterrole dev-cr --verb=get,list,create,update,delete --resource=deployments.apps,pods --dry-run=client -o yaml > dev-cr.yaml`
  * (Nan20, 5.9)
  * 'cr' stands for 'Cluster Role'
  * Resources are always listed in plurals
  * lookup resource api groups
    * [API Overview](https://kubernetes.io/docs/reference/using-api/)
    * Actually I could only find this old API overview page: [API Overview 1.19](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.19/)
    * From there I simply update the version num,ber in the ppath and found: [API Overview 1.26](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/)
* You can add additional resources to the yaml files
  * If you want to provide all verbs to resources you can just write: `verbs: ["*"]`
* `kubectl apply -f dev-cr.yaml`
* `kubectl get clusterroles`
* `kubectl describe clusterrole dev-cr`
* `kubectl create clusterrolebinding dev-crv --clusterrole=dev-cr --user=tom --dry-run=client -o yaml > dev-crb.yaml`
  * crb: cluster role binding
* `kubectl apply -f dev-crb.yaml`
* `kubectl describe clusterrolebinding dev-cr`
* `kubectl --kubeconfig dev-tom.conf get pods`
  * works
* `kubectl --kubeconfig dev-tom.conf get ns`
  * fails, because the rolebinding is not allowed to list the namespaces
* `kubectl auth can-i create pod --as tom`
  * yes
* `kubectl auth can-i get node --as tom`
  * no
* `kubectl auth can-i get node --as tom`
  * no

#### Enabling user access via certificates

* Manually create the certificates for each user

Nan20, 5.4

* /etc/kubernetes/pki
  * server certificates
    * apiserver.crt
    * apiserver.key
* /etc/kubernetes/pki/etcd
  * etcd certs
* client certificates for services talking to the API server(Nan20, 5.4)
  * (client doesn't mean kubectl specifically, just anyone talking to the control plane)
  * /etc/kubernetes/kubelet.conf
  * Who signed them
    * kubeadm generated a CA for the k8s cluster(Nan20, 5.4)
      * kubernetes-ca or "cluster root CA"(Nan20, 5.4)
      * etcd-ca
  * Why does the client trust a non-global certificate?
    * All the clients have a copy of the k8s CA(Nan20, 5.4)

* The process of signing a Client Certificate(Nan20, 5.5)
  * 1 create a key-pair
  * 2 Generate "Certificate Signing Request(CSR)"
  * 3 Send the CSR using the k8s certificate API
  * 4 k8s signs the certificates for you
    * gets put in a pending queue
  * 5 k8s admin approves the certificate
    * manual stop
* Demo(Nan20, 5.7)
  * create client key with opsenssl
    * `openssl genrsa -out dev-tom.key 2048`
      * this generates an rsa private key file(2048 bit)
  * create CSR for the key
    * `openssl req -new -key dev-tom.key -subj "/CN=tom" -out dev-tom.csr`
      * csr - certificate signing request
  * Approve the CSR
    * search kubernetes documentation for certificatesigningrequest : [Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
    * `vim dev-tom-csr.yaml`
      * Copy the content from [Create CertificateSigningRequest](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#create-certificatesigningrequest)
      * name: dev-tom
      * request: `cat dev-tom.csr | base64 | tr -d "\n"`
      * expirationSeconds: 8640000
        * just to have some time.
    * `kubectl apply -f dev-tom-csr.yaml`
      * sends the signing requests
  * Get the signed certificate
    * `kubectl get csr`
  * give permissions to create, delete and update k8s resources
    * `kubectl certificate approve dev-tom`
    * `kubectl get csr`
      * the condition should now be 'Approved,Issued'
    * `get csr dev-tom -o yaml | grep certificate: | awk '{ print $2}' | base64 --decode > dev-tom.crt`
  * validate user permissions
  * test the new user
    * `kubectl cluster-info`
    * `kubectl --server https://192.168.122.205:6443 --certificate-authority /etc/kubernetes/pki/ca.crt --client-certificate dev-tom.crt --client-key dev-tom.key get pod`
      * the .kube/config content will take precedent over the command-line options.
      * mv ~/.kube/config  ./admin_config
      * retry the command.
    * create a config for tom
      * cp admin_config dev-tom.conf
      * vim dev-tom.conf
        * contexts: user: dev-tom
        * contexts: name: dev-tom@kubernetes
        * current-context: dev-tom@kubernetes
        * users: name: dev-tom
        * client-certificate-data: rename to 'client-certificate:' `/home/ubuntu/dev-tom.crt`
          * ref file or base64-encoded content
        * client-key-data: rename to 'client-key:'  `/home/ubuntu/dev-tom.key`
      * `kubectl --kubeconfig dev-tom.conf get pod`
      * Give the three files to Tom: dev-tom.conf, dev-tom.crt, dev-tom.key(Nan20, 5.8)
        * Tom puts copies the files to ~/.kube/
        * and mv ~/.kube/dev-tom.conf to ~/.kube/config
        * Note: if you put the crt and key inside the .conf file there is only one file to copy.
          * use `base64` on the files and  call the two entries client-certificate-data: and client-key-data::w

#### Add service account for e.g. Jenkins

* kubectl create serviceaccount --help
* `kubectl create serviceaccount jenkins --dry-run=client -o yaml > jenkins-sa.yaml`
  * (Nan20, 5.10)
  * sa: service account
* `kubectl apply -f jenkins-sa.yaml`
* `kubectl describe serviceaccount jenkins`
* `kubectl create token jenkins > jenkins.token`
  * This is for some fancy short term thingy [](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
* see creation below
  * [Manually create a long-lived API token for a ServiceAccount](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#manually-create-a-long-lived-api-token-for-a-serviceaccount)
  * kubectl get secret/jenkins-secret
  * kubectl describe secrets/jenkins-secret
    * This dumps out the token
      * the token is NOT base64
  * `kubectl describe secrets/jenkins-secret | grep token:`
  * `kubectl --server=https://192.168.122.205:6443 --certificate-authority /etc/kubernetes/pki/ca.crt --token $token get pods`
    * (Nan20, 5.10)
    * error: You must be logged in to the server (Unauthorized)
      * this was because  the --token stated 'token' not '$token'
* cp dev-tom.conf jenkins.conf
* vim jenkins.conf
  * change context: user: 'jenkins'
  * change context: name: 'jenkins@kubernetes'
  * change current-context: 'jenkins@kubernetes'
  * change users: name: 'jenkins'
  * delete client-certificate:
  * delete client-key:
  * add user: token and then add the token
    * DO NOT USE this in real life. anyone with access to the conf file could see the token
* `kubectl --kubeconfig jenkins.conf  get pod`
  * this will still error on acces but it works.
* Give jenkins access rights(Nan20, 5.10)
  * `kubectl --kubeconfig admin_config create role cicd-role --verb=create,update,list --resource=deployments.apps,services --dry-run=client -o yaml > cicd-role.yaml`
    * Create a role(not a cluster role)
    * you might need to add 'namespace:' to the 'metadata:' secction in the yaml file.
  * `kubectl --kubeconfig admin_config apply -f cicd-role.yaml`
  * `kubectl --kubeconfig admin_config describe role cicd-role`
  * `kubectl --kubeconfig admin_config create rolebinding cicd-binding --role=cicd-role --serviceaccount=default:jenkins --dry-run=client -o yaml > cicd-binding.yaml`
  * `kubectl --kubeconfig admin_config apply -f cicd-binding.yaml`
  * `kubectl --kubeconfig admin_config describe rolebinding`
  * `kubectl --kubeconfig admin_config auth can-i create service --as system:serviceaccount:default:jenkins -n default`
    * yes

```text
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: jenkins-secret
  annotations:
    kubernetes.io/service-account.name: jenkins
type: kubernetes.io/service-account-token
EOF
```

#### Error from server (BadRequest): Unable to list "/v1, Resource=pods": the server rejected our request for an unknown reason (get pods)

the --server must state: 'https' (the 's' was missing).

```text
kubectl --server=http://192.168.122.205:6443 --certificate-authority /etc/kubernetes/pki/ca.crt --token token get pods 
Error from server (BadRequest): Unable to list "/v1, Resource=pods": the server rejected our request for an unknown reason (get pods)
```

#### Creating user access via LDAP

### Creating roles

From (Nan20, 5.2)

You can use `kubectl apply` to pprovide roles and `kubectl get` to get info

* check your own access rights
  * kubectl auth can-i create deployments --namespace dev
* admins can check permissions of other users

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cicd-role
  # if this is for a non-defaul namespace you would add 'namespace: my-app'
rules:
# "" indicate the core API group
- apiGroups:
  - ""
  # resources like pods, deployments, ...
  resources:
  - services
  # allowed actions on a resource: "get" "list" (read-only) or "create", "update" (read-write)
  verbs:
  - create
  - update
  - list
  # you can define access to certain pods/serviece by specifying the names: 'resourceNames: ["myapp"]
- apiGroups:
  - apps
  resources:
  - deployments
  verbs:
  - create
  - update
  - list
```

### RoleBinding

(Nan20, 5.2)

### Layers of secutiry

* (Nan20, 5.2)
* [Authorization Modes](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
* /etc/kubernetes/manifests/kube-apiserver.yaml
  * --authorization-mode

* Authiticate users
* Autherization check

* k8s supports 4 Authorization modes
  * Node
  * ABAC - Attribute Based Access Control.
  * RBAC - Role Based Access Control.
  * Webhook

## Networking

### Network policies

(Nan20, 19.2)

* Network Policy is defined in a NetworkPolicy resource in a k8s manifest(Nan20, 19.2)
  * It configures the CNI application(Nan20, 19.2)
  * The network plugin implements the network policies(Nan20, 19.2)
    * Not all network plugins support network policies, e.g. Flannel does not support network policies(Nan20, 19.2)

* Configuring Network Policies(Nan20, 19.2)
  * Which applications are we affecting using 'podSelector'(Nan20, 19.2)
    * if `podSelector: ""` is used then the network policy is applied to all pods in the given namespace(Nan20, 19.2)
  * What rule types
    * ingress - incomming traffic
      * from where should the incomming traffic be allowed(Nan20, 19.2)
    * egress - outgoing traffic
      * to where should the outgoing traffic be allowed(Nan20, 19.2)
      * only define rules for outgoing traffic that the pod initiates(Nan20, 19.3)
  * if the source/destination pod is in a different namespace you need to add 'namespaceSelector:' to the configuration(Nan20, 19.2).
    * be carefull that is is placed under 'podSelector' not next to 'podSelector'(Nan20, 19.2)

* kubectl config set-context --current --namespace myapp
* kubectl get networkpolicy

## Scratchpad

* Static pods
  * started, and managed, by the kubelet
  * kubelet monitors: /etc/kubernetes/manifests/
  * cannot be controlled by the controller manager

### install stuff

#### ssh to all nodes at once

* clusterssh --options '-i ~/.ssh/AWS_KEY_PAIR.pem' ubuntu@IP_ADDR_1 ubuntu@IP_ADDR_2 ubuntu@IP_ADDR_3

### Installing HA-Proxy for KVM

* [Adding HAProxy as load balancer to the Kubernetes cluster](https://www.domstamand.com/adding-haproxy-as-load-balancer-to-the-kubernetes-cluster/)
* [Using SSL Certificates with HAProxy](https://serversforhackers.com/c/using-ssl-certificates-with-haproxy)
* [How to Configure a CA SSL Certificate in HAProxy](https://www.tecmint.com/configure-ssl-certificate-haproxy/)

* [Load Balancing with HAProxy](https://serversforhackers.com/c/load-balancing-with-haproxy)
* [Custom load balancers](https://ubuntu.com/kubernetes/docs/custom-loadbalancer)
* [Kubernetes Multi Master Setup with LoadBalancer on Ubuntu](https://www.learnitguide.net/2021/10/kubernetes-multi-master-setup-with.html)
* [Getting started with Kubernetes Part 3 - Load Balancers](https://www.scaleway.com/en/docs/tutorials/get-started-kubernetes-loadbalancer/)

* Say20, 349

#### HAProxy config file

Default: /etc/haproxy/haproxy.cfg

* frontend
  * mode tcp - passthrough, no certificate validation is done for the incomming traffic, it is simply passed through to the backend
    * [Kube 1.3 - Set up multi master Kubernetes cluster using Kubeadm](https://youtu.be/c1SCdv2hYDc?t=388)

* Links to clean out
  * [Load Balancing with HAProxy](https://serversforhackers.com/c/load-balancing-with-haproxy)
  * [HAProxy : SSL/TLS Setting](https://www.server-world.info/en/note?os=Ubuntu_20.04&p=haproxy&f=2)
  * [Install and Configure HAProxy on RHEL 8 / CentOS 8 Linux](https://linuxconfig.org/install-and-configure-haproxy-on-redhat-8)
  * [HAProxy-configs](https://github.com/HariSekhon/HAProxy-configs)
  * [Kubernetes-configs](https://github.com/HariSekhon/Kubernetes-configs)
  * [HAProxy 101](https://csemanit2015.medium.com/haproxy-101-b10abce5102d)
  * [Create a PEM-formatted SSL Certificate File](https://www.tecmint.com/configure-ssl-certificate-haproxy/)
  * [Using SSL Certificates with HAProxy](https://serversforhackers.com/c/using-ssl-certificates-with-haproxy)
  * [Troubleshooting SSL](https://docs.gitlab.com/omnibus/settings/ssl/ssl_troubleshooting.html)
  * [kubeadm init options](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/#options)
  * [minikube start options](https://minikube.sigs.k8s.io/docs/commands/start/#options)
  * [Access Minikube Using Kubectl From Remote Machine](https://dzone.com/articles/access-minikube-using-kubectl-from-remote-machine)
  * [Installing a Kubernetes cluster on VMware vSphere and what I’ve learned](https://www.domstamand.com/installing-a-kubernetes-cluster-on-vmware-vsphere-and-what-ive-learned/)
  * [HAProxy Documentation](http://docs.haproxy.org/)
  * [HAProxy Starter Guide](http://docs.haproxy.org/2.4/intro.html)
  * [HAProxy Configuration Manual](http://docs.haproxy.org/2.4/configuration.html)
  * [Adding HAProxy as load balancer to the Kubernetes cluster](https://www.domstamand.com/adding-haproxy-as-load-balancer-to-the-kubernetes-cluster/)

  * [All The Troubles You Get Into When Setting up a Production-ready Kubernetes Cluster](https://s.itho.me/day/2017/k8s/1020-1100%20All%20The%20Troubles%20You%20Get%20Into%20When%20Setting%20Up%20a%20Production-ready%20Kubernetes%20Cluster.pdf)

#### Set-up haproxy and k8s with passthrough

* For the kubeadm the parameter needs to be added: `--apiserver-advertise-address=<HAPROXY_FRONT_END_ADDRESS>
  * [Kube 1.3 - Set up multi master Kubernetes cluster using Kubeadm](https://youtu.be/c1SCdv2hYDc?t=680)
  * The IP address the API Server will advertise it's listening on. If not set the default network interface will be used. [k8s doc](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/#options)
  * 172.16.16.100

#### Set-up haproxy and minikube with passthrough

* minikube parameter [Minikube parameter](https://minikube.sigs.k8s.io/docs/commands/start/#options)
  * --apiserver-ips ipSlice
    * A set of apiserver IP Addresses which are used in the generated certificate for kubernetes.  This can be used if you want to make the apiserver available from outside the machine (default [])
  * `minikube start --apiserver-ips=192.168.1.144`

### Of certs and keys

* x509 -
* CA in ca.crt - Certificate Authority, which is a trusted entity that issues SSL certificates.
* ca.crt - contains
  * name of the server and subdomains
  * the servers public key
  * signature of the CA
* certificate - A digital certificate certifies the ownership of a public key by the named subject of the certificate.
  * [Cert auth definition](https://en.wikipedia.org/wiki/Certificate_authority)
  * The format of these certificates is specified by the [X.509](https://en.wikipedia.org/wiki/X.509) or EMV standard.
* Client certificate - used by the server to verify that the client is a valide client.
  * Usually client certificates a created in the background
* crt - certificate
* CSR - Certificate Signing Request.
* PKI - Public Key Infrastructure([PKI](https://en.wikipedia.org/wiki/Public_key_infrastructure))
* SSL - Secure Socket Layer.
* suffixes[what-is-a-pem-file-and-](https://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file)
  * .cert .cer .crt - A .pem (or rarely .der) formatted file with a different extension, one that is recognized by Windows Explorer as a certificate, which .pem is not.
  * .crl - A certificate revocation list.
    * Certificate Authorities produce these as a way to de-authorize certificates before expiration.
    * You can sometimes download them from CA websites.
  * .csr - This is a Certificate Signing Request.
    * Some applications can generate these for submission to certificate-authorities.
    * The actual format is PKCS10 which is defined in RFC 2986.
    * It includes some/all of the key details of the requested certificate such as subject, organization, state, whatnot, as well as the public key of the certificate to get signed.
      * These get signed by the CA and a certificate is returned.
      * The returned certificate is the public certificate (which includes the public key but not the private key), which itself can be in a couple of formats.
  * .key - This is a (usually) PEM formatted file containing just the private-key of a specific certificate and is merely a conventional name and not a standardized one.
    * In Apache installs, this frequently resides in /etc/ssl/private.
    * The rights on these files are very important, and some programs will refuse to load these certificates if they are set wrong.
  * .pem -  Privacy Enhanced Mail; this is a container format that may include just the public certificate, or may include an entire certificate chain including public key, private key, and root certificates.
    * Defined in RFC 1422 (part of a series from 1421 through 1424) this is a container format that may include just the public certificate (such as with Apache installs, and CA certificate files /etc/ssl/certs),
      * or may include an entire certificate chain including public key, private key, and root certificates. Confusingly, it may also encode a CSR (e.g. as used here) as the PKCS10 format can be translated into PEM.
    * The name is from Privacy Enhanced Mail (PEM), a failed method for secure email but the container format it used lives on, and is a base64 translation of the x509 ASN.1 keys.
  * .pkcs12 .pfx .p12 - This is a password-protected container format that contains both public and private certificate pairs.
    * Originally defined by RSA in the Public-Key Cryptography Standards (abbreviated PKCS), the "12" variant was originally enhanced by Microsoft, and later submitted as RFC 7292.
    * Unlike .pem files, this container is fully encrypted.
    * Openssl can turn this into a .pem file with both public and private keys: openssl pkcs12 -in file-to-convert.p12 -out converted-file.pem -nodes
* TLS - Transport Layer Secruity.
* TLS Certificates

* openssl x509 -text -noout -in ~/.k8s_certs/minkube_isrock/ca.crt
  * Dump certificate
* openssl req -text -noout -verify -in ca.csr
  * dump certificate Signing request

[The Most Common OpenSSL Commands](https://www.sslshopper.com/article-most-common-openssl-commands.html)

* [TLS Basics](https://www.internetsociety.org/deploy360/tls/basics/)
* [Certificate authority](https://en.wikipedia.org/wiki/Certificate_authority)
* [Key ceremony](https://en.wikipedia.org/wiki/Key_ceremony)
* [Public key certificate](https://en.wikipedia.org/wiki/Public_key_certificate)
* [Public key infrastructure](https://en.wikipedia.org/wiki/Public_key_infrastructure)
* [X.509](https://en.wikipedia.org/wiki/X.509)

#### Generate certs and keys

* [Generate Certificates Manually](https://kubernetes.io/docs/tasks/administer-cluster/certificates/#openssl)
* [openssl ca, key, csr and crt](https://mac-blog.org.ua/openssl-ca-key-csr-crt/)
* [OpenSSL Certification Authority (CA) on Ubuntu Server](https://www.youtube.com/watch?v=oCl0gzLPPMI)

* Create the root certificate, ???
  * openssl genrsa -out ca.key 2048
  * openssl req -x509 -new -key ca.key -out ca.crt -days 10000
    * -x509 - Output a x509 structure instead of a cert request
    * I think this is the root certificate
* Create the server certificate
  * openssl genrsa -out server_cert.key 2048
    * Generate the private key
  * openssl req -new -key server_cert.key -out cert.csr
    * Generate the certificate signing request
    * does this also generate a public key?
  * openssl x509 -req -in cert.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out cert.crt -days 100
    * This is the creation of the server certificate, this is being done by the CA

#### Flow

(Nan20, 2.4)

* The process of getting a certificate
  * create a key-pair
  * generate Certificate Signing Request(CSR), with the public key inside
  * Send the CSR to the Certificate Authority(CA)
  * CA validates the information
  * CA signs and issues a certificate to you

* Client Connects to server
* CA stuff?
  * the server sends server certificate(signed with the root certificate)
    * optionally the server certificate can also have IP addresses or server names in it
* Symteric key stuff
  * The server generates an asymetric key pair and sends the public part to the client
  * The client generates a symetric key
  * the client encrypts the symetric key, using the servers public key
  * client sends the encrypted symetric key,
  * The server will decrypt the symetric key package using the servers private key of the asymetric key pair
* all communication between client and server will now be using the clients symetric key

#### Cert troubleshooting

* `couldn't get current server API group list: Get "https://192.168.122.205:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority`
  * When using the ca.crt from minikube, against the KVM k8s setup
* the server has asked for the client to provide credentials
  * when using the ca.crt from the k8s kvm, but the client.crt from minikube
* `couldn't get current server API group list: Get "https://192.168.44.144:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate is valid for 192.168.49.2, 10.96.0.1, 127.0.0.1, 10.0.0.1, not 192.168.1.144`
  * when trying to access the remote minikube, via haproxy on the remote machine
  * I think this is when validating the minikub apiserver certificate: /var/lib/minikube/certs/apiserver.crt
    * X509v3 Subject Alternative Name:
      * DNS:minikubeCA, DNS:control-plane.minikube.internal, DNS:kubernetes.default.svc.cluster.local, DNS:kubernetes.default.svc, DNS:kubernetes.default, DNS:kubernetes, DNS:localhost, IP Address:192.168.49.2, IP Address:10.96.0.1, IP Address:127.0.0.1, IP Address:10.0.0.1
* E0424 10:19:44.309655 3161730 memcache.go:265] couldn't get current server API group list: the server has asked for the client to provide credentials
  * I think this is because it is a new minikube has new client certs and keys.
* `error during connect: Get "https://192.168.1.144:2376/v1.24/containers/json": x509: cannot validate certificate for 192.168.1.144 because it doesn't contain any IP SANs`
  * maybe because the subjectAltName should be IP and not DNS
  * after updates the .csr contain the extention `openssl req -text -noout -in haproxy_cert.csr`
    * [Provide subjectAltName to openssl directly on the command line](https://security.stackexchange.com/questions/74345/provide-subjectaltname-to-openssl-directly-on-the-command-line)
  * The copy_extensions directive is only understood by the openssl ca command. There is no way to copy extensions from a CSR to the certificate with the openssl x509 command.
    * Instead, you should specify the exact extensions you want as part of the openssl x509 command, using the same directives you used for openssl req.
    * [Subject Alternative Name is not copied to signed certificate](https://stackoverflow.com/questions/33989190/subject-alternative-name-is-not-copied-to-signed-certificate)
* `error during connect: Get "https://192.168.1.144:2376/v1.24/containers/json": x509: certificate signed by unknown authority`
  * had to use the ca-key.pem and ca.pem for crt signing
* Error response from daemon: Client sent an HTTP request to an HTTPS server.
  * possibly it is because haproxy is sending non TLS?
    * [HAProxy to terminate SSL also send SSL to backend server](https://serverfault.com/questions/738045/haproxy-to-terminate-ssl-also-send-ssl-to-backend-server)
* Server dockerd_backend/minikube_1 is DOWN, reason: Socket error, check duration: 29ms. 0 active and 0 backup servers left. 0 sessions active, 0 re>
  * when setting server to ssl verify none
  * see /var/log/haproxy.log

#### haproxy no certs

This does not work

* sudo apt update
* sudo apt upgrade
* sudo apt install haproxy
* cp /etc/haproxy/haproxy.cfg k8s_haproxy.cfg
* find the host ip address with: `ip a`
  * please note if your ip isn't hardcoded or locked on the dhcp server, then this IP address might change.
* find the kubernetes control plane IP address(s)
  * for minikube run: `minikube ip`
    * e.g. 192.168.49.2
* sudo haproxy -c -f k8s_haproxy.cfg
* sudo cp k8s_haproxy.cfg /etc/haproxy/haproxy.cfg
* sudo systemctl restart haproxy
* systemctl status haproxy
  * if there are problems run: `journalctl -u haproxy`

#### haproxy with SSL termination

* [HAProxy SSL Termination](https://www.haproxy.com/blog/haproxy-ssl-termination/)
* [Create CSR with a configfile using OpenSSL on Ubuntu](https://www.terataki.net/2021/02/11/create-csr-with-a-configfile-using-openssl-on-ubuntu/)
* [Create self-signed x509 certificates with Subject Alternative Names](https://github.com/chef-boneyard/openssl/issues/37)
* [How to generate a self-signed SSL certificate for an IP address](https://medium.com/@antelle/how-to-generate-a-self-signed-ssl-certificate-for-an-ip-address-f0dd8dddf754)
* [Generate Certificates Manually](https://kubernetes.io/docs/tasks/administer-cluster/certificates/#openssl)

* login to haproxy host
* mkdir ha_proxy_certs
* cd ha_proxy_certs
* vi haproxy_cert.cnf
* openssl req -newkey rsa:2048 -keyout haproxy_cert.key -out haproxy_cert.csr -config  haproxy_cert.cnf -nodes
  * Generate the key and the csr
  * run on the host
* openssl x509 -req -extensions v3_req -extfile haproxy_cert.cnf -in haproxy_cert.csr -CA ~/.minikube/certs/ca.pem -CAkey ~/.minikube/certs/ca-key.pem -CAcreateserial -out haproxy_cert.crt -days 100
  * This is the creation of the server certificate, this is being done by the CA
  * The `-extensions v3_req -extfile haproxy_cert.cnf` are required on the CA to copy the 'subjectAltName' from the .csr to the .crt
* cat haproxy_cert.crt haproxy_cert.key ~/.minikube/ca.crt > haproxy_cert.pem
* chmod 600 haproxy_cert.pem
* sudo cp haproxy_cert.pem /etc/ssl/certs/

```text
[req]
default_bits  = 2048
distinguished_name = req_distinguished_name
x509_extensions = v3_req
prompt = no

[req_distinguished_name]
countryName = VX
stateOrProvinceName = N/A
localityName = N/A
organizationName = Self-signed certificate
commonName = admin

[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
IP.1 = 192.168.1.144
```

Fix the server ca set-up for haproxy

* sudo cp .minikube/certs/ca.pem /etc/ssl/certs/minikube_ca.pem

* openssl x509 -req -extensions v3_req -extfile haproxy_cert.cnf -in haproxy_cert.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out haproxy_cert.crt -days 100

### REST API

#### use kubectl proxy

(Nan20, 15.2)

* kubectl proxy --port=8080&
* `curl http://localhost:8080/api/`
* `curl http://localhost:8080/api/v1/namespaces/default/services`

#### REST API access withoug kubectl proxy

* create a service account(to reduce the power of the account)
  * kubectl create serviceaccount myscript
* role and rolebinding
  * kubectl apply -f script-role.yaml
  * kubectl create rolebinding script-role-binding --role=script-role --serviceaccount=default:myscript
  * kubectl get serviceaccount myscript -o yaml
  * run kubctl create secret command below...
  * kubectl get secret myscript-secret -o yaml
  * decode the token:
    * `echo <TOKEN> | base64 --decode | tr -d "\n"`
  * `TOKEN=<TOKEN>`
  * kubectl auth can-i list deployments  --as system:serviceaccount:default:myscript
* conncect to the REST API
  * kubectl config view | grep server:
  * `API_SERVER=https://192.168.122.205:6443`
  * curl -X get $API_SERVER/apis --header "Authorization: Bearer $TOKEN" --cacert /etc/kubernetes/pki/ca.crt
    * curl -X get $API_SERVER/api --header "Authorization: Bearer $TOKEN" --cacert /etc/kubernetes/pki/ca.crt
    * this fails (due to missing 's' in /apis) with: "message": "the server does not allow this method on the requested resource",
    * This doesn't work either: curl -X get ${API_SERVER}/api/ --header "Authorization: Bearer $TOKEN" --header  "Content-Type: application/strategic-merge-patch+json" --cacert /etc/kubernetes/pki/ca.crt
      * [K8s: gets HTTP 415 for PATCH request to Kubernetes REST API server](https://stackoverflow.com/questions/63087397/k8s-gets-http-415-for-patch-request-to-kubernetes-rest-api-server)
    * for paths see e.g.: [list deployments, via API](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.22/#list-deployment-v1-apps)
  * curl -X GET $API_SERVER/apis/apps/v1/namespaces/default/deployments --header "Authorization: Bearer $TOKEN" --cacert /etc/kubernetes/pki/ca.crt

script-role.yaml

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: script-role
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "delete"] 
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "delete"]
```

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: myscript-secret
  annotations:
    kubernetes.io/service-account.name: myscript
type: kubernetes.io/service-account-token
EOF
```

### Exams tips

(Nan20, 20.2)

During the exam use imperative kubectl commands, instead of creating yaml file(Nan20, 20.2).

* Prep(Nan20, 20.2)
  * alias k=kubectl
  * export do="--dry-run=client -o yaml"
  * alias kdp='kubectl delete pod --force --grace-period=0'
    * k delete pod
  * alias kgc='kubectl config current-context'
    * k get current context
  * stup autocomplete

* Every time, copy the context command and paste it into the terminal, then verify it
* Check the percentage that answering the question, gives you.
* You need time in the end for installation and troubleshooting
* Split the question into sub tasks and execute them
* for each question, verify your answer
* always exit the ssh
* flag question you couldn't answer
* Track your score
* If you have time at the end, review the answers
* Don't panic

* kubectl run mypod --image=nginx
* kubectl create deployment nginx-deployment --image=nginx --replicas=2
* kubectl expose deployment nginx-deployment --type=NodePort --name=nginx-service
  * TODO look up this 'expose'
* kubectl create service clusterip myservice --tcp=80:80 --dry-run=client -o yaml > myservice.yaml
* kubectl create service clusterip myservice --tcp=80:80 $do > myservice.yaml

* get used to using --help(Nan20, 20.2)
  * kubectl create --help
* generate boilerplate manifests using 'kubectl create ..... --dry-run=client -o yaml'(Nan20, 20.2)
* use shortcuts for frequently used commands and options(Nan20, 20.2)
* kubectl edit will store if the changes fails.
  * TODO how dump yaml from active/existing Deployment

* prep for exam(Nan20, 20.2)
  * scale
  * filter
    * display all nodes, which don't have taints "NoSchedule"
    * Display all "ready" Nodes
    * Display all pods that have Resource Requests set
    * List all pods running on worker1
  * kubectl top
    * TODO look-up "error: Metrics API not available"
  * kubectl config set-context

* Exam resources
  * [CKA-practice-exercises](https://github.com/alijahnas/CKA-practice-exercises)
  * [Certified Kubernetes Administrator (CKA)](https://www.cncf.io/certification/cka/)
  * [Unlock the Secrets to Acing the CKA Exam on Your First Attempt in 2023](https://www.youtube.com/watch?v=lR1-XfWeDcc)
  * [Curriculum](https://github.com/cncf/curriculum)

* during the exams
  * Pay attention to what server you are logged in at any given time(Nan20, 20.3)
  * Answers
    * k8s resources
    * text files
      * Answer are saved into you initial environment(Nan20, 20.2) SO REMEMBER TO PAY ATTTENTION to where you are at any given time
  * When you answer a question then you will be given a context switch command to use. Make sure that context switch is successful before proceeding
  * You can only use the official browser page, and only a single page is allowed, no other sites, and only one tab(Nan20, 20.3)
  * learn how to use the official documentation(Nan20, 20.3)
    * use that as the only source(Nan20, 20.3)
  * other
    * manifest files of control plane components
    * certificate creation

* Addition topics?
  * elk/efk
  * promethious
  * security
  * multi control-plane
  * external connection so the cluster is accessible from the outside world

## Volumes

[Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

(Nan20, 8.2)

* Persistent volume(PV), a cluster resource(Nan20, 8.2)
  * Are resources(Nan20, 8.2)
    * Must exist before the pod, that uses it, is created.
  * Created via YAML file
  * Needs actual physical storage, like
    * local disk in the k8s cluster(Nan20, 8.2)
      * violates 2. and 3. requirements for DB persistense(see below)(Nan20, 8.2)
    * external nfs server(Nan20, 8.2)
    * cloud-storage(Nan20, 8.2)
* You need to decide what type of storage you need(Nan20, 8.2)
  * You need to create and manage them yourself(Nan20, 8.2)
    * back-up
    * avoid corruption
    * etc.

* Persistent volumes are not namespaced(Nan20, 8.2)
  * Accessible to the whole cluster(Nan20, 8.2)
  * The PV is ouside of the namespaces(Nan20, 8.2)

* DB storage requirements
  * 1. Storage that doesn't depend on the pod lifecycle(Nan20, 8.2)
  * 2. Storage must be available on all nodes(Nan20, 8.2)
  * 3. Storage needs to survive even if the cluster crashes(Nan20, 8.2)

* The k8s admin configures the actual storage(Nan20, 8.2)
  * Based off of what the developers needs(Nan20, 8.2)
  * creates the nfs-storage or cloud storage
  * Creates the PV components from these storage backends(Nan20, 8.2)

* Why so many abstraction
  * users don't care about where the data exists, as long as it has anough space and is healthy(Nan20, 8.2)
  * The user simply use PVC(Nan20, 8.2)

TODO what happens to a PV/SC when a node/pod crashes or is deleted?

### Storage Class(SC)

* SC provisions PV dynamically, when PVC claims it(Nan20, 8.2)
* Created using YAML(Nan20, 8.2)
* via "provisioner" attribute(Nan20, 8.2)
  * each storage backend has its own provisioner(Nan20, 8.2)
  * internal provisioner - "kubernetes.io"
    * e.g. kubernetes.io/aws-ebs
  * external provisioner
  * configure parameters for the storage we want to request for PV(Nan20, 8.2)
* Another abstraction level
  * abstracts the underlying storage provider(Nan20, 8.2)
  * parameters for that storage(Nan20, 8.2)
* Requested by PVC(Nan20, 8.2)

### Volume examples

#### Example Create a PersistentVolume

[PersistentVolume](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/#create-a-persistentvolume)

* Configuring PV(Nan20, 8.3)
  * 1 Type of persistent volume
  * 2 Capacity
  * 3 Access Mode

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: data-pv
  labels:
    type: local
spec:
  hostPath:
    path: "/mnt/data"
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
```

* kubectl apply -f myapp-pv.yaml
* kubectl get pv

#### Example Create a PersistentVolumeClaim

[PersistentVolumeClaim](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/#create-a-persistentvolumeclaim)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  resources:
    requests:
      storage: 500M
  accessModes:
    - ReadWriteMany
```

(Nan20, 8.3)

* k apply -f myapp-pvc.yaml
* k get pvc
* TODO why is the Status Pending?

#### Example of using pvc in pod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-db
  labels:
    app: my-db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-db
  template:
    metadata:
      labels:
        app: my-db
    spec:
      containers:
      - name: mysql
        image: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: mypwd
        # This is in the container
        volumeMounts:
        - name: db-data
          mountPath: "/var/lib/mysql"
      # This is at the POD level
      volumes:
      - name: db-data
        persistentVolumeClaim:
          claimName: mysql-pvc
```

* k apply -f mysql-deployment.yaml
* k describe pod my-db-5d65d648d8-g4glj
* k get pods
* k describe pod my-db-5d65d648d8-g4glj
  * verify the volume
* look at which node the pod is running at
* ssh worker(1?)
* ls /mnt/data

### emptyDir Volume

* suitable for ulti-container pods(Nan20, 8.4)
* All the containers in the pod can read and write the same files in the emptyDir volume(Nan20, 8.4)
* emptyDir volume n is initially empty(Nan20, 8.4)
* is first created when a pod is assigned to a node and exists as long as that pod is running on that node(Nan20, 8.4)
* When the pod is removed from a node, the data is deleted permanently(Nan20, 8.4)
* no PV or PVC is needed(Nan20, 8.4)

The side-car is able to see the nginx /var/log in /var/sidecar

```yaml
...
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
        volumeMounts:
        - name: log-data
          mountPath: /var/log
      - name: log-sidecar
        image: busybox
        volumeMounts:
        - name: log-data
          mountPath: /var/sidecar
        command: ['sh', '-c']
        args:
...
      volumes:
      - name: log-data
        emptyDir: {}    
```

### ConfigMap and Secret

* local volumes(Nan20, 8.2)
* not created vi PV and PVC(Nan20, 8.2)
* managed by k8s(Nan20, 8.2)
* used for
  * configuration file for your pod(Nan20, 8.2)
  * certificate file for your pod(Nan20, 8.2)

How it works

* 1 create ConfigMap and/or Secret component(Nan20, 8.2)
* 2 mount that into your pod or container(Nan20, 8.2)
  * Same way as PVC(Nan20, 8.2)

## Resources

* kubectl get pod -o jsonpath="{range .items[*]} {.metadata.name}{.spec.containers[*].resources}{'\n'}"
  * (Nan20, 10.3)

* When a node is running out of resources and has to evict a pod, it will start with pods without resource definitions.

## Metrics

* [Metrics For Kubernetes System Components](https://kubernetes.io/docs/concepts/cluster-administration/system-metrics/)
* [Resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
* [kubectl top](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#top)
* [Metrics server](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#metrics-server)

* kubectl top requires 'Metrics Server'

* `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`
  * [kubernetes-sigs/metrics-server](https://github.com/kubernetes-sigs/metrics-server)

* `k top nodes`
  * error: Metrics API not available

[How to Install Kubernetes (K8s) Metrics Server Step by Step](https://www.linuxtechi.com/how-to-install-kubernetes-metrics-server/)

* Install on Single control plane
  * `wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`
  * vi components.yaml'
    * Add to args section of the metrics-server: `- --kubelet-insecure-tls`
    * add to spec section: `hostNetwork: true`
      * Same level as 'containers:'

## Security

* Bastion

## Troubleshooting

### Troubleshooting kubelet and kubectl issues

#### Troubleshoot kubelet

* systemctl status kubelet
  * (Nan20, 6.5)
* journalctl -u kubelet
* which kubelet
* sudo cat /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

#### Troubleshoot kubectl

(Nan20 6.5)

* cat ~/.kube/config
  * Validate all conf are ok
* Check the cluster configuration
  * check the CA
    * take the content of certificate-authority-data:
    * base64 --decode it
    * compare it to the cluster /etc/kubernetes/pki/ca.crt
  * kubectl config view
    * verify the ip address

### troubleshooting seting up master

#### Container runtime network not ready" networkReady="NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized

In Nan20, 2.15 it is mentioned that this is because there is no pod networl

* master status NotReady
* both coredns' are pending.

it seems to be the swap that has to be permanently disabled.
Nah it still fails.

Maybe this? [troubleshooting-cni-plugin-related-errors](https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/troubleshooting-cni-plugin-related-errors/)

* sudo swapon --show

* systemctl status kubelet

* sudo ls -l /var/run/containerd/containerd.sock
* sudo crictl --runtime-endpoint unix:///var/run/containerd/containerd.sock ps -a | grep kube | grep -v pause

[container-runtime-network-not-ready-cni-config-uninitialized](https://stackoverflow.com/questions/49112336/container-runtime-network-not-ready-cni-config-uninitialized)

* sudo systemctl stop apparmor
* sudo systemctl disable apparmor
* sudo systemctl restart containerd.service

```text
Unfortunately, an error has occurred:
  timed out waiting for the condition

This error is likely caused by:
  - The kubelet is not running
  - The kubelet is unhealthy due to a misconfiguration of the node in some way (required cgroups disabled)

If you are on a systemd-powered system, you can try to troubleshoot the error with the following commands:
  - 'systemctl status kubelet'
  - 'journalctl -xeu kubelet'

Additionally, a control plane component may have crashed or exited when started by the container runtime.
To troubleshoot, list all containers using your preferred container runtimes CLI.
Here is one example how you may list all running Kubernetes containers by using crictl:
  - 'crictl --runtime-endpoint unix:///var/run/containerd/containerd.sock ps -a | grep kube | grep -v pause'
  Once you have found the failing container, you can inspect its logs with:
  - 'crictl --runtime-endpoint unix:///var/run/containerd/containerd.sock logs CONTAINERID'
error execution phase wait-control-plane: couldn't initialize a Kubernetes cluster
To see the stack trace of this error execute with --v=5 or higher
```

### Troubleshoot volumes

#### pvc fail with no persistent volumes available for this claim and no storage class is set

I had to add `storageClassName: slow` to the spec: section of the volume claim.

```yaml
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: slow
      resources:
        requests:
          storage: 1Gi
```

Administrators can specify a default StorageClass only for PVCs that don't request any particular class to bind to: see the [PersistentVolumeClaim section](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) for details.

```text
k get pvc
NAME        STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
www-web-0   Pending

k describe pvc www-web-0
Name:          www-web-0
Namespace:     default
StorageClass:
Status:        Pending
Volume:
Labels:        app=nginx
Annotations:   <none>
Finalizers:    [kubernetes.io/pvc-protection]
Capacity:
Access Modes:  
VolumeMode:    Filesystem
Used By:       web-0
Events:
  Type    Reason         Age                  From                         Message
  ----    ------         ----                 ----                         -------
  Normal  FailedBinding  8h (x3042 over 21h)  persistentvolume-controller  no persistent volumes available for this claim and no storage class is set
  Normal  FailedBinding  4s (x2 over 19s)     persistentvolume-controller  no persistent volumes available for this claim and no storage class is set


k describe pv nfs-pv-01
Name:            nfs-pv-01
Labels:          <none>
Annotations:     <none>
Finalizers:      [kubernetes.io/pv-protection]
StorageClass:    slow
Status:          Available
Claim:
Reclaim Policy:  Recycle
Access Modes:    RWO
VolumeMode:      Filesystem
Capacity:        5Gi
Node Affinity:   <none>
Message:
Source:
    Type:      NFS (an NFS mount that lasts the lifetime of a pod)
    Server:    192.168.1.108
    Path:      /hdd1/nfs_share/nfsvol01
    ReadOnly:  false
Events:        <none>
```

#### bad option; for several filesystems (e.g. nfs, cifs) you might need a /sbin/mount. `<type>` helper program

```yaml
  mountOptions:
    - hard
    - nfsvers=4.1
```

```text
  Warning  FailedMount       25s (x8 over 89s)  kubelet            MountVolume.SetUp failed for volume "nfs-pv-02" : mount failed: exit status 32
Mounting command: mount
Mounting arguments: -t nfs -o hard,nfsvers=4.1 192.168.1.108:/hdd1/nfs_share/nfsvol02 /var/lib/kubelet/pods/b475fc5c-0d1e-483b-97df-de65feab09c9/volumes/kubernetes.io~nfs/nfs-pv-02
Output: mount: /var/lib/kubelet/pods/b475fc5c-0d1e-483b-97df-de65feab09c9/volumes/kubernetes.io~nfs/nfs-pv-02: bad option; for several filesystems (e.g. nfs, cifs) you might need a /sbin/mount.<type> helper program.
cadm@cluster1:~/statfulset_k8s$
```
