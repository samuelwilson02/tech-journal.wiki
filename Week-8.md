# Week 8 - Routers and Routing Tables
## Routers
* routers are devices that transfer packets between different networks
* the Net ID portion of an IP identifies the network
> routers are like post offices - no routers = no post offices, they separate and organize networks
* smallest Net ID (prefix) is /8, largest is /30
* routers inspect Layer 3 headers and make decisions based on IP information
* routers don't need to know the whole path, just the next hop
* they build tables of Net IDs and the IPs of the closest routers
## Routing tables
* routing tables include: route (destination Net ID), subnet mask, next hop, and interface (which physical interface on the router to use)
* they may also contain distance (metric) and preference (administrative distance)
### Default route
* routers add a default route to their table
* used by default if the destination IP is not on the table
* usually sends traffic to the ISP
## How routing tables are built
* **Directly connected** - added to the table automatically
* **Static** - admins type them into the system, doesn't scale well
* **Dynamic** - uses protocols so routers can send routing table information to their neighbors
* /30s are used to subnet the links between routers (2 usable hosts, one per router) - routers don't need default gateways
> to create a routing table entry you need the next hop, subnet mask, and destination IP
