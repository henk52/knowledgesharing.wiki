# Kubernetes SW architecture documentation

## Introduction

### Purpose

### Vocabulary

* cidr
* mTLS - mutual TLS; both sides of the connection are authenticated.
* service mesh
* SPIFFE - Secure Production Identity Framework for Everyone.

### References

## X Networking

NetworkPolicies are divided into ingress and egress rules. If you declare a direction of transport, then only the traffic explicitly allowed will connect(LFS260, ch6)

### CNI

#### CNI configuration

* [Kubernetes Networking: How to Write a CNI Plugin From Scratch - Eran Yanay, Twistlock](https://www.youtube.com/watch?v=zmYxdtFzK6s)

* /etc/cni/net.d/10-my-cni-demo.conf - configuration of the CNI
  * cniVersion -
  * name - name of the file to look for in /opt/cni/bin
  * type - ?
  * podcidr -

* There is a network space for the host nodes
  * e.g. 10.10.10.10/24
* There is network space for the pods
  * each node gets a subnet of the pods network space.
    * node1: 10.240.0.0/24
    * node2: 10.240.1.0/24

#### What happens during add

* enable forwarding - to allow routing of the pod packets?
* enable masquerating - to allow nodes to connect to the internet
* create the bridge
  * at the host level?
* create the veth set, between pod and bridge
* allow the network traffic with iptables
* ip route add 10.240.1.0/24 via 10.10.10.11 dev enp0s9
  * 10.10.10.11 - node ip

#### Module - Ingress controller

Implementation apps

* Envoy Proxy
* NGINX
* Traefik
* Ambasador
