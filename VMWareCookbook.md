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
    * Please note that on, some?, Linux the /tmp directory is a special mount when run via vmrun...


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

#### Instantiating an OVF on an ESXi server
  ovftool --name=ESXI_NAME_OF_VM  --datastore=ESXI_STORAGE --net:cp1=ESXI_NETWORK_A --net:cp2=ESXI_NETWORK_B  --net:znm0=ESXI_NETWORK_C  /export/ocs/release/ZC-Astro-07.16.00.55-01/ZC-Astro-07.16.00.55-01/ZC-Astro-07.16.00.55-01.ovf vi://root:ESXI_ROOT_PASSWORD@ESXI_IP

* ESXI_ROOT_PASSWORD: Please note that special char like '!' and '*' etc must be provided as Hex numbers prepended by '%': 
  * E.g. '!' is "%21"
* ESXI_NAME_OF_VM: Name shown in vSphere and lists, not the hostname in the guest.

### Converting KVM image to ESXi

#### Converting qcow2 to vmdk and import it

* https://nowhere.dk/articles/moving-virtual-machines-from-kvm-to-esxi-6-0


1. 

# Performance analysis

## esxtop


* https://www.altaro.com/vmware/introduction-esxtop-part-1/

Starting esxtop:
* ssh -l root ESXI_IP
* or: login to the console/terminal directly on the physical server.


# Troubleshooting
## troubleshooting ovftool
### troubleshooting ovftool upload problems

#### Error: Invalid target disk adapter type: pvscsi

####  - Invalid VM configuration. Reason: 'Incompatible device backing specified for device '7'.' for property 'virtualDevice.backing'

On the same freaking host that the OVF was pulled from...

https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2128084
To remove the Serial Port Section:

1. Navigate to the location of the OVF template.
2. Create a backup of the templatename.ovf and templatename.mf files.
3. Open the templatename.ovf file using a text editor.
4.  Locate and remove the Serial Port section and save the templatename.ovf file. The Serial Port section looks similar to:

    <Item ovf:required="false">
            <rasd:AutomaticAllocation>true</rasd:AutomaticAllocation>
            <rasd:ElementName>Serial port 1</rasd:ElementName>
            <rasd:InstanceID>12</rasd:InstanceID>
            <rasd:ResourceSubType>vmware.serialport.device</rasd:ResourceSubType>
            <rasd:ResourceType>21</rasd:ResourceType>
            <vmw:Config ovf:required="false" vmw:key="yieldOnPoll" vmw:value="true" />
          </Item>
5.    Open the templatename.mf file using a text editor.
6.  Locate the row that contains the SHA1 hash of templatename.ovf and remove this line.
7.  Save the templatename.mf file.
8.  Redeploy the virtual machine using the modified templatename.ovf.
