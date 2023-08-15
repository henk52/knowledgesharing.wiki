# General Unix Tools

## Introduction

### Purpose

Common for both Debian and RedHat

### References

* [CPU flame graphs](http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)

## Network tools

### Remote commands

See: https://www.tecmint.com/run-commands-on-multiple-linux-servers/

#### Remote commands on multiple servers, via clusterssh

See: https://www.tecmint.com/run-commands-on-multiple-linux-servers/

1. sudo apt install clusterssh
2. clusterssh admin@server1 admin@server2 admin@server3

(please remember that to access a machine without a password do: ssh-copy-id USER@SERVER)

#### ssh with forced password

* ssh -o PreferredAuthentications=password   USER@SERVER

### tcpdump

See: https://danielmiessler.com/study/tcpdump/

* tcpdump port 3478
* tcpdump host 10.10.10.10
* show vlan tags: -e
* Do not convert IP to names: -n
* Do not convert port numbers to names: -nn

#### tshark - cli wireshark?

1. dumpcap -D -M
2. tshark -ni 1 -f "icmp"
  * Please replace '1' with the ID, from dumpcap, of your interface.

#### tcpdump inside a container

1. docker inspect CONTAINER_NAME | grep -i pid
2. sudo nsenter -t CONTAINER_PID -n tcpdump -nn -i any port 1234

### Check if an application has set NODELAY

See: https://github.com/veithen/knetstat

1. build the knetstat.ko (as per described on git)
2. sudo insmode knetstat.ko
3. cat /proc/net/tcpstat

## Terminal

#### Fix terminal with garbled font/text

1. reset

See: https://unix.stackexchange.com/questions/79684/fix-terminal-after-displaying-a-binary-file

## volume tools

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

### mkfs - create file system

sudo mkfs -t ext4 /dev/vdb1

## Systemd

### Systemd introduciton

#### systemd references

* Systemd
  * https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files
  * https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units
* Systemctl
  * https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files
  * https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units
  * https://access.redhat.com/documentation/en/red-hat-enterprise-linux/?version=7/ system administration book.
  * https://fedoramagazine.org/systemd-unit-dependencies-and-order/
* Preset
  * https://freedesktop.org/wiki/Software/systemd/Preset/

### Systemd overview

* Directories
  * /lib/systemd/system - where systemd files are stored
  * /etc/systemd/system - where systemd files are copied after systemd enable

### Systemd commands

* systemctl daemon-reload
  * Always run the systemctl daemon-reload command after creating new unit files or modifying existing unit files
* systemctl list-dependencies --after gdm.service
  * what services are ordered to start before the specified service
* systemctl list-dependencies --before gdm.service
  * what services are ordered to start after the specified service
* systemctl enable name.service
  * reads the [Install] section of the selected service unit and creates appropriate symbolic links to the /usr/lib/systemd/system/name.service file in the /etc/systemd /system/ directory and its subdirectories. (Does not re-create an existing link).
* systemctl reenable name.service
* systemctl disable name.service
* systemctl mask name.service
  * to prevent it from being started manually or by another service.
* systemctl unmask name.service
* systemctl list-units --type target
* systemctl get-default
* systemctl list-units --type target [--all]
* systemctl show name.service [-p]
* systemd -delta
* systemdctl restart - Service restart requests are implemented as stop operations followed by start operations. This means that ExecStop= and ExecStopPost= are executed during a service restart operation.

### Systemd Target units

Content of the unit.service file

http://www.dsm.fordham.edu/cgi-bin/man-cgi.pl?topic=systemd.unit&ampsect=5

#### [Unit]
* After: Start this unit(defined by this file) to start after the units give in the after list.
  * If a unit in the 'After=' list isn't started, then this unit wont be started either.
  * You separate the list with space
* Before: Start this unit, before the given list of units.
* Requires: If the required unit fails, then this unit fails too. If this unit is also set as 'After' the Requires unit, then this unit isn't started until after the 'After' unit is successfully started.
  * If the given unit doesn't fails, then this unit fails.
  * If one of the other units gets deactivated or its activation fails, this unit will be deactivated.
  * If the given unit is restarted, then this unit is restarted as well(I think)
  * Note that requirement dependencies do not influence the order in which services are started or stopped. This has to be configured independently with the After= or Before= options.
* Wants: If this unit is started, it will start (or try to start) the units listed in Wants, but this unit wont fail if a wants unit fails.     
  * If the given unit doesn't start successfully, this unit is still started.

#### [Install] - This section is optional and is used to define the behavior or a unit if it is enabled or disabled

See: https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files

#### [Service] - is used to provide configuration that is only applicable for services

See: https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files

* Type= -
  * simple - The main process of the service is specified in the start line. and keeps running in the foreground
  * forking - This service type is used when the service forks a child process, exiting the parent process almost immediately.
  * oneshot - used for one-off tasks.
* User=

#### xorp example

* /usr/bin/systemctl preset xorp.service
* /usr/bin/systemctl enable xorp.service
* /usr/bin/systemctl start xorp
  * See also: http://0pointer.de/public/systemd-man/systemd.unit.html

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

See also: https://alesnosek.com/blog/2016/12/04/controlling-a-multi-service-application-with-systemd/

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

* http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/proc.html
* https://github.com/torvalds/linux
* ./Documentation/sysctl/kernel.txt
* ./include/uapi/linux/shm.h

* shmmax Parameter: the maximum size in bytes of a single shared memory segment that a Linux process can allocate in its virtual address space.
  * Default: (ULONG_MAX - (1UL &lt;&lt; 24))
    * include/uapi/linux/shm.h
  * It also seems to be the max total amount of shared memory a process can attach to.
    * So if SHMMAX is 3G and 3 process has allocated 2GB each, then a process can only attach to one of the pages at a time. (from RHEL3?)
  * Access to it:
    * cat /proc/sys/kernel/shmmax
    * sysctl -w kernel.shmmax=2147483648
    * echo "kernel.shmmax=2147483648" &gt;&gt; /etc/sysctl.conf
* shmall: The total amount of shared memory pages that can be used system wide.
  * Please note this is in pages, not in bytes.

* getconf PAGE_SIZE
* ipcs -m
* pmap -p PID
* /proc/PID/map
  * containing the currently mapped memory regions and their access permissions.
  * The format is:
    * address perms offset dev inode pathname
  * From: Documentation/filesystems/proc.txt in the linux source tree.
  * I looks like the "inode" for shm is actually the shmid (not the key)
    * it seems that all the /SYSV are shared memory.

## Logging

### logrotation

#### prevent syslog et al. to fill up the /var partition

* Add 'maxsize 1G' to '/var/log/syslog' section of /etc/logrotate.d/rsyslog
* sudo mv /etc/cron.daily/logrotate /etc/cron.hourly/
  * Move the logrotate to be done hourly, to ensure file sizes get checked once per hour.

* rotate 12: keep twelve old log files.
* monthly: rotate once a month.

Update using augtool:

This assumes that the first entry is for '/var/log/syslog'

```text
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/rotate 3
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/schedule "daily"
sudo augtool set /files/etc/logrotate.d/rsyslog/rule[1]/maxsize "1G"

```

See:
* https://stackoverflow.com/questions/35638219/ubuntu-large-syslog-and-kern-log-files
* https://stackoverflow.com/questions/20162176/centos-linux-setting-logrotate-to-maximum-file-size-for-all-logs
* https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-16-04

## Augeas

* https://augeas.net/tour.html
* https://unix.stackexchange.com/questions/79673/augeas-in-shell-script

Installation: sudo apt install augeas-tools

1. augtool print /files/etc/logrotate.d/rsyslog

Examples:

* https://digitalageexperts.com/tldr-augeas-editing-config-files-made-easy/

### Using augtool as an interpreter

See: https://unix.stackexchange.com/questions/79673/augeas-in-shell-script

```bash
#!/usr/bin/augtool -f
print /files/etc/logrotate.d/rsyslog
set /files/etc/logrotate.d/rsyslog/rule[1]/rotate 3
set /files/etc/logrotate.d/rsyslog/rule[1]/schedule "daily"
set /files/etc/logrotate.d/rsyslog/rule[1]/maxsize "1G"
save
```

## Lightning rounds

#### Have root run a command as a specific user

```text
su --login --command \"SCRIPT_TO_RUN SCRIPT_PARM_1\" USER_NAME
```