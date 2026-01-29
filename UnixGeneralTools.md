# General Unix Tools

## Introduction

### Purpose

Common for both Debian and RedHat

### References

- [CPU flame graphs](http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)

## Network tools

### Remote commands

See: [](https://www.tecmint.com/run-commands-on-multiple-linux-servers/)

#### Remote commands on multiple servers, via clusterssh

See: [](https://www.tecmint.com/run-commands-on-multiple-linux-servers/)

1. sudo apt install clusterssh
2. clusterssh admin@server1 admin@server2 admin@server3

(please remember that to access a machine without a password do: ssh-copy-id USER@SERVER)

#### ssh with forced password

- ssh -o PreferredAuthentications=password USER@SERVER

### tcpdump

- [tcpdump Tutorial with Examples](https://danielmiessler.com/study/tcpdump/)
- [Capture and Record Specific Protocols / Port Traffic](http://www.cyberciti.biz/faq/tcpdump-capture-record-protocols-port/)
- [](https://danielmiessler.com/study/tcpdump/#source-destination)

- tcpdump -i eth0 dst 192.168.1.18
- tcpdump -i eth0 -w n8n.trc not port 22
- tcpdump port 3478
- tcpdump host 10.10.10.10
- show vlan tags: -e
- Do not convert IP to names: -n
- Do not convert port numbers to names: -nn

#### tshark - cli wireshark?

- dumpcap -D -M
- tshark -ni 1 -f "icmp"
  - Please replace '1' with the ID, from dumpcap, of your interface.

#### tcpdump inside a container

1. docker inspect CONTAINER_NAME | grep -i pid
2. sudo nsenter -t CONTAINER_PID -n tcpdump -nn -i any port 1234

### Check if an application has set NODELAY

See: [](https://github.com/veithen/knetstat)

1. build the knetstat.ko (as per described on git)
2. sudo insmode knetstat.ko
3. cat /proc/net/tcpstat

## Terminal

### Fix terminal

#### Fix terminal with garbled font/text

1. reset

See: [](https://unix.stackexchange.com/questions/79684/fix-terminal-after-displaying-a-binary-file)

## volume tools

- [How To Format A 3TB + Drive On Ubuntu](https://kenfavors.com/code/how-to-format-a-3tb-drive-on-ubuntu/)

- lsblk - list blok storage.

### fdisk - cli interactive disk partition

### sfdisk - cli scriptable disk partioning tool

[Auto partition via script](https://unix.stackexchange.com/questions/583351/auto-partition-via-script)

```bash
#!/bin/bash

DISK_DEV="/dev/vdb"
DATA_SIZE=40960

echo "label: dos
device: ${DISK_DEV}
unit: sectors
sector-size: 512

${DISK_DEV}1 : size=${DATA_SIZE}MiB, type=83" | sfdisk ${DISK_DEV}
```

### parted

- sudo apt install parted
- sudo parted --align optimal /dev/sda mkpart primary ext4 0% 100%
- sudo mkfs -t ext4 /dev/sda1
- sudo parted /dev/sda

### mkfs - create file system

sudo mkfs -t ext4 /dev/vdb1

## Systemd

### Systemd introduciton

#### systemd references

- Systemd
  - [](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
  - [](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
- Systemctl
  - [](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
  - [](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
  - [](https://access.redhat.com/documentation/en/red-hat-enterprise-linux/?version=7/) system administration book.
  - [](https://fedoramagazine.org/systemd-unit-dependencies-and-order/)
- Preset
  - [](https://freedesktop.org/wiki/Software/systemd/Preset/)

### Systemd overview

- Directories
  - /lib/systemd/system - where systemd files are stored
  - /etc/systemd/system - where systemd files are copied after systemd enable

### Systemd commands

- systemctl daemon-reload
  - Always run the systemctl daemon-reload command after creating new unit files or modifying existing unit files
- systemctl list-dependencies --after gdm.service
  - what services are ordered to start before the specified service
- systemctl list-dependencies --before gdm.service
  - what services are ordered to start after the specified service
- systemctl enable name.service
  - reads the [Install] section of the selected service unit and creates appropriate symbolic links to the /usr/lib/systemd/system/name.service file in the /etc/systemd /system/ directory and its subdirectories. (Does not re-create an existing link).
- systemctl reenable name.service
- systemctl disable name.service
- systemctl mask name.service
  - to prevent it from being started manually or by another service.
- systemctl unmask name.service
- systemctl list-units --type target
- systemctl get-default
- systemctl list-units --type target [--all]
- systemctl show name.service [-p]
- systemd -delta
- systemdctl restart - Service restart requests are implemented as stop operations followed by start operations. This means that ExecStop= and ExecStopPost= are executed during a service restart operation.

### Systemd Target units

Content of the unit.service file

[](http://www.dsm.fordham.edu/cgi-bin/man-cgi.pl?topic=systemd.unit&ampsect=5)

#### [Unit]

- After: Start this unit(defined by this file) to start after the units give in the after list.
  - If a unit in the 'After=' list isn't started, then this unit wont be started either.
  - You separate the list with space
- Before: Start this unit, before the given list of units.
- Requires: If the required unit fails, then this unit fails too. If this unit is also set as 'After' the Requires unit, then this unit isn't started until after the 'After' unit is successfully started.
  - If the given unit doesn't fails, then this unit fails.
  - If one of the other units gets deactivated or its activation fails, this unit will be deactivated.
  - If the given unit is restarted, then this unit is restarted as well(I think)
  - Note that requirement dependencies do not influence the order in which services are started or stopped. This has to be configured independently with the After= or Before= options.
- Wants: If this unit is started, it will start (or try to start) the units listed in Wants, but this unit wont fail if a wants unit fails.
  - If the given unit doesn't start successfully, this unit is still started.

#### [Install] - This section is optional and is used to define the behavior or a unit if it is enabled or disabled

See: [](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)

#### [Service] - is used to provide configuration that is only applicable for services

See: [](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)

- Type= -
  - simple - The main process of the service is specified in the start line. and keeps running in the foreground
  - forking - This service type is used when the service forks a child process, exiting the parent process almost immediately.
  - oneshot - used for one-off tasks.
- User=

#### xorp example

- /usr/bin/systemctl preset xorp.service
- /usr/bin/systemctl enable xorp.service
- /usr/bin/systemctl start xorp
  - See also: [](http://0pointer.de/public/systemd-man/systemd.unit.html)

```ini
[Unit]
Description=XORP softrouter.
After=network.target

[Service]
Type=forking
PIDFile=/var/run/xorp.pid
ExecStart=/root/xorp_bg
#ExecReload=/opt/sonar/bin/linux-x86-64/sonar.sh restart
ExecStop=/root/stop_xorp

Restart=always

[Install]
WantedBy=multi-user.target
```

#### Using a service to start a bunch of other services(though not stop)

See also: [](https://alesnosek.com/blog/2016/12/04/controlling-a-multi-service-application-with-systemd/)

```ini
[Unit]
Description=My owner App
After=network.target app1.service app2.service
Requires=app1.service
# Do not restart app solution just because these services restart.
Wants=app2.service

[Service]
Type=oneshot
ExecStart=/bin/true
#ExecStop=/root/stop_xorp

Restart=no

[Install]
WantedBy=multi-user.target
```

## Kernel concepts

### Shared memory

- [](http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/proc.html)
- [](https://github.com/torvalds/linux)
- ./Documentation/sysctl/kernel.txt
- ./include/uapi/linux/shm.h

- shmmax Parameter: the maximum size in bytes of a single shared memory segment that a Linux process can allocate in its virtual address space.
  - Default: (ULONG_MAX - (1UL &lt;&lt; 24))
    - include/uapi/linux/shm.h
  - It also seems to be the max total amount of shared memory a process can attach to.
    - So if SHMMAX is 3G and 3 process has allocated 2GB each, then a process can only attach to one of the pages at a time. (from RHEL3?)
  - Access to it:
    - cat /proc/sys/kernel/shmmax
    - sysctl -w kernel.shmmax=2147483648
    - echo "kernel.shmmax=2147483648" &gt;&gt; /etc/sysctl.conf
- shmall: The total amount of shared memory pages that can be used system wide.
  - Please note this is in pages, not in bytes.

- getconf PAGE_SIZE
- ipcs -m
- pmap -p PID
- /proc/PID/map
  - containing the currently mapped memory regions and their access permissions.
  - The format is:
    - address perms offset dev inode pathname
  - From: Documentation/filesystems/proc.txt in the linux source tree.
  - I looks like the "inode" for shm is actually the shmid (not the key)
    - it seems that all the /SYSV are shared memory.

## Logging

### logrotation

#### prevent syslog et al. to fill up the /var partition

- Add 'maxsize 1G' to '/var/log/syslog' section of /etc/logrotate.d/rsyslog
- sudo mv /etc/cron.daily/logrotate /etc/cron.hourly/
  - Move the logrotate to be done hourly, to ensure file sizes get checked once per hour.

- rotate 12: keep twelve old log files.
- monthly: rotate once a month.

Update using augtool:

This assumes that the first entry is for '/var/log/syslog'

```text
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/rotate 3
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/schedule "daily"
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/maxsize "1G"

```

See:

- [](https://stackoverflow.com/questions/35638219/ubuntu-large-syslog-and-kern-log-files)
- [](https://stackoverflow.com/questions/20162176/centos-linux-setting-logrotate-to-maximum-file-size-for-all-logs)
- [](https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-16-04)

## Augeas

- [](https://augeas.net/tour.html)
- [](https://unix.stackexchange.com/questions/79673/augeas-in-shell-script)

Installation: sudo apt install augeas-tools

1. augtool print /files/etc/logrotate.d/rsyslog

Examples:

- [](https://digitalageexperts.com/tldr-augeas-editing-config-files-made-easy/)

### Using augtool as an interpreter

See: [](https://unix.stackexchange.com/questions/79673/augeas-in-shell-script)

```bash
#!/usr/bin/augtool -f
print /files/etc/logrotate.d/rsyslog
set /files/etc/logrotate.d/rsyslog/rule[1]/rotate 3
set /files/etc/logrotate.d/rsyslog/rule[1]/schedule "daily"
set /files/etc/logrotate.d/rsyslog/rule[1]/maxsize "1G"
save
```

## haproxy

- [HAProxy Documentation](https://docs.haproxy.org/)
- [HAProxy Starter Guide](https://docs.haproxy.org/2.4/intro.html)
- [HAProxy Configuration Manual](https://docs.haproxy.org/2.4/configuration.html)
- [HAProxy Management Guide](https://docs.haproxy.org/2.4/management.html)

### HAProxy overview

the machine HAProxy runs on must never ever swap, and its CPU must not be artificially throttled (sub-CPU allocation in hypervisors) nor be shared with compute-intensive processes which would induce a very high context-switch latency.[How HAProxy works](https://docs.haproxy.org/2.4/intro.html)

### Installing HA-Proxy for KVM

- [Adding HAProxy as load balancer to the Kubernetes cluster](https://www.domstamand.com/adding-haproxy-as-load-balancer-to-the-kubernetes-cluster/)
- [Using SSL Certificates with HAProxy](https://serversforhackers.com/c/using-ssl-certificates-with-haproxy)
- [How to Configure a CA SSL Certificate in HAProxy](https://www.tecmint.com/configure-ssl-certificate-haproxy/)

- [Load Balancing with HAProxy](https://serversforhackers.com/c/load-balancing-with-haproxy)
- [Custom load balancers](https://ubuntu.com/kubernetes/docs/custom-loadbalancer)
- [Kubernetes Multi Master Setup with LoadBalancer on Ubuntu](https://www.learnitguide.net/2021/10/kubernetes-multi-master-setup-with.html)
- [Getting started with Kubernetes Part 3 - Load Balancers](https://www.scaleway.com/en/docs/tutorials/get-started-kubernetes-loadbalancer/)

- Say20, 349

#### HAProxy config file

Default: /etc/haproxy/haproxy.cfg

- frontend
  - mode tcp - passthrough, no certificate validation is done for the incomming traffic, it is simply passed through to the backend
    - [Kube 1.3 - Set up multi master Kubernetes cluster using Kubeadm](https://youtu.be/c1SCdv2hYDc?t=388)

- Links to clean out
  - [Load Balancing with HAProxy](https://serversforhackers.com/c/load-balancing-with-haproxy)
  - [HAProxy : SSL/TLS Setting](https://www.server-world.info/en/note?os=Ubuntu_20.04&p=haproxy&f=2)
  - [Install and Configure HAProxy on RHEL 8 / CentOS 8 Linux](https://linuxconfig.org/install-and-configure-haproxy-on-redhat-8)
  - [HAProxy-configs](https://github.com/HariSekhon/HAProxy-configs)
  - [Kubernetes-configs](https://github.com/HariSekhon/Kubernetes-configs)
  - [HAProxy 101](https://csemanit2015.medium.com/haproxy-101-b10abce5102d)
  - [Create a PEM-formatted SSL Certificate File](https://www.tecmint.com/configure-ssl-certificate-haproxy/)
  - [Using SSL Certificates with HAProxy](https://serversforhackers.com/c/using-ssl-certificates-with-haproxy)
  - [Troubleshooting SSL](https://docs.gitlab.com/omnibus/settings/ssl/ssl_troubleshooting.html)
  - [kubeadm init options](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/#options)
  - [minikube start options](https://minikube.sigs.k8s.io/docs/commands/start/#options)
  - [Access Minikube Using Kubectl From Remote Machine](https://dzone.com/articles/access-minikube-using-kubectl-from-remote-machine)
  - [Installing a Kubernetes cluster on VMware vSphere and what I’ve learned](https://www.domstamand.com/installing-a-kubernetes-cluster-on-vmware-vsphere-and-what-ive-learned/)
  - [HAProxy Documentation](http://docs.haproxy.org/)
  - [HAProxy Starter Guide](http://docs.haproxy.org/2.4/intro.html)
  - [HAProxy Configuration Manual](http://docs.haproxy.org/2.4/configuration.html)
  - [Adding HAProxy as load balancer to the Kubernetes cluster](https://www.domstamand.com/adding-haproxy-as-load-balancer-to-the-kubernetes-cluster/)

  - [All The Troubles You Get Into When Setting up a Production-ready Kubernetes Cluster](https://s.itho.me/day/2017/k8s/1020-1100%20All%20The%20Troubles%20You%20Get%20Into%20When%20Setting%20Up%20a%20Production-ready%20Kubernetes%20Cluster.pdf)
  - [Route SSH Connections with HAProxy](https://www.haproxy.com/blog/route-ssh-connections-with-haproxy)
  - [Setting up SSH port forwarding](https://confluence.atlassian.com/bitbucketserver/setting-up-ssh-port-forwarding-776640364.html)

#### installing haproxy

- sudo apt install haproxy haproxyctl hatop

#### Set-up haproxy and k8s with passthrough

- For the kubeadm the parameter needs to be added: `--apiserver-advertise-address=<HAPROXY_FRONT_END_ADDRESS>
  - [Kube 1.3 - Set up multi master Kubernetes cluster using Kubeadm](https://youtu.be/c1SCdv2hYDc?t=680)
  - The IP address the API Server will advertise it's listening on. If not set the default network interface will be used. [k8s doc](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/#options)
  - 172.16.16.100

#### Set-up haproxy and minikube with passthrough

- minikube parameter [Minikube parameter](https://minikube.sigs.k8s.io/docs/commands/start/#options)
  - --apiserver-ips ipSlice
    - A set of apiserver IP Addresses which are used in the generated certificate for kubernetes. This can be used if you want to make the apiserver available from outside the machine (default [])
  - `minikube start --apiserver-ips=192.168.1.144`

#### /etc/haproxy/haproxy.cfg

```text
global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
        stats timeout 30s
        user haproxy
        group haproxy
        daemon

        # Default SSL material locations
        ca-base /etc/ssl/certs
        crt-base /etc/ssl/private

        # See: https://ssl-config.mozilla.org/#server=haproxy&server-version=2.0.3&config=intermediate
        ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
        ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
        ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http

listen stats
   # my server has 2 IP addresses, but you can use *:<port> to listen on all interfaces and on the specific port
   bind 192.168.1.144:8086
   mode http
   stats enable
   stats uri /

# Kubernetes

frontend k8s_frontend
   description "Kubernetes Master API server"
   # my server has 2 IP addresses, but you can use *:6443 to listen on all interfaces and on that specific port
   bind *:6443
   # TODO do I need 'tcplog' ?
   option tcplog
   mode tcp
   default_backend k8s_backend

backend k8s_backend
   description "Kubernetes Master API server"
   mode tcp
   balance roundrobin
   option ssl-hello-chk
   acl internal_networks src 192.168.49.0/24 172.16.0.0/12 10.0.0.0/8 127.0.0.1
   # k8s apiServer requires a host
   # TODO how do I configure this generacyl???
   #option httpchk GET /healthz HTTP/1.1\r\nHost:\ 192.168.1.144
   server 192.168.49.2 192.168.49.2:8443 check
   #server minikube_1 192.168.49.2:8443 check check-ssl verify none
   # server minikube_1 192.168.49.2:8443 check
   #server k8s_master_2 192.168.1.16:6443 check check-ssl verify none

frontend airsonic_frontend
  description "AirSonic http pass through"
  mode http
  bind *:4041
  default_backend airsonic_backend

backend airsonic_backend
  description "AirSonic k8s cluster"
  balance roundrobin
  server airsonic 192.168.49.2:30033

#backend airsonic_frontend
#  description "AirSonic k8s cluster"
#  balance roundrobin
#  server airsonic 192.168.49.2:80

frontend jellyfin_frontend
  description "jellyfin http pass through"
  mode http
  bind *:8096
  default_backend jellyfin_backend

backend jellyfin_backend
  description "jellyfin k8s cluster"
  balance roundrobin
  server jellyfin 192.168.49.2:30096

frontend dockerd_frontend
   bind *:2376 ssl crt /etc/ssl/certs/haproxy_cert.pem
   option tcplog
   mode tcp
   default_backend dockerd_backend

backend dockerd_backend
   description "dockerd"
   mode tcp
   balance roundrobin
   option ssl-hello-chk
   # acl : Declare or complete an access list.
   acl internal_networks src 192.168.49.0/24 172.16.0.0/12 10.0.0.0/8 127.0.0.1
   server minikube_1 192.168.49.2:2376 check ssl verify required ca-file /etc/ssl/certs/minikube_ca.pem crt /etc/ssl/certs/minikube_client.pem
   #server minikube_1 192.168.49.2:2376 check verify required ca-file /etc/ssl/certs/minikube_ca.pem


   #  http://docs.haproxy.org/2.4/configuration.html#5.2-check
   # check - the server is considered available when a connection can be established at the highest configured transport layer.
   # ssl
   #
```

#### /etc/haproxy/haproxy.cfg for simple ssh pass-through

```text
global
 log /dev/log local0
 log /dev/log local1 notice
 chroot /var/lib/haproxy
 stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
 stats timeout 30s
 user haproxy
 group haproxy
 daemon

 # Default SSL material locations
 ca-base /etc/ssl/certs
 crt-base /etc/ssl/private

 # See: https://ssl-config.mozilla.org/#server=haproxy&server-version=2.0.3&config=intermediate
        ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
        ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
        ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
 log global
 mode http
 option httplog
 option dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
 errorfile 400 /etc/haproxy/errors/400.http
 errorfile 403 /etc/haproxy/errors/403.http
 errorfile 408 /etc/haproxy/errors/408.http
 errorfile 500 /etc/haproxy/errors/500.http
 errorfile 502 /etc/haproxy/errors/502.http
 errorfile 503 /etc/haproxy/errors/503.http
 errorfile 504 /etc/haproxy/errors/504.http

listen stats
   # my server has 2 IP addresses, but you can use *:<port> to listen on all interfaces and on the specific port
   bind 192.168.1.102:8086
   mode http
   stats enable
   stats uri /

frontend lfs_labclient_front
   mode tcp
   bind *:2222
   log-format "%ci:%cp [%t] %ft %b/%s %Tw/%Tc/%Tt %B %ts %ac/%fc/%bc/%sc/%rc %sq/%bq dstName:%[var(sess.dstName)] dstIP:%[var(sess.dstIP)] "
   default_backend lfs_labclient_back
   timeout client 1h

backend lfs_labclient_back
   mode tcp
   server lfs_labclient 192.168.122.38:22 check
```

after update connect using: `ssh -i private_ansible_cloud_init ansible@192.168.1.102 -p 2222`

#### Verify and update the haproxy cfg

- sudo haproxy -c -f haproxy.cfg
- sudo cp haproxy.cfg /etc/haproxy/haproxy.cfg
- sudo systemctl restart haproxy
- systemctl status haproxy

#### haproxy no certs

This does not work

- sudo apt update
- sudo apt upgrade
- sudo apt install haproxy
- cp /etc/haproxy/haproxy.cfg k8s_haproxy.cfg
- find the host ip address with: `ip a`
  - please note if your ip isn't hardcoded or locked on the dhcp server, then this IP address might change.
- find the kubernetes control plane IP address(s)
  - for minikube run: `minikube ip`
    - e.g. 192.168.49.2
- sudo haproxy -c -f k8s_haproxy.cfg
- sudo cp k8s_haproxy.cfg /etc/haproxy/haproxy.cfg
- sudo systemctl restart haproxy
- systemctl status haproxy
  - if there are problems run: `journalctl -u haproxy`

#### haproxy with SSL termination

- [HAProxy SSL Termination](https://www.haproxy.com/blog/haproxy-ssl-termination/)
- [Create CSR with a configfile using OpenSSL on Ubuntu](https://www.terataki.net/2021/02/11/create-csr-with-a-configfile-using-openssl-on-ubuntu/)
- [Create self-signed x509 certificates with Subject Alternative Names](https://github.com/chef-boneyard/openssl/issues/37)
- [How to generate a self-signed SSL certificate for an IP address](https://medium.com/@antelle/how-to-generate-a-self-signed-ssl-certificate-for-an-ip-address-f0dd8dddf754)
- [Generate Certificates Manually](https://kubernetes.io/docs/tasks/administer-cluster/certificates/#openssl)

- login to the haproxy host
- mkdir ha_proxy_certs
- cd ha_proxy_certs
- vi haproxy_cert.cnf
- openssl req -newkey rsa:2048 -keyout haproxy_cert.key -out haproxy_cert.csr -config haproxy_cert.cnf -nodes
  - Generate the key and the csr
  - run on the host
- openssl x509 -req -extensions v3_req -extfile haproxy_cert.cnf -in haproxy_cert.csr -CA ~/.minikube/certs/ca.pem -CAkey ~/.minikube/certs/ca-key.pem -CAcreateserial -out haproxy_cert.crt -days 100
  - This is the creation of the server certificate, this is being done by the CA
  - The `-extensions v3_req -extfile haproxy_cert.cnf` are required on the CA to copy the 'subjectAltName' from the .csr to the .crt
- cat haproxy_cert.crt haproxy_cert.key ~/.minikube/ca.crt > haproxy_cert.pem
- chmod 600 haproxy_cert.pem
- sudo cp haproxy_cert.pem /etc/ssl/certs/

```text
[req]
default_bits  = 2048
distinguished_name = req_distinguished_name
x509_extensions = v3_req
prompt = no

[req_distinguished_name]
countryName = VX
stateOrProvinceName = N/A
localityName = N/A
organizationName = Self-signed certificate
commonName = admin

[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
IP.1 = 192.168.14.42
```

Fix the server ca set-up for haproxy

- sudo cp .minikube/certs/ca.pem /etc/ssl/certs/minikube_ca.pem

- openssl x509 -req -extensions v3_req -extfile haproxy_cert.cnf -in haproxy_cert.csr -CA ~/.minikube/ca.crt -CAkey ~/.minikube/ca.key -CAcreateserial -out haproxy_cert.crt -days 100

#### haproxy Cert troubleshooting

- `couldn't get current server API group list: Get "https://192.168.122.205:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate signed by unknown authority`
  - When using the ca.crt from minikube, against the KVM k8s setup
- the server has asked for the client to provide credentials
  - when using the ca.crt from the k8s kvm, but the client.crt from minikube
- `couldn't get current server API group list: Get "https://192.168.44.144:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate is valid for 192.168.49.2, 10.96.0.1, 127.0.0.1, 10.0.0.1, not 192.168.1.144`
  - when trying to access the remote minikube, via haproxy on the remote machine
  - I think this is when validating the minikub apiserver certificate: /var/lib/minikube/certs/apiserver.crt
    - X509v3 Subject Alternative Name:
      - DNS:minikubeCA, DNS:control-plane.minikube.internal, DNS:kubernetes.default.svc.cluster.local, DNS:kubernetes.default.svc, DNS:kubernetes.default, DNS:kubernetes, DNS:localhost, IP Address:192.168.49.2, IP Address:10.96.0.1, IP Address:127.0.0.1, IP Address:10.0.0.1
- E0424 10:19:44.309655 3161730 memcache.go:265] couldn't get current server API group list: the server has asked for the client to provide credentials
  - I think this is because it is a new minikube has new client certs and keys.
- `error during connect: Get "https://192.168.1.144:2376/v1.24/containers/json": x509: cannot validate certificate for 192.168.1.144 because it doesn't contain any IP SANs`
  - maybe because the subjectAltName should be IP and not DNS
  - after updates the .csr contain the extention `openssl req -text -noout -in haproxy_cert.csr`
    - [Provide subjectAltName to openssl directly on the command line](https://security.stackexchange.com/questions/74345/provide-subjectaltname-to-openssl-directly-on-the-command-line)
  - The copy_extensions directive is only understood by the openssl ca command. There is no way to copy extensions from a CSR to the certificate with the openssl x509 command.
    - Instead, you should specify the exact extensions you want as part of the openssl x509 command, using the same directives you used for openssl req.
    - [Subject Alternative Name is not copied to signed certificate](https://stackoverflow.com/questions/33989190/subject-alternative-name-is-not-copied-to-signed-certificate)
- `error during connect: Get "https://192.168.1.144:2376/v1.24/containers/json": x509: certificate signed by unknown authority`
  - had to use the ca-key.pem and ca.pem for crt signing
- Error response from daemon: Client sent an HTTP request to an HTTPS server.
  - possibly it is because haproxy is sending non TLS?
    - [HAProxy to terminate SSL also send SSL to backend server](https://serverfault.com/questions/738045/haproxy-to-terminate-ssl-also-send-ssl-to-backend-server)
- Server dockerd_backend/minikube_1 is DOWN, reason: Socket error, check duration: 29ms. 0 active and 0 backup servers left. 0 sessions active, 0 re>
  - when setting server to ssl verify none
  - see /var/log/haproxy.log

#### kex_exchange_identification: Connection closed by remote host

- it turned out the target was shut down.
- another time the frontend was selecting the wrong backend, and that wrong backend wasn't running.

There qws no check on the backend server.

- sudo journalctl -u haproxy

```text
sh -i private_ansible_cloud_init -p 2201 ansible@192.168.1.104
kex_exchange_identification: Connection closed by remote host
Connection closed by 192.168.1.104 port 2201
```


## Time service

- ntpd for bare-metal
- chrony for VMs and laptops

### Chrony

- The kubespray [ntp_tinker_panic](https://github.com/kubernetes-sigs/kubespray/blob/master/docs/advanced/ntp.md) setting refers to the [maxchange](https://chrony-project.org/faq.html) in the chronyd configuration. If set it will stop the chronyd if the time is skewed for too long.
  - ntp_tinker_panic seems to be disabled by default.
  - If enabled it only stops the chronyd application not the kernel.

Verify ntp is workding: `chronyc tracking`

- [](https://chrony-project.org/faq.html)
- [](https://github.com/kubernetes-sigs/kubespray/blob/master/docs/advanced/ntp.md)
- [](https://chrony-project.org/comparison.html)
- [](https://chrony-project.org/doc/4.8/chrony.conf.html)
- [](https://jfearn.fedorapeople.org/fdocs/en-US/Fedora_Draft_Documentation/0.1/html/System_Administrators_Guide/sect-Checking_if_chrony_is_synchronized.html)


## Lightning rounds

### running commands

#### Have root run a command as a specific user

```text
su --login --command \"SCRIPT_TO_RUN SCRIPT_PARM_1\" USER_NAME
```

## Project planning

### TaskJuggler

- [task juggler](https://taskjuggler.org/)

#### Installing TaskJuggler

- [rubygems.org/gems/taskjuggler](https://rubygems.org/gems/taskjuggler)

- sudo apt install ruby
- gem install taskjuggler --user-install
- update the shell resource file with: `export PATH="$HOME/.local/share/gem/ruby/3.0.0/bin:$PATH"`
- start a new shell
- tj3 --version

#### TaskJuggler example

test_project.tjp content:

```text
project test_project "Test Project" 2026-01-01-00:00 +14d {
  timezone "UTC"
}

# Resources (TOP LEVEL)
resource alice "Alice"
resource bob   "Bob"

# Tasks (TOP LEVEL)
task project_work "Project Work" {

  task planning "Planning" {
    effort 2d
    allocate alice
  }

  task implementation "Implementation" {
    effort 5d
    allocate bob
    depends project_work.planning
  }

  task review "Review" {
    effort 1d
    allocate alice
    depends project_work.implementation
  }
}

textreport frame "" {
  textreport index "Overview" {
    formats html
    center '<[report id="overview"]>'
  }
}

taskreport overview "" {
  columns bsi { title 'WBS' },
          name, start, end, effort, cost,
          revenue, chart
}
```

- tj3 test_project.tjp
- xdg-open Overview.html

generateweb.sh:

```bash
echo "" > testing-bookings.tji
echo "now 2015-10-29" > testing-header.tji
tj3 -o web testing.tjp
#tj3 -o web --freeze testing.tjp --freezedate 2015-12-31
#  with timesheet.
#tj3 -o web --freeze cdandrhel7.tjp --freezedate 2016-01-10
```

### Examples

```text
# This is a set of example resources.
resource testa "Test Alpha" {
  # Load factor of 1.3
  efficiency 0.77
  leaves annual 2026-02-16 - 2026-02-20
}
```

#### Task and allocation

```tjp
task news "News 2026" {
  start ${projectstart}

  task infrastructure_ready "infrastructure_ready" {
    priority 600

    task rnd24 "rnd24-Update the sandbox environment" {
      effort 3d
      allocate testa
      # assign either or both as it fits the plan.
      #allocate testa {mandatory} , testb {mandatory}
      # Assign either but that person is the only person working on the task for the entire time.
      #allocate testa {alternative testb persistent}
    }
    task rnd35 "rnd35-Install operational environment" {
      effort 0.5d
      allocate testa
      depends news.infrastructure_ready.rnd24
    }
  }
}
```

#### Macros

```text
macro ALLOCATE_WEEKLY_INTERRUPTION [
  # Arguments: week_number, start_date, end_date, resource_name
  task week_${1} "Interruptions Week ${1}" {
    start ${2}
    end ${3}
    allocate ${4}
    priority 1000
  }
]

# Use the macro
task interruptions "Weekly Interruption Rotation" {
  # Call the macro for each week
  ${ALLOCATE_WEEKLY_INTERRUPTION "3" "2026-01-12" "2026-01-18" "testa"}
  ${ALLOCATE_WEEKLY_INTERRUPTION "4" "2026-01-19" "2026-01-25" "testb"}
  ${ALLOCATE_WEEKLY_INTERRUPTION "5" "2026-01-26" "2026-02-01" "testa"}
  ${ALLOCATE_WEEKLY_INTERRUPTION "6" "2026-02-02" "2026-02-08" "testb"}
  ${ALLOCATE_WEEKLY_INTERRUPTION "7" "2026-02-09" "2026-02-15" "testa"}
}
```

#### Report

```text
navigator navbar {
  hidereport 0
}

macro TaskTip [
  tooltip istask() -8<-
    '''Start: ''' <-query attribute='start'->
    '''End: ''' <-query attribute='end'->
    ----
    '''Resources:'''

    <-query attribute='resources'->
    ----
    '''Precursors: '''

    <-query attribute='precursors'->
    ----
    '''Followers: '''

    <-query attribute='followers'->
    ->8-
]

textreport frame "" {
  header -8<-
    == test 2026 ==
    <[navigator id="navbar"]>
  ->8-
  footer "----"
  textreport index "Overview" {
    formats html
    center '<[report id="overview"]>'
  }

  textreport "Status" {
    formats html
    center -8<-
      <[report id="status.dashboard"]>
      ----
      <[report id="status.completed"]>
      ----
      <[report id="status.ongoing"]>
      ----
      <[report id="status.future"]>
    ->8-
  }

  textreport wps "Projects" {
    textreport interruptions "Interruptions" {
      formats html
      center '<[report id="interruptions"]>'
    }

    textreport test "test2026" {
      formats html
      center '<[report id="test"]>'
    }

    textreport maintenance "Maintenance" {
      formats html
      center '<[report id="maintenance"]>'
    }

  }

  textreport "Deliveries" {
    formats html
    center '<[report id="deliveries"]>'
  }

  textreport "ContactList" {
    formats html
    title "Contact List"
    center '<[report id="contactList"]>'
  }
  textreport "ResourceGraph" {
    formats html
    title "Resource Graph"
    center '<[report id="resourceGraph"]>'
  }
}


# A traditional Gantt chart with a project overview.
taskreport overview "" {
  header -8<-
    === Project Overview ===

    The there are four projects, that have been split into multiple epics.

    # <-reportlink id='frame.wps.test'->

    === Original Project Plan ===
  ->8-
  columns bsi { title 'WBS' },
          name, start, end, effort, cost,
          revenue, chart { ${TaskTip} }
  # For this report we like to have the abbreviated weekday in front
  # of the date. %a is the tag for this.
  timeformat "%a %Y-%m-%d"
  loadunit days
  hideresource 0
  balance cost rev
  caption 'All effort values are in man days.'

  footer -8<-
    === Staffing ===

    See [[ResourceGraph]] for detailed resource allocations.

    === Current Status ===

    test 2026 plan not on target yet.
  ->8-
}

# Macro to set the background color of a cell according to the alert
# level of the task.
macro AlertColor [
  cellcolor plan.alert = 0 "#00D000" # green
  cellcolor plan.alert = 1 "#D0D000" # yellow
  cellcolor plan.alert = 2 "#D00000" # red
]

taskreport status "" {
  columns bsi { width 50 title 'WBS' }, name { width 150 },
          start { width 100 }, end { width 100 },
          effort { width 100 },
          alert { tooltip plan.journal
                          != '' "<-query attribute='journal'->" width 150 },
          status { width 150 }

  taskreport dashboard "" {
    headline "Project Dashboard (<-query attribute='now'->)"
    columns name { title "Task" ${AlertColor} width 200},
            resources { width 200 ${AlertColor}
                        listtype bullets
                        listitem "<-query attribute='name'->"
                        start ${projectstart} end ${projectend} },
            alerttrend { title "Trend" ${AlertColor} width 50 },
            journal { width 350 ${AlertColor} }
    journalmode status_up
    journalattributes headline, author, date, summary, details
    hidetask ~hasalert(0)
    sorttasks alert.down, plan.end.up
    period %{${now} - 1w} +1w
  }
  taskreport completed "" {
    headline "Already completed tasks"
    hidetask ~(plan.end <= ${now})
  }
  taskreport ongoing "" {
    headline "Ongoing tasks"
    hidetask ~((plan.start <= ${now}) & (plan.end > ${now}))
  }
  taskreport future "" {
    headline "Future tasks"
    hidetask ~(plan.start > ${now})
  }
}

# A list of tasks showing the resources assigned to each task.
taskreport interruptions "" {
  headline "Interruptions Q1 2026 - Resource allocation report"
  columns bsi { title 'WBS' }, name, start, end, effort { title "Work" },
          duration, chart { ${TaskTip} scale day width 500 }
  timeformat "%Y-%m-%d"
  hideresource ~(isleaf() & isleaf_())
  sortresources name.up
  taskroot interruptions
}

taskreport test "" {
  headline "test 2026 - Resource allocation report"
  columns bsi { title 'WBS' }, name, start, end, effort { title "Work" },
          duration, chart { ${TaskTip} scale day width 500 }
  timeformat "%Y-%m-%d"
  hideresource ~(isleaf() & isleaf_())
  sortresources name.up
  taskroot test
}
taskreport maintenance "" {
  headline "Maintenance Q1 2026 - Resource allocation report"
  columns bsi { title 'WBS' }, name, start, end, effort { title "Work" },
          duration, chart { ${TaskTip} scale day width 500 }
  timeformat "%Y-%m-%d"
  hideresource ~(isleaf() & isleaf_())
  sortresources name.up
  taskroot maintenance
}

# A list of all tasks with the percentage completed for each task
taskreport deliveries "" {
  headline "Project Deliverables"
  columns bsi { title 'WBS' }, name, start, end, note { width 150 }, complete,
          chart { ${TaskTip} }
  taskroot test.infrastructure_ready
  hideresource 1
}
# A list of all employees with their contact details.
resourcereport contactList "" {
  headline "Contact list and duty plan"
  columns name,
          email { celltext 1 "[mailto:<-email-> <-email->]" },
          managers { title "Manager" },
          chart { scale day }
  hideresource ~isleaf()
  sortresources name.up
  hidetask 1
}

# A graph showing resource allocation. It identifies whether each
# resource is under- or over-allocated for.
resourcereport resourceGraph "" {
  headline "Resource Allocation Graph"
  columns no, name, effort, rate, weekly { ${TaskTip} }
  loadunit shortauto
  # We only like to show leaf tasks for leaf resources.
  hidetask ~(isleaf() & isleaf_())
  sorttasks plan.start.up
}

include "test-bookings.tji"
```
