# Terraform

## Introduction

### References

* https://www.linkedin.com/learning/learning-terraform/azure-provider-and-network
* [Provider Configuration](https://developer.hashicorp.com/terraform/language/providers/configuration)
* [Terraform Course - Automate your AWS cloud infrastructure](https://www.youtube.com/watch?v=SLB_c_ayRMo)

This is an attempt to set-up a K8s cluster in Azure, using the information in https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/03-compute-resources.md

See terraform plugin at: https://www.terraform.io/docs/providers/azurerm/r/virtual_machine.html

### Overview

1. terraform init
2. terraform plan
3. terraform apply

x. terraform destroy !!! it seems it also tries to delete the resource group :-(

#### File structure

* .terraform/ - gets create when any plugin is initialized
* terraform.tfstate - represents all the states for terraform
  * keeps track of how terraform believes the state is.

## Installation

See: [www.terraform.io/downloads.html](Install Terraform)

* wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
* echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
* sudo apt update && sudo apt install terraform

## Start a new project

* [Providers list](https://registry.terraform.io/browse/providers)

```text
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.
```

### Libvirt

* [Libvirt Provider](https://registry.terraform.io/providers/multani/libvirt/latest/docs)
* [Example](https://computingforgeeks.com/how-to-provision-vms-on-kvm-with-terraform/?expand_article=1)

* https://www.phillipsj.net/posts/terraform-with-libvirt-creating-a-single-node-rancher/
* https://blog.ruanbekker.com/blog/2020/10/08/using-the-libvirt-provisioner-with-terraform-for-kvm/

#### libvirt example

```text
# Configure the Libvirt provider

terraform {
  required_providers {
    libvirt = {
      source = "dmacvicar/libvirt"
      version = "0.7.1"
    }
  }
}

# https://registry.terraform.io/providers/dmacvicar/libvirt/latest

# See: https://registry.terraform.io/providers/multani/libvirt/latest/docs

provider "libvirt" {
  uri = "qemu:///system"
}

# Defining VM Volume
resource "libvirt_volume" "terraform-test-qcow2" {
  name = "terraform_test.qcow2"
  pool = "default" # List storage pools using virsh pool-list
  source = "/disk2/jammy-server-cloudimg-amd64.qcow2"
  format = "qcow2"
}

# Define KVM domain to create
resource "libvirt_domain" "terraform-test-vm" {
  name   = "tf_test_vm"
  memory = "2048"
  vcpu   = 2

  network_interface {
    network_name = "default" # List networks with virsh net-list
    bridge = "virbr0"
    wait_for_lease = true
  }

  disk {
    volume_id = "${libvirt_volume.terraform-test-qcow2.id}"
  }

  console {
    type = "pty"
    target_type = "serial"
    target_port = "0"
  }

  graphics {
    type = "spice"
    listen_type = "address"
    autoport = true
  }
}

# Output Server IP
output "ip" {
  value = "${libvirt_domain.terraform-test-vm.network_interface.0.addresses.0}"
}
```

See also:

* [Using the Libvirt Provisioner With Terraform for KVM](https://blog.ruanbekker.com/blog/2020/10/08/using-the-libvirt-provisioner-with-terraform-for-kvm/)

## Syntax

### details

* resource
  * `resource "TYPE" "INTERNAL_NAME"`
  * TYPE: e.g. 'aws_instance'
  * INTERNAL_NAME: name used by this terraform file to reference this resource

## Troubleshooting

### libvirt

#### Could not open '/var/lib/libvirt/images/terraform_test.qcow2': Permission denied

Solution: [How to fix Terraform libvirt permission denied on /var/lib/libvirt/images](https://cnygaard.com/2022/02/26/how-to-fix-terraform-libvirt-permission-denied-on-var-lib-libvirt-images.html)

```text
libvirt_domain.terraform-test-vm: Creating...
╷
│ Error: error creating libvirt domain: internal error: process exited while connecting to monitor: 2023-07-20T12:24:03.855286Z qemu-system-x86_64: -blockdev {"driver":"file","filename":"/var/lib/libvirt/images/terraform_test.qcow2","node-name":"libvirt-1-storage","auto-read-only":true,"discard":"unmap"}: Could not open '/var/lib/libvirt/images/terraform_test.qcow2': Permission denied
│ 
│   with libvirt_domain.terraform-test-vm,
│   on template.tf line 31, in resource "libvirt_domain" "terraform-test-vm":
│   31: resource "libvirt_domain" "terraform-test-vm" {
```

* vi /etc/apparmor.d/libvirt/TEMPLATE.qemu
* sudo systemctl restart libvirtd

```text
#
# This profile is for the domain whose UUID matches this file.
#

#include <tunables/global>

profile LIBVIRT_TEMPLATE flags=(attach_disconnected) {
  /var/lib/libvirt/images/**.qcow2 rwk,
  /var/lib/libvirt/images/**.raw rwk,
}
```

original

```text
#
# This profile is for the domain whose UUID matches this file.
#

#include <tunables/global>

profile LIBVIRT_TEMPLATE flags=(attach_disconnected) {
  #include <abstractions/libvirt-qemu>
}
```

#### Error: error retrieving volume for disk: Storage volume not found: no storage vol with matching name 'csgo.qcow2'

See: https://github.com/dmacvicar/terraform-provider-libvirt/issues/949

* rm terraform.tfstate terraform.tfstate.backup
