# Introduction

## References
* VIX
    * https://blogs.vmware.com/vix/2008/12/managing-vm-guests-using-vmrun.html
    * https://www.vmware.com/support/developer/vix-api/
    * https://www.vmware.com/support/developer/vix-api/vix115_reference/

Clone VM in vSphere: https://www.youtube.com/watch?v=Bu0XLOA07yU


# vmrun

* vmrun -T server -h IP_ADDR -u root -p ROOT_PW list
    * list all apps
* vmrun -T server -h IP_ADDR -u root -p ROOT_PW -gu GUEST_ROOT -gp GUEST_ROOT_PW runProgramInGuest "[DATASTORAGE] SOMETHING.vmx" /test_run.sh


fin
# vmtool

## installation
1. download
2. TERM=DUMB sh /VMware-ovftool-4.2.0-4586971-lin.x86_64.bundle  --required --eulas-agreed --console

Extracting VMware Installer...done.
Installing VMware Installer 2.1.0
Copying files...
Configuring...
Installing VMware OVF Tool component for Linux 4.2.0
Copying files...
Configuring...
Installation was successful.

### Converting KVM image to ESXi

#### Converting qcow2 to vmdk and import it

* https://nowhere.dk/articles/moving-virtual-machines-from-kvm-to-esxi-6-0


1. 

# Troubleshooting
## troubleshooting ovftool
### troubleshooting ovftool upload problems

#### Error: Invalid target disk adapter type: pvscsi

####  - Invalid VM configuration. Reason: 'Incompatible device backing specified for device '7'.' for property 'virtualDevice.backing'

On the same freaking host that the OVF was pulled from...
