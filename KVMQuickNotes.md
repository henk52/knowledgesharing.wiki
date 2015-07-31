# Introduction

## References 

  * https://fedoraproject.org/wiki/Getting_started_with_virtualization?rd=Virtualization_Quick_Start
  * http://virt-tools.org/learning/install-with-command-line/
  * http://www.linux-kvm.org/page/HOWTO
  * http://wiki.gentoo.org/wiki/QEMU
  * http://opennebula.org
  * https://www.centos.org/docs/5/html/5.2/Virtualization/chap-Virtualization-Managing_guests_with_virsh.html#form-Virtualization-Managing_guests_with_virsh-Configuring_an_XML_dump_
  * http://www.linuxquestions.org/questions/blog/druuna-60084/rhel-local-dvd-repo-35469/
  * http://www.cyberciti.biz/faq/centos-rhel-linux-kvm-virtulization-tutorial/
  * https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Virtualization_Deployment_and_Administration_Guide/sect-Guest_virtual_machine_disk_access_with_offline_tools-Using_virt_sysprep.html
  * http://www.ducea.com/2011/07/06/howto-improve-io-performance-for-kvm-guests/
  * https://www.kernel.org/doc/Documentation/virtual/kvm/api.txt
  * http://wiki.mikrotik.com/wiki/Manual:KVM#Configuring_a_virtual_network
  * https://help.ubuntu.com/community/KVM/CreateGuests
  * http://cloudstack-installation.readthedocs.org/en/latest/qig.html
  * http://www.linux-kvm.org/page/Documents
  * http://docs.slackware.com/howtos:general_admin:kvm_libvirt
  * http://www.linux4beginners.info/node/xen-LVM-PVM-install
  * https://tweak4u.wordpress.com/virtulization/
  * http://dachary.org/?p=1318 - OpenStack nested virtual machines
  * https://blog.codecentric.de/en/2012/02/automated-virtual-test-environments-with-vagrant-and-puppet/
  * http://jensd.be/?p=207 - Install and use CentOS 7 or RHEL 7 as KVM virtualisation host
  * https://wiki.inf.ed.ac.uk/DICE/SimpleKVMHost
  * http://wordeology.com/computer/complete-guide-to-setting-up-an-openstack-development-environment-devstack-in-kvm-with-kvm-in-kvm-for-guests.html
  * http://support.c2c.com/2014/05/21/howto-migrate-repositories-from-cloud-storage-to-local-storage/


  * Virtual routers
    * http://hackstack.org/x/blog/2014/08/17/openwrt-images-for-openstack/
    * Quagga

  * Libvirt API
    * http://search.cpan.org/dist/Sys-Virt/lib/Sys/Virt.pm

  * virt-clone
    * http://serverfault.com/questions/590078/how-to-clone-a-vm-on-lvm-to-another-in-kvm
    * http://www.dedoimedo.com/computers/kvm-clone.html
    * http://www.greenhills.co.uk/2013/03/24/cloning-vms-with-kvm.html
    * http://stackoverflow.com/questions/12386398/does-libvirt-support-clone-qcow2-with-copy-on-write


  * Virtual nesting
    * http://kashyapc.com/2012/01/14/nested-virtualization-with-kvm-intel/

  * vSwitch
    * http://blog.scottlowe.org/2015/02/17/vagrant-box-ovs/


  * Quemu
    * https://www.packer.io/docs/builders/qemu.html
 
  * LXC
    * https://wiki.deimos.fr/LXC_:_Install_and_configure_the_Linux_Containers

  * Console
    * http://serverfault.com/questions/257962/kvm-guest-installed-from-console-but-how-to-get-to-the-guests-console
    * http://serverfault.com/questions/322374/kickstart-virtual-console-no-shell-prompt-at-alt-f2

  * Network
    * https://forge.puppetlabs.com/thias/libvirt
    * https://help.ubuntu.com/community/KVM/Networking
    * http://www.wagemakers.be/english/doc/linux_kvm_private_virtual_switch
    * http://www.linux-kvm.org/page/Networking
    * http://ubuntuforums.org/showthread.php?t=2244446
    * http://www.dedoimedo.com/computers/kvm-bridged.html
    * http://packetlife.net/blog/2008/sep/24/169-254-0-0-addresses-explained/
    * http://en.wikipedia.org/wiki/Link-local_address
    * http://en.wikipedia.org/wiki/Zero-configuration_networking
    * http://en.wikipedia.org/wiki/Private_network

  * Cloud
    * http://en.wikipedia.org/wiki/Amazon_Elastic_Compute_Cloud

  * Puppet
    * http://joejulian.name/blog/how-i-do-vm-management-using-puppet-kvm-and-glusterfs-on-rhelcentos/

  * cloud-init
    * http://cloudinit.readthedocs.org/en/latest/topics/examples.html#setup-and-run-puppet
    * http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html
    * http://cloudinit.readthedocs.org/en/latest/topics/datasources.html - good overview of how it works with some sort of web server on the 169 net.
    * https://coreos.com/docs/sdk-distributors/distributors/notes-for-distributors/
    * http://www.projectatomic.io/blog/2014/10/getting-started-with-cloud-init/ - example of how to use an ISO for KVM virtual machine configuration.
    * http://cloudinit.readthedocs.org/en/latest/topics/examples.html#yaml-examples - example of cloud-config data.
    * http://people.redhat.com/mskinner/rhug/q3.2014/cloud-init.pdf - very nice overview.
    * https://developer.rackspace.com/blog/using-cloud-init-with-rackspace-cloud/
    * http://johnleach.co.uk/downloads/slides/cloud-init-talk-slides.pdf
    * http://www.scalehorizontally.com/2013/02/24/introduction-to-cloud-init/
    * https://coreos.com/docs/cluster-management/setup/cloudinit-cloud-config/
    * http://stackoverflow.com/questions/23236640/when-is-cloud-init-run-and-how-does-it-find-its-data
    * https://help.ubuntu.com/community/CloudInit
    * https://github.com/coreos/coreos-overlay/blob/master/coreos-base/oem-rackspace/files/cloud-config.yml
    * http://docs.openstack.org/user-guide/content/user-data-boot-scripts-and-cloud-init.html
    * http://www.projectatomic.io/blog/2014/10/getting-started-with-cloud-init/
    * https://help.ubuntu.com/community/CloudInit
    * https://cloudinit.readthedocs.org/en/latest/
    * http://docs.aws.amazon.com/AWSEC2/2007-03-01/DeveloperGuide/AESDG-chapter-instancedata.html
    * http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

    * http://www.chrismoos.com/2014/05/28/coreos-with-cloud-config-on-vmware-esxi
    * https://www.digitalocean.com/community/tutorials/an-introduction-to-cloud-config-scripting
    * https://access.redhat.com/articles/rhel-atomic-cloud-init-faq
    * http://tech.flyclops.com/cloud-init-in-vagrant-with-ubuntu-12-10-and-13-04-340 - Cloud-init with Vagrant
    * https://www.zetta.io/en/help/documentation/documentation/cloud-init-reference/
    * http://brandon.fuller.name/archives/2011/05/02/06.40.57/

    * https://coreos.com/docs/cluster-management/setup/cloudinit-cloud-config/
    * http://stackoverflow.com/questions/23236640/when-is-cloud-init-run-and-how-does-it-find-its-data
    * https://coreos.com/docs/running-coreos/cloud-providers/ec2/

  * AWS
    * http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/RootDeviceStorage.html
    * https://coreos.com/docs/quickstart/

  * Node configuration 
    * https://docs.puppetlabs.com/guides/external_nodes.html
    * http://www.chriscowley.me.uk/blog/2014/01/24/nfs-with-puppet-and-an-enc/


  * Hyperthreading
    * https://forge.puppetlabs.com/jhoblitt/hyperctl

  * Networking
    * Tunelling: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Virtualization_Deployment_and_Administration_Guide/sect-Virtual_Networking-Creating_Tunnels.html#sect-Creating_Tunnels-Creating_Multicast_tunnels

    * http://askubuntu.com/questions/585421/configure-private-network-within-a-ubuntu-14-04-lts-kvm-host
    * http://serverfault.com/questions/589375/proxmox-private-network-between-kvm-and-vz
    * https://jaredkipe.com/blog/programming/general/ubuntu-kvm-4-second-network-interface/
    * http://www.dedoimedo.com/computers/kvm-bridged.html
    * http://www.cyberciti.biz/faq/rhel-linux-kvm-virtualization-bridged-networking-with-libvirt/
    * http://www.linux-kvm.org/page/Networking

    * 
    * 

  * LVM
    * https://rhcelinuxguide.wordpress.com/2006/06/03/create-logical-volume-manager-lvm-partitions-using-kickstart/
    * https://forge.puppetlabs.com/puppetlabs/lvm

  * Quick provisioning
    * http://kashyapc.com/2012/10/04/creating-rapid-thin-provisioned-guests-using-qemu-backing-files/
    * https://kashyapc.fedorapeople.org/virt/thin-provisioinig-demo.txt
    * http://serverfault.com/questions/502995/how-to-create-multiple-clones-of-a-vm-in-kvm-libvirt
    * http://captainkvm.com/2011/11/dont-kickstart-clone/
    * http://www.greenhills.co.uk/2013/03/24/cloning-vms-with-kvm.html
    * https://github.com/lzap/snap-guest


  * OVF
    * http://virtuallyhyper.com/2013/06/migrate-from-libvirt-kvm-to-virtualbox/
    * http://stackoverflow.com/questions/15891515/does-qemu-kvm-support-ovf
    * http://virtuallyhyper.com/2013/06/migrate-from-libvirt-kvm-to-virtualbox/

  * Workflow
    * http://www.greenhills.co.uk/2013/03/24/cloning-vms-with-kvm.html

  * ACPI
    * http://www.linuxquestions.org/questions/linux-software-2/difference-between-noapic-and-acpi%3Doff-kernel-parameters-454675/
    * https://wiki.ubuntu.com/DebuggingACPI
    * http://www.linux-noob.com/forums/index.php?/topic/2601-why-did-acpiht-fix-my-network-problem/
    * https://wiki.ubuntu.com/DebuggingACPI
    * http://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface
    * http://serverfault.com/questions/406338/libvirt-cant-shutdown-or-reboot-virtual-guest

  * Kernel configuration
    * https://www.kernel.org/doc/Documentation/kernel-parameters.txt


  * Performance
    * https://major.io/2014/06/22/performance-benchmarks-kvm-vs-xen/



## Open issues 

  * How do I inject commands into a VM guest that I'm starting up?
    * Possibly have a local vNIC, know the MAC address, code the DHCP server to serve a specific IP address, then based on the IP address, provide the proper install script or pupet /etc/puppet/data/default file.
    * Possibly do a wget based on the primary mac address of the guest-VM, this will be a script which is then run.  The network has to be a local network, that can't get out of the box, for security reasons.
  * How do I create vNICs
  * How do I crate VLANs on the vNICs
  * How do I change the network connections for a guest-vm

## Concepts 

  * Storage: Use LVM
    * primary partition
    * IBE, to switch to during upgrades.
    * /swap
    * The rest in an unused VG.

  * Base images
    * Soft router: Fedora 20
    * m1: RHEL 6.3 - 64bit, with 32bit libs and apps, common for all other images.

# commands 

## Virsh 

  * virsh destroy - stop
  * virsh console - connect to the serial port on the machine
    * Requires that the kernel has been given the extra args: `console=tty0 console=ttyS0,115200`
  * virsh undefine
  * virsh dominfo
  * virsh shutdown
  * virsh autostart 
    * virsh autostart –disable 
  * virsh attach-disk vm1 /dev/sdb vdb --driver qemu --mode shareable
  * virsh detach-disk vm1 vdb

## virt- commands 

  * virt-clone 
    * virt-clone --connect qemu:///system --original baseks --name clone1 --file /var/lib/libvirt/images/clone1.qcow2
    * time virt-clone  --connect qemu:///system --original basecow --name vroute1 --file /virt_images/vroute1.qcow2
       * ~1m10s
    * With LVM: http://askaralikhan.blogspot.dk/2011/07/clone-kvm-with-virt-clone.html
      # virsh vol-clone baseks-1 cloen1 --pool vg_images
        * Took ~ 8 min to clone 10GB
      # virt-clone --connect qemu:///system --original baseks --name clone1 --file /dev/vg_images/cloen1
       * Not this, must be a different way.
       * virsh create clone.xml --paused
    * lvm method
       # time lvcreate --name clone1 --size 20G vg_images
       # time virt-resize --expand vda2 /dev/vg_images/baseks /dev/vg_images/clone1 
         * real	8m10.571s
         * time virt-resize --resize-force vda2=4G /dev/vg_images/baseks /dev/vg_images/clone1b
         * ~4m, there was a block writing error.
      # virsh dumpxml baseks > clone1.xml
      # vi clone1.xml
      # virsh create clone1.xml
  * virt-install
  * virt-sysprep
    * http://libguestfs.org/virt-sysprep.1.html

## brctl 

  * brctl show

  * deleting a bridge
    * ifconfig virbr18 down
    * brctl delbr virbr18
    * See: http://unix.stackexchange.com/questions/62751/cannot-delete-bridge-bridge-br0-is-still-up-cant-delete-it

  
# testing  

  * virt-install --name baseks --memory 768 --disk "pool=vg_images,bus=virtio,size=10" --vcpus 1 --location http://10.1.233.3/images/linux/releases/20/Fedora/x86_64/os --graphics none --extra-args="console=tty0 console=ttyS0,115200 ks=http://10.1.233.3/configs/ks_fedora-20-x86_64_http_kvm_guest.cfg" --network bridge:virbr0
    * QCOW2 version: virt-install --name baseks --memory 768 --disk "pool=qcows,bus=virtio,size=10" --vcpus 1 --location http://10.1.233.3/images/linux/releases/20/Fedora/x86_64/os --graphics none --extra-args="console=tty0 console=ttyS0,115200 ks=http://10.1.233.3/configs/ks_fedora-20-x86_64_http_kvm_guest.cfg" --network bridge:virbr0
  * virt-install --name baseks --memory 768 --disk size=10  --vcpus 1 --location http://10.1.233.3/images/linux/releases/20/Fedora/x86_64/os --graphics none --extra-args="console=tty0 console=ttyS0,115200 ks=http://10.1.233.3/configs/ks_fedora-20-x86_64_http_kvm_guest.cfg" --network bridge:br0
  * virt-install --name baseks --memory 768 --disk size=10  --vcpus 1 --location http://10.1.233.3/images/linux/releases/20/Fedora/x86_64/os --graphics none --extra-args="console=tty0 console=ttyS0,115200 ks=http://10.1.233.3/configs/ks_fedora-20-x86_64_http_kvm_host.cfg" --network bridge:br0
  * virt-install --name base --memory 768 --disk size=10  --vcpus 1 --location http://10.1.233.3/images/linux/releases/18/Fedora/x86_64/os --graphics none --extra-args="console=tty0 console=ttyS0,115200"  --network bridge:br0
    * --extra-args="ks=http://my.server.com/pub/ks.cfg console=tty0 console=ttyS0,115200”


  * virt-install --name=base --memory=768 --vcpus=1 --location=http://10.1.2.3/linux/releases/18/Fedora/x86_64/os --pxe --os-variant=fedora20 --disk size=10 --network=default --paravirt --virt-type=kvm 


# libvirt

* http://blog.scottlowe.org/2013/11/27/linux-containers-via-lxc-and-libvirt/
* https://help.ubuntu.com/lts/serverguide/lxc.html
* https://libvirt.org/drvlxc.html
* https://libvirt.org/uri.html
  * http://libvirt.org/guide/html/Application_Development_Guide-Architecture-Remote_URIs.html
* https://major.io/2015/04/11/run-virsh-and-access-libvirt-as-a-regular-user/

* virsh -c lxc:/// list
  * Will only list containers that was started with libvirt, not containers started with `lxc-start -n somethingelse`

1. sudo apt-get install libvirt-bin
1. virsh -c lxc+ssh://root@HOSTNAME/ list
  * http://libvirt.org/guide/html/Application_Development_Guide-Architecture-Remote_URIs.html

# Cookbook 

## VM Cookbook 

#### Creating a instance based on a base image using qcow2 images 
See: http://stackoverflow.com/questions/12386398/does-libvirt-support-clone-qcow2-with-copy-on-write
http://forums.fedoraforum.org/showthread.php?t=292912

  # qemu-img create -f qcow2 -o backing_file=/virt_images/baseks-1.qcow2 /virt_images/vrouter.qcow2
  # virsh define --file /opt/gas/vrouter.xml

### Domain creation 

#### define a CDROM ISO image in the domain XML file 
  * http://mycfg.net/articles/booting-from-a-cdrom-in-a-kvm-guest-with-libvirt.html
  * http://serverfault.com/questions/373372/how-to-connect-a-cdrom-device-to-a-kvm-qemu-domain-using-command-line-tools
  * https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/5/html/Para-virtualized_Windows_Drivers_Guide/appe-Para-virtualized_Windows_Drivers_Guide-Using_virsh_to_mount_a_CD_ROM_image_on_an_inactive_domain.html
  * http://mycfg.net/articles/booting-from-a-cdrom-in-a-kvm-guest-with-libvirt.html



## Network cookbook 

#### Creating a private network 


  * http://serverfault.com/questions/383208/creating-a-private-network-for-two-vms
  * https://help.ubuntu.com/community/KVM/Networking

I finally tracked down a solution. The following sysctl variables have to be set:
```
net.bridge.bridge-nf-call-arptables = 0,
net.bridge.bridge-nf-call-ip6tables = 0, 
net.bridge.bridge-nf-call-iptables = 0
```
From: https://bugzilla.redhat.com/show_bug.cgi?id=512206

  # Create a virtual bridge.
  # Define the private network and set it to forward to the relevant virtual bridge
  # Configure the domain to use the private network.

## Pools 

### Directory type pools 


#### Create a directory based storage pool 
  # mkdir /virt_images
  # virsh pool-define-as --name qcows --type dir --target /virt_images
  # virsh pool-autostart qcows
  # virsh pool-start qcows
  # virsh pool-list


### LVM Pools 

#### Create lvm pool 
See: http://tjjr.fi/log/libvirt-kvm-lvm/

  * vg_images: The name of the Volume group: `vgdisplay`
    * Create using: `vgcreate vg_images`

```
# virsh pool-define-as --name vg_images --type logical --source-format lvm2 --target /dev/vg_images
# virsh pool-autostart vg_images
# virsh pool-start vg_images
# virsh pool-list
```

Possible errors:
  * Pool vg_images defined
    * 'vg_images' already exists.


### LVM volumes 

   * virsh vol-info --vol baseks-1 --pool vg_images
   * virsh vol-clone baseks-1 cloen1 --pool vg_images

## VM config 

#### run a script at startup 
See: http://www.linuxquestions.org/questions/fedora-35/fedora-17-systemd-how-to-get-a-startup-script-to-execute-4175520648/

```
[Unit]
Description=Startup
After=syslog.target
After=network.target

[Service]
Type=forking
User=root
Group=root
ExecStart=/root/startup.sh
TimeoutSec=300

[Install]
WantedBy=multi-user.target
```

#### Enabling hyper threading 
See: http://arstechnica.com/civis/viewtopic.php?f=16&t=1245161

`acpi=ht` i needed.

This should be simple enough with Grub2. You don't want to modify /boot/grub/grub.conf ever, and you never want Puppet trying to install a configuration that the OS may overwrite, leading to inconsistent states. 

You should be able to simply add your modifications to /etc/default/grub on the GRUB_CMDLINE_LINUX line. 

Then execute `/sbin/grub2-mkconfig -o /boot/grub2/grub.cfg`

If you want to get fancy, add an exec resource that is only refreshed when your file resource updates /etc/default/grub to run grub2-mkconfig. Otherwise, your cmdline changes won't take effect until the next kernel update, which runs grub2-mkconfig. 


## Post boot configuration 


  * http://daniel.haxx.se/docs/curl-vs-wget.html - wget or curl
    * If using curl, have a manifest file, that describes what to get?
    * Probably just use wget to get the recursive thing going.

## cloud-init 

#### user-data 
See also:
  * https://coreos.com/docs/cluster-management/setup/cloudinit-cloud-config/
  * https://coreos.com/docs/cluster-management/setup/cloudinit-cloud-config/
  * https://www.digitalocean.com/community/tutorials/how-to-use-cloud-config-for-your-initial-server-setup

```
#cloud-config
users:
  - name: vagrant
    gecos: generic administration.
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: adm,wheel,systemd-journal
    lock-passwd: true
    chpasswd: { expire: False }
    ssh_pwauth: True
    ssh_authorized_keys:
      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC1YDp28djnVCnpULIepAlHhlfiwO94V5Kaxe3yfjp+2vZhVHNDddnZlRDrn+dc9BIzYrddCnc59JhVDo/SY76Ba8g+/BTr7bKxN0Ak6HxlhH4t1Mfh7bFaUjqZIBcYqkc28sle5rZ4qXIzjvh4R4NLWaKtuFbFtXte7Gp9PfWkGnZZ3bZsNl/3XMPyYB97BAfF9DknoR6D500zhaE16bHqKOt72NRGm2xyPj2mfbA3K6my3IocZeUNFyjBFPWIotdogtgqovKtncBnbcA6+ivaEPu4YZF8yB7pYuiufQIPl79Wdi8QYweMwg3hf3NNa75usilTA7l53cBW4xuj3vVN root@localhost.localdomain

write_files:
  - path: /etc/puppet/data/global.yaml
    permissions: 0644
    owner: root
    encoding: gzip+base64
    content: |
      H4sICC1L8lQAA2dsb2JhbC55YW1sAI3MTQqAIBQE4L2neBdQ9JkbLyNiVhK+oqTz978TajEwDMPHOWcUS5ioS71lABulQPlsAEd15HO0EMugrinNzrftYkFJgQK1Fmia+xxL9utoAY0Rb+QjHn5RFRSrqPqPYgXVVRS/ULYDOj115wwBAAA=
```


## Testing 

### storage testing 

#### qcow test 

  # lvcreate --name storage --size 30G vg_images
  # mkfs.ext4 /dev/vg_images/storage
  # mkdir /virt_images
  # mount /dev/vg_images/storage /virt_images
  # virsh pool-define-as --name qcows --type dir --target /virt_images
  # virsh pool-autostart qcows
  # virsh pool-start qcows
  # virsh pool-list
  # virt-install --name basecow --memory 768 --disk "pool=qcows,size=10" --vcpus 1 --location http://10.1.233.3/images/linux/releases/20/Fedora/x86_64/os --graphics none --extra-args="acpi=on console=tty0 console=ttyS0,115200 ks=http://10.1.233.3/configs/ks_fedora-20-x86_64_http_kvm_guest.cfg" --network bridge:virbr0 


## Converting images 

### Convert from VMDK to QCOW2 

# time qemu-img convert -O qcow2 junos-vsrx-12.1X47-D20.7-domestic-disk1.vmdk junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2.3
# time qemu-img convert -f qcow2 -O qcow2 -o compat=0.10 junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2.3 junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2



http://blog.wikichoon.com/2014/12/virt-manager-10-creates-qcow2-images.html
```
Error starting domain: internal error process exited while connecting to monitor: qemu-kvm: -drive file=/opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2,if=none,id=drive-virtio-disk0,format=qcow2,cache=none: 'drive-virtio-disk0' uses a qcow2 feature which is not supported by this qemu version: QCOW version 3
qemu-kvm: -drive file=/opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2,if=none,id=drive-virtio-disk0,format=qcow2,cache=none: could not open disk image /opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2: Operation not supported


Traceback (most recent call last):
  File "/usr/share/virt-manager/virtManager/asyncjob.py", line 44, in cb_wrapper
    callback(asyncjob, *args, **kwargs)
  File "/usr/share/virt-manager/virtManager/asyncjob.py", line 65, in tmpcb
    callback(*args, **kwargs)
  File "/usr/share/virt-manager/virtManager/domain.py", line 1063, in startup
    self._backend.create()
  File "/usr/lib64/python2.6/site-packages/libvirt.py", line 620, in create
    if ret == -1: raise libvirtError ('virDomainCreate() failed', dom=self)
libvirtError: internal error process exited while connecting to monitor: qemu-kvm: -drive file=/opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2,if=none,id=drive-virtio-disk0,format=qcow2,cache=none: 'drive-virtio-disk0' uses a qcow2 feature which is not supported by this qemu version: QCOW version 3
qemu-kvm: -drive file=/opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2,if=none,id=drive-virtio-disk0,format=qcow2,cache=none: could not open disk image /opt/zones/disks/junos-vsrx-12.1X47-D20.7-domestic-disk1.qcow2: Operation not supported
```

# Troubleshooting 


## cloud-init 

#### cloud-init takes 500 seconds to start 

Removing a file, that was 19MB before Base64 encryption, fixed the issue.

```
Starting cloud-init: /usr/lib/python2.6/site-packages/cloudinit/url_helper.py:45: UserWarning: Module backports was already imported from /usr/lib64/python2.6/site-packages/backports/__init__.pyc, but /usr/lib/python2.6/site-packages is being added to sys.path
  import pkg_resources
Cloud-init v. 0.7.5 running 'init' at Mon, 06 Apr 2015 22:26:08 +0000. Up 255.98 seconds.
...
Starting cloud-init: /usr/lib/python2.6/site-packages/cloudinit/url_helper.py:45: UserWarning: Module backports was already imported from /usr/lib64/python2.6/site-packages/backports/__init__.pyc, but /usr/lib/python2.6/site-packages is being added to sys.path
  import pkg_resources
Cloud-init v. 0.7.5 running 'modules:config' at Mon, 06 Apr 2015 22:26:52 +0000. Up 299.88 seconds.
Starting cloud-init: /usr/lib/python2.6/site-packages/cloudinit/url_helper.py:45: UserWarning: Module backports was already imported from /usr/lib64/python2.6/site-packages/backports/__init__.pyc, but /usr/lib/python2.6/site-packages is being added to sys.path
  import pkg_resources

Starting cloud-init: /usr/lib/python2.6/site-packages/cloudinit/url_helper.py:45: UserWarning: Module backports was already imported from /usr/lib64/python2.6/site-packages/backports/__init__.pyc, but /usr/lib/python2.6/site-packages is being added to sys.path
  import pkg_resources
Cloud-init v. 0.7.5 running 'modules:final' at Mon, 06 Apr 2015 22:29:03 +0000. Up 431.07 seconds.
```

## Virtual devices 

#### first NIC is eth1, not eth0 
  * http://ubuntuforums.org/showthread.php?t=1548254
  * http://www.sysarchitects.com/em1_to_eth0

Fixed it:
  * `rm /etc/udev/rules.d/70-persistent-net.rules`

## Virtual networks 


#### Error starting domain: internal error: network 'alpha' uses a direct mode, but has no forward dev and no interface pool 

A forwarding  bridge must be specified as well.

```
Error starting domain: internal error: network 'alpha' uses a direct mode, but has no forward dev and no interface pool
```

## VM creation 

#### ERROR    Error validating install location: Opening URL 

The HTTP server had not enabled directory listing.
E.g. for lighttpd: 
  * `dir-listing.activate = "enable"`
  * /etc/lighttpd/conf.d/dirlisting.conf

```
# virt-install --name rhel63_x86_64 --memory 768 --disk "pool=qcows,bus=virtio,size=10" --vcpus 1 --location http://169.254.0.3/images/rhel_63_x86_64 --graphics none --extra-args="acpi=on console=tty0 console=ttyS0,115200 ks=http://169.254.0.3/configs/ks_rhel-63-x86_64_http_kvm_guest.cfg" --network bridge:virbrconf
ERROR    Error validating install location: Opening URL http://169.254.0.3/images/rhel_63_x86_64 failed.
```

#### guest VM doesn't power down after finished KS 
See: http://forum.proxmox.com/threads/6688-Shutdown-on-KVM-Ubuntu-guests-doesn-t-complete

acpid

#### ERROR    Host does not support virtualization type 'xen'  

`--paravirt` is the offending parameter.

This got a bit further:
```
virt-install --name base --memory 768 --disk size=10  --vcpus 1 --location http://10.1.2.3/images/linux/releases/18/Fedora/x86_64/os
WARNING  No 'console' seen in --extra-args, a 'console=ttyS0' kernel argument is likely required to see text install output from the guest.

Starting install...
Retrieving file .treeinfo...                                                                                                                                                                                                           | 2.2 kB  00:00:00 !!! 
Retrieving file vmlinuz...                                                                                                                                                                                                             | 9.3 MB  00:00:00 !!! 
Retrieving file initrd.img...                                                                                                                                                                                                          |  53 MB  00:00:02 !!! 
Allocating 'base-2.qcow2'                                                                                                                                                                                                              |  10 GB  00:00:00     
ERROR    internal error: Network 'default' is not active.
Domain installation does not appear to have been successful.
If it was, you can restart your domain by running:
  virsh --connect qemu:///system start base
otherwise, please restart your installation.
```



See also: http://www.linuxquestions.org/questions/linux-virtualization-and-cloud-90/virt-install-error-host-does-not-support-any-virtualization-options-4175483456/page2.html


```
# virt-install --name base --memory 768 --vcpus 1 --location http://10.1.2.3/linux/releases/18/Fedora/x86_64/os --pxe --os-variant fedora20 --disk size=10 --network default --paravirt --virt-type kvm 
ERROR    Host does not support virtualization type 'xen' 
[root@localhost kvm-host]# virt-install --name base --memory 768 --vcpus 1 --location http://10.1.2.3/linux/releases/18/Fedora/x86_64/os  --os-variant fedora20 --disk size=10 --network default --paravirt --virt-type kvm 
ERROR    Host does not support virtualization type 'xen' 
[root@localhost kvm-host]# virt-install --prompt
WARNING  --prompt mode is no longer supported.
ERROR    
--name is required
--memory amount in MB is required
--disk storage must be specified (override with --nodisks)
An install method must be specified
(--location URL, --cdrom CD/ISO, --pxe, --import, --boot hd|cdrom|...)
[root@localhost kvm-host]# virt-install --name base --memory 768 --disk size=10 --pxe
WARNING  The guest's network configuration does not support PXE

Starting install...
Allocating 'base.qcow2'                                                                                                                                                                                                                |  10 GB  00:00:00     
ERROR    internal error: Network 'default' is not active.
Domain installation does not appear to have been successful.
If it was, you can restart your domain by running:
  virsh --connect qemu:///system start base
otherwise, please restart your installation.
```