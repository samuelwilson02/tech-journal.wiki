# Routing Table
## Minimum fields
* **Network Address** - the address of the destination network
* **Subnet Mask** - how many bits are in the Net ID
* **Next Hop** - IP of a neighboring router to send the packet to
* **Interface** - which of the router's own physical interfaces to send it out of
> may also have distance (hops to the network) and preference (if there's more than one route to the same network)
## Example routing table

| **Network** | **Mask** | **Next Hop** | **Interface** |
| :--- | :--- | :--- | :--- |
| 153.104.0.0 | 255.255.0.0 | 192.168.10.1 | 2 |
| 129.170.0.0 | 255.255.0.0 | 192.168.10.1 | 2 |
| 192.168.10.0 | 255.255.255.0 | Direct | Connected |
| 192.168.2.0 | 255.255.255.0 | Direct | Connected |
| 216.87.23.0 | 255.255.255.0 | 192.168.2.2 | 3 |
## Example: building a table for the Central router

| **Network** | **Mask** | **Next Hop** | **Interface** | **Hops** |
| :--- | :--- | :--- | :--- | :--- |
| 153.104.1.0 | /24 | Direct | G0 | - |
| 153.104.28.0 | /22 | Direct | G1 | - |
| 153.104.8.0 | /21 | WLAN router backbone IP | G0 | 1 |
| 153.104.58.0 | /23 | West router backbone IP | G0 | 1 |
| 153.104.60.0 | /23 | East router backbone IP | G0 | 1 |
* directly connected networks don't need a route - they're added automatically
* every other network points to the next router's IP on the shared (backbone) network
## Default route (gateway of last resort)
* used when the destination network isn't in the table
* commonly sends all Internet traffic to the ISP
