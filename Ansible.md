# Ansible

## Introduction

### Purpose

Provide information on how to use ansible.

### Refernces

* Ali18 - Ansible quick start guide, Mohamed Alibi
* [Ansible documentation](https:/​/​docs.​ansible.​com/​)

### Vocabulary

* Ansible inventory - for client host organization
* Ansible playbooks -

### Commands

* docker run -it --rm --entrypoint sh ansible_host:0.1.0
* ansible --version
* ansible-config

## Overview

* Ansible relies on SSH to communicate with its clients(Ali18, p41).
* The only important tool that is required to be installed and running on the client machine is the OpenSSH-server(Ali18, p43).
* To have the target work you need
  * SSH server
  * python
* We recommend adding a new system user who has the sole purpose of being used by Ansible to control the host(Ali18, p43).
  * We give this user superuser privileges and make their access passwordless to further enhance automation(Ali18, p43).
  * This user can be the same on all the hosts of a certain inventory group to be configured at the inventory group level(Ali18, p43).
* The Windows clients require you to have some specific versions of the following
applications installed(Ali18,p44):
  * PowerShell 3.0 or higher
  * .NET 4.0

## Getting started

### Creating a docker container for the ansible host

```dockerfile
FROM alpine

RUN echo "III Update the OS package index and tools" &&\
    apk update && apk upgrade

RUN echo "III install ansible" &&\
    apk add ansible

RUN echo "III Initializing Ansible inventory with the localhost" &&\
    mkdir -p /etc/ansible/library /etc/ansible/roles /etc/ansible/lib /etc/ansible/ &&\
    echo "localhost" >> /etc/ansible/hosts

ENV ANSIBLE_GATHERING smart
ENV ANSIBLE_HOST_KEY_CHECKING false
ENV ANSIBLE_LIBRARY /etc/ansible/library
ENV ANSIBLE_RETRY_FILES_ENABLED false
ENV ANSIBLE_ROLES_PATH /etc/ansible/roles
ENV ANSIBLE_SSH_PIPELINING True
ENV HOME /home/ansible
ENV PATH /etc/ansible/bin:$PATH
ENV PYTHONPATH /etc/ansible/lib

RUN adduser -h $HOME ansible -D &&\
    chown -R ansible:ansible $HOME

RUN echo "ansible ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers &&\
    chmod 0440 /etc/sudoers

WORKDIR $HOME

USER ansible

ENTRYPOINT ["ansible"]
```

## Configuration

The disabled configuration options are implemented either by using
a hash sign, #, or a semicolon, ;. The semicolon, ;, is often used to
introduce an enabled option.

### Ansible's configuration file

#### `[defaults]` general section.

* inventory -
* roles_path -
* log_path -
* retry_files_enabled - It is better to keep this disabled unless you really need it.
  * This is because it creates multiple files and clogs your playbook folder with old failed tasks(Ali18, p39).
* host_keychecking - Ansible holds a key for those machines to prevent security issues.
Disabling this parameter will make Ansible ignore the error messages related to the known_hosts keys
* forks - max number of paralel tasks on a single target(Ali18, p40).
* nocolor -

#### [ssh_connection]

* pipelining - (Ali18, p40)
* scp_if_ssh -
* transfer_method -

#### [persistent_connection]

* connect_timeout - (Ali18, p41)
* connect_retry_timeout - (Ali18, p41)

#### [colors]

* warn = bright purple
* error = red
* debug = dark gray
* ok = green
* changed = yellow
* skip = cyan

## Troubleshooting

#### "[Errno 99] Address not available"

Missing SSH server?

[Docker not running SSH](https://github.com/inhumantsar/docker-ansible/issues/10)