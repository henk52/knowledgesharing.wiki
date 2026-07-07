# AWS Elastic Kubernetes Service

## Introduction

### Purpose

Describe how to administrate Elastic Kubernetes Service(EKS) in AWS.

### Vocabulary

EKS - Elastic Kubernetes Service.

## Upgrade EKS

- In the EKS console view the 'Upgrade insigths'
- Read the relevant release note: https://kubernetes.io/releases/
- Possibly read the Relevant Changelog
- 

## AWS Load Balancer controller

Allow to set up network path into the EKS using the AWS network services.

### AWS Load Balancer controller - references

- [AWS Load Balancer controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/)

- [Ingress resources](https://kubernetes.io/docs/concepts/services-networking/ingress/) - Support ingress configuration, replaced by Gateway API.
- [Service resources](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Gateway resources](https://gateway-api.sigs.k8s.io/)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [AWS Load Balancer Controller](https://medium.com/@tmshashankjain18/aws-load-balancer-controller-880e5e0c44df)
- [How AWS Load Balancer controller works](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/how-it-works/)
- [AWS Load Balancer Controller adds general availability support for Kubernetes Gateway API](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-load-balancer-controller-adds-general-availability-support-for-kubernetes-gateway-api/)
- [Kubernetes Gateway API in action](https://aws.amazon.com/blogs/containers/kubernetes-gateway-api-in-action/)
- [AWS Load Balancer Controller installation](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/)


### AWS Load Balancer controller - vocabulary

- LBC - AWS Load Balancer Controller.

### AWS Load Balancer controller - Overview

- [How it works](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/how-it-works/)

- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Kubernetes API](https://kubernetes.io/docs/reference/kubernetes-api/)

- How is something allowed to register to watch
- How is something allowed to make changes to the API flow?


- the aws-load-balancer-controller
  - runs in a pod
  - in namespace kube-system
  - deployed via replica set
  - Service account: aws-load-balancer-controller
    - Cluster role.
    - Also ties into AWS via the metadata anotation:  eks.amazonaws.com/role-arn: arn:aws:iam::REDACTED:role/aws-load-balancer-controller
  - Secrets: aws-load-balancer-tls TODO what is this used for?
  - ports
    - wekhook-server: 9443 - TODO is this used for receiving the changes from the kubernetes API server?
    - metric-server: 8080 - TODO how to scrap this? is there a grafana dashboard for it?

#### LBC Deployment

```mermaid
flowchart LR
    subgraph AWS["AWS Account"]
        subgraph EKS["EKS"]
            kubernetes_api[Kubernetes API]
            lbc[AWS Load Balancer Controller]
            cluster_role["Cluster role"]
        end

        sts[Security Token Service]
        aws_entities
    end

    kubernetes_api-->|events|lbc
    lbc---|patch|kubernetes_api
    lbc---aws_entities
    lbc---|get token|sts
    lbc---|authenticate with cluster role|kubernetes_api
```


#### LBC Installation

- the work: helm chart

```mermaid
flowchart LR


  subgraph terraform
    helm_chart
  end

  subgraph ECR["public.ecr.aws"]
    lbc_image["/eks/aws-load-balancer-controller"]
  end

  subgraph AWS["AWS Account"]
      subgraph EKS["EKS"]
          lbc[AWS Load Balancer Controller]
          cluster_role["Cluster role"]
      end

      sts[Security Token Service]
  end

  terraform---|irsa|sts
  helm_chart---|deploy|lbc
  helm_chart---|create|cluster_role
  lbc---|pull image|lbc_image
```

Starting the LBC

```mermaid
sequenceDiagram
    participant LBC
    participant api as kubernetes api

    LBC->>api: watch ingress
    LBC->>api: watch service
    LBC->>api: watch gateway api

    LBC->>sts: get temporary token
```


#### Upgrade

- Go to https://artifacthub.io/packages/helm/aws/aws-load-balancer-controller
- Identify the latest helm release in the right pane.
- go to https://github.com/kubernetes-sigs/aws-load-balancer-controller
- Select the release tag at the top of the file list (main)
  - https://github.com/kubernetes-sigs/aws-load-balancer-controller/tree/v3.4.0
- go to docs -> install -> iam_policy.json

## cluster autoscaler

- TODO how does it detect pod are not scheduled
- TODO how does execut the scaling operations?
- TODO how to get telemetry from this?
- TODO where is the helm chart for this?
- TODO where to find the image tag for container image?

### cluster autoscaler references

- [Cluster Autoscaler](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html)
- [Cluster Autoscaler on AWS](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/cloudprovider/aws/README.md)
- [Cluster AutoScaler Setup on AWS EKS: A Comprehensive Guide](https://devopscube.com/cluster-autoscaler/)
- [cluster-autoscaler helm chart](https://artifacthub.io/packages/helm/cluster-autoscaler/cluster-autoscaler/)
- [Scale cluster compute with Karpenter and Cluster Autoscaler](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)
- [Cluster Autoscaler configure on AWS EKS](https://medium.com/@yakuphanbilgic3/aws-eks-cluster-autoscaler-configuration-a0082e6deb2c)


### Overview of cluster autoscaler

It watches for pods that fail to schedule and for nodes that are underutilized. It then simulates the addition or removal of nodes before applying the change to your cluster. The AWS Cloud Provider implementation within Cluster Autoscaler controls the .DesiredReplicas field of your EC2 Auto Scaling Groups.


- The Autoscaler deployes a container
  - The container regularly monito the k8s API server and if 'too many' pods are not schedules then deploy more nodes.
- There is a dependency on labels having to be available on nodes?


### Upgrading the cluster autoscaler

- find the latest helm version
  - https://artifacthub.io/packages/helm/cluster-autoscaler/cluster-autoscaler
  - TODO latest or the one fitting the container tag below?
- find the latest cluster autoscaler container tag
  - curl -L https://registry.k8s.io/v2/autoscaling/cluster-autoscaler/tags/list | jq
- Get the correct irsa
  - https://github.com/kubernetes/autoscaler/blob/cluster-autoscaler-1.34.3/cluster-autoscaler/cloudprovider/aws/README.md#full-cluster-autoscaler-features-policy-recommended
  - the '1.34.3' comes from the container tag above.