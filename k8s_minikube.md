# MiniCube

## Introduction

### References

* Mastering Kubernetes 3rd ed, 2020, Cigi Sayfan,
* Hec18 - Kubernetes for developers by Joseph Heck
* [minikube documentation](https://minikube.sigs.k8s.io/docs/handbook/persistent_volumes/)

### Overview

minikube is a single-node cluster.

## Operations

* minikube dashboard
* minikube delete
* minikube delete --all --purge
* minikube start
* minikube status
* minikube stop
* minikube service
  * minikube service flask --url
    * Show the full path to accessing a service that has been speced using 'nodePort'(Hec18,p80)
* minikube service list

## Installation

See: [Minikube start](https://minikube.sigs.k8s.io/docs/start/)

### Fresh installation

1. cd ~/Downloads
2. `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`
3. `sudo install minikube-linux-amd64 /usr/local/bin/minikube`
4. `minikube start`
5. `minikube addons enable ingress`
6. `minikube addons enable dashboard`

### Update

See: [how-to-update-minikube-latest-version](https://stackoverflow.com/questions/57821066/how-to-update-minikube-latest-version)

* [How to — Upgrade minikube to latest version ?](https://medium.com/cloudnloud/how-to-upgrade-minikube-to-latest-version-251c76e65842)

* minikube update-check
* TODO get the latest version
* minikube stop
* minikube delete

See: Set-up haproxy and minikube with passthrough in UnixGeneralTools.md

## Using minikube

### deploying a local container

See:

* [docker-local-images-minikube](https://www.baeldung.com/docker-local-images-minikube)
* [medium-rust-dockerize](https://github.com/mr-pascal/medium-rust-dockerize)
* [create-an-optimized-rust-alpine-docker-image](https://levelup.gitconnected.com/create-an-optimized-rust-alpine-docker-image-1940db638a6c)

1. minikube start
2. minikube dashboard
3. eval $(minikube -p minikube docker-env)
4. cd ~/training/k8s/medium-rust-dockerize
5. docker build -t rust-web-alpine .
6. docker images
7. minikube image ls --format table
8. kubectl run rust-web-alpine --image=rust-web-alpine:latest --port=3030 --save-config --image-pull-policy=Never
9. kubectl get pods --namespace=default

## Troubleshooting

Please run `minikube logs --file=logs.txt` and attach logs.txt to the GitHub issue.

### Minkube installation

#### The recommended driver is "systemd"

```text
 stderr:
   [WARNING IsDockerSystemdCheck]: detected "cgroupfs" as the Docker cgroup driver. The recommended driver is "systemd". Please follow the guide at https://kubernetes.io/docs/setup/cri/
```

#### kubelet service is not enabled, please run 'systemctl enable kubelet.service'

Just run it

```text
  [WARNING Service-Kubelet]: kubelet service is not enabled, please run 'systemctl enable kubelet.service'
```

#### failed to load certificate: the certificate has expired

1. minikube delete
2. minikube start

```text
error execution phase certs/apiserver-kubelet-client: failed to write or validate certificate "apiserver-kubelet-client": failure loading apiserver-kubelet-client certificate: failed to load certificate: the certificate has expired
```
