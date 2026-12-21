# Cloudstack

## Introduction

### References

* [Installations guide](https://docs.cloudstack.apache.org/en/latest/installguide/index.html)
* [Installation overview](https://docs.cloudstack.apache.org/en/4.18.0.0/installguide/management-server/index.html)

### Vocabulary

* [region](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview) - geographic regions
* [zone](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview) - single data center.
  * TODO why is the secondary storage at this level? I would have thought it was at the pod level.
* [pod](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview) - rack or row of racks.
* [cluster](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview) - one or more hosts.
  * [Each cluster must contain only hosts with the identical hypervisor](https://docs.cloudstack.apache.org/en/latest/installguide/configuration.html#adding-a-host)
  * For KVM, do not put more than 16 hosts in a cluster
* [host](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview) - single compute node

### Overview

Structure

* [Cloud infrastructure overview](http://docs.cloudstack.apache.org/projects/archived-cloudstack-getting-started/en/latest/concepts.html#cloud-infrastructure-overview)
* [Overview of Provisioning Steps](https://docs.cloudstack.apache.org/en/4.18.0.0/installguide/configuration.html#overview-of-provisioning-steps)

* Regions
  * Zones
    * Secondary storage
    * pods
      * Layer 2 switch
      * Clusters
        * Primary storage
        * hosts

### installation notes

Please ensure ports 8080, 8250, 8443, and 9090 are opened and not firewalled for the management server and not in use by other processes on this host.

* default login:
  * username: admin
  * password: password

## Troubleshooting

### x

#### xx

mysql -u cloud -p new_password -h localhost -P 3306 -D cloud
systemctl status mysql.service

