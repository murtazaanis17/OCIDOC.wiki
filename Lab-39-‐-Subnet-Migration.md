## What is subnet migration

Subnet Migration is the process of moving a resource (such as a server, VM, application, or network device) from one subnet to another subnet within the same network or across different networks.

### Simple Example

Suppose you have a VM in:

* Subnet-A: 10.0.0.0/24

and you want to move it to:

* Subnet-B: 10.0.0.0/28

Changing the VM's network attachment from Subnet-A to Subnet-B is called subnet migration.

### Why Perform Subnet Migration?

* Network redesign or restructuring
* Better security segmentation
* Moving workloads to a different environment
* Expanding IP address space
* Separating production and test workloads
* Compliance requirements

**In OCI (Oracle Cloud Infrastructure)**

For an OCI compute instance, subnet migration typically means:

* Detach the VNIC from the current subnet (if applicable).
* Create or attach a VNIC in the target subnet.
* Update routing, security lists, and NSGs.
* Verify connectivity.

**Things to Check Before Migration**

* IP address changes
* Route tables
* Security Lists / NSGs
* DNS records
* Load Balancer configurations
* Firewall rules
* Application dependencies