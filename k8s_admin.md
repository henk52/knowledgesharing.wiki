# Kubernetes administrator

## Introduction

### Purpose

Describe the administration aspects of Kubernetes.

### References

* Nan20: k8s admin course.
* Lig21: [Kubernetes Multi Master Setup with LoadBalancer on Ubuntu](https://www.youtube.com/watch?v=Zxozz8P_l5M)
* [KVM k8s the hard way](https://github.com/Pick1a1username/kubernetes-the-hard-way-on-kvm)
* [k8s the hard way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

### Vocabulary

* CNI - Container Networking Interface
* Container run-time - containerd,
* CRI - Container Runtime Interface.
  * An interface that allows k8s to talk to the container run-time, like docker or (Nan20,2.7)
* dockershim - a layer that talks to docker runtime and presents as a CRI to kubelet(no longer available as of 1.23)
* pki - public key infrastructure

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

See: https://kubernetes.io/docs/concepts/cluster-administration/addons/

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
  * <servicename>.<namespace>
    * e.g. test-nginx-svc.test-ns(Nan20, 3.9)
  * <servicename>.<namespace>.svc
  * FQDN <servicename>.<namespace>.svc.cluster.local
  * Shorter names are supported due to the 'search' entry in the /etc/resolv.conf
    * `search test-ns.svc.cluster.local svc.cluster.local cluster.local`
* If you have a problem accessing the service via the name and the name-space but the fully qualified name works, it means your cluster has an issue resolving the service name, e.g. look at the 'search' entry in /etc/resolv.conf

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
    * client certificates for k8s admins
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
    * 6443 - external
    * 2379-2380 - internal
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
    * sudo hostnamectl set-hostname worker1
    * ...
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
  * sudo curl -fsSLo /etc/apt/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
  * echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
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
    * wget https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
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

#### kubeadm init output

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

## Scratchpad

* Static pods
  * started, and managed, by the kubelet
  * kubelet monitors: /etc/kubernetes/manifests/
  * cannot be controlled by the controller manager

### install stuff

#### ssh to all nodes at once

* clusterssh --options '-i ~/.ssh/AWS_KEY_PAIR.pem' ubuntu@IP_ADDR_1 ubuntu@IP_ADDR_2 ubuntu@IP_ADDR_3

### Installing HA-Proxy for KVM

[Load Balancing with HAProxy](https://serversforhackers.com/c/load-balancing-with-haproxy)


## Troubleshooting

### troubleshooting seting up master

#### Container runtime network not ready" networkReady="NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized

In Nan20, 2.15 it is mentioned that this is because there is no pod networl

* master status NotReady
* both coredns' are pending.

it seems to be the swap that has to be permanently disabled.
Nah it still fails.

Maybe this? https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/troubleshooting-cni-plugin-related-errors/

* sudo swapon --show

* systemctl status kubelet

* sudo ls -l /var/run/containerd/containerd.sock
* sudo crictl --runtime-endpoint unix:///var/run/containerd/containerd.sock ps -a | grep kube | grep -v pause

https://stackoverflow.com/questions/49112336/container-runtime-network-not-ready-cni-config-uninitialized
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
