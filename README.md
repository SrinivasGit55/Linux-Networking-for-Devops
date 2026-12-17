# Linux Networking for DevOps

This repository contains beginner-friendly networking notes, subnetting explanations, and DevOps-focused Linux networking concepts.

## Daily / Topic Notes

- [Day 01 - Network Basics](./Day_01-Network-Basics.md)
- [Day 02 - IP Addressing](./Day_02-IP-Addressing.md)
- [Day 03 - IPv4 Addressing](./Day_03-IPv4-Addressing.md)
- [Day 04 - Subnetting Deep Dive](./Day_04-Subnetting-Deep-Dive.md)
- [Day 05 - Subnetting and Supernetting](./Day_05-Subnetting-and-Supernetting.md)
- [Day 06 - Inter-Networking Devices](./Day_06-Inter-Networking-Devices.md)
- [Day 07 - DHCP, TCP, and Port Numbers](./Day_07-DHCP-TCP-and-Port-Numbers.md)
- [Day 08 - Subnetting Practice Questions](./Day_08-Subnetting-Practice-Questions.md)
- [Day 9 - Switching, VLANs, Network Design & Linux Networking](./Day_09-Switching-VLANs-and-Linux-Networking.md)
- [Day 10 - Routing Basics](./Day_10-Routing-Basics.md)
- [Day 11 - Advanced Routing Concepts](./Day_11-Advanced-Routing-Concepts.md)
- [Day 12 - IPv6 Addressing](./Day_12-IPv6-Addressing.md)
- [Day 13 - Network Ports and Protocols](./Day_13-Network-Ports-and-Protocols.md)
- [Day 14 - Ports and Protocols Required for a Junior DevOps Engineer](./Day_14-Ports-and-Protocols-for-DevOps.md)

## Repository Purpose

This repository is designed for practical learning in:
- Linux networking
- IPv4 and IPv6 addressing
- CIDR and subnetting
- CCNA-style networking fundamentals
- DevOps network design and troubleshooting

## Key Topics Covered

- Network fundamentals
- OSI and TCP/IP model
- IP addressing basics
- Private vs public IPs
- NAT
- IPv4 addressing flow
- IPv6 address format, compression, and address scopes
- IPv4 and IPv6 header structures and fragmentation
- IPv6 unicast, multicast, anycast, link-local addressing, and SLAAC
- CIDR and classless addressing
- Class C subnetting
- Borrowing bits from host portion
- Magic table for Class C
- Network ID, broadcast ID, valid hosts
- VLSM and efficient subnet allocation
- AWS VPC and cloud subnetting examples
- Docker and Kubernetes networking basics
- Firewall and security CIDR examples
- Practical network troubleshooting
- Inter-networking devices: hubs, switches, and routers
- MAC learning, flooding, and forwarding
- ARP and IPv6 Neighbor Discovery
- Default gateways and routed packet flow
- DHCP, DORA, DHCP relay, and address pools
- TCP connection establishment, windowing, flow control, and congestion control
- Common TCP/UDP ports and end-to-end FTP communication
- ARP, routing, NAT, TTL, and Ethernet FCS/CRC
- Subnetting practice using CIDR prefixes, block sizes, network IDs, and broadcast IDs
- Routing tables, route selection, and Longest Prefix Match (LPM)
- Static, default, host, and backup routes
- Linux route configuration, next-hop selection, and IP forwarding
- AWS VPC and Azure VNet route tables, gateways, peering, and virtual appliances
- VLAN segmentation, ARP behavior, and ICMP/ping troubleshooting
- Linux network diagnostic commands and real-world routing troubleshooting
- Dynamic routing concepts and BGP in cloud networking
- IPv6 address planning and dual-stack cloud networking
- Network ports, source and destination ports, port ranges, and sockets
- TCP and UDP communication, TCP handshake, and transport reliability
- HTTP/HTTPS, FTP/FTPS/SFTP, SMTP, POP3, and IMAP
- TLS/SSL, WebSocket, QUIC, and HTTP/3
- BGP, autonomous systems, RPKI, and ICMP diagnostics
- Common service ports and Linux socket inspection with `ss`
- AWS Security Groups, Azure NSGs, Docker port mapping, and connectivity troubleshooting
- Essential ports for junior DevOps engineers across Linux, web services, databases, CI/CD, Docker, Kubernetes, monitoring, and Windows administration
- Port prioritization (must know, should recognize, and learn when needed)
- Linux port inspection and connectivity testing with `ss`, `nc`, `curl`, `nslookup`, and `dig`
- Cloud firewall rules and practical port-based troubleshooting in AWS Security Groups and Azure NSGs

## Recommended Learning Order

1. Start with Day 01 - Network Basics
2. Study Day 02 - IP Addressing
3. Understand CIDR and classless addressing
4. Learn Class C subnetting with the magic table
5. Practice subnet calculations using ipcalc
6. Study VLSM and efficient IP planning
7. Apply subnetting in DevOps and cloud networking scenarios
8. Study device behavior with CCNA internetworking concepts
9. Learn DHCP, TCP communication, port numbers, and end-to-end packet flow
10. Solve the subnetting practice questions and review the step-by-step calculations in Day 8
11. Study switching, VLAN segmentation, network design, and Linux networking in Day 9
12. Learn routing fundamentals, default gateways, ARP, routing tables, static and dynamic routing, and routing protocols in Day 10
13. Continue with advanced routing concepts in Day 11, including route selection, Longest Prefix Match, Linux static routes, IP forwarding, cloud route tables, ARP, ICMP/ping, and practical network troubleshooting
14. Study IPv6 addressing in Day 12, including address notation and compression, IPv4/IPv6 header differences, fragmentation, unicast/multicast/anycast, address scopes, link-local autoconfiguration, EUI-64, and cloud dual-stack networking
15. Study network ports and protocols in Day 13, including port ranges, sockets, TCP/UDP, common application protocols, TLS, WebSocket, QUIC, BGP, ICMP, cloud firewall rules, Docker port mapping, Linux socket commands, and connectivity troubleshooting
16. Learn the ports and protocols commonly encountered by junior DevOps engineers in Day 14, covering Linux administration, web traffic, databases, CI/CD tools, Docker, Kubernetes, monitoring, Windows administration, cloud firewall rules, and practical connectivity troubleshooting

## Notes

This repository is intended for:
- beginner network learners
- Linux administrators
- DevOps engineers
- cloud engineers
- interview preparation for networking and DevOps roles

## Review Reminder

Use the daily topic files as classroom notes, then practice by solving subnetting questions manually and verifying with ipcalc.
