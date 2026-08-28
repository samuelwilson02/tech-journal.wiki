## How Data Travels
* data is sent in packets, need an IP address to send it, DNS converts to a human friendly hostname
* every packet has headers with sender/receiver addresses
* packets first go to NIC (Network Interface Controller on the motherboard), then the router which acts as a gateway and sends the packets forward
* routers pass traffic hop-by-hop using routing tables until the packet reaches the recipients local router
** uses the IP + MAC to find the exact device
* 