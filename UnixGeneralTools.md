# General Unix Tools

## Introduction

### Purpose

Common for both Debian and RedHat

# Tools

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

# Terminal

#### Fix terminal with garbled font/text

1. reset

See: https://unix.stackexchange.com/questions/79684/fix-terminal-after-displaying-a-binary-file