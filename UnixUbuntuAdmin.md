# Ubuntu administration

## Introduction

### Purpose

Describe Ubuntu administrator quick notes.

### General commands

- `lsb_release -sc` : get the name of the release.

### Repo / Packages

- [Ubuntu](https://help.ubuntu.com/community/Repositories/Ubuntu)
- [Repositories/CommandLine](https://help.ubuntu.com/community/Repositories/CommandLine)
- [SecureApt](https://wiki.debian.org/SecureApt)
- [Synaptic/Offline](https://help.ubuntu.com/community/Synaptic/Offline)

### Tools

- scanpackages: Generate the `Packages` db file used by the `apt-get install`.
  - `sudo apt-get install dpkg-dev`
    - [](http://ubuntuforums.org/showthread.php?t=778188)
    - Uses quite a lot of packages; like gcc
    - [](http://manpages.ubuntu.com/manpages/jaunty/man1/dpkg-scanpackages.1.html)
- apt
  - `sudo apt clear`: Clear the /var/cache/apt/archives
- apt-cache search : search for packages
- dpkg

Install local deb file: sudo apt install path_to_deb_file

- ssh-keygen -q -N "" -t ed25519 -f vm_devops -C "comment-dont-use-spaces"
  - do not use spaces in the comment. It causes problems in some places.
  - -q - quiet
  - -N "" - set password to empty. Avoid being prompted for password.

### Update

1. sudo apt update
2. sudo apt --with-new-pkgs upgrade

### Upgrade

If you need to force it:

- sudo do-release-upgrade

### Clean up /boot

- [What is the safest way to clean up /boot partition?](https://askubuntu.com/questions/345588/what-is-the-safest-way-to-clean-up-boot-partition)

- sudo uname -r
- sudo dpkg --list 'linux-image\*'|awk '{ if ($1=="ii") print $2}'|grep -v `uname -r`
- sudo apt purge linux-image-5.15.0-78-generic
- sudo apt-get -f install
- sudo apt autoremove

- if all else fails delete some of the old files in /boot
- then
  - sudo apt-get -f install
  - sudo apt purge linux-image-5.15.0-78-generic
  - sudo apt autoremove

#### Core dumps

To do a core dump:

- ulimit -c unlimited
- ulimit -c
  - Should state 'unlimited'
- sudo systemctl status apport.service
- run your failing command

If it does not generate a 'core' file in the current dir, try:

1. ls /var/run/apport.lock
2. sudo systemctl stop apport.service
3. sudo rm /var/run/apport.lock
4. sudo systemctl start apport.service
5. Try again

/var/lib/systemd/coredump/

Try coredumpctl

1. sudo apt install systemd-coredump
2. sudo systemctl stop apport.service
3. sudo rm /var/run/apport.lock
4. ./runner
5. coredumpctl list
6. coredumpctl debug

## Repo Cookbook

### package information

#### Find out what package provides a file

- dpkg -S FILE
  - e.g.: dpkg -S /usr/sbin/anacron

#### get information on a package

- apt info PACKAGE
  - e.g.: apt info anacron

#### list installed packages

- apt list --installed | grep docker-ce

#### Get list of package versions

- apt-cache policy docker-ce

#### Install specific pkg version

- [](https://www.tecmint.com/disable-lock-blacklist-package-updates-ubuntu-debian-apt/)

- /etc/apt/preferences

```text
Package: docker-ce*
Pin: version 5:19*
Pin-Priority: 990
```

See also: [](https://linux.die.net/man/5/apt_preferences)

#### dry-run installation

- apt install --dry-run docker-ce

### Create your own repo

- [](https://help.ubuntu.com/community/Repositories/Personal)
- [](https://help.ubuntu.com/community/AptGet/Offline/Repository)

#### Downloading packages to a local repo

- `sudo apt-get install --downloadonly PKG`
  - [](http://stackoverflow.com/questions/4419268/how-do-i-download-a-package-from-apt-get-without-installing-it)
- /var/cache/apt/archives/
  - This is where the downloaded files are stored.

e.g.:

```text
wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install --download-only jenkins
```

#### Generate the Packages index file for the local repo

#### Adding a key to the package key chain

## Cron jobs

### Contab

### hourly, daily, weekly, monthly cron jobs

See: [](https://askubuntu.com/questions/337204/cron-daily-jobs-not-running)

- Put your script in one of: /etc/cron.hourly /etc/cron.daily etc.
- Make sure that the filename has only alphanumeric characters, not dots, dashes etc.
- For daily and up make sure /usr/sbin/anacron is installed (see: /etc/crontab)

## Network

### IP addresses

#### Hardcode IP addresses in Ubuntu 20.04

- sudo vi /etc/netplan/00-installer-config.yaml
  - See below for content
- sudo netplan apply

```text
# This is the network config written by 'subiquity'
network:
  ethernets:
   ens160:
    dhcp4: true
  ens192:
    dhcp4: false
    addresses: [10.1.2.3/24, 10.2.3.3/24]
 version: 2
```

#### Change NIC names to ethX

See: [](https://www.itzgeek.com/how-tos/mini-howtos/change-default-network-name-ens33-to-old-eth0-on-ubuntu-16-04.html)

- sudo vi /etc/default/grub
  - GRUB_CMDLINE_LINUX="net.ifnames=0 biosdevname=0"
  - There can only be one line with 'GRUB_CMDLINE_LINUX' otherwise it seems the last GRUB_CMDLINE_LINUX is the one being used.
- sudo update-grub
  - or?: sudo grub-mkconfig -o /boot/grub/grub.cfg
- sudo vi /etc/netplan/00-installer-config.yaml
  - Change the ethernet names to eth0, eth1 etc.

### SSH server

#### Enable SSH server

1. sudo apt-get install openssh-server
2. sudo systemctl enable ssh

### NFS server

- [How to Install and Configure an NFS Server on Ubuntu 22.04](https://linuxhint.com/install-and-configure-nfs-server-ubuntu-22-04/)

- sudo apt install nfs-kernel-server
- sudo mkdir -p /hdd1/airsonic/music
  - sudo chown -R nobody:nogroup /hdd1/airsonic/music
- sudo chmod 777 /hdd1/airsonic/music
- sudo vi /etc/exports
- sudo exportfs -a
- sudo systemctl restart nfs-kernel-server
- showmount -e

```text
/hdd1/airsonic/music 192.168.49.0/24(rw,sync,no_subtree_check)
```

## Other tools

### Scheduling

- Check current policies for a PID:
  - chrt -p 29522
- List available priorities
  - chrt -m
- Set PID to RR top? priority
  - Set sudo chrt --rr --pid 99 29522

## Installation

### USB installation

- [How to optimize installation process during offline autoinstall Ubuntu 22.04?](https://askubuntu.com/questions/1490821/how-to-optimize-installation-process-during-offline-autoinstall-ubuntu-22-04)
- [ubuntu-autoinstall-generator](https://github.com/covertsh/ubuntu-autoinstall-generator)
- [autoinstall-desktop](https://github.com/canonical/autoinstall-desktop)
- [](https://askubuntu.com/questions/1490821/how-to-optimize-installation-process-during-offline-autoinstall-ubuntu-22-04)
- [](https://github.com/michaeltandy/ubuntu-desktop-22.04-autoinstall/blob/main/make-autoinstall-image.sh)
- [](https://github.com/canonical/autoinstall-desktop/tree/main)

#### USB installation on dell 5420

- get ISO from [](https://www.dell.com/support/contents/en-us/article/product-support/self-support-knowledgebase/software-and-downloads/how-to-download-install-ubuntu-linux-recovery-image)
- boot from USB
  - spam the f12 after power on
- Select Customize installation and click 'Continue'
- Select 'Erase disk and install Ubuntu' and click 'Advanced features...'
  - Use LVM
  - Encrypt
  - click OK
- click Install Now
- fill out security key and click Install Now

#### USB installation with swap partition

- Copy the ISO image to local dir

```bash
mkdir ~/ubuntu-custom
cd ~/ubuntu-custom
sudo mkdir mnt iso
sudo mount -o loop ~/Downloads/ubuntu-22.04-desktop-amd64.iso mnt
rsync -a mnt/ iso/
sudo umount mnt
```

- Create the autoinstall config file

```bash
mkdir -p ~/ubuntu-custom/iso/autoinstall
nano ~/ubuntu-custom/iso/autoinstall/user-data
```

- user-data yaml file

```yaml
#cloud-config
autoinstall:
  version: 1

  interactive-sections:
    - identity
    - storage.crypto
    - storage.config.crypto

  identity:
    hostname: ubuntu-host
    username: user
    password: "$6$rounds=4096$PLACEHOLDER$PLACEHOLDER..."  # placeholder only; user will override interactively

  locale: en_US
  keyboard:
    layout: us
  timezone: Etc/UTC

  storage:
    layout:
      name: direct
    config:
      - id: disk0
        type: disk
        match:
          size: largest
        ptable: gpt
        wipe: superblock-recursive
        preserve: false
        grub_device: true
        partitions:
          - id: efi
            size: 512M
            flag: boot
            type: fat32
            mount: /boot/efi
          - id: luks-part
            size: -1
            flag: ''
            type: crypto_LUKS
            wipe: superblock
            preserve: false
            crypto:
              dm_name: cryptroot
              # no password specified → prompt user for it interactively
              volume:
                type: lvm_volgroup
                name: vg0
                volumes:
                  - id: lv-root
                    name: root
                    type: lvm_lv
                    size: -1
                    filesystem: ext4
                    mount: /
                  - id: lv-swap
                    name: swap
                    type: lvm_lv
                    size: 18G
                    filesystem: swap
                    mount: none

  late-commands:
    # late-commands section (runs in target system chroot, after install but before reboot.

    # Mount the installed system (already done by installer)
    # Find swap partition UUID and update GRUB for hibernation
    - curtin in-target --target=/target bash -c '
        # Identify swap logical volume (inside LUKS)
        SWAP_PATH="/dev/mapper/vg0-swap"
        if [ -b "$SWAP_PATH" ]; then
          sed -i "s|GRUB_CMDLINE_LINUX_DEFAULT=.*|GRUB_CMDLINE_LINUX_DEFAULT=\"quiet splash resume=$SWAP_PATH\"|" /etc/default/grub
          echo "RESUME=$SWAP_PATH" > /etc/initramfs-tools/conf.d/resume
          update-grub
          update-initramfs -u -k all
        fi
      '
```

- rebuild the ISO

```bash
cd ~/ubuntu-custom/iso
sudo mkisofs -D -r -V "UBUNTU-AUTO" -cache-inodes -J -l \
-b isolinux/isolinux.bin -c isolinux/boot.cat -no-emul-boot \
-boot-load-size 4 -boot-info-table -o ../ubuntu-22.04-auto.iso .
```

- Write to USB

```bash
sudo dd if=~/ubuntu-custom/ubuntu-22.04-auto.iso of=/dev/sdX bs=4M status=progress && sync
```

## Troubleshooting

### Trobuleshoot package handling

#### WARNING: The following packages cannot be authenticated

- [](http://jenkins-ci.361315.n4.nabble.com/Problem-installing-Hudson-on-Ubuntu-WARNING-The-following-packages-cannot-be-authenticated-td964213.html)

1. cd /vagrant/repo/binary
1. wget [](http://pkg.jenkins-ci.org/debian/binary/Release.gpg)
1. wget [](http://pkg.jenkins-ci.org/debian/binary/Release)
1. apt-get update
1. dpkg-scanpackages . /dev/null > Packages

#### W: Failed to fetch file:/vagrant/repo/binary/Packages Hash Sum mismatch

1. cd /vagrant/repo/binary
1. wget [](http://pkg.jenkins-ci.org/debian/binary/Packages.gz)
1. apt-get update
   E: Some index files failed to download. They have been ignored, or old ones used instead.

#### Errors were encountered while processing: openmpi-bin

After update from 20.04 to 21.04

```text
sudo apt-get purge --auto-remove openmpi-bin
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages will be REMOVED:
  libevent-core-2.1-7* libevent-pthreads-2.1-7* libfabric1* libhwloc-plugins* libhwloc15* libopenmpi3* libpmix2* libpsm-infinipath1* libpsm2-2* libucx0* libxnvctrl0*
  openmpi-bin* openmpi-common*
0 upgraded, 0 newly installed, 13 to remove and 1 not upgraded.
1 not fully installed or removed.
After this operation, 18.6 MB disk space will be freed.
Do you want to continue? [Y/n] y
(Reading database ... 376328 files and directories currently installed.)
Removing openmpi-bin (4.1.0-7ubuntu2) ...
update-alternatives: error: /var/lib/dpkg/alternatives/mpi corrupt: slave link same as main link /usr/bin/mpicc
dpkg: error processing package openmpi-bin (--remove):
 installed openmpi-bin package pre-removal script subprocess returned error exit status 2
dpkg: too many errors, stopping
Errors were encountered while processing:
 openmpi-bin
Processing was halted because there were too many errors.
```

Fix:

See: [](https://stackoverflow.com/questions/62464085/openmpi-bin-error-after-update-kubuntu-18-04-to-20-04)

1. sudo rm /var/lib/dpkg/alternatives/mpi
2. sudo apt-get purge --auto-remove openmpi-bin

#### The following packages have been kept back: dh-python

```text
sudo apt-get --with-new-pkgs upgrade
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Calculating upgrade... Done
The following packages have been kept back:
  dh-python
0 upgraded, 0 newly installed, 0 to remove and 1 not upgraded.
```

See: [](https://askubuntu.com/questions/1351374/i-dont-understand-why-i-cant-update-grade-from-20-10-to-21-04)

Fix: sudo apt-get install --reinstall dh-python

OR

- `apt-cache policy  python3-distupgrade`
  - to see what is holding it back.
  - [Phase updates](https://askubuntu.com/questions/1420969/how-to-force-packages-that-have-been-kept-back-to-be-installed-as-automat)

## Network troubleshooting

### NIC troubleshooting

#### ens192: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000

In a ESXi VM, another VM has connection on the same VM network.

I had to create a new vNIC, delete the other second one and then reboot, then it worked.

## upgrade troubleshooting

### Troubleshoot upgrade from 21.10 to 22.04

#### could run do-release-update because 21.10 was no longer supported

#### Key is stored in legacy trusted.gpg keyring

Fix: [](https://askubuntu.com/questions/1407632/key-is-stored-in-legacy-trusted-gpg-keyring-etc-apt-trusted-gpg)

sudo apt-key export 5044912E | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/dropbox.gpg

the '5044912E' was seen in sudo apt-key list

```text
W: http://linux.dropbox.com/ubuntu/dists/disco/Release.gpg: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
```
