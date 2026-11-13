# Wireless Standards
## Widely used 802.11 standards

| **IEEE Standard** | **Wi-Fi Name** | **Year Released** | **Frequency** | **Max Data Rate** |
| :--- | :--- | :--- | :--- | :--- |
| 802.11b | Wi-Fi 1 | 1999 | 2.4 GHz | 11 Mbps |
| 802.11a | Wi-Fi 2 | 1999 | 5 GHz | 54 Mbps |
| 802.11g | Wi-Fi 3 | 2003 | 2.4 GHz | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2009 | 2.4 GHz & 5 GHz | 600 Mbps |
| 802.11ac | Wi-Fi 5 | 2014 | 2.4 GHz & 5 GHz | 1.3 Gbps |
| 802.11ax | Wi-Fi 6 | 2019 | 2.4 GHz & 5 GHz | 10-12 Gbps |
## Physical layer technologies
* **DSSS** - Direct Sequence Spread Spectrum (802.11b)
* **FHSS** - Frequency Hopping Spread Spectrum (not widely used)
* **OFDM** - Orthogonal Frequency Division Multiplexing (802.11a/g/n)
* **Infrared** (special cases)
## 2.4 GHz channels
* 11 channels, each 20 MHz wide, but only 100 MHz of total bandwidth - so channels overlap
* each channel's center is 5 MHz from the next one
> only 3 usable non-overlapping channels: **1, 6, and 11**
* 5 GHz has many more channels
## Wi-Fi security (WPA2)
* provides authentication and encryption
* **Pre-Shared Key (PSK)** - one password for the SSID (cafe Wi-Fi with the password on the board)
* **Enterprise** - integrated with the organization's directory (Champ-Student with username/password)
## Managing access points

| **Method** | **How it works** | **Good for** |
| :--- | :--- | :--- |
| Direct control ("fat AP") | each AP configured on its own | single AP, small business, home |
| Controller-based ("thin AP") | APs get config from a central controller (appliance or VM) | multi-AP deployments |
| Cluster | APs form a mesh, config on 1 AP is shared to the others | a few APs, simple config |
| Controller-less | APs get config from a cloud service (Cisco Meraki, Aruba Central) | increasingly popular |
