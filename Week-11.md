# Week 11 - VLANs
## VLAN (Virtual Local Area Network)
* group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire
* they can be on different LAN segments and still behave as if they are on the same one
* VLANs are based on logical vs. physical connections, which makes them very flexible
## Broadcast domains
* VLANs define broadcast domains on a Layer 2 network
> broadcast domain = all the devices that will receive a broadcast if one is sent from a device in the domain
* broadcast domains are typically defined by routers
* VLANs span switches - devices separated by switches or physically still behave as if they are on the same network segment
* traffic cannot pass between VLANs without a router or Layer 3 switch - traffic needs to be routed
* VLANs are often associated with IP subnetworks
## Switch ports
* when using VLANs, ports on switches need to be configured properly for the appropriate VLAN

| **Port Type** | **VLANs** | **Used For** |
| :--- | :--- | :--- |
| Access | can only be assigned one VLAN | end devices |
| Trunk | carries multiple VLANs | connecting switches |
* trunks let VLANs span across multiple switches
* trunk ports tag packets with a VLAN ID # (802.1Q)
* the VLAN ID must be consistent across switches
* switches read the VLAN ID # and act accordingly
