# Final Exam Study Guide

Study guide for the NET-150 final, organized by the Final Exam Study Guide topics. Built from my Weeks 1–12 notes, Labs 1.1–12.1, and the Module 1–13 lecture slides. Items marked *(added)* fill gaps that my notes and the slides don't cover.

## Contents
* **OSI & Devices:** OSI model (focus 1–4) · Hub · Switch · Multilayer switch · Router
* **Addresses & Config:** MAC address · OUI & UID · IPv4 · Net ID & Host ID · Private & reserved ranges · Subnet mask & host count · VLSM worked design · Wildcard mask
* **Switching & Routing:** Network topologies · MAC address tables · Routing tables · Default gateway · Static vs dynamic routing · VLANs
* **Wireless & DHCP:** SSID · Access point · Channels & standards · WPA2 · DHCP (DORA)
* **Commands:** ipconfig · ipconfig /all · ping · tracert · nslookup · Cisco IOS modes & show
* **Protocols:** ICMP · ARP · HTTP · RIPv2 · OSPF · IGP vs EGP
* **Security:** CIA triad · Firewall · IDS vs IPS
* **Packet Tracer:** Connect PCs, switches, routers · Configure router interfaces · Configure PCs / hosts · PDU vs ping · VLANs on switch ports · Wireless router + laptop
* **Troubleshooting:** Troubleshooting process · 6 troubleshooting approaches

***

## OSI & Devices

### OSI Model — Layers 1–4 in Depth

| # | Layer | Job | Address / unit | Devices |
| --- | --- | --- | --- | --- |
| 4 | **Transport** | Port numbers say which app the data is for | Ports (80 HTTP, 443 HTTPS, 25 SMTP, 22 SSH, 3389 RDP) | Firewalls filter here |
| 3 | **Network** | Logical addressing and routing between networks | IP address | Router, multilayer switch |
| 2 | **Data Link** | Gets frames onto the media, avoids collisions, NIC-to-NIC | MAC address | Switch, NIC |
| 1 | **Physical** | Moves bits: copper, fiber, radio | Bits | Hub, cables, AP radio |

* Upper layers: **5 Session** (set up/tear down), **6 Presentation** (compression, encryption, encoding), **7 Application** (the data itself, e.g. HTTP)
* Mnemonic, 1→7: *Please Do Not Throw Sausage Pizza Away*
* **Encapsulation**: each layer adds its header. The IP header (L3) stays the same end to end; the MAC header (L2) is rewritten at every router
* Why OSI: common language, isolates problems to a layer, lets vendors interoperate, drives top-down/bottom-up troubleshooting
* Layer 4 protocols: TCP (reliable, connection-based) and UDP (fast, no handshake) *(added)*

*Sources: [[Week 1|Week 1]], [[OSI Model|OSI Model]], [Lecture: OSI Model](https://champlain.instructure.com/courses/2682962/files/401277651)*

### Hub

* **Layer 1** (Physical), obsolete
* Repeats every frame out *every* port; never reads addresses
* Each NIC keeps or drops the frame based on destination MAC, so most traffic is wasted
* One collision domain and one broadcast domain for everything plugged in *(added)*
* Configuration needed: none

*Sources: [[Week 3|Week 3]], [Lecture: LANs & ARP](https://champlain.instructure.com/courses/2682962/files/401277773)*

### Switch

* **Layer 2** (Data Link); the device in nearly every modern LAN ("switched star")
* Learns source MAC → port into its MAC/CAM table; acts like a hub until the table is built
* **Filter or flood**: known destination → one port; unknown → flood all ports
* Full duplex; still forwards broadcasts, so a plain switch is one broadcast domain
* Configuration: none for basic use; VLANs need access/trunk ports (see VLANs)
* View table: `show mac-address-table`

*Sources: [[Week 3|Week 3]], [[Week 11|Week 11]], [[Lab 10.2|10.2]], [Lecture: LANs & ARP](https://champlain.instructure.com/courses/2682962/files/401277773)*

### Multilayer (Layer 3) Switch

* Works at **Layer 2 and Layer 3**: switches frames by MAC *and* routes between subnets/VLANs by IP
* Lets traffic pass between VLANs without a separate router ("routers or Layer 3 switches")
* Configured like a router: give each interface an IP and subnet mask
* Each end device's default gateway = the IP you set on the switch interface its network uses
* Faster than a router for internal LAN routing because forwarding is done in hardware *(added)*

*Sources: [[Lab 10.1|10.1]], [Lecture: Intro to VLANs](https://champlain.instructure.com/courses/2682962/files/401278267)*

### Router

* **Layer 3** device that moves packets *between* networks ("post office" between zip codes)
* Has an interface (NIC) on each network it connects; reads the destination IP's Net ID
* Forwards hop by hop with a routing table; only needs the next hop, not the whole path
* Does not forward broadcasts → each interface is its own broadcast domain
* Rewrites the MAC header each hop; IP header unchanged
* Configuration: interface IP + mask, `no shutdown`, routes (static or RIP/OSPF), save with `copy run start`
* Edge router: last router before the ISP; it is the default route for outside traffic

*Sources: [[Week 5|Week 5]], [[Week 8|Week 8]], [[Lab 8.2|8.2]], [Lecture: Static Routing](https://champlain.instructure.com/courses/2682962/files/401278257)*

***

## Addresses & Config

### MAC Address — Format, OUI and UID

* 48 bits = 6 bytes, written as 12 hex digits: `00-50-73-6C-32-11` or `33:c4:d8:90:e2:fb`
* Burned into the NIC at the factory; Layer 2; only meaningful inside the LAN
* First 6 hex digits = **OUI** (Organizationally Unique Identifier: vendor/manufacturer)
* Last 6 hex digits = **UID** (serial number the vendor assigns)
* Broadcast MAC: `FF-FF-FF-FF-FF-FF`
* Find it: `ipconfig /all` ("Physical Address"), Wireshark's Ethernet II header

> **Example: 00-50-73-6C-32-11** — OUI `00-50-73` = Cisco Systems · UID `6C-32-11`

*Sources: [[Lab 2.2|2.2]], [[Week 3|Week 3]], [Lecture: Intro to Addressing](https://champlain.instructure.com/courses/2682962/files/401277631)*

### IPv4 Address — Network ID and Host ID

* 32 bits in 4 octets (0–255), written in **dotted-decimal notation**: `129.170.18.220`
* Network ID = the front bits (zip code); Host ID = what's left (street address)
* The subnet mask says where the split is: 1 bits = network, 0 bits = host
* Net ID can be 8 to 30 bits long
* Host ID all 0s = network address; all 1s = broadcast; neither can go on a device

> **Example: 129.170.18.220 /24** — First 24 bits are network → Net ID `129.170.18` (network 129.170.18.0) · Host ID `220`

| Class | First octet | Default | Use |
| --- | --- | --- | --- |
| A | 1–127 | /8 | ISPs, huge orgs |
| B | 128–191 | /16 | Universities, large business |
| C | 192–223 | /24 | Small business, home |
| D/E | 224+ | — | Multicast / research |

*Sources: [[Week 4|Week 4]], [Lecture: Intro to Addressing](https://champlain.instructure.com/courses/2682962/files/401277631), [Lecture: Intro to Subnetting](https://champlain.instructure.com/courses/2682962/files/401277851)*

### Reserved / Private IP Ranges

| Range | Block | Purpose |
| --- | --- | --- |
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Private |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Private |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Private |
| 127.0.0.0/8 | Loopback | Test your own stack (127.0.0.1) |
| 169.254.0.0/16 | Link-local (APIPA) | Self-assigned when DHCP fails |

* Private ranges are not routable on the Internet; **NAT** maps them to public IPs (IPv4 exhaustion)
* Champlain: public 216.93.144.0/20; labs use 192.168.x.x, wireless uses 172.16.x.x

*Sources: [[Week 6|Week 6]], [[Week 4|Week 4]], [Lecture: Intro to Subnetting](https://champlain.instructure.com/courses/2682962/files/401277851), [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829)*

### Subnet Mask — Allocating for Hosts

* Mask = 1s for network bits, 0s for host bits; written `255.255.255.0` or `/24` (CIDR / prefix)
* Usable hosts = 2^host bits − 2
* Pick the **smallest** subnet whose usable count ≥ hosts needed
* Block size = 256 − the mask's interesting octet. /23 → 3rd octet even · /22 → ×4 · /21 → ×8

| Prefix | Mask | Host bits | Usable | Steps of |
| --- | --- | --- | --- | --- |
| /20 | 255.255.240.0 | 12 | 4094 | 16 (3rd) |
| /21 | 255.255.248.0 | 11 | 2046 | 8 (3rd) |
| /22 | 255.255.252.0 | 10 | 1022 | 4 (3rd) |
| /23 | 255.255.254.0 | 9 | 510 | 2 (3rd) |
| /24 | 255.255.255.0 | 8 | 254 | 1 (3rd) |
| /25 | 255.255.255.128 | 7 | 126 | 128 |
| /26 | 255.255.255.192 | 6 | 62 | 64 |
| /27 | 255.255.255.224 | 5 | 30 | 32 |
| /28 | 255.255.255.240 | 4 | 14 | 16 |
| /29 | 255.255.255.248 | 3 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 2 | 4 |

> **Lecture example: 4 campus networks** — Wireless 1,600 → /21 · Central 1,000 → /22 · West 500 → /23 · East 500 → /23. /30 is used for router-to-router links (2 hosts, one per router).

*Sources: [[Week 4|Week 4]], [[Week 6|Week 6]], [[VLSM Table|VLSM Table]], [Lecture: Intro to Subnetting](https://champlain.instructure.com/courses/2682962/files/401277851), [Lecture: More on Subnetting](https://champlain.instructure.com/courses/2682962/files/401278245)*

### VLSM — Network, Broadcast and Host Ranges

VLSM = different-size subnets carved from one block. Sort largest first, give each the smallest mask that fits, and start each one where the last ended.

| Subnet (hosts) | CIDR | Network | First usable | Last usable | Broadcast |
| --- | --- | --- | --- | --- | --- |
| Central (800) | /22 | 172.16.0.0 | 172.16.0.1 | 172.16.3.254 | 172.16.3.255 |
| East (325) | /23 | 172.16.4.0 | 172.16.4.1 | 172.16.5.254 | 172.16.5.255 |
| West (300) | /23 | 172.16.6.0 | 172.16.6.1 | 172.16.7.254 | 172.16.7.255 |
| East Lab (50) | /26 | 172.16.8.0 | 172.16.8.1 | 172.16.8.62 | 172.16.8.63 |
| West Lab (50) | /26 | 172.16.8.64 | 172.16.8.65 | 172.16.8.126 | 172.16.8.127 |

* **Network** = all 0s in host bits · **Broadcast** = all 1s (= next network − 1)
* **Usable range** = network + 1 to broadcast − 1; gateway is usually the first usable
* Find a network from any IP: 153.104.19.6/23 → 3rd octet must be even → `153.104.18.0`

> **Source** — This is the "Subnet Design Example" from the More on Subnetting lecture (172.16.0.0, five subnets); the filled-in answers are worked here *(added)*

*Sources: [[Week 6|Week 6]], [[Lab 6.1|6.1]], [[VLSM Table|VLSM Table]], [Lecture: More on Subnetting](https://champlain.instructure.com/courses/2682962/files/401278245)*

### Wildcard Mask

* The inverse of a subnet mask: 0 = "must match", 1 = "don't care" *(added)*
* Shortcut: subtract each octet of the mask from 255 *(added)*
* Used in **OSPF** network statements (and in ACLs)
* Lab 9.2: `network <net ID> <wildcard> area <n>`

| Prefix | Subnet mask | Wildcard |
| --- | --- | --- |
| /24 | 255.255.255.0 | 0.0.0.255 |
| /26 | 255.255.255.192 | 0.0.0.63 |
| /30 | 255.255.255.252 | 0.0.0.3 |
| /23 | 255.255.254.0 | 0.0.1.255 |

```
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
```

*Sources: [[Lab 9.2|9.2]]*

***

## Switching & Routing

### Network Topologies

| Topology | Layout | Pro | Con |
| --- | --- | --- | --- |
| **Bus** | One cable, devices in a line (old coax Ethernet) | Simple, little cable | One break takes the whole network down |
| **Ring** | Loop; each takes a turn | No collisions, predictable | Inefficient on bursty networks |
| **Star** | Every node to a central switch | A cable break affects one node; most common | Central device = single point of failure; lots of cable |
| **Mesh** | Everything interconnected | Redundant, fault tolerant | Expensive, doesn't scale |
| **Star-mesh** | Meshed backbone, star to users | Balances efficiency and redundancy | — |

* Network sizes: PAN < LAN < CAN < MAN < WAN

*Sources: [[Week 2|Week 2]], [Lecture: Topologies](https://champlain.instructure.com/courses/2682962/files/401277765)*

### MAC Address Tables (Switching)

* Kept by switches: MAC address ↔ switch port (no IPs). Also called CAM or lookup table
* Built by reading the **source** MAC of each frame that arrives
* Known destination → forward to that port; unknown → flood
* Switching = Layer 2 (MAC); routing = Layer 3 (IP)
* Don't mix up with the **ARP table** (IP ↔ MAC), which hosts and routers keep: `arp -a`
* Packet Tracer: `show mac-address-table` on the switch

*Sources: [[Week 3|Week 3]], [[Week 9|Week 9]], [[Lab 10.2|10.2]], [Lecture: LANs & ARP](https://champlain.instructure.com/courses/2682962/files/401277773), [Lecture: Static Routing](https://champlain.instructure.com/courses/2682962/files/401278257)*

### Routing Tables

* Minimum fields: **network address, subnet mask, next hop, interface**
* May add distance (hop count/metric) and preference (administrative distance)
* Directly connected networks are added automatically; everything else points to a neighbor router's IP on a shared network
* **Default route** (gateway of last resort): used when nothing else matches; usually to the ISP
* View: `show ip route` (router), `netstat -r` (Windows)

| Network | Mask | Next hop | Interface |
| --- | --- | --- | --- |
| 153.104.1.0 | /24 | Direct | G0 |
| 153.104.28.0 | /22 | Direct | G1 |
| 153.104.8.0 | /21 | WLAN router backbone IP | G0 |
| 153.104.58.0 | /23 | West router backbone IP | G0 |

*Sources: [[Routing Table|Routing Table]], [[Week 8|Week 8]], [Lecture: Static Routing](https://champlain.instructure.com/courses/2682962/files/401278257), [Lecture: Routing Intro](https://champlain.instructure.com/courses/2682962/files/401278591)*

### Default Gateway

* The router (or L3 switch) interface a host sends to when the destination is on *another* network
* Host ANDs the destination with its mask: same Net ID → deliver directly; different → gateway
* For remote traffic the host ARPs for the **gateway's** MAC, never the far host's
* Configured on every host with IP + mask (or handed out by DHCP's `default-router`)
* Convention in the labs: first usable IP of the subnet, set on the router interface
* Routers themselves don't need a default gateway; they use a default route

*Sources: [[Week 3|Week 3]], [[Lab 6.1|6.1]], [[Week 8|Week 8]], [Lecture: LANs & ARP](https://champlain.instructure.com/courses/2682962/files/401277773)*

### Static vs Dynamic Routing

|   | Static | Dynamic |
| --- | --- | --- |
| How | Admin types each route | Routers share tables using a routing protocol |
| Scale | Poor (100s of networks × dozens of routers) | Good; adapts when links change |
| Examples | `ip route` | RIPv2, OSPF (IGP); BGP (EGP) |

* Static syntax: `ip route <network> <mask> <next-hop IP>` — use the **network** address; next hop must be on a network both routers share
* Directly connected networks never need a route
* Default route: `ip route 0.0.0.0 0.0.0.0 <next hop>` *(added)*

```
ip route 129.170.60.0 255.255.254.0 153.104.1.2
ip route 129.170.149.0 255.255.255.0 153.104.1.2
```

*Sources: [[Router Commands|Router Commands]], [[Lab 8.1|8.1]], [[Lab 8.2|8.2]], [Lecture: Static Routing](https://champlain.instructure.com/courses/2682962/files/401278257), [Lecture: Dynamic Routing](https://champlain.instructure.com/courses/2682962/files/401278593)*

### VLANs

* Devices grouped logically so they act like one LAN, even across switches and floors
* Each VLAN = its own **broadcast domain** (= all devices that get a broadcast)
* Benefits: security/separation (e.g. Engineering vs Accounting), fewer switches, smaller broadcast domains, flexible moves
* Traffic between VLANs must be **routed** (router or Layer 3 switch); each VLAN usually = one IP subnet
* **Access port**: one VLAN, for end devices · **Trunk port**: many VLANs, switch-to-switch
* Trunks tag frames with a VLAN ID (IEEE **802.1Q**); IDs must match across switches

*Sources: [[Week 11|Week 11]], [[Lab 11.1|11.1]], [Lecture: Intro to VLANs](https://champlain.instructure.com/courses/2682962/files/401278267)*

***

## Wireless & DHCP

### SSID (Service Set Identifier)

* The wireless network's **name**; tells clients which network they're joining
* The AP uses it to decide whether a client belongs; controls who you can talk to, security and resources
* SSID ≈ VLAN for wireless; APs often map each SSID to a VLAN
* More SSIDs per AP = less bandwidth/airtime for each

*Sources: [[Week 12|Week 12]], [[Lab 12.1|12.1]]*

### Access Point

* Transmits the wireless signal and bridges clients back to the wired network
* 802.11 covers the physical layer (bits through air: DSSS, FHSS, OFDM) and MAC layer (addressing, collision avoidance)
* Management protocols: authentication, association, packet delivery, privacy

| Management | How | Good for |
| --- | --- | --- |
| Fat AP (direct) | Each AP configured alone | Home, small business |
| Thin AP (controller) | Central controller pushes config | Many APs |
| Cluster | Config on one AP shared to others | A few APs |
| Controller-less (cloud) | Cloud service (Meraki, Aruba Central) | Growing |

*Sources: [[Week 12|Week 12]], [[Wireless Standards|Wireless Standards]]*

### Channels, Interference and 802.11 Standards

* 2.4 GHz: 11 channels, 20 MHz wide, 5 MHz apart → overlap. Only **1, 6 and 11** don't overlap
* 5 GHz: many more non-overlapping channels
* Overlap → collisions, retransmissions, slow speeds. **Site surveys** map channels and interference
* Walls and floors weaken the signal

| Standard | Wi-Fi | Year | Band | Max rate |
| --- | --- | --- | --- | --- |
| 802.11b | 1 | 1999 | 2.4 GHz | 11 Mbps |
| 802.11a | 2 | 1999 | 5 GHz | 54 Mbps |
| 802.11g | 3 | 2003 | 2.4 GHz | 54 Mbps |
| 802.11n | 4 | 2009 | 2.4 + 5 | 600 Mbps |
| 802.11ac | 5 | 2014 | 5 GHz *(added)* | 1.3 Gbps+ |
| 802.11ax | 6 | 2019 | 2.4 + 5 | ~9.6 Gbps *(added)* |

*Sources: [[Wireless Standards|Wireless Standards]], [[Week 12|Week 12]]*

### WPA2 (Wi-Fi Security)

* Provides **authentication** and **encryption** for Wi-Fi (Confidentiality in CIA)
* **WPA2-Personal (PSK)**: one shared password for the SSID (café password on the board)
* **WPA2-Enterprise**: each user logs in with directory credentials (Champ-Student)
* Encrypts with AES *(added)*
* Lab 12.1: set SSID, password and security mode on the wireless router

*Sources: [[Wireless Standards|Wireless Standards]], [[Lab 12.1|12.1]], [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829)*

### DHCP — Dynamic Host Configuration Protocol

* Hands out **IP, subnet mask, default gateway, DNS server** automatically
* Client has no IP yet, so it broadcasts (dest MAC all F's)

| Step | Direction | What happens |
| --- | --- | --- |
| **D**iscover | client → broadcast | "I need an IP address!" |
| **O**ffer | server → client | Server offers a lease |
| **R**equest | client → server | Client asks for that lease |
| **A**cknowledge | server → client | Lease confirmed |

* Why 4 steps: multiple servers can offer; confirmation stops spoofed requests draining the pool (DoS)
* Leases: short on busy Wi-Fi (minutes), long in labs (hours/days). **Renew** at ~50% of lease; **Rebind** = broadcast to any server if the original doesn't answer

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.2.10
show ip dhcp pool
```

*Sources: [[DHCP DORA|DHCP DORA]], [[Week 10|Week 10]], [[Lab 10.4|10.4]], [Lecture: Intro to DHCP](https://champlain.instructure.com/courses/2682962/files/401278221)*

***

## Commands

### ipconfig and ipconfig /all

* `ipconfig`: IPv4 address, subnet mask, default gateway for each adapter
* `ipconfig /all`: adds MAC (Physical Address), DHCP enabled, DHCP server, DNS servers, lease times

```
C:\> ipconfig /all
Ethernet adapter Ethernet0:
   Physical Address. . . . . . . . . : 00-50-56-A1-2B-3C
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.10.25(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.10.1
   DHCP Server . . . . . . . . . . . : 192.168.10.1
   DNS Servers . . . . . . . . . . . : 192.168.10.5
```

Sample output with made-up addresses *(added)*

*Sources: [[Lab 1.1|1.1]], [[Lab 2.2|2.2]], [Lecture: Intro to Addressing](https://champlain.instructure.com/courses/2682962/files/401277631)*

### ping

* Sends **ICMP echo requests**; replies prove a working path both ways. Windows sends 4
* Shows bytes, round-trip time, TTL, and a loss summary
* "Request timed out" = no reply · "Destination host unreachable" = no route/ARP failed
* Troubleshoot outward: 127.0.0.1 → own IP → gateway → remote host *(added)*
* First pings in Packet Tracer often fail while ARP resolves; retry

```
C:\> ping 192.168.20.5
Reply from 192.168.20.5: bytes=32 time=1ms TTL=127
Reply from 192.168.20.5: bytes=32 time<1ms TTL=127
...
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

*Sources: [[Lab 1.1|1.1]], [[Lab 4.2|4.2]], [[Lab 8.2|8.2]]*

### tracert (traceroute)

* Lists every router (hop) between you and a destination
* How (Lab 7-1): sends ICMP echo with **TTL 1**, then 2, 3… Each router decrements TTL; the one that hits 0 drops it and sends back **ICMP Time-to-live exceeded**, revealing its IP
* The destination finally answers with an echo reply
* 3 probes per hop with times; `*` = no answer for that probe
* Used in the follow-the-path troubleshooting approach

```
C:\> tracert 132.198.255.246
  1    <1 ms   <1 ms   <1 ms  10.0.17.1
  2     1 ms    1 ms    1 ms  216.93.144.1
  3     4 ms    3 ms    4 ms  132.198.255.246
Trace complete.
```

Sample output; hop addresses made up *(added)*

*Sources: [[Lab 1.1|1.1]], [Lecture: Lab 7-1 Traceroute](https://champlain.instructure.com/courses/2682962/assignments/41709788), [Lecture: Troubleshooting](https://champlain.instructure.com/courses/2682962/files/401277827)*

### nslookup

* Asks a **DNS** server to resolve a name to an IP (or IP to name) *(added)*
* Output: which DNS server answered, then the name and its address(es) *(added)*
* "Non-authoritative answer" = came from a server's cache, not the domain's own DNS server *(added)*
* Use it when ping by IP works but ping by name fails → DNS problem (Layer 7) *(added)*

```
C:\> nslookup champlain.edu
Server:  dns1.example.local
Address:  192.168.10.5

Non-authoritative answer:
Name:    champlain.edu
Address: 203.0.113.40
```

Sample output; addresses made up

*Sources: [[Week 1|Week 1]]*

### Cisco IOS — Modes and Show Commands

| Mode | Prompt | Get there |
| --- | --- | --- |
| User EXEC | Router> | Log in |
| Privileged EXEC | Router# | `enable` |
| Global config | Router(config)# | `configure terminal` |
| Interface config | Router(config-if)# | `interface g0/0` |

* **running-config** = live in RAM · **startup-config** = saved in NVRAM. Save: `copy run start`
* `show run`, `show ip route`, `show ip route ospf`, `show ip ospf 1`, `show mac-address-table`, `show ip dhcp pool`
* `no` removes a line · `?` lists options · Tab completes · `exit` goes up a mode · `do show run` from config mode

*Sources: [[Lab 8.1|8.1]], [[Router Commands|Router Commands]], [Lecture: Intro to Cisco IOS](https://champlain.instructure.com/courses/2682962/files/401278113)*

***

## Protocols

### ICMP (Internet Control Message Protocol)

* Layer 3 helper protocol for error and status messages
* Echo request (type 8) / echo reply (type 0) → **ping** *(added)*
* Time exceeded (type 11) → **tracert** *(added)*
* Destination unreachable (type 3) *(added)*
* Filter in Wireshark with `icmp`; PT simple PDUs are ICMP too

*Sources: [[Lab 2.2|2.2]], [Lecture: Lab 7-1 Traceroute](https://champlain.instructure.com/courses/2682962/assignments/41709788)*

### ARP (Address Resolution Protocol)

* **Purpose**: find the MAC for a known IP on the local network (NICs only accept their own MAC or broadcast)
* **Request**: broadcast to `FF:FF:FF:FF:FF:FF` — "who has 192.168.1.12?"
* **Reply**: the owner answers directly with its MAC
* **Cache**: stored for reuse; `arp -a` (Windows), clear on Linux with `sudo ip -s -s neigh flush all`
* Remote destination → ARP for the default gateway instead
* ARP broadcasts are why networks get split into subnets joined by routers
* Analogy: asking every house in 05401 "who is 124 Chauncey St?"

*Sources: [[Week 3|Week 3]], [[Lab 3.1|3.1]], [[Lab 10.2|10.2]], [Lecture: LANs & ARP](https://champlain.instructure.com/courses/2682962/files/401277773)*

### HTTP

* Layer 7 web protocol; **port 80** (HTTPS = 443, encrypted)
* Lab 10.3: browse to a server's IP from a laptop in Packet Tracer; watch HTTP in Simulation Mode
* Lab 10.4: capture HTTP with sniffers between devices; filter for HTTP
* Plain HTTP is readable by anyone sniffing → HTTPS protects confidentiality
* L7 firewalls can allow port 80 but block a URL like `/admin.php`

*Sources: [[Lab 10.3|10.3]], [[Lab 10.4|10.4]], [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829), [Lecture: OSI Model](https://champlain.instructure.com/courses/2682962/files/401277651)*

### RIPv2 (Routing Information Protocol)

* Dynamic **IGP**, **distance vector**
* Routers send their whole table to neighbors every 30 s ("use me as a next hop")
* Best path = fewest **hops**; max 15
* RIPv1 broadcasts; RIPv2 multicasts
* Easy, but noisy, slow to converge, doesn't scale → small networks

```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# network 192.168.3.0
R1(config-router)# network 192.168.1.0
```

Advertise each **directly connected** network.

*Sources: [[Week 9|Week 9]], [[Router Commands|Router Commands]], [[Lab 9.1|9.1]], [Lecture: Dynamic Routing](https://champlain.instructure.com/courses/2682962/files/401278593)*

### OSPF (Open Shortest Path First)

* Dynamic **IGP**, **link state**; the most popular IGP
* Routers discover neighbors with **hellos**, then only send updates when something changes
* Picks routes by **cost** (based on bandwidth), not hops; elects a designated router
* Faster convergence and scales better than RIP

```
R1(config)# router ospf 1
R1(config-router)# network 10.10.10.0 0.0.0.255 area 0
R1# show ip route ospf
R1# show ip ospf 1
```

Network statements use a **wildcard mask** and an area number.

*Sources: [[Week 9|Week 9]], [[Lab 9.2|9.2]], [Lecture: Dynamic Routing](https://champlain.instructure.com/courses/2682962/files/401278593)*

### IGP vs EGP

|   | IGP | EGP |
| --- | --- | --- |
| Where | Inside one organization | Between organizations / ISPs |
| Carries | Internal prefixes | Routes between autonomous networks |
| Examples | RIPv2, OSPF, IS-IS | BGP |

* Why EGP: scale to huge networks, hierarchy, limit scope of failure, administrative boundaries, policy, connect multiple IGPs
* IGP types: **distance vector** (RIP: whole table, hop count, noisy) vs **link state** (OSPF: hellos + changes, bandwidth cost)

*Sources: [[Week 9|Week 9]], [Lecture: Dynamic Routing](https://champlain.instructure.com/courses/2682962/files/401278593)*

***

## Security

### CIA Foundations

* **Confidentiality**: only the right people read it. Threat: sniffing/eavesdropping. Defend: physical security, encryption (HTTPS, WPA2, IPsec, VPN)
* **Integrity**: data isn't altered in transit or storage. Defend: hashes, digital signatures *(added)*
* **Availability**: systems stay up. Threat: DoS / DDoS (many machines at once)
* DoS methods: resource exhaustion (flood requests, flood a switch with fake MACs), bandwidth exhaustion, spoofing, **amplification** (small spoofed question, big answer: DNS, NTP monlist)
* Attack steps: reconnaissance (whois via ICANN/ARIN) → probe → exploit

*Sources: [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829)*

### Firewall

* Controls traffic into and out of a network based on a **ruleset**
* **Layer 3/4 firewall**: rules on IPs and ports, e.g. allow any → 129.170.20.101 port 80; deny any → 129.170.15.0/24 port 3389
* **Layer 7 (application) firewall**: inspects the data too, so it can block an app or URL regardless of port (allow HTTP, block Facebook)
* Other access controls: router ACLs, NAT with private IPs, isolated networks, VPN, secure wireless

*Sources: [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829)*

### IDS vs IPS

|   | IDS | IPS |
| --- | --- | --- |
| Does | Monitors and **alerts** | Monitors and **blocks/drops** |
| Placement | Watches a copy of traffic *(added)* | Inline, traffic flows through it *(added)* |

* **Signature-based**: matches known-bad patterns (exploits, probes)
* **Reputation-based**: blocks lists of bad IPs/domains, updated often
* **Anomaly-based**: learns normal flows; flags scans, spam bursts, DoS (e.g. Stealthwatch)
* Palo Alto L7 firewall = firewall + signature IPS + reputation list
* My final research paper topic

*Sources: [Lecture: Net Defense](https://champlain.instructure.com/courses/2682962/files/401277829)*

***

## Packet Tracer

### Connecting Devices

* Drag devices onto the workspace; cables are under the lightning-bolt icon; Ctrl-click to place several
* **PC → switch** and **switch → router**: copper straight-through *(added)*
* **Router → router** (and PC → router direct): copper cross-over, or a serial link *(added)*
* Pick a port on each end; match the port you configure (Lab 10.2/12.1 mistakes were wrong ports)
* Each router-to-router link is its own network, often a /30
* Hover to see interface info; save .pkt every 5–10 minutes

*Sources: [[Lab 2.1|2.1]], [[Lab 4.2|4.2]], [[Lab 10.3|10.3]], [Lecture: Intro to Packet Tracer](https://champlain.instructure.com/courses/2682962/files/401277761)*

### Configure Router Interfaces

* Turn the router **On**; add modules if needed (Lab 5.1)
* Each interface: IP + mask, and enable the port (`no shutdown` / Port Status On)
* The interface IP is the default gateway for that network
* Add routes (static or RIP/OSPF), then save

```
Router> enable
Router# configure terminal
Router(config)# interface g0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# do copy run start
```

*Sources: [[Lab 5.1|5.1]], [[Lab 6.1|6.1]], [[Lab 8.1|8.1]], [Lecture: Intro to Cisco IOS](https://champlain.instructure.com/courses/2682962/files/401278113)*

### Configure PCs and Host Devices

* PC → **Desktop → IP Configuration**
* Static: IP address, subnet mask, default gateway (and DNS if needed)
* Or choose **DHCP** when a DHCP pool exists (Lab 10.4, 12.1)
* Host and gateway must share the same Net ID and mask
* Test from Desktop → Command Prompt with `ping` / `ipconfig`

*Sources: [[Lab 2.1|2.1]], [[Lab 4.2|4.2]], [[Lab 10.4|10.4]]*

### PDU vs ping

|   | Simple PDU (envelope) | ping |
| --- | --- | --- |
| Where | GUI: envelope, click source then destination | Command Prompt on the PC |
| Sends | One ICMP echo | 4 ICMP echoes with stats |
| Result | Successful / Failed in the PDU list; can resend | Replies, times, TTL, loss % |

* A PDU (Protocol Data Unit) is the general name for a packet at any layer *(added)*
* First attempts often fail while ARP resolves; wait and resend
* **Simulation mode** (bottom right) steps through packets one at a time; edit filters to pick protocols

*Sources: [[Lab 4.2|4.2]], [[Lab 8.2|8.2]], [[Lab 10.1|10.1]], [[Lab 10.3|10.3]]*

### Configure Switch Ports with VLANs

* Switch → Config → **VLAN Database**: enter number and name → Add
* End-device port → **Access**, pick one VLAN number
* Switch-to-switch (usually gigabit) port → **Trunk**, allow the needed VLANs
* Give every PC in a VLAN the same subnet

```
Switch(config)# vlan 10
Switch(config-vlan)# name Engineering
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config)# interface g0/1
Switch(config-if)# switchport mode trunk
```

CLI equivalent of the GUI steps *(added)*

*Sources: [[Lab 11.1|11.1]], [[Week 11|Week 11]], [Lecture: Intro to VLANs](https://champlain.instructure.com/courses/2682962/files/401278267)*

### Configure a Wireless Router and Join a Laptop

* Turn the router on and cable its Internet and Ethernet ports to the right places
* GUI: set IP and default gateway for the Internet (WAN) side and the LAN side
* Wireless tab: set **SSID**, security (WPA2-Personal) and passphrase
* Laptops use DHCP from the wireless router, so no manual IPs
* Laptop → Desktop → PC Wireless: create a profile with the SSID and passphrase → connect
* Test by browsing to the web server's IP

*Sources: [[Lab 12.1|12.1]], [[Week 12|Week 12]]*

***

## Troubleshooting

### Troubleshooting Process

* **1.** Gather information
* **2.** Analyze information
* **3.** Eliminate possible causes
* **4.** Formulate a hypothesis
* **5.** Test the hypothesis (most likely or easiest first)
* **6.** Solve the problem
* Lab 13-1 rules: make a plan before changing anything, change one thing at a time, take notes
* Common lab culprits: router off, port shut, wrong port cabled, wrong gateway, wrong mask, missing route, PC in wrong VLAN

> **Lecture analogy** — Kitchen light out → other lights work? (house has power) → hypothesis: bulb → swap bulb → fixed.

*Sources: [Lecture: Troubleshooting](https://champlain.instructure.com/courses/2682962/files/401277827), [Lecture: Lab 13-1](https://champlain.instructure.com/courses/2682962/assignments/41709744)*

### The 6 Troubleshooting Approaches

| Approach | How | Network example |
| --- | --- | --- |
| **Top-down** | Start at L7, go down to find the highest working layer | Other pages on server? → port 80? → ping server → ping router → cable |
| **Bottom-up** | Start at L1 and go up | Cable → ping router → ping server → port 80 → page |
| **Divide & conquer** | Split the system to find which half fails | Server pings router? yes → client-side problem |
| **Follow the path** | Test each hop from one end | `tracert` |
| **Spot the differences** | Compare working vs broken configs | `show running-config` side by side |
| **Move the problem** | Swap a part; does the problem follow it? | Different switch port, cable, AP or SSID |

* Methods can be combined; just never answer "it doesn't work" without a method

*Sources: [Lecture: Troubleshooting](https://champlain.instructure.com/courses/2682962/files/401277827), [Lecture: Lab 13-1](https://champlain.instructure.com/courses/2682962/assignments/41709744)*
