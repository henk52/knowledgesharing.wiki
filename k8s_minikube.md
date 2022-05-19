# MiniCube

## Introduction

### References

* Mastering Kubernetes 3rd ed, 2020, Cigi Sayfan, 

### Overview

minikube is a single-node cluster.

## Operations

* minikube dashboard
* minikube delete
* minikube delete --all --purge
* minikube start
* minikube status
* minikube stop

## Installation

See: https://minikube.sigs.k8s.io/docs/start/

### Fresh installation

1. cd ~/Downloads
2. curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
3. sudo install minikube-linux-amd64 /usr/local/bin/minikube
4. minikube start

### Update

See: https://stackoverflow.com/questions/57821066/how-to-update-minikube-latest-version


## Troubleshooting

Please run `minikube logs --file=logs.txt` and attach logs.txt to the GitHub issue.


### Minkube installation

#### The recommended driver is "systemd"

```
 stderr:
	[WARNING IsDockerSystemdCheck]: detected "cgroupfs" as the Docker cgroup driver. The recommended driver is "systemd". Please follow the guide at https://kubernetes.io/docs/setup/cri/
```

#### kubelet service is not enabled, please run 'systemctl enable kubelet.service'

Just run it

```
	[WARNING Service-Kubelet]: kubelet service is not enabled, please run 'systemctl enable kubelet.service'
```

#### failed to load certificate: the certificate has expired

1. minikube delete
2. minikube start

```
error execution phase certs/apiserver-kubelet-client: failed to write or validate certificate "apiserver-kubelet-client": failure loading apiserver-kubelet-client certificate: failed to load certificate: the certificate has expired
```
