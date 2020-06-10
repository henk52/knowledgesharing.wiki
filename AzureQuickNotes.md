# Azure quick notes

## Introduction

### References

* https://docs.microsoft.com/en-us/learn/azure/
* https://microsoftcloudworkshop.com/
* https://www.aksworkshop.io/
* https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/build/gradle?view=azure-devops - List of modules available
* Azure CLI
  * https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli?view=azure-cli-latest
* Azure built in variables:
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml
* Resource manager: 
  * https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview
  * https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-keyvault-parameter
  * https://docs.microsoft.com/en-us/azure/azure-resource-manager/template-best-practices
  * https://docs.microsoft.com/bs-latn-ba/azure/machine-learning/service/how-to-create-workspace-template?view=azurekeyvaultwebkey-2.0.4
  * https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-register-provider-errors
  * https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-deploy-cli
* Key vault: 
  * https://docs.microsoft.com/en-us/azure/key-vault/quick-create-cli
  * https://docs.microsoft.com/en-us/azure/data-factory/store-credentials-in-key-vault
  * https://docs.microsoft.com/bs-latn-ba/azure/machine-learning/service/how-to-create-workspace-template?view=azurekeyvaultwebkey-2.0.4
* pipelines
  * Troubleshooting: https://docs.microsoft.com/en-us/azure/devops/pipelines/troubleshooting?view=azure-devops
  * CLI task: https://docs.microsoft.com/bs-latn-ba/azure/machine-learning/service/how-to-create-workspace-template?view=azurekeyvaultwebkey-2.0.4
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands?view=azure-devops&tabs=bash
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch
  * Azure Key Vault task: https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/deploy/azure-key-vault?view=azure-devops
  * YAML schema reference: https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema?view=azure-devops&tabs=schema#checkout
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/deploy/kubernetes?view=azure-devops
  * https://docs.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml

* PostGreSQL
  * https://docs.microsoft.com/en-us/azure/postgresql/concepts-ssl-connection-security
  * https://docs.microsoft.com/en-us/azure/postgresql/tutorial-design-database-using-azure-cli
  * https://www.postgresql.org/docs/11/sql-commands.html
  * https://docs.microsoft.com/en-us/cli/azure/postgres/server?view=azure-cli-latest#az-postgres-server-wait
  * https://docs.microsoft.com/en-us/azure/postgresql/howto-restore-server-cli
  * https://docs.microsoft.com/en-us/azure/postgresql/concepts-firewall-rules
  * https://docs.microsoft.com/en-us/azure/postgresql/howto-manage-firewall-using-portal

* Powershell
  * https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-linux?view=powershell-7

* Azure training 
  * https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE2PjDI
  * Certificates path to deveops
    * 73h - AZ-103: Microsoft Azure Administrator - https://docs.microsoft.com/en-us/learn/certifications/exams/az-103?WT.mc_id=certposter_poster-wwl
      * 11h - https://docs.microsoft.com/en-us/learn/paths/administer-infrastructure-resources-in-azure/
      * 6h - https://docs.microsoft.com/en-us/learn/paths/architect-storage-infrastructure/
      * 9h - https://docs.microsoft.com/en-us/learn/paths/architect-network-infrastructure/
      * 4h - https://docs.microsoft.com/en-us/learn/paths/architect-infrastructure-operations/
      * 7h - https://docs.microsoft.com/en-us/learn/paths/architect-compute-infrastructure/
      * 7h - https://docs.microsoft.com/en-us/learn/paths/architect-migration-bcdr/
      * 5h - https://docs.microsoft.com/en-us/learn/paths/manage-resources-in-azure/
      * 6h - https://docs.microsoft.com/en-us/learn/paths/manage-identity-and-access/
      * 7h - https://docs.microsoft.com/en-us/learn/paths/manage-security-operations/
      * 5h - https://docs.microsoft.com/en-us/learn/paths/implement-resource-mgmt-security/
      * 5h - https://docs.microsoft.com/en-us/learn/paths/administer-containers-in-azure/
      * h - 
    * AZ-204: Developing Solutions for Microsoft Azure - https://docs.microsoft.com/en-us/learn/certifications/exams/az-204?WT.mc_id=certposter_poster-wwl
    * 26h - AZ-400: Microsoft Azure DevOps Solutions - https://docs.microsoft.com/en-us/learn/certifications/exams/az-400?WT.mc_id=certposter_poster-wwl
      * 2h - https://docs.microsoft.com/en-us/learn/paths/evolve-your-devops-practices/
      * 9h - https://docs.microsoft.com/en-us/learn/paths/build-applications-with-azure-devops/
      * 7h - https://docs.microsoft.com/en-us/learn/paths/deploy-applications-with-azure-devops/
      * 4h - https://docs.microsoft.com/en-us/learn/paths/automate-deployments-azure-devops/
      * 2h - https://docs.microsoft.com/en-us/learn/paths/capture-feedback-monitoring/
    * 36h - AZ-500: Microsoft Azure Security Technologies - https://docs.microsoft.com/en-us/learn/certifications/exams/az-500?WT.mc_id=certposter_poster-wwl
      * 6h - https://docs.microsoft.com/en-us/learn/paths/secure-your-cloud-apps/
      * 5h - https://docs.microsoft.com/en-us/learn/paths/implement-resource-mgmt-security/
      * 6h - https://docs.microsoft.com/en-us/learn/paths/implement-network-security/
      * 6h - https://docs.microsoft.com/en-us/learn/paths/implement-host-security/
      * 6h - https://docs.microsoft.com/en-us/learn/paths/manage-identity-and-access/
      * 7h - https://docs.microsoft.com/en-us/learn/paths/manage-security-operations/
    * AZ-300: Microsoft Azure Architect Technologies - https://docs.microsoft.com/en-us/learn/certifications/exams/az-300?WT.mc_id=certposter_poster-wwl
      * Will become AZ-303
    * AZ-301: Microsoft Azure Architect Design - https://docs.microsoft.com/en-us/learn/certifications/exams/az-301?WT.mc_id=certposter_poster-wwl
      * Will become AZ-304

  * on linked in: https://www.linkedin.com/learning/microsoft-azure-architecting-azure-infrastructure/define-dns-and-dhcp
  * https://docs.microsoft.com/en-us/learn/browse/?products=azure
  * https://docs.microsoft.com/en-us/learn/modules/host-build-agent/
  * https://azuredevopslabs.com/labs/vstsextend/azurekeyvault/
  * https://docs.microsoft.com/en-us/learn/modules/host-build-agent/
  * https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent

* az account list --output table
  * https://docs.microsoft.com/en-us/cli/azure/manage-azure-subscriptions-azure-cli?view=azure-cli-latest

### Vocabulary

* ACL - Access Control List
* Availability sets - spread accrous fault domains.
* BGP - ?
* ExpressRoutes - 
* Fault domain - Servers that share networking and power resources(e.g. a rack)
* GRS - Geo-Redundant Storage. Data is replicated to another region.
* IAC - Infrastructure as code.
* LRS - Locally Redundant Storage. Three copies within the region.
* Managed Disks - Placed in different storage domains.
* NSG - Network Security Groups
  * Max 100 NSG allowed, per region, per subscription
  * Max 200 rules per NSG
  * You must not apply to:
    * VPN Gateways
    * ExpressRoute subnet
* SLA - Service level agreement
* UDR - User Defined Routes
  * Basically a table with your configured routes in it.
  * Must not have virtual appliance in the same subnet where the traffic originates
  * Must Enable IP forwarding on Azure. (Not on the applicance)
  * Must create a separate network for the appliance
  * Only one route table per subnet
  * Affects all virtual machines in the subnet
  * Can assign rout table to multiple subnets
    * max 256 routes per subnet
* Unmanaged disks
  * Keep VMs OS and data disks in the same storage account
  * Create a separate storage account for each VM in an availability set.
* Update domain - Logical group of VMs
  * All VMs in an update domain will be rebooted together.
  * Only one domain is rebooted at a time.
* VPN - Virtual Private Network

### Moving to Azure

#### Planning

* Network
* Storage
* Workloads
  * Domain controllers
  * DNS servers
  * Line of business applications
  * Remote Desktop Services
  * Most Windows Server operating system and roles
* High availability
* Backups
* Considerations
  * Cost of virtual machines
  * VMs still require update/patches
  * Right size of virtual machines
  * Egress charges(data going out of Azure)
  * Bandwidth restrictions
  * Backups

  See also: https://www.linkedin.com/learning/azure-administration-deploy-and-manage-virtual-machines/availability-set-overview

#### Best practices

* Disks and storage
  * Understand the limitations ot the VM, including disk limits
  * Add a data disk
  * ?Install apps on the data disk
  * Virtual machine scaling (I dont understand what this is)
  * encrypt storage
* VM Availability
  * Use availability
  * Backup
  * Monitor VMs
    * performance issue
* General
  * Use secure passwords
  * Stop the VM from the portal, not the VM.
    * This ensures that it is dealocated and thus not billed
  * Autoscaling requires availability set
  * Implement NSG for VMs exposed to the internet
  * Harden the VM
  * Lock down the VM
  * Patch the VM

### High availability

* Availability sets
  * no resource shares the same physical component
* Availabililty zones
* Azure region
* Azure vm scale sets
  * Not HA on itself.

#### HA for VMs

MS SLA for VMs

* for VMs with 2+ instances in 2+ Availability Zones, in the same region, at least one VM will be available 99.99% of the time
* for VMs with 2+ instances in the same Availability set, at least one VM will be available 99.95% of the time
* For VMs with 1 instance, using premium storage for all OS and data disks VM connectivity is at least 99.9%

## Networking

#### DNS

* Azure provided DNS
  * https://www.linkedin.com/learning/microsoft-azure-architecting-azure-infrastructure/define-dns-and-dhcp?u=2203402
* Bringing your own DNS

### Azure Gateways

* ExpressRoute
* VPN gateway
  * Site to site
  * Point to site
* VNet to VNet
* Peering(gw not required)

Limits:

* VNets/subscription: 50(default)/500(max)
* Subnets/VNet: 1000/*
* NSG: 100/400
* NSG rules/NSG: 200/500

Subnets:

* Loose 5 ip addresses to Azure
  * Subnet addr
  * multicast
  * three for internal (Azure) use.
* You need to delete and recreate subnets that are undersized.
* Virtual appliances and gateways require their own subnet.


#### ExpressRoute

* Dedicated private connection
* Secure
* Reliable
* Fast
* Offered by regional carriers
  * TODO What does this mean?
  * Not available in all regions.
* Not all services can use ExpressRoute
  * Does not support:
    * CDN
    * Visual Studio Team Services load testing
    * Multifactor authentication
    * Traffic Manager

#### VPN

* VNet to On-Premise via a VPN Gateway

* Order of routing:
  * User defined routes
  * BGP routes(Express Routes)
    * Must use force tunneling
  * System routes

If you are using ExpressRoute, you need to use force tunneling via BGP not UDR.

* Basic
* Policy based
  * Site to site only
  * Only one tunnel
* Route based VPN
  * will 

Types:

* Site to site (S2S)
  * IPsex/IKE VPN tunnel
  * 1 VPN gw per virtual network.
  * VPN device is required.
  * Public IP requried
* Multisite Site to Site
  * Single VPN GW
  * All connections share the bandwidth.
  * Route based VPN
* Point to Site (P2S)
  * For Remote users
    * Anyone behind NAT.
  * Secure connection from client using SSTP
  * Does not require a public-facing IP
  * Conciderations
    * Must be on Win7+
    * Server 2008 R2+
    * Requires certificate
      * Self-signed
      * Existing CA solution
* VNet to VNet
  * IPsec/IKE VPN tunnel
  * Used for 
    * connecting sites in different regions
    * networks in different subscriptions
* VNet peering
  * Same region
  * Networks must not have overlapping IPs
  * ARM to classic


### Azure application gateway

Provides:

* Load balancing
  * Only for HTTP, HTTPS and WebSocket.
* SSL Offload
  * GW handles SSL decryption and enpcryption, and sends the traffic as clear(HTTP) to the backends.
* Cookie-Based Session Affinity(aka Sticky-session)
  * Ensures all user requests are sent to the same instance during the session
  * TODO what happens if the backend VM crashes during the session?
* End-to-End SSL
  * EtE encryption
  * Does not support SSL 2.0 nor 3.0(Due to security issues)
  * Support TLSv1.0 etc
  * Requires a certificate.
  * Seems to re-encrypt the traffic between the Application GW and the backend.
* URL-Based Content Routing.
  * Basic rule - round-robin
  * Path-based rule - round robin and path pattern
    * Send traffic to specific backend pools based on the path in the URL e.g. '*/images/*' traffic is sent to the 'Image pool'.
* Multisite Routing
  * Destination name is used to choose the pool.
    * E.g. a.com is pool A, bb.com is pool B etc.
  * Up to 20 websites on one application GW
  * Routing based on the host header
* Health monitoring
  * monitors health of servers and does not route traffic to an unhealthy server
* Advanced diagnostics
* Web application Firewall
  * Protecs agains common attacks
    * e.g. XSS, SQL injection etc.
* Supports WebSocket traffic.

Differences between Load Balancers:

* Azure Load balancer - works on layer 4
  * Any protocol
* Application Gateway - Works on Layer 7
  * Only HTTP(S) and WebSocket.
* Traffic Manager - DNS
  * Any protocol.


### Load balancing

* https://docs.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

See also application gateway

* Passes everything through to the backend, including the SSL stuff
  * source IP is also unmodified

Probes:
* TCP: The minimum probe interval is 5 seconds and the minimum number of unhealthy responses is 2. The total duration of all intervals cannot exceed 120 seconds.
* HTTP(s): The minimum probe interval is 5 seconds. The total duration of all intervals cannot exceed 120 seconds.

Load Balancer uses a distributed probing service for its internal health model. The probing service resides on each host where VMs and can be programmed on-demand to generate health probes per the customer's configuration. 

Load Balancer health probes originate from the IP address 168.63.129.16 as their source. 


## Storage

### Storage components

* MS Azure Storage Explorer

#### Azure storage

* Supports 'almost any' type of data
* Provides security
* Provides redundancy
* scalable access

#### Storage Account

provides access to objects in Azure storage for a specific subscription.

VMs always have one or more storage accounts to hold each attached virtual disk.


* A single storage account has a fixed-rate limit of 20,000 I/O operations/sec
  * This means that a storage account is capable of supporting 40 standard virtual hard disks at full utilization.

* Container blob service
  * Unstructured files
    * virtual machine disks
    * backups
    * logs
    * media
  * Block blobs
    * used for media content
    * sequential?
  * Page blobs
    * Optimized for random access
    * used for VM disks
  * Append blobs
    * logs and auditing activities
* File service
  * SMB file shares
  * Mount and manage
* Queue service
* Table service

#### Storage

The data for the VHD' is held in Azure Storage as page blobs

* Unmanaged disks: you are responsible for the storage accounts that are used to hold the VHDs that correspond to your VM disks.
* Managed disks: putting the burden of managing the storage accounts onto Azure. You specify the size of the disk, up to 4 TB, and Azure creates and manages both the disk and the storage. You don't have to worry about storage account limits, which makes managed disks easier to scale out.

#### Types of storage

* Blob

# Troubleshooting

## Troubleshooting Pipelines

### Troubleshooting AzureCLI

#### debconf: unable to initialize frontend: Dialog

```
debconf: unable to initialize frontend: Dialog
debconf: (Dialog frontend will not work on a dumb terminal, an emacs shell buffer, or without a controlling terminal.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (This frontend requires a controlling tty.)
debconf: falling back to frontend: Teletype
```

#### WARNING: terminal is not fully functional

    export TERM=xterm

See: http://blog.rtwilson.com/how-to-fix-warning-terminal-is-not-fully-functional-error-on-windows-with-cygwinmsysgit/

#### dpkg-preconfigure: unable to re-open stdin: No such file or directory

See: https://serverfault.com/questions/500764/dpkg-reconfigure-unable-to-re-open-stdin-no-file-or-directory

```
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
locale-gen en_US.UTF-8
dpkg-reconfigure locales
export DEBIAN_FRONTEND=noninteractive
```

The DEBIAN_FRONTEND may or may not have an effect.

# Azure Devops

* https://www.azuredevopslabs.com/
* https://docs.microsoft.com/en-us/learn/browse/?products=azure-devops&resource_type=learning%20path


* Evolve your DevOps practices: https://docs.microsoft.com/en-us/learn/paths/evolve-your-devops-practices/
  * https://docs.microsoft.com/en-us/learn/modules/assess-your-development-process/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/get-started-with-devops/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/choose-an-agile-approach/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/manage-delivery-plans/7-summary


# Azure devops

## Azure pipelines

* https://docs.microsoft.com/en-us/learn/modules/implement-code-workflow/4-create-pull-request

```
trigger:
  branches:
    include:
    - '*'     # build all branches
  paths:
    exclude:
    - docs/*  # exclude the docs folder
```

* A continuous integration (CI) build is a build that runs when you push a change to a branch.
* A pull request (PR) build is a build that runs when you open a pull request or when you push additional changes to an existing pull request.

### Stage, jobs etc

* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml

Hierarchy:

* stages:
  * stage:
    * jobs:
      * job | deployment :
        * steps:
          * bash | checkout | powershell | pwsh | script | task | templateReference :

Full job syntax:

* - job: string  # name of the job, A-Z, a-z, 0-9, and underscore
  * displayName: string  # friendly name to display in the UI
  * dependsOn: string | [ string ]
  * condition: string
  * strategy:
    * parallel: # parallel strategy
    * matrix: # matrix strategy
    * maxParallel: number # maximum number simultaneous matrix legs to run
  * continueOnError: boolean  # 'true' if future jobs should run even if this job fails; defaults to 'false'
  * pool: pool # see pool schema
  * workspace:
    * clean: outputs | resources | all # what to clean up before the job runs
  * container: containerReference # container to run this job inside
  * timeoutInMinutes: number # how long to run the job before automatically cancelling
  * cancelTimeoutInMinutes: number # how much time to give 'run always even if cancelled tasks' before killing them
  * variables: { string: string } | [ variable | variableReference ] 
  * steps: [ script | bash | pwsh | powershell | checkout | task | templateReference ]
  * services: { string: string | container } # container resources to run as a service container

* Each agent can run only one job at a time. To run multiple jobs in parallel you must configure multiple agents. You also need sufficient parallel jobs.


### Variables in Azure pipelines

* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch
* https://docs.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands?view=azure-devops&tabs=bash
* https://medium.com/microsoftazure/how-to-pass-variables-in-azure-pipelines-yaml-tasks-5c81c5d31763
* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#share-variables-across-pipelines

### Log investigation in Azure pipelines

* https://docs.microsoft.com/en-us/rest/api/azure/devops/release/releases/get%20task%20log?view=azure-devops-rest-5.1
* https://stackoverflow.com/questions/60004185/easily-catch-error-from-maven-install-task-in-build-pipeline-in-azure-devops
* https://stackoverflow.com/questions/60210743/using-azure-build-pipeline-log-within-build

## Creating tasks
https://github.com/microsoft/azure-pipelines-tasks/issues/3822



#### Message: Unable to edit or replace deployment 'vm-template': previous deployment from  is still active

See: https://github.com/Azure/service-fabric-mesh-preview/issues/257

If you browse the resource group in the portal,  at the upper part of the main list , it will state '1 deploying,...'
Click that link and cancel the vm-template ongoing deployment.