# Terraform

## Introduction

### References

* [Azure providers and network](https://www.linkedin.com/learning/learning-terraform/azure-provider-and-network)
* [Provider Configuration](https://developer.hashicorp.com/terraform/language/providers/configuration)
* [Terraform Course - Automate your AWS cloud infrastructure](https://www.youtube.com/watch?v=SLB_c_ayRMo)

This is an attempt to set-up a K8s cluster in Azure, using the information in [compute resources](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/03-compute-resources.md)

See terraform plugin at: [Azure VM](https://www.terraform.io/docs/providers/azurerm/r/virtual_machine.html)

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

* `wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg`
* `echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list`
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

* [terraform with libvirt](https://www.phillipsj.net/posts/terraform-with-libvirt-creating-a-single-node-rancher/)
* [using libvirt for terraform](https://blog.ruanbekker.com/blog/2020/10/08/using-the-libvirt-provisioner-with-terraform-for-kvm/)

#### libvirt data disk

```tf
resource "libvirt_volume" "data-qcow2" {
  name = "csgo-data.qcow2"
  pool = "default" # List storage pools using virsh pool-list
  format = "qcow2"
  size = 45097156608
}
```

The disk can be formated using the cloudinit, see 'prepare an extra disk'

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

## Providers

### LibVirt

## Variables

### Defining variables

```tf
variable "csgo_client_access_password" {
  description = "Password clients use to connect to the server"
  default = "VerySecret"
}
```

### Using variables

```tf
var.csgo_client_access_password
```

### Providing variables at the command line call

```bash
terraform apply -var csgo_client_access_password="WelcomeToMyServer"
```

## Cloudinit

* [libvirt example](https://github.com/rgl/terraform-libvirt-ubuntu-example/blob/master/main.tf)
* [cloudinit Provider](https://registry.terraform.io/providers/hashicorp/cloudinit/latest/docs)
* [Cloud config examples](https://cloudinit.readthedocs.io/en/latest/reference/examples.html)

Cloud-init commands are run when a VM boots for the first time.

Them commands and files are packed onto an ISO file and that ISO file is mounted by the VM at first boot.
Then a std command is called on the ISO and the operations are then executed.

### Using cloud init in terraform

You need the following

#### Define the YAML with the cloud-init actions

```yaml
#cloud-config
# Add groups to the system
groups:
  - hashicorp

# Add users to the system. Users are added after groups are added.
users:
  - default
  - name: ansible
    gecos: ansible
    shell: /bin/bash
    primary_group: hashicorp
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    lock_passwd: false
    ssh_authorized_keys:
      - ${ansible_ssh_public_key}

# install packages
packages:
  - ansible
  - git

# create format a second disk
disk_setup:
  /dev/vdb:
    table_type: 'gpt'
    layout: True
    overwrite: false
fs_setup:
  - label: data
    device: /dev/vdb1
    filesystem: ext4
    overwrite: false
mounts:
  - [/dev/vdb1, /data, ext4, 'defaults,discard,nofail', '0', '2']

# commands to run at the end
runcmd:
  - cd /home/ansible; git clone  https://github.com/XXX/ansible_instructions
  - cd ansible_instructions && ansible-playbook -v some_playbook.yaml
```

#### Define the cloud-init template

```tf
data "template_file" "user_data" {
  template = file("./cloud-init-actions.yaml")

  # left hand var names are the var names used in the cloud-init yaml.
  vars = {
    ansible_ssh_public_key = file(var.ansible_ssh_public_key_filename)
    csgo_client_access_password = var.csgo_client_access_password
    csgo_server_rcon_password = var.csgo_server_rcon_password
    one_for_local_zero_for_global = var.one_for_local_zero_for_global
    server_name = var.server_name
    steam_server_token = var.steam_server_token
  }
}
```

#### Generate the cloud-init ISO file

```tf
resource "libvirt_cloudinit_disk" "commoninit" {
  name      = "csgo_commoninit.iso"
  user_data = data.template_file.user_data.rendered
}
```

#### Reference the cloud-init ISO file in the domain(vm) definition

```tf
resource "libvirt_domain" "csgo-vm" {
  ...
  cloudinit = libvirt_cloudinit_disk.commoninit.id
  ...
}
```

### Tranferring variables from terraform to cloud-init

* [Dynamic Cloud-Init Content with Terraform File Templates](https://grantorchard.com/dynamic-cloudinit-content-with-terraform-file-templates/)
  * [terraform-vsphere-cloudinit-dynamic](https://github.com/grantorchard/terraform-vsphere-cloudinit-dynamic)
* [Terraform : passing variables from resource to cloudinit data block](https://discuss.hashicorp.com/t/terraform-passing-variables-from-resource-to-cloudinit-data-block/51143/2)

```tf
data "template_file" "user_data" {
  template = file("./cloud-init-actions.yaml")

  # left hand var names are the var names used in the cloud-init yaml.
  vars = {
    ansible_ssh_public_key = file(var.ansible_ssh_public_key_filename)
    csgo_client_access_password = var.csgo_client_access_password
    csgo_server_rcon_password = var.csgo_server_rcon_password
    one_for_local_zero_for_global = var.one_for_local_zero_for_global
    server_name = var.server_name
    steam_server_token = var.steam_server_token
  }
}
```

#### Passing cloud init variables onto script

```bash
ansible-playbook --extra-vars "ansible_var_namecsgo_client_access_password=${cloud_init_var_name_csgo_client_access_password}"
```

### Cloudinit disk operations

#### prepare an extra disk

```yaml
disk_setup:
  /dev/vdb:
    table_type: 'gpt'
    layout: True
    overwrite: false
fs_setup:
  - label: data
    device: /dev/vdb1
    filesystem: ext4
    overwrite: false
mounts:
  - [/dev/vdb1, /data, ext4, 'defaults,discard,nofail', '0', '2']
```

## Troubleshooting

### libvirt

#### Could not open '/var/lib/libvirt/images/terraform_test.qcow2': Permission denied

Solution: [How to fix Terraform libvirt permission denied on /var/lib/libvirt/images](https://cnygaard.com/2022/02/26/how-to-fix-terraform-libvirt-permission-denied-on-var-lib-libvirt-images.html)

```bash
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

See: [Error retrieving volume for disk](https://github.com/dmacvicar/terraform-provider-libvirt/issues/949)

* rm terraform.tfstate terraform.tfstate.backup
