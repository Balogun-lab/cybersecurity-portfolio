Objective : Analyze network traffic to understand common protocols and identify activity that may require further investigation.


Lab environment and tools:
Windows 11 host

Ubuntu and Windows 10 virtual machines

Wireshark

tcpdump

VirtualBox networking



Investigation steps:
Captured network traffic on an available network interface.

Reviewed DNS queries and responses.

Examined TLS Client Hello packets and visible server name information.

Observed DHCP and mDNS traffic.

Reviewed TCP connection states and flags.

Examined FIN, ACK, and RST behavior.

Used tcpdump on Ubuntu to capture traffic when direct VM-to-VM traffic was not visible on the host.



Evidence or screenshots



Findings:
Observed DNS traffic and name-resolution activity.

Identified TLS handshake information.

Observed mDNS traffic to multicast addresses.

Reviewed TCP connection states such as ESTABLISHED, TIME_WAIT, and CLOSE_WAIT.

Learned that traffic between virtual machines may not appear in a host capture depending on the network configuration.



conclusions:Packet analysis helps an analyst understand normal network behavior and investigate suspicious communication. A missing packet in one capture does not prove that communication did not occur; the capture interface and network path must also be considered.



Skills demonstrated: Wireshark, tcpdump, DNS analysis, TLS analysis, TCP/IP fundamentals, packet capture.




