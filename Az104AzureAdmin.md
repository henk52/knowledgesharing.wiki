# AZ-104 Azure Admin

* https://docs.microsoft.com/en-us/learn/modules/intro-to-azure-virtual-machines/2-compile-a-checklist-for-creating-a-vm

## Network

* VNet
* subnets
  * Azure reserves the first four addresses and the last address in each subnet for its use.
  * By default, there is no security boundary between subnets
* NSG
* separate subnets addresses so they can be connected together, e.g. with on-prem

## VMs

take an inventory:

* What does the server communicate with?
* Which ports are open?
* Which OS is used?
* How much disk space is in use?
* What kind of data does this use? Are there restrictions (legal or otherwise) with not having it on-premises?
* What sort of CPU, memory, and disk I/O load does the server have? Is there burst traffic to account for?

#### Naming the VM

You can specify a name of up to:

* 15 characters on a Windows VM 
* 64 characters on a Linux VM.

A good convention is to include the following information in the name:

| Element     | Example  | Notes |
| ----------- | -------- | ----- |
| Environment |	dev, prod, QA |	Identifies the environment for the resource |
| Location    | uw (US West), ue (US East) | Identifies the region into which the resource is deployed |
| Instance    | 01, 02 | For resources that have more than one named instance (web servers, etc.) |
| Product or Service |	service | Identifies the product, application, or service that the resource supports |
| Role |	sql, web, messaging | Identifies the role of the associated resource |

For example, devusc-webvm01 might represent the first development web server hosted in the US South Central location.

#### VM Location

* place your VMs as close as possible to your users to improve performance and to meet any legal, compliance, or tax requirements.
* the location can limit your available options.
  *  Each region has different hardware available and some configurations are not available in all regions. * there are price differences between locations.

