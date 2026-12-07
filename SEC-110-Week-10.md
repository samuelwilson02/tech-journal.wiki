# Week 10 - Network Security
## Why it Matters
* more devices = more vulnerabilities, every connected device could be vulnerable
* balance security and convenience
* network attacks can lead to data breaches, financial losses, and privacy violations
> Allianz Life (2025) - a third-party cloud vendor was hacked, exposing data of most of its 1.4 million US customers → you're only as secure as your partners

***

## Common Network Threats
### Passive attacks
* monitoring traffic without changing it
* **Packet sniffing** - capturing data with tools like Wireshark
* **Traffic analysis** - studying patterns to gather intel
* **Man-in-the-middle** - intercepting and altering private communications

### Active attacks
* **Denial of Service (DoS)** - overwhelming network resources
* **Distributed DoS (DDoS)** - using multiple compromised systems (botnet)
* **IP spoofing** - faking an IP address to impersonate another device
* **Session hijacking** - taking over someone's active login

### Social engineering
* tricking people into giving up info
* **Phishing** - fake emails/sites to steal data
* **Pretexting** - pretending to be someone trustworthy

***

## Network Vulnerabilities
* **unencrypted communications** - sent in plaintext
* **weak authentication** - default passwords, etc.
* **unpatched systems** - known flaws not updated
* **misconfigured devices** - routers, switches, firewalls

***

## Security at Each OSI Layer
| **Layer** | **Risks** |
| :--- | :--- |
| Physical (1) | physical access - locked server rooms, cable protection, don't allow physical access to cables, wireless signal interception, rogue access points, cable tapping |
| Data Link (2) | MAC spoofing (changing identifiers), ARP poisoning, VLAN security (isolating network segments) |
| Network (3) | IP spoofing (faking packet source addresses), routing attacks (manipulating network paths), ICMP attacks (ping floods) |
| Transport (4) | port scanning (finding open services), TCP hijacking (taking over connections), UDP flooding |
| Upper (5-7) | application vulnerabilities, design flaws, using legitimate protocols to spread threats (malware delivery) |
* apps are targeted because they aren't security tested as much as they should be

***

## Network Defense Strategies
* **Defense in depth** - security needs layers and redundancy, no single point of failure
> the security onion - attackers have to peel through every layer
* **Network segmentation**
  * separating private and public networks (DMZ)
  * VLANs - virtual network isolation
  * subnetting - limiting broadcast domains and access
* **Access controls (AAA)**
  * **Authentication** - proving identity (passwords, certificates, biometrics)
  * **Authorization** - what privileges you have
  * **Accounting** - monitoring and logging access

### Firewalls
* **Packet filtering** - examining individual packets (IPs, ports)
* **Stateful inspection** - tracking connection states
* **Deep packet inspection** - filtering at the application layer
* firewall rules can allow, deny, and log traffic

### Intrusion Detection/Prevention (IDS/IPS)
* **Network IDS** - monitoring for suspicious traffic patterns across the network
* **Host-based IDS** - monitoring individual systems
* **Signature-based detection** - recognizes known attack patterns
* **Anomaly-based detection** - looks for unusual behavior

***

## Encryption and Secure Protocols
* using basic cryptography - symmetric/asymmetric encryption, hashing, certificates, digital signatures
* replacing insecure protocols:

| **Insecure** | **Secure** |
| :--- | :--- |
| HTTP | HTTPS (SSL/TLS) |
| Telnet | SSH |
| FTP | SFTP/FTPS |
| SMTP | SMTPS |

### VPNs
* create an encrypted tunnel over untrusted networks (like the internet)
* **Site-to-site** - connects office locations
* **Remote access** - secure connections for remote workers
* tunneling protocols - IPSec, L2TP, OpenVPN

### Wi-Fi Security
* **WEP** - weak, easily broken
* **WPA/WPA2** - stronger protection
* **WPA3** - latest standard
* **Enterprise vs. Personal** - individual logins with an auth server vs. one shared password
