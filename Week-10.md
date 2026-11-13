# Week 10 - DHCP
## DHCP (Dynamic Host Configuration Protocol)
* you need an IP, subnet mask, default gateway, and DNS server
* DHCP assigns this information for you
> Champlain uses a private DNS server to keep our traffic private
* **DHCP server** - runs the service that assigns and tracks IP addresses
## DORA
* when a device doesn't know its IP, it sends out a broadcast with all "F"s as the destination MAC
* DHCP responds with an assigned IP - this process is called DORA
* **Discover** - client attempts to find a DHCP server
* **Offer** - once DHCP gets the packet it offers an IP
* **Request** - client requests to use the offered IP
* **Acknowledgement** - server sends an acknowledgement to the client that the IP was accepted
* DORA happens very quickly using MAC addresses (the client doesn't have an IP yet)
* the request/acknowledgement is needed in case the client gets multiple offers
* also helps prevent spoofing/denial of service
## Leases
* clients must renew their IP addresses with the DHCP server if they want to keep using it - prevents networks from tying up IPs
* how long the IP lease lasts depends on factors like how often clients join and leave the subnet (cafe vs. computer lab)
* more static subnets may have leases that last hours or days (reduces traffic and renewals)
* dynamic subnets may have leases that last minutes (prevents the server from holding onto unused IPs)
## DHCP operations
* **Initialization** - DORA
* **Renewing** - request for renewal of the lease (normally at 50% of the lease time)
* **Rebinding** - if the DHCP server does not respond, the client will broadcast a request to see if a different DHCP server will let them use the same IP
