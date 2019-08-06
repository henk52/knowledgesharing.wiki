# Azure quick notes

## Introduction

### References

* https://docs.microsoft.com/en-us/learn/azure/
* https://microsoftcloudworkshop.com/
* https://www.aksworkshop.io/

* Azure training on linked in: https://www.linkedin.com/learning/microsoft-azure-architecting-azure-infrastructure/define-dns-and-dhcp?u=2203402 


* az account list --output table
  * https://docs.microsoft.com/en-us/cli/azure/manage-azure-subscriptions-azure-cli?view=azure-cli-latest

### Vocabulary

* ACL - Access Control List
* BGP - ?
* ExpressRoutes - 
* NSG - Network Security Groups
  * Max 100 NSG allowed, per region, per subscription
  * Max 200 rules per NSG
  * You must not apply to:
    * VPN Gateways
    * ExpressRoute subnet
* UDR - User Defined Routes
  * 
* VPN - Virtual Private Network

## Networking

#### DNS

* Azure provided DNS
  * https://www.linkedin.com/learning/microsoft-azure-architecting-azure-infrastructure/define-dns-and-dhcp?u=2203402
* Bringing your own DNS

#### VPN

* VNet to On-Premise via a VPN Gateway

* Order of routing:
  * User defined routes
  * BGP routes(Express Routes)
    * Must use force tunneling
  * System routes