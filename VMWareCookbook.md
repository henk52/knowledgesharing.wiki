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

* https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/vmware-vsphere-cpu-sched-performance-white-paper.pdf
* http://www.electricmonk.org.uk/2014/08/03/understanding-cpu-ready-time-in-vmware-5-x/
* https://www.lynda.com/vSphere-tutorials/Understanding-CPU-Scheduler/499091/516921-4.html
* https://docs.vmware.com/en/VMware-vSphere/5.5/vsphere-esxi-vcenter-server-552-monitoring-performance-guide.pdf

## esxtop


* https://www.altaro.com/vmware/introduction-esxtop-part-1/
* https://communities.vmware.com/docs/DOC-9279 - Interpreting esxtop Statistics
* https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1008205#Analyzing%20esxtop%20columns
* http://www.running-system.com/wp-content/uploads/2012/08/esxtop_english_v11.pdf
* http://www.running-system.com/wp-content/uploads/2015/04/ESXTOP_vSphere6.pdf

Starting esxtop:
* ssh -l root ESXI_IP
* or: login to the console/terminal directly on the physical server.

Information from: https://www.altaro.com/vmware/introduction-esxtop-part-2/

* CPU
    * %RDY- Indicates the percentage of time a VM was ready to run but could not because there wasn’t enough CPU resources available.  Could be due to too many vCPUs, vSMP VMs or a CPU limit enforced on a VM. Threshold: Higher than 10.
    * %SWPWT – Indicates the percentage of time a VM has to wait for the host to swap memory. This could be a sign of overcommitted memory. Threshold: Higher than 5.
    * %MLMTD– Indicates the percentage of time a VM or world was not scheduled because of a limit setting. Unless a limit on a resource pool or VM was purposely configured by design, there shouldn’t be anything higher than 0 in this field. Threshold: Greater than 0.
    * %CSTP – Indicates the percentage of time a VM spends in a ready, co-deschedule state. This field really only applies to virtual machines that are using vSMP and indicates that one vCPU is being used a lot more than the other vCPU allocated to the VM. Threshold: Higher than 3.
* Memory
    * MCTLSZ (MB)– Indicates the amount of physical memory the ESXi Host is reclaiming by balloon driver. Could possibly be a sign of overcommitted memory. Threshold: Greater than 0.
    * ZIP/s (MB/s)– Indicates the amount of memory that is compressed per second on the host. If the host is compressing memory pages it’s an indicator of memory contention issues and is usually due to overcommitted memory. Threshold: greater than 0.
    * UNZIP/s (MB/s) – Indicates the amount of memory that is decompressed per second on the host. Can be a sign of overcommitted memory. Threshold: greater than 0.
    * SWCUR (MB)– Memory that that is being swapped by the VM or resource pool. Points to overcommitted memory. Threshold: greater than 0.
    * CACHEUSD (MB)– Amount of memory being compressed by the ESXi host. Could be an indication of overcommitted memory. Threshold: greater than 0.
    * SWW/s and SWR/s– Indicates the rate at which the ESXi Host read or writes to the disk from or to swapped memory. Possible cause would be overcommitted memory. Threshold: greater than 0.
* Network
    * %DRPTX – Dropped packages transmitted. Higher values than 0 could be a sign of high network utilization. Threshold: greater than 0.
    * %DRPRX – Dropped packages received. Higher values than 0 could be a sign of high network utilization. Threshold: greater than 0.
    * Used-by and Team-PNIC– These two fields are very useful to distinguishing which physical NIC a VM is using.
* Disk
    * DAVG/cmd – Indicates the average device Latency per command at the device driver level. High values point to storage performance issues. Threshold: Over 25
    * ABRTS/s – Commands aborted per second. Aborts are issued from the guest OS when storage stops responding. The Windows OS has a default time out of 60 seconds. Possible cause could be an issue with the storage fabrics or array. Threshold: Anything over 0
    * KAVG/cmd– Average VMKernel latency per command. A high value indicates I/O is being throttled between guest OS and storage, best bet is to check with vendor for performance tuning options or an updated firmware release. Threshold Over 2
    * GAVG/cmd– Average guest operating system latency per command. This value is calculated by the sum of the DAVG and KAVG. Threshold: Over 25
    * Resets/s– Command reset’s per second. A reset command get issued when the operation fails to reach the target. Threshold: Anything over 0


# Troubleshooting
## troubleshooting ovftool

### troubleshooting ovftool upload problems

####
* https://lukebarklimore.wordpress.com/2012/10/25/esxi-5-1-fixing-failed-to-deploy-ovf-package-the-task-was-canceled-by-a-user/

1. tar -xf my.ova
1. rm my.mf
1. vi my.ovf
    *     change: vmware.cdrom.iso to vmware.cdrom.atapi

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
