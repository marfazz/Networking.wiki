
# Network Layers

**Layer 1: The Physical Layer**

_can be made up of coaxial cable, radio waves, and of course, Ethernet cables. The physical layer has no intelligence. The data link layer controls how it's used._

**Layer 2: The Data Link Layer**

_The data link layers transforms the network's upper layers into signals transmitted over the wire._

**Layer 3: Network**

_The network layer maps connectivity between hosts. A single chunk of network data is called a packet._

**Layer 4: Transport**

_The Data you care about flows on the transport layer. The 3 layers above are there to support the transport layer. A piece of transport layer data is a segment. The Three most important transport layer protocols are, Internet Control Message Protocol (ICMP), The Transmission control protocol (TCP), and the User Data gram Protocol (UDP)._ 

_ICMP handles low level connectivity messages between hosts. ICMP is where hosts respond to ping requests and tell traffic to go around the other way. Most of the time, ICMP runs silently in the background._

_UDP and TCP carry application data between hosts. UDP offers the minimal services needed to transmit data over the network. UDP is meant for where reliability is handled by the application, instead of the network. TCP, or Transmission Control Protocol, includes, error checking, congestion control, and re-transmission of lost data, however, it lacks the flexibility and simplicity of UDP._


**Network Layers and Trouble Shooting Tools**


| Layer         | Name          | Suggested Tools |
| ------------- | ------------- | ------------ |
| 1 | physical  | link light, ipconfig/ifconfig, cable replacement |
| 2 | datalink | arp, ND, tcpdump |
| 3 | network | ping, tracroute |
| 4 | transport | netstat, netcat, tcpdump |
| 5+ | yours | logs, debuggers |