# Day 12 – IPv6 Addressing

## 1. Introduction to IPv6

IPv6 (Internet Protocol version 6) is the successor to IPv4. It was developed primarily to address the long-term limitations of the IPv4 address space and support the continued growth of Internet-connected devices and networks.

IPv4 uses a 32-bit address, providing 2^32 (4,294,967,296) possible address values. IPv6 uses a 128-bit address, providing 2^128 possible address values.

IPv4 address-conservation techniques such as private addressing, CIDR, and NAT/PAT helped extend the usable IPv4 address space, but they did not create additional IPv4 addresses. IPv6 provides a much larger address space and supports modern network designs without depending on widespread address translation.

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Address notation | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Example | 192.168.1.10 | 2001:db8:1:1::10 |
| Address capacity | 2^32 | 2^128 |
| Header size | Variable, minimum 20 bytes | Fixed 40-byte base header |
| Header checksum | Present | Not present |
| Broadcast | Supported | Not supported |
| Fragmentation | Source and routers can fragment when permitted | Only the source node fragments |

IPv4 and IPv6 can operate together. Many enterprise and cloud networks use dual-stack networking, where both protocols are enabled.

## 2. IPv6 Address Format

An IPv6 address contains 128 bits and is represented as eight groups of hexadecimal digits. Each group contains 16 bits, or up to four hexadecimal digits.

Example:

~~~text
2001:0DB8:0000:0000:0000:0000:0000:0001
~~~

Each hexadecimal digit represents four bits. Therefore, four hexadecimal digits represent 16 bits.

### 2.1 Remove Leading Zeros

Leading zeros within an individual group can be removed.

~~~text
Original:  2001:0DB8:0000:0000:0000:0000:0000:0001
Shortened: 2001:DB8:0:0:0:0:0:1
~~~

Only leading zeros are removed. Zeros in the middle or at the end of a group are not removed.

### 2.2 Compress Consecutive Zero Groups

A consecutive sequence of zero groups can be represented by a double colon (::).

~~~text
Original:   2001:DB8:0:0:0:0:0:1
Compressed: 2001:DB8::1
~~~

The double-colon notation can be used only once in an IPv6 address. If it appeared more than once, the number of omitted groups would be ambiguous.

### 2.3 Expand a Compressed Address

Consider FE80::54. An IPv6 address contains eight groups. The visible address contains two groups, so the double colon represents six omitted zero groups.

~~~text
FE80:0000:0000:0000:0000:0000:0000:0054
~~~

For consistent IPv6 documentation, use lowercase hexadecimal letters, remove leading zeros, and compress the longest consecutive sequence of zero groups. If two zero sequences have the same length, compress the first one. Do not use double-colon compression for a single zero group.

## 3. IPv4 Header Structure

An IP header contains information required to deliver a packet from its source to its destination. IPv4 has a variable-length header because it supports optional fields.

The minimum IPv4 header size is 20 bytes. When options are present, the header can be longer, up to 60 bytes.

| Field | Purpose |
|---|---|
| Version | Identifies the IP version; IPv4 uses value 4. |
| IHL (Internet Header Length) | Specifies the IPv4 header length. |
| Type of Service (ToS) / DS field | Supports traffic classification and differentiated services. |
| Total Length | Specifies the total IPv4 packet length, including header and payload. |
| Identification | Identifies fragments belonging to the same original packet. |
| Flags | Includes fragmentation-related control bits, including DF and MF. |
| Fragment Offset | Identifies a fragment's position in the original packet. |
| TTL (Time to Live) | Limits how many router hops a packet can traverse. |
| Protocol | Identifies the encapsulated protocol, such as TCP or UDP. |
| Header Checksum | Checks the IPv4 header for corruption. |
| Source Address | IPv4 address of the sender. |
| Destination Address | IPv4 address of the receiver. |
| Options and Padding | Optional information and alignment when used. |

### 3.1 IPv4 Fragmentation

When an IPv4 packet is larger than the Maximum Transmission Unit (MTU) of a link, fragmentation may be required.

- Identification helps the receiver identify fragments belonging to the same original packet.
- Flags include DF (Don't Fragment) and MF (More Fragments).
- Fragment Offset indicates where the fragment belongs in the original packet. The offset is measured in units of eight bytes.

If DF is set, a router must not fragment the packet. If the packet cannot be forwarded because it is too large, the router can return an ICMP error indicating that fragmentation is needed. The destination host reassembles the fragments.

## 4. IPv6 Header Structure

IPv6 uses a fixed 40-byte base header. Unlike IPv4, the IPv6 base header does not contain a header-length field, header checksum, or router-fragmentation fields.

| Field | Size | Purpose |
|---|---:|---|
| Version | 4 bits | Identifies IPv6; the value is 6. |
| Traffic Class | 8 bits | Supports traffic classification and handling, including QoS-related behavior. |
| Flow Label | 20 bits | Identifies packets belonging to a particular flow. |
| Payload Length | 16 bits | Length of everything following the 40-byte base header. |
| Next Header | 8 bits | Identifies the next header, which can be an extension header or an upper-layer protocol. |
| Hop Limit | 8 bits | Limits the number of forwarding hops. |
| Source Address | 128 bits | IPv6 address of the sender. |
| Destination Address | 128 bits | IPv6 address of the destination. |

### 4.1 Important IPv6 Header Fields

- **Traffic Class:** Used to classify packets and support differentiated handling of traffic.
- **Flow Label:** Identifies packets belonging to the same flow. It is not the same as Traffic Class; the two fields have different purposes.
- **Payload Length:** Specifies the length after the fixed 40-byte base header. It includes extension headers and upper-layer data, not only application data.
- **Next Header:** Identifies what follows the current header. It may identify TCP or UDP directly, or an IPv6 extension header.
- **Hop Limit:** Similar in purpose to IPv4 TTL. Each forwarding router decreases the value. A packet is discarded when the Hop Limit reaches zero.

### 4.2 Why IPv6 Does Not Have a Header Checksum

IPv6 removed the IP header checksum to reduce processing overhead at forwarding routers. Routers do not need to recalculate an IP header checksum at every hop.

This does not mean that all packet data is unchecked. Upper-layer protocols such as TCP and UDP provide their own checksum mechanisms.

### 4.3 IPv4 and IPv6 Header Comparison

| Feature | IPv4 | IPv6 |
|---|---|---|
| Minimum/base header size | 20 bytes | 40 bytes |
| Header length field | IHL | Not required |
| Header checksum | Yes | No |
| TTL / Hop Limit | TTL | Hop Limit |
| Fragmentation fields in base header | Yes | No |
| Options | IPv4 options | Extension headers |
| Protocol identification | Protocol | Next Header |
| Source address | 32 bits | 128 bits |
| Destination address | 32 bits | 128 bits |

IPv6 extension headers provide additional functions without making every field part of the fixed base header.

## 5. Fragmentation in IPv6

IPv6 handles fragmentation differently from IPv4.

- IPv6 routers do not fragment packets while forwarding them.
- The source node can fragment a packet using the IPv6 Fragment extension header when necessary.
- If a router cannot forward a packet because it exceeds the next link's MTU, it sends an ICMPv6 Packet Too Big message to the source.
- The source can reduce the packet size using Path MTU Discovery or use fragmentation where appropriate.
- The destination reassembles fragments.

| IPv4 | IPv6 |
|---|---|
| Source and routers can fragment packets when permitted. | Only the source node performs fragmentation. |
| Fragmentation fields are in the IPv4 header. | Fragmentation information is in a separate extension header. |
| DF and MF flags are used. | IPv6 uses a Fragment extension header. |
| ICMP can report that fragmentation is needed. | ICMPv6 Packet Too Big helps the source discover the path MTU. |

## 6. IPv6 Communication Types

IPv6 supports unicast, multicast, and anycast communication. It does not use broadcast addresses.

### 6.1 Unicast – One-to-One

Unicast communication sends a packet from one source interface to one destination interface.

Example: an application server sends a request to a database server's IPv6 address. The packet is intended for that particular destination.

### 6.2 Multicast – One-to-Many Group

Multicast communication sends packets to a group of interfaces that have joined a multicast group.

IPv6 uses multicast for several network functions, including Neighbor Discovery. Multicast is useful when information needs to be delivered to a selected group rather than every device on a link.

IPv6 does not use broadcast. Some functions that use broadcast in IPv4 are implemented using IPv6 multicast or other mechanisms.

### 6.3 Anycast – One-to-One-of-Many

An anycast address is assigned to more than one interface. A packet sent to that address is delivered to one of the interfaces, selected by the routing system.

The selected destination is commonly described as the nearest instance, but "nearest" means the instance selected by routing—not necessarily the one that is geographically closest.

Anycast can be used with IPv4 as well as IPv6. It can be useful in distributed services, where routing directs clients toward an available network instance.

### 6.4 Communication Types Comparison

| Communication type | Meaning |
|---|---|
| Unicast | One sender to one destination interface |
| Multicast | One sender to a group of subscribed interfaces |
| Anycast | One sender to one of multiple interfaces sharing the address |
| Broadcast | Not supported in IPv6 |

Multicast is not a universal replacement for every IPv4 broadcast behavior. IPv6 uses specific multicast groups and protocols for the functions that require group communication.

## 7. IPv6 Address Categories and Scopes

It is important to distinguish address types from address scopes. The main unicast address categories covered here are link-local, unique local, and global unicast.

### 7.1 Link-Local Unicast Address

A link-local address is used for communication on the same local link. It is not forwarded by routers to other links.

The reserved link-local prefix is:

~~~text
FE80::/10
~~~

A link-local address is normally configured automatically when an IPv6 interface becomes enabled. It is important for local IPv6 operations, including Neighbor Discovery.

Example:

~~~text
FE80::1322:33FF:FE44:5566
~~~

A link-local address is similar in concept to IPv4 link-local addressing, which uses:

~~~text
169.254.0.0/16
~~~

Both are intended for communication within a local link. They are not substitutes for globally routed addresses.

**Prefix clarification:** FE80::/10 is the reserved IPv6 link-local prefix. A common interface subnet length is /64; these are not the same thing.

### 7.2 Unique Local Address (ULA)

A Unique Local Address is intended for communication within a site, organization, or connected private network.

The ULA prefix is:

~~~text
FC00::/7
~~~

Locally assigned ULAs commonly use:

~~~text
FD00::/8
~~~

ULAs are similar in purpose to private IPv4 addresses such as 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16.

They can be routed within an organization and between connected sites, but they are not intended to be routed across the public Internet.

**Important terminology:** The correct modern term is Unique Local Address. The old IPv6 site-local range FEC0::/10 was deprecated and should not be used for new network designs.

### 7.3 Global Unicast Address (GUA)

A Global Unicast Address is a globally scoped unicast address intended for communication across routed networks.

The commonly allocated Global Unicast Address range is:

~~~text
2000::/3
~~~

A global IPv6 address does not automatically make a device reachable from the Internet. Routing, firewall rules, security groups, network ACLs, and other policies still determine whether traffic can reach it.

### 7.4 Address Categories Comparison

| Address category | Prefix | Main purpose |
|---|---|---|
| Link-local | FE80::/10 | Communication within the same link |
| Unique Local Address | FC00::/7 | Private organizational or local network communication |
| Common locally assigned ULA range | FD00::/8 | Locally assigned unique local addresses |
| Global Unicast | Commonly 2000::/3 | Globally routed unicast communication |
| Deprecated site-local | FEC0::/10 | Historical range; do not use for new designs |

## 8. IPv6 Link-Local Address Autoconfiguration

IPv6 interfaces normally configure a link-local address automatically when IPv6 is enabled. This allows devices on the same link to communicate even before a global or unique-local address is configured.

The interface identifier is the lower 64 bits in the common 64-bit interface-ID format. However, it does not always have to be generated from the device's MAC address.

IPv6 address configuration can use different mechanisms, including:

- Stateless Address Autoconfiguration (SLAAC).
- DHCPv6.
- Manual configuration.
- A combination of mechanisms, depending on the network design.

SLAAC uses information advertised by IPv6 routers to help a host configure an address. Link-local addressing is also used for local IPv6 communication and Neighbor Discovery.

### 8.1 Link-Local Address and IPv4 APIPA Comparison

| IPv4 link-local | IPv6 link-local |
|---|---|
| Uses 169.254.0.0/16 | Uses FE80::/10 |
| 32-bit address | 128-bit address |
| Used on the local link | Used on the local link |
| Not routed by routers | Not routed by routers |
| Commonly associated with IPv4 link-local autoconfiguration | Normally configured automatically on an enabled IPv6 interface |

## 9. Modified EUI-64 Interface Identifier

Modified EUI-64 is a traditional method for creating a 64-bit IPv6 interface identifier from a 48-bit MAC address.

The process is:

1. Start with the 48-bit MAC address.
2. Divide the MAC address into its first three and last three bytes.
3. Insert FF:FE between those two parts.
4. Invert the Universal/Local (U/L) bit in the first byte.

Example MAC address:

~~~text
11:22:33:44:55:66
~~~

**Step 1 – Divide the MAC address:**

~~~text
11:22:33    44:55:66
~~~

**Step 2 – Insert FF:FE:**

~~~text
11:22:33:FF:FE:44:55:66
~~~

**Step 3 – Invert the U/L bit in the first byte:**

~~~text
11 becomes 13
~~~

The resulting Modified EUI-64 interface identifier is:

~~~text
13:22:33:FF:FE:44:55:66
~~~

When represented as the lower 64 bits of an IPv6 address:

~~~text
1322:33FF:FE44:5566
~~~

A sample link-local address using this interface identifier is:

~~~text
FE80::1322:33FF:FE44:5566
~~~

### 9.1 Modern Interface Identifier Practices

EUI-64 remains useful for understanding traditional IPv6 address construction and recognizing addresses generated by older systems.

However, embedding a stable MAC address in an IPv6 interface identifier is not recommended as the default approach for modern stable SLAAC addresses. It can expose a device's hardware identifier and make it easier to correlate the device's activity across networks.

Modern IPv6 implementations can use stable, opaque interface identifiers and temporary addresses to improve privacy. Therefore, an IPv6 interface identifier should not be assumed to contain a MAC address.

## 10. NAT and IPv6

NAT is widely used in IPv4 networks because private IPv4 devices often share a smaller number of public IPv4 addresses.

For example, multiple private IPv4 instances in a cloud subnet can access the Internet through a NAT Gateway. The gateway translates their private source addresses for supported outbound connectivity.

IPv6 provides a much larger address space, so widespread address sharing is not required in the same way. A device can have a global IPv6 address while still being protected by firewall and security policies.

Important distinctions:

- NAT performs address translation.
- A firewall filters traffic according to security rules.
- NAT is not a replacement for a firewall.
- A global IPv6 address does not automatically mean that inbound traffic is permitted.
- IPv6 networks still require security groups, firewall policies, routing controls, and monitoring.

IPv6 deployments should use explicit traffic-filtering policies rather than assuming that address translation provides security.

## 11. IPsec and IPv6 Security

IPsec is a suite of protocols used to provide network-layer security services such as authentication, integrity, and encryption.

IPsec can be used with both IPv4 and IPv6. IPv6 supports IPsec, but this does not mean that every IPv6 connection automatically uses IPsec or that a VPN tunnel is created by default.

Earlier IPv6 specifications placed stronger mandatory implementation requirements on IPsec. Current IPv6 node requirements treat IPsec support as a SHOULD rather than requiring every IPv6 connection to use it.

### 11.1 ESP and NAT Traversal

ESP (Encapsulating Security Payload) is an IPsec protocol that can provide confidentiality, integrity, and authentication.

Traditional NAT devices can create complications for some IPsec traffic because address and port translation can affect packet handling. NAT Traversal (NAT-T) addresses this by encapsulating ESP traffic inside UDP so it can pass through NAT devices.

NAT does not make IPsec universally impossible. NAT-T is a standardized solution for supported scenarios.

## 12. IPv6 Mobility and Address Changes

A global IPv6 address is associated with an interface and its network prefix. When a device moves to a different network, it will generally configure an address using the new network's prefix.

Having a global IPv6 address does not automatically allow a device to keep the same address while moving between unrelated networks.

Maintaining a stable identity while changing networks requires additional mechanisms, such as Mobile IPv6 or an overlay/VPN design. This is separate from ordinary global IPv6 addressing.

## 13. IPv6 in DevOps and Multi-Cloud Networking

IPv6 is relevant to modern cloud networking because AWS and Azure support IPv6 networking, including dual-stack designs in supported services.

A DevOps or cloud engineer should understand how IPv6 affects:

- VPC and VNet address planning.
- Subnet prefixes and address allocation.
- Route tables and next-hop selection.
- Security groups and Network Security Groups.
- Network ACLs and firewall policies.
- Load balancers and application endpoints.
- Hybrid connectivity and VPN designs.
- Dual-stack application deployments.
- Network troubleshooting and monitoring.

### 13.1 AWS VPC

AWS VPCs can be configured for IPv4-only, IPv6-only in supported scenarios, or dual-stack networking depending on the service and architecture.

An IPv6 deployment requires attention to:

- Associating an IPv6 CIDR block with the VPC.
- Assigning IPv6 prefixes to subnets.
- Configuring route tables for the required IPv6 destinations.
- Configuring security group and network ACL rules.
- Assigning IPv6 addresses to supported resources.
- Selecting appropriate IPv6 connectivity, such as an egress-only Internet Gateway for supported outbound-only IPv6 internet access.

An IPv6 address alone does not provide connectivity. The route table and security controls must also permit the intended traffic.

### 13.2 Azure Virtual Network

Azure Virtual Network supports IPv4 and IPv6 networking in supported configurations. A dual-stack design uses IPv4 and IPv6 address spaces and corresponding subnet configuration.

When planning Azure IPv6 networking, review:

- VNet address spaces.
- IPv6 subnet prefixes.
- Route tables and user-defined routes.
- Network Security Group rules.
- Load balancer and service support.
- Connectivity between VNets and on-premises networks.

Not every Azure networking service or feature supports IPv6 in exactly the same way. Service-specific limitations should be checked during architecture design.

### 13.3 Why Dual-Stack Networking Matters

In a dual-stack environment, applications and hosts can communicate using both IPv4 and IPv6.

This is useful during migration because existing IPv4 systems can continue operating while IPv6 connectivity is introduced and tested.

A successful dual-stack design requires both protocol paths to be considered. An application may work over IPv4 but fail over IPv6 if the IPv6 route, firewall rule, DNS record, or service listener is missing.

## 14. Key Takeaways

- IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
- IPv6 addresses are written as eight groups of hexadecimal digits.
- Leading zeros can be removed, and consecutive zero groups can be compressed using :: once per address.
- IPv4 has a variable-length header with a minimum size of 20 bytes.
- IPv6 has a fixed 40-byte base header and can use extension headers.
- IPv6 does not have a base-header checksum.
- IPv6 routers do not fragment packets; the source node handles fragmentation.
- IPv6 supports unicast, multicast, and anycast, but not broadcast.
- Anycast selects a destination through routing; it does not necessarily select the geographically closest instance.
- Link-local addresses use FE80::/10 and are not routed beyond the local link.
- Unique Local Addresses use FC00::/7; locally assigned ULAs commonly use FD00::/8.
- The old site-local range FEC0::/10 is deprecated.
- Global Unicast Addresses are commonly allocated from 2000::/3, but a global address does not automatically permit Internet reachability.
- EUI-64 is a traditional MAC-derived interface identifier method; modern stable SLAAC addresses should not default to embedding a MAC address.
- IPv6 supports automatic address configuration through mechanisms such as SLAAC.
- NAT is not a firewall, and IPv6 still requires explicit security policies.
- IPsec can be used with IPv4 and IPv6; IPv6 does not automatically encrypt traffic.
- AWS and Azure support IPv6 in their networking services, but service capabilities and configuration requirements must be checked.

## 15. Final Understanding

IPv6 is more than an address format with a larger number of available addresses. It introduces changes to packet headers, address configuration, communication methods, fragmentation, and network operations.

For DevOps and cloud networking, understanding IPv6 helps with VPC/VNet design, subnet allocation, route configuration, security policies, dual-stack deployments, and troubleshooting. IPv4 and IPv6 can coexist, so network engineers need to understand both protocols and verify that routing and security controls are correct for each one.
