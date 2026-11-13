# Week 12 - Wireless
## Wired vs. wireless
* some networks use Ethernet to connect devices, others use wireless
### Benefits of Wi-Fi
* increased mobility (phones, laptops)
* easy to set up quickly, lots of people connecting
* scalable and cost effective
## IEEE 802.11
* the standard defines:
  * physical layer - how bits move through the air
  * MAC layer - addressing and avoiding collisions
* **DSSS** - Direct Sequence Spread Spectrum
* **FHSS** - Frequency Hopping Spread Spectrum
* **OFDM** - Orthogonal Frequency-Division Multiplexing
## Wi-Fi standards
* lots of flavors of Wi-Fi, we need to know:
  * how far the signal can reach
  * how much data it can send
  * is it backward compatible with older standards
> different standards are like cars - race car vs. 18-wheeler vs. station wagon
* some standards are older and are only used for specific cases
* newest standards have high data rates and work on multiple frequencies
* supports lots of IoT devices, supports longer battery life, increases network efficiency, etc.

| **Standard** | **Wi-Fi Name** |
| :--- | :--- |
| 802.11ax | Wi-Fi 6 |
| 802.11ac | Wi-Fi 5 |
* some devices only support older standards - important that the network is compatible
## Wireless management protocols
* **Authentication** - confirming identity
* **Association** - allocating resources
* **Packet delivery** - ensures data gets to its destination
* **Privacy** - encryption
## Access points and SSIDs
* access points are used to transmit the wireless signal and connect back to the wired network
* **SSID** (Service Set Identifier) - "name" of the wireless network
* used to identify which wireless clients are allowed to connect to the network
* the access point uses the SSID to determine if the client is a member of the wireless network
> SSID ≈ VLAN
* your SSID determines who can communicate with you, how secure the connection is, and what resources are allocated
* more SSIDs = less bandwidth and fewer resources the transceivers can give
## Interference and channels
* Wi-Fi interference - when too many devices are using a Wi-Fi signal they can interfere with each other
* to combat interference, Wi-Fi frequencies have a spectrum of channels
* 2.4 GHz band has 11 channels, each about 20 MHz, some overlap
> really only use channels 1, 6, and 11
* 5 GHz has even more channels
* usable channels have to be spaced out from each other so they don't overlap
* if channels overlap, transmissions interfere and collide (retransmissions, slower speeds)
* **site surveys** - used to map where channels are and which transceivers are using them
* helps to find interference and overlap of channels
* signal degrades as it passes through walls and floors
