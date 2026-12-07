# Week 4 - Networking Basics
## Postal Mail Analogy
| **Letter** | **Packet** |
| :--- | :--- |
| 1. look up recipient address | 1. look up recipient address - DNS converts hostname to IP address |
| 2. put letter in addressed envelope, write recipient and return address | 2. add headers to data, include recipient/sender IP |
| 3. put letter in mailbox | 3. send packet to NIC |
| 4. mail carrier picks up letter, letter is taken to post office | 4. transmits to network via default gateway (local router) |
| 5. post office sorts and sends to next facility | 5. router sends packet to next router |
| 6. postal service has routing lists so they know where to send next | 6. uses routing table of IP networks |
| 7. ends at local post office of recipient | 7. ends at local router of recipient |
| 8. mail carrier delivers to recipient | 8. routers/switches send to recipient using host ID and MAC address |

***

## Network Addressing
* 3 components to a computer's network address
1. **Net ID** (192.168.11.113) - first part of the IP → like a zip code
2. **Host ID** (192.168.11.**113**) - final part of the IP → like a street address
3. **MAC address** (00:0A:45:9D:67:16) - unique to every network adapter
  * first half (00:0A:45) = organization/vendor ID
  * second half (9D:67:16) = unique NIC-specific ID
* an IP address is 32 bits, divided into 4 octets
* the **subnet mask** defines how many bits are in the Net ID
  * example: 129.170.18.220 /24 → Net ID = 129.170.18, Host ID = 220

***

## DNS - Domain Name System
* hierarchical system that translates website names to IPs, like a phonebook for the internet
* user requests the IP from DNS → requests HTTPS from the server for the actual website using the IP
* example: my.champlain.edu → 216.93.150.217
* 8.8.8.8 is Google's public DNS server, not the IP of google.com itself

### DNS Hierarchy
* **Top Level Domains (TLDs)** - .com, .org, .edu, .mil, .uk
* **Organizations** - google, amazon, dartmouth
* **Subdomains** - www, app, blog
* **Subdirectories** - /blog, /home, /user, etc.
> full website - www.dartmouth.edu/home

***

## OSI Model
* 7 layer system, defines the different stages data goes through in a network and the devices it interacts with
1. **Physical** - wires and signals (carries data)
2. **Data Link** - getting data across the wires (MAC addresses)
3. **Network** - finding the best route (IP addresses/routers)
4. **Transport** - keeping data in order (TCP/UDP)
5. **Session** - managing connections, keeping you connected
6. **Presentation** - translation, converting data into a format your device understands
7. **Application** - what you see and use (apps)

***

## Wireshark
* tool for capturing network data (sniffing)
* sees all traffic to and from the local host
* parses packet headers and displays the info in an organized way
* can add filters to show specific sessions, protocols, hosts, etc.
