# Kubernetes

## Introduction

### References

* Hec18 - Kubernetes for developers by Joseph Heck

* [kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
* https://www.howtoforge.com/tutorial/centos-kubernetes-docker-cluster/
* https://github.com/kelseyhightower/kubernetes-the-hard-way
* https://theagileadmin.com/2010/08/20/logging-for-success/
* https://kubernetes.io/docs/home/
* https://kubernetes.slack.com/
* https://www.cncf.io/
* https://www.meetup.com/pro/cncf
* https://www.digitalocean.com/community/tutorials/an-introduction-to-helm-the-package-manager-for-kubernetes
* Install minkube - https://kubernetes.io/docs/tasks/tools/install-minikube/
  * https://github.com/kubernetes/minikube
* Micro k8s: https://microk8s.io/

Kubernetes: native tools

* kubectl config get-contexts
  * https://stackoverflow.com/questions/43643463/how-to-switch-kubectl-clusters-between-gcloud-and-minikube
* kubectl config use-context minikube

Azure kubernetes - AKS
* https://docs.microsoft.com/en-us/azure/aks/
  * Also look at the 'Concepts' entry

Network
* https://matthewpalmer.net/kubernetes-app-developer/articles/kubernetes-networking-guide-beginners.html
* https://stackoverflow.com/questions/58009551/kubernetes-how-to-allow-two-pods-running-in-same-different-namespace-communicat

Security:
* https://kubesec.io/
* https://github.com/instrumenta/conftest

TODO look at these pages:

* https://docs.bitnami.com/kubernetes/get-started-kubernetes/
* https://www.bmc.com/blogs/kubernetes-services/
* https://kubernetes.io/docs/concepts/services-networking/service/
* https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
* https://kubernetes.io/docs/tutorials/hello-minikube/
* https://github.com/IBM/portieris
* https://learnk8s.io/blog/
* https://lightstep.com/blog/kubernetes-distribution-comparison-a-brief-overview/

### Vocabulary

* Dashboard
  * [Dashboard Documents](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
  * [Project page](https://github.com/kubernetes/dashboard)
  * [Dashboard Wiki](https://github.com/kubernetes/dashboard/wiki)
  * [Dashboard access control](https://github.com/kubernetes/dashboard/wiki/Access-control#login-view)
* Deployment controller - primarily responsible for rolling out software updates and managing the process of that rollout when you update your deployment resource with new versions of your software(Hec18,p19).
* ephemeral - lasting a very short time
* Federation - sync accross clusters
  *  http://blog.kubernetes.io/2016/12/cluster-federation-in-kubernetes-1.5.html
  * https://kubernetes.io/docs/tasks/federation/set-up-cluster-federation-kubefed/
* helm - installation and management of kubernetes apploications.
  * https://github.com/kubernetes/helm/blob/master/docs/charts.md
  * Stable charts: https://github.com/kubernetes/charts/tree/master/stable
* kubeadm - used for setting up single master clusters.
* kubectl - command interface
* Kompose - tool to convert Docker Compose files into Kubernetes objects.
* kops - Kubernetes Operations.
  * Allow you to create, destroy, maintain kubernetes clusters from the command line.
* minikube - VM with a master in it, for testing out stuff.
* Namespaces - Pods are collected into namespaces, which are used to group Pods together for a variety of purposes(Hec18,p16).
* Node - a machine(physical or VM) that has been added to the Kubernetes
cluster(Hec18,p17).
* pod - made up of one or more containers and information assuciated with those container(Hec18, p15) Like affinity, how k8s should react if the container fails
* ReplicaSet - wraps Pods, defining how many need to run in parallel(Hec18,p19). represent horizontal scaling
  * A ReplicaSet is associated with a Pod and indicates how many instances of that Pod should be running within the cluster(Hec18,p19).
* terraform -

### Commands

* kubectl config get-contexts
* kubectl config use-context minikube
* kubectl create -f helloworld-all.yml
* kubectl expose deployment helloworld --type=NodePort
* kubectl get all
* kubectl delete ...
  * kubectl delete deploy/hw
  * kubectl delete service/hw
  * kubectl delete deployment helloworld-all-deployment
  * kubectl delete service helloworld-all-service
  * kubectl delete pods --selector dev-lead=karthik 
* kubectl get deployments
  * kubectl get deployment hw -o yaml
* kubectl get nodes
* kubectl get pods
  * kubectl get pod helloworld-deployment-with-bad-liveness-probe-575d9d65c5-l546s
  * kubectl get pods --selector env=production --show-labels
  * kubectl get pods --selector dev-lead=karthik,env=staging --show-labels
  * kubectl get pods --selector dev-lead!=karthik,env=staging --show-labels
  * kubectl get pods --selector 'release-version in (1.0,2.0)' --show-labels
    * show for either 1.0 or 2.0
  * kubectl get pods --selector 'release-version notin (1.0,12.0)' --show-labels
  * kubectl get pods --show-labels
* kubectl get rs
* kubectl get services
* kubectl get services
* kubectl label ...
  * kubectl label pod helloworld app=helloworldapp --overwrite
    * This seems to overwrite if 'app' exists not all labels.
  * kubectl label pod helloworld app-
    * Delete the 'app' label.
* kubectl scale --replicas=3 deploy/helloworld-all-deployment
* kubectl set image deployment navbar-deployment helloworld=karthequian/helloworld:blue
* kubectl rollout ...
  * kubectl rollout history deployment navbar-deployment
  * kubectl rollout undo deployment navbar-deployment
    * --to-revision
* kubectl run helloworld --image=karthequian/helloworld --port=80

basic Troubleshooting

* kubectl describe deployment
* kubectl describe pod
* kubectl logs helloworld-deployment-with-bad-liveness-probe-575d9d65c5-l546s
* kubectl exec -it helloworld-deployment-with-bad-liveness-probe-575d9d65c5-l546s /bin/bash
* kubectl exec -it helloworld-deployment-with-bad-liveness-probe-575d9d65c5-l546s -c helloworld /bin/bash
  * If you have multiple containers in a pod.

* minikube addons list
* minikube dashboard
* minikube addons enable heapster
* kc get pods --all-namespaces

* kubectl create configmap logger --from-literal=log_level=debug
  * Configmap name: logger
  * key: log_level
  * value: debug
* kubectl get configmaps
* kubectl get configmap/logger -o yaml
* kubectl create secret generic apikey --from-literal=api_key=123456789
* kubectl get secrets
* kubectl get secret apikey -o yaml
* kubectl get jobs
* kubectl get cronjobs
* kubectl get daemonsets
* kubectl get nodes --show-labels
* kubectl get statefulsets
* kubectl get namespaces
* kubectl create namespace NAME_SPACE
* kubectl get deployments -o wide
* kubectl apply -f red.yaml
* kubectl create URL
* kubectl get pods -o wide --all-namespaces
* kubectl get pods -o json --all-namespaces
* kubectl get pods --sort-by=.metadata.name --all-namespaces
* kubectl get pods -o=jsonpath="{..image}" -l env=staging -n cart
  * https://kubernetes.io/docs/reference/kubectl/jsonpath/
* kubctl delete pods -n cart --all
* kubctl delete pods -n cart --all --grace-period=0 --force

#### Deploying from private registry

* https://stackoverflow.com/questions/42267164/kubectl-not-able-to-pull-the-image-from-private-repository

## Overview

TODO make a SwArcDoc like overview

* Keynote: Kubernetes by Kelsey Hightower, Staff Developer Advocate, Google - https://www.youtube.com/watch?v=8SvQqZNP6uo

* API
* Cloud Controller Manager(CCM): https://kubernetes.io/docs/concepts/architecture/cloud-controller/
* kubelet
* Scheduler 
* Kube Controller manager
* kube proxy
* kube dns
* etcd

Things to add
* Helm
* logging
* policies
* metrics
* storage
* security

See also: https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/

* Labels are key/value pairs that are attached to objects, such as pods.
* annotations to attach arbitrary non-identifying metadata to objects.

## Monitoring

### Logging

Log to stdout

### Health

* Nodes health
* health of kubernetes
* Application health and metrics

* cAdvisor
* heapster - seems to indirectly collect from cAdvisor
* Prometheus
* Grafana

#### liveness probe

See: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/

Indicates if the pod is still alive and providing service.

There are two ways to to this(that I know of):
* httpGet
  * probably expects 200 or something for ok.
* exec
  * Expects 0, if things are ok

e.g.
```
              livenessProbe:
                exec:
                  command: 
                  - pgrep
                  - sockperf
                initialDelaySeconds: 5
```

#### readiness probe

* The readinessProbe is meant to indicate whether the container is ready to service requests(Hec18,p16).

## Security

* Normal users:
* Service accounts:

Def:

* Username
* UID
* Group
* Extra fields

* Authentication: Does a user have access to the system?
  * Client certs
  * Static token files
  * OpenID connect
  * Webhook mode
* Authorization: Can the user perform an action in the system?
  * ABAC: Attribute-based access control
  * RBAC: Role-based access control (recomended to be turned on)
  * Webhook (works well with third party authorization tool (e.g. AD))

## kubernetes sections

### ingress

* https://kubernetes.io/docs/concepts/services-networking/ingress/

#### Websocket

https://github.com/nginxinc/kubernetes-ingress/tree/master/examples/websocket

## K8s networking

### network policies

* https://kubernetes.io/docs/concepts/services-networking/network-policies/
* https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.18/#networkpolicy-v1-networking-k8s-io
* Mastering kubernetes, 2nd edition.


### networking accross name spaces

* https://stackoverflow.com/questions/37221483/service-located-in-another-namespace
* https://stackoverflow.com/questions/58009551/kubernetes-how-to-allow-two-pods-running-in-same-different-namespace-communicat

# High availability

* https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/

# Kubernetes the hard way

* https://github.com/ivanfioravanti/kubernetes-the-hard-way-on-azure
* https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/03-compute-resources.md


## Installing private k8s clusters

### Microk8s

#### Installing microk8s

See: https://microk8s.io/

1. sudo snap install microk8s --classic
2. microk8s status --wait-ready
3. microk8s enable dashboard dns registry istio
4. microk8s kubectl get all --all-namespaces
5. microk8s dashboard-proxy


* microk8s start
* microk8s stop

```
If RBAC is not enabled access the dashboard using the default token retrieved with:

token=$(microk8s kubectl -n kube-system get secret | grep default-token | cut -d " " -f1)
microk8s kubectl -n kube-system describe secret $token

In an RBAC enabled setup (microk8s enable RBAC) you need to create a user with restricted
permissions as shown in:
https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md
```

### KinD

See: https://kind.sigs.k8s.io/docs/user/quick-start/#installing-with-go-get--go-install

#### Installing KinD

1. go install sigs.k8s.io/kind@v0.11.1
2. kind create cluster
3. kind get kubeconfig > ~/.kube/kind.config
4. export KUBECONFIG=~/.kube/kind.config
5. (kind delete cluster)


1. kind get kubeconfig > ~/.kube/kind.config
2. export KUBECONFIG=~/.kube/kind.config
3. kc cluster-info


#### Create KinD multi-node

1. vi .kind/kind-multi-node-config.yaml
2. kind create cluster --config ~/.kind/kind-multi-node-config.yaml

~/.kind/kind-multi-node-config.yaml

```
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

#### Create KinD HA cluster

cat ~/.kind/kind-ha-multi-node-config.yaml
```
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: control-plane
- role: worker
- role: worker
```


## Errors troubleshooted

#### The connection to the server localhost:8080 was refused - did you specify the right host or port?

e.g. from `kubectl version`

Fix:

* kubectl config current-context
  * if empty, go to next step
* kubectl config get-contexts
* kubectl config use-context CLUSTER_TO_SELECT

####  Error: container has runAsNonRoot and image will run as root

See: <https://medium.com/@k8spin/rootless-containers-on-kubernetes-part-2-dfff67f899a6>

# Videos to watch?

* telecom
  * https://www.youtube.com/watch?v=Sb2K_b0s5W0
  * https://www.youtube.com/watch?v=ZfKXyshy9BQ
* Multi-cluster
  * https://www.youtube.com/watch?v=ay7NibpRAYU
  * https://www.youtube.com/watch?v=jMvuchSMCKU
  * https://www.youtube.com/watch?v=jPA6zTGg_LY
  * https://www.youtube.com/watch?v=KriEaW-Jm-g
  * https://www.youtube.com/watch?v=nCON0U2dZ_w
* Multi-tenant
  * https://www.youtube.com/watch?v=m19D9vZ1QFQ
  * https://www.youtube.com/watch?v=vvVmx0EDdkw
  * https://www.youtube.com/watch?v=39FLsSc2P-Y
* linkerd
  * https://www.youtube.com/watch?v=ay7NibpRAYU
* Azure
  * https://www.youtube.com/watch?v=oLVxxo2XR08
* On-prem
  * https://www.youtube.com/watch?v=vLrxOhZ6Wrg
* Observing
  * https://www.youtube.com/watch?v=BknenxQ_NLQ
  * https://www.youtube.com/watch?v=lEACvRW6T_U
  * https://www.youtube.com/watch?v=FlghuHDlQdM
  * https://www.youtube.com/watch?v=mC6Zt5Ga9UQ
  * https://www.youtube.com/watch?v=m0JgWlTc60Q
  * https://www.youtube.com/watch?v=AA8e5v43AcU
* Performance / latency
  * https://www.youtube.com/watch?v=Mj5zgbC6YDI
  * https://www.youtube.com/watch?v=uodXrKk7I-o
  * https://www.youtube.com/watch?v=R3u2CqCJkSU
  * https://www.youtube.com/watch?v=X99X-VDzxnw
  * https://www.youtube.com/watch?v=usHG-woLYiI
  * https://www.youtube.com/watch?v=cpIO5h7EuEE
  * https://www.youtube.com/watch?v=oRyliQmdhrg
  * https://www.youtube.com/watch?v=rcJi08_sbGA
  * https://www.youtube.com/watch?v=GPxQqxh-lII
* DevOps
  * https://www.youtube.com/watch?v=OClSwxhsspA
  * https://www.youtube.com/watch?v=KkKSoQBp2oQ
* Training
  * https://www.youtube.com/watch?v=KBTXBUVNF2I
  * https://www.youtube.com/user/windowsazure/videos
* New things
  * https://www.youtube.com/watch?v=eFnDwwckrKU
* Storage
  * https://www.youtube.com/watch?v=Qbfp2QJ-Png
* Security
  * https://www.youtube.com/watch?v=6rMGRvcjvKc
  * https://www.youtube.com/watch?v=uzNIZcqOKd4
  * https://www.youtube.com/watch?v=kkfrL4wAYbQ
* HA
  * https://www.youtube.com/watch?v=NpT9RraqKdY
  * https://www.youtube.com/watch?v=qRPNuT080Hk
  * https://www.youtube.com/watch?v=PLSDvFjR9HY
  * https://www.youtube.com/watch?v=RKU7oFQser0
  * https://www.youtube.com/watch?v=AWGSchaLnJA
  * https://www.youtube.com/watch?v=likHm-KHGWQ
  * https://www.youtube.com/watch?v=xIjcxDSa3lw
  * https://www.youtube.com/watch?v=7sOMTTFJSis
  * https://www.youtube.com/watch?v=gu3XJ5l2XxM
  * https://www.youtube.com/watch?v=41kLGjY7c6U
  * https://www.youtube.com/watch?v=q5iGKCkzRV8
  * https://www.youtube.com/watch?v=ji3seKHf8m4
  * https://www.youtube.com/watch?v=M5y92imCkh0


* Lightning Talk: Is Your Kubernetes Cluster's DNS Working? - Jonathan Perry, Flowmill- https://www.youtube.com/watch?v=thBCB7YeZ2g

