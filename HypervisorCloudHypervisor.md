# Cloud-hypervisor

## Introduction

### Purpose

### References

- [cloud-hypervisro website](https://www.cloudhypervisor.org/)
- [cloud-hypervisor github](https://github.com/cloud-hypervisor/cloud-hypervisor)
- []()

### Vocabuary


### First run

From: [Quick Start](https://www.cloudhypervisor.org/docs/prologue/quick-start/)

- wget -P ~/Downloads https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img
- qemu-img convert -p -f qcow2 -O raw ~/Downloads/focal-server-cloudimg-amd64.img ~/tmp/cloudhypervisor/focal-server-cloudimg-amd64.raw
- wget -P ~/tmp/cloudhypervisor https://github.com/cloud-hypervisor/rust-hypervisor-firmware/releases/download/0.4.2/hypervisor-fw
- wget -P ~/tmp/cloudhypervisor https://raw.githubusercontent.com/cloud-hypervisor/cloud-hypervisor/refs/heads/main/scripts/create-cloud-init.sh
- cd ~/external_repos
- git clone https://github.com/cloud-hypervisor/cloud-hypervisor
- cd cloud-hypervisor
- bash ~/tmp/cloudhypervisor/create-cloud-init.sh

ContextSwitch
  this needs to be cloned for the create cloud init to work: https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/test_data/cloud-init/ubuntu/local/user-data
  


getcap ./cloud-hypervisor

It creates a FAT12 disk image used as a cloud-init NoCloud seed disk.

mkdosfs -n CIDATA -C "$OUTPUT_FILE" 8192 — creates a 8192-block FAT filesystem image with volume label CIDATA (the label cloud-init looks for)
mcopy -oi "$OUTPUT_FILE" -s ... :: — copies each file into the root of that image (:: means root of the FAT image)
The three files copied are the standard cloud-init NoCloud sources:

File	Purpose
user-data	Runs on first boot: users, packages, commands
meta-data	Instance ID and hostname
network-config	Network interface configuration
When the VM boots, cloud-init detects the CIDATA-labeled disk and reads these files to configure the instance — no network metadata server needed.

CONTEXT-SWITCHING
- current - download cloud-hypervisor to the tmp/cloud-hypervisor dir
- then do the setcap
- then continue with the get started from the cloud-hypervisor webpage.
