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
  * Basically a table with your configured routes in it.
  * Must not have virtual appliance in the same subnet where the traffic originates
  * Must Enable IP forwarding on Azure. (Not on the applicance)
  * Must create a separate network for the appliance
  * Only one route table per subnet
  * Affects all virtual machines in the subnet
  * Can assign rout table to multiple subnets
    * max 256 routes per subnet
  * 
* VPN - Virtual Private Network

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


#### Azure application gateway

Provides:

* Load balancing
  * Only for HTTP, HTTPS and WbeSocket.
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
