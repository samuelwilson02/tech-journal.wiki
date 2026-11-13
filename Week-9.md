# Week 9 - Routing Protocols
## Routing vs. switching tables
* routing tables need: network address, subnet mask, next hop, and interface
* switching tables have no IP addresses, just MAC and port
* static routing tables are not scalable - inconvenient for large networks
* instead we use dynamic routing tables: routers send routing table information to their neighbors
## Routing protocols
* allow routers to talk to each other
* leads to dynamic/automatic creation of routing tables
* used to send info about networks and how to access them
* routers use this info to build routing tables
## IGP and EGP
* **IGP** (Interior Gateway Protocol) - process running on routers inside an organization's network
  * carries info about internal infrastructure
  * RIPv2, OSPF, IS-IS
* **EGP** (Exterior Gateway Protocol) - processes running between routers bordering directly connected ISP networks
  * conveys routing info between organizations
  * BGP (Border Gateway Protocol) is the widely used one
  * BGP is used to scale to large networks (ISPs), limits the scope of failure (if one router goes down others aren't affected), and creates hierarchy
  * EGP is also used to connect multiple IGPs - defines administrative boundaries, large organizations handle policy
> IGP and EGP both have static and dynamic
## RIP (Routing Information Protocol) - dynamic IGP
* routers send out their routing tables to other routers with the networks they are directly connected to
> "you can use me as a next hop"
* RIPv1 uses broadcasts, RIPv2 uses multicast
* other routers update their tables accordingly
* tables are sent every 30-60 seconds (RIP's default is 30)
* routing preference is based on hop count (max 15)
* lots of updates = very noisy
* better for smaller, simple networks
## Link-state IGP (more popular method)
* routers figure out who their neighbors are
* only send hellos and updates with changes
* uses bandwidth (link cost) to pick routes, router election (designated router)
* most popular is **OSPF** (Open Shortest Path First)
