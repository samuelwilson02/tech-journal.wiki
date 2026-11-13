# Router Commands
## Static routes
* syntax: `ip route <network> <subnet mask> <next hop IP> [interface]`
```
ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1
```
* use the **network** address (e.g. 192.168.3.0/24), not a host address
* the next hop IP has to be on a network shared between the 2 routers
> directly connected networks don't need a static route

| **Network** | **Mask** | **Next Hop** | **Command** |
| :--- | :--- | :--- | :--- |
| 129.170.60.0 | /23 | 153.104.1.2 | `ip route 129.170.60.0 255.255.254.0 153.104.1.2` |
| 129.170.149.0 | /24 | 153.104.1.2 | `ip route 129.170.149.0 255.255.255.0 153.104.1.2` |
| 129.170.150.0 | /24 | 153.104.1.2 | `ip route 129.170.150.0 255.255.255.0 153.104.1.2` |
## RIPv2
* enable RIP: `router rip`
* use version 2: `version 2`
* advertise each connected network: `network <network address>`
```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# network 192.168.3.0
R1(config-router)# network 192.168.1.0
```
