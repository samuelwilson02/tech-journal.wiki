# DHCP DORA
## What DHCP gives a client
* IP address
* subnet mask
* default gateway
* DNS server address
## DORA

| **Step** | **Direction** | **What happens** |
| :--- | :--- | :--- |
| **D**iscover | client -> broadcast | "help, I need an IP address!" - client looks for a DHCP server |
| **O**ffer | server -> client | server offers an IP lease |
| **R**equest | client -> server | client asks to use the offered lease |
| **A**cknowledgement | server -> client | server confirms the lease was accepted |
## Why 4 steps instead of 2?
* there can be multiple DHCP servers for redundancy, so a client could get multiple offers
* without a confirmation step, an attacker could spoof lots of requests and use up every IP (denial of service)
## DHCP operations
* **Initialization** - DORA
* **Renewing** - client asks to keep using its lease
* **Rebinding** - if the original server doesn't answer, client broadcasts to see if another DHCP server will let it keep the same IP
