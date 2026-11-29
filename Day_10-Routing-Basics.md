# Day 10 – Routing Basics

## 1. Introduction to Routing

Routing is the process of determining how data packets travel from a source network to a destination network.

In networking, switches and routers perform different responsibilities:

- **Switch:** Connects devices within a local network and forwards Ethernet frames using MAC addresses.
- **Router:** Connects different IP networks and forwards packets using destination IP addresses and routing information.

After understanding switching, the next important concept is routing. Routers help devices communicate even when they belong to different networks.

This knowledge is useful in traditional networking as well as cloud environments such as AWS VPC and Azure VNet.

## 2. Reviewing Data Flow and TCP Three-Way Handshake

Before understanding routing, it is useful to review how data travels through a network.

Consider a client trying to establish an FTP connection with a server.

Example network information:

| Device | IP Address |
|---|---|
| Client | `10.1.1.10` |
| Server | `30.1.1.10` |

Assume the client wants to connect to the server using FTP on TCP port 21.

### 2.1 TCP Three-Way Handshake

TCP establishes a connection using a three-way handshake.

The sequence is:

1. **SYN:** The client sends a connection request to the server.
2. **SYN-ACK:** The server acknowledges the request and responds with its own SYN.
3. **ACK:** The client acknowledges the server's response.

```text
Client                         Server
  |                              |
  | -------- SYN --------------> |
  |                              |
  | <------ SYN-ACK ------------ |
  |                              |
  | -------- ACK --------------> |
  |                              |
  |    TCP Connection Established|
```

The client uses a source port selected for the connection and destination port 21 for the FTP control connection.

TCP operates at the transport layer. Routing is required to deliver the TCP segments between networks.

## 3. IP Addresses and MAC Addresses During Communication

When a client communicates with a server in another network, both Layer 2 and Layer 3 addressing are involved.

Consider:

```text
Client → Switch → Router 1 → Router 2 → Server
```

The client creates an IP packet containing:

- Source IP: `10.1.1.10`
- Destination IP: `30.1.1.10`

During ordinary routing without NAT:

- Source and destination IP addresses normally remain unchanged.
- Source and destination MAC addresses change at each routed Ethernet hop.
- Each router removes the incoming Layer 2 framing and creates new Layer 2 framing for the outgoing link.

### 3.1 Example of MAC Address Changes

| Network hop | Source MAC | Destination MAC |
|---|---|---|
| Client → Router 1 | Client MAC | Router 1 MAC |
| Router 1 → Router 2 | Router 1 MAC | Router 2 MAC |
| Router 2 → Server | Router 2 MAC | Server MAC |

The important distinction is:

- IP addresses identify the source and destination at the network layer.
- MAC addresses provide local link-layer delivery.

A router also modifies certain IP header fields during forwarding. For example, it decrements the IPv4 TTL and updates the IPv4 header checksum.

NAT is another exception: it can modify IP addresses and sometimes transport-layer port information.

## 4. Default Gateway

A default gateway is the router or Layer 3 device that a host uses to send traffic to destinations outside its local network when no more specific route is available.

Consider:

```text
Client IP:        10.1.1.10
Subnet Mask:      255.255.255.0
Default Gateway:  10.1.1.1
Destination IP:   30.1.1.10
```

The client checks whether the destination belongs to its local subnet.

The client belongs to:

```text
10.1.1.0/24
```

The destination belongs to another network:

```text
30.1.1.0/24
```

Therefore, the client sends the packet to its default gateway, `10.1.1.1`.

### 4.1 Who Decides the Gateway IP Address?

The network administrator decides which valid IP address will be assigned to the router interface acting as the gateway.

For example:

```text
Router Interface:  10.1.1.1
Client IP:          10.1.1.10
Subnet:             10.1.1.0/24
```

The first or last usable address is commonly selected as the gateway address, but this is a convention rather than a mandatory rule.

The default gateway can be configured in two ways:

**Static IP configuration:**

The administrator manually enters the IP address, subnet mask, and default gateway on the client.

**Dynamic IP configuration:**

DHCP provides the client with its IP configuration, including the default gateway.

The client needs a valid gateway address to communicate with destinations outside its local subnet.

## 5. ARP – Address Resolution Protocol

When a client wants to send a packet to another network, it needs the MAC address of its default gateway to construct the Ethernet frame.

ARP resolves an IPv4 address into its corresponding MAC address on the local network.

Assume the client knows the gateway IP:

```text
Gateway IP: 10.1.1.1
```

But it does not know the gateway's MAC address.

The client broadcasts an ARP request:

```text
Who has 10.1.1.1?
Please provide your MAC address.
```

The switch forwards this broadcast within the local Layer 2 broadcast domain.

The router receives the request and recognizes that `10.1.1.1` belongs to its interface.

It sends an ARP reply containing its interface MAC address.

The client stores the result in its ARP cache and can now construct an Ethernet frame addressed to the gateway.

### 5.1 ARP Communication Flow

```text
Client
  |
  | ARP Request:
  | Who has 10.1.1.1?
  |
  v
Switch
  |
  | Broadcast within VLAN
  |
  v
Router
  |
  | ARP Reply:
  | 10.1.1.1 is at AA:BB:CC:DD:EE:FF
  |
  v
Client
```

ARP is used for IPv4 address resolution. IPv6 uses Neighbor Discovery Protocol (NDP) instead.

## 6. Ethernet FCS and CRC

Before an Ethernet frame is transmitted, the sender calculates a Frame Check Sequence (FCS).

FCS uses a CRC calculation to help detect errors in the received frame.

The basic process is:

1. The sender calculates the FCS.
2. The calculated value is placed in the Ethernet frame.
3. The frame travels through the network.
4. The receiving device checks the received frame's FCS.
5. If the check fails, the corrupted frame is discarded.

### 6.1 What Happens When a Frame Is Corrupted?

Ethernet FCS detects frame corruption, but standard Ethernet does not normally request retransmission of a corrupted frame.

A higher-layer protocol such as TCP can detect missing data and retransmit TCP segments when required.

| Mechanism | Responsibility |
|---|---|
| Ethernet FCS / CRC | Detects corruption in an Ethernet frame |
| Ethernet | Discards a frame with an invalid FCS |
| TCP | Provides reliable data delivery and retransmission mechanisms |

This distinction is important when troubleshooting packet loss and network communication problems.

## 7. How Does a Router Know Where to Send a Packet?

A router uses a **routing table** to make forwarding decisions.

A routing table contains information about destination networks and how to reach them.

Consider a router with these interfaces:

| Interface | IP Address | Connected Network |
|---|---|---|
| F0/0 | `10.1.1.1` | `10.1.1.0/24` |
| F0/1 | `20.1.1.1` | `20.1.1.0/24` |

When these interfaces are configured and operational, the router can install routes to their directly connected networks.

These routes are known as directly connected routes.

The router does not need a dynamic routing protocol to learn about its directly connected networks.

### 7.1 How Does the Router Learn Remote Networks?

Consider another router connected to the first router.

```text
Network A          Network B          Network C
10.1.1.0/24        20.1.1.0/24        30.1.1.0/24

     LAN ─── Router 1 ─── Router 2 ─── LAN
```

Router 1 initially knows about its directly connected networks.

Router 2 also knows about its directly connected networks.

However, Router 1 may not know how to reach Network C.

To learn about remote networks, routers can use:

1. Static routing.
2. Dynamic routing protocols.

## 8. How a Router Forwards a Packet

When a router receives an Ethernet frame, it performs the following general process:

1. Receives the frame on an interface.
2. Checks the Layer 2 frame and its FCS.
3. Removes the incoming Layer 2 framing.
4. Examines the destination IP address in the IP packet.
5. Looks up the destination in its routing information.
6. Selects the appropriate route and next hop.
7. Decrements the IPv4 TTL, updates the header checksum, and prepares the outgoing packet.
8. Resolves the next-hop MAC address when necessary.
9. Encapsulates the packet in a new Layer 2 frame.
10. Forwards the frame through the selected outgoing interface.

The same process continues at subsequent routers until the packet reaches its destination network.

## 9. Routing Table Selection

A router may have multiple routes that match a destination IP address.

It uses routing information to select the appropriate route.

### 9.1 Longest Prefix Match

Longest Prefix Match means selecting the most specific matching destination network.

For example, assume a routing table contains:

```text
10.0.0.0/8
10.1.0.0/16
10.1.1.0/24
```

If a packet is destined for:

```text
10.1.1.25
```

All three prefixes match, but `10.1.1.0/24` is the most specific match.

Therefore, the router selects the `/24` route.

### 9.2 Administrative Distance and Metric

Two additional concepts help explain route selection.

**Administrative Distance (AD):**

Administrative distance indicates the relative preference of a route source when multiple sources provide a route to the same destination prefix.

For example, a router may learn the same destination through a static route and a dynamic routing protocol. Administrative distance helps determine which source is preferred.

**Metric:**

A metric is a value used by a routing protocol to compare candidate paths.

Different routing protocols calculate metrics differently:

- RIP uses hop count.
- OSPF uses cumulative cost.
- EIGRP uses a composite metric.

Remember the distinction:

- Longest prefix match selects the most specific matching route.
- Administrative distance compares route sources.
- Metric compares paths according to the routing protocol.

## 10. Types of Routing

There are two basic routing approaches:

1. Static routing.
2. Dynamic routing.

### 10.1 Static Routing

Static routing is a method where a network administrator manually configures routes on routers.

Consider three routers:

```text
Network A          Network B          Network C          Network D
10.1.1.0/24        20.1.1.0/24        30.1.1.0/24        40.1.1.0/24

    LAN ─── R1 ─────── R2 ─────── R3 ─── LAN
```

Initially:

- R1 knows about Networks A and B.
- R2 knows about Networks B and C.
- R3 knows about Networks C and D.

If Network A needs to communicate with Network D, the routers need appropriate routes to the remote networks.

The administrator manually configures those routes.

A route identifies the destination network and the next hop or outgoing interface used to reach it.

Example Cisco IOS command:

```text
ip route 40.1.1.0 255.255.255.0 20.1.1.2
```

This is an illustrative command for configuring a route to `40.1.1.0/24` through next-hop address `20.1.1.2`.

The actual next-hop address must match the network topology and be reachable.

### 10.2 Why Is Return Routing Important?

Suppose R1 knows how to reach Network D, but R3 does not know how to reach Network A.

The request may reach the destination, but the response may fail because the return route is missing.

Therefore, successful communication requires valid routing in both directions.

The forward and return paths do not necessarily need to be identical.

### 10.3 Advantages of Static Routing

- Simple to understand and configure in small networks.
- Gives administrators direct control over routes.
- Useful for default routes and specific network paths.
- Does not require a dynamic routing protocol to exchange route information.

### 10.4 Limitations of Static Routing

As the network grows, administrators must maintain many routes manually.

For example, with ten routers and several remote networks, adding or changing a network may require updates on multiple routers.

This increases configuration effort and the possibility of mistakes.

Static routes also do not automatically adapt to topology changes unless administrators configure suitable backup or tracking mechanisms.

## 11. Dynamic Routing

Dynamic routing allows routers to exchange routing information using routing protocols.

Instead of manually configuring every remote destination, administrators configure a routing protocol on participating routers.

The routers exchange route information and calculate paths based on the protocol's rules.

Consider:

```text
             R2
           /    \
          /      \
         R1       R3
          \      /
           \    /
             R4
```

If a link or path becomes unavailable, a dynamic routing protocol can detect the change through its protocol mechanisms and recalculate routes.

The routers can then update their routing tables when the network converges.

### 11.1 Route Convergence

Route convergence is the process through which routers exchange updated routing information and reach a consistent routing state after a topology change.

Dynamic routing can reduce the amount of manual route maintenance, especially in larger networks.

However, routers must be configured correctly, establish the necessary neighbor relationships, and advertise the relevant networks.

Dynamic routing does not automatically discover every network without appropriate configuration.

## 12. Routing Protocol Categories

Routing protocols can be grouped according to their role.

### 12.1 IGP – Interior Gateway Protocol

IGP protocols exchange routing information within an autonomous system.

An autonomous system (AS) is a collection of networks and routers operating under a common routing administration or policy.

Examples of IGP protocols:

- RIP
- OSPF
- EIGRP

These protocols are commonly used within enterprise and internal network environments.

### 12.2 EGP – Exterior Gateway Protocol

Exterior gateway protocols are used for routing between autonomous systems.

For example, Internet service providers and large networks exchange routing information with other autonomous systems.

The commonly used protocol for this purpose is BGP.

**Important terminology:**

EGP can refer to the general category of exterior gateway protocols. It was also the name of a historical routing protocol.

Do not confuse the historical EGP protocol with the modern use of BGP for inter-domain routing.

## 13. Distance Vector Routing

Distance-vector routing protocols exchange information about destination networks and the distance or metric required to reach them.

A router uses information received from its neighbors to calculate routes.

### 13.1 RIP Example

RIP is a distance-vector routing protocol.

It uses hop count as its routing metric.

Consider two possible paths:

```text
Path A:
R1 ───────────────── R4
       1 hop
       128 Kbps

Path B:
R1 ─── R2 ─── R3 ─── R4
       3 hops
       100 Mbps links
```

RIP prefers Path A because it has fewer hops.

Even though Path A has a slower link, RIP does not use link bandwidth as its metric.

This demonstrates an important limitation of hop-count-based routing.

### 13.2 RIP Hop Count

RIP uses the following hop-count rules:

- 1 hop represents one router hop.
- The maximum usable hop count is 15.
- A hop count of 16 represents an unreachable destination.

RIP is simple and useful for understanding the basic operation of distance-vector routing.

## 14. Link State Routing

Link-state routing protocols build a view of the network topology using link-state information.

Routers exchange information about their links and maintain a link-state database.

They use this information to calculate the shortest-path tree.

### 14.1 OSPF Example

OSPF is a link-state routing protocol.

It uses the Shortest Path First (SPF) algorithm.

Consider two paths:

```text
Path A:
R1 ───────────────── R4
Total OSPF Cost: 100

Path B:
R1 ─── R2 ─── R3 ─── R4
Total OSPF Cost: 30
```

OSPF selects Path B because its total path cost is lower.

OSPF does not simply select the path with fewer hops or automatically choose the path with the fastest physical link.

It calculates a cumulative cost using interface costs.

The default interface cost is generally derived from bandwidth, but administrators can configure interface costs manually.

### 14.2 RIP vs OSPF

| Feature | RIP | OSPF |
|---|---|---|
| Routing category | Distance Vector | Link State |
| Main algorithm | Distance-vector route calculation | Shortest Path First (SPF) |
| Metric | Hop count | Cost |
| Topology information | Learned from neighbors | Link-state database |
| Path comparison | Fewer hops | Lower cumulative cost |
| Main limitation | Hop-count metric does not consider bandwidth | Requires more topology and configuration knowledge |

## 15. EIGRP – Enhanced Interior Gateway Routing Protocol

EIGRP is a routing protocol developed by Cisco.

It is commonly described as a hybrid routing protocol because it combines characteristics associated with distance-vector and link-state routing.

Its more precise technical classification is **advanced distance vector**.

EIGRP uses the Diffusing Update Algorithm (DUAL) to calculate loop-free paths.

### 15.1 How EIGRP Works

EIGRP maintains routing and topology information about reachable destinations.

It identifies:

- **Successor:** The best route to a destination.
- **Feasible Successor:** A qualifying backup route that satisfies EIGRP's feasibility condition.

If the current successor becomes unavailable and a feasible successor is available, EIGRP can use the backup path without performing a full route recalculation.

This helps EIGRP respond efficiently to certain network failures.

### 15.2 EIGRP Classification

For accurate technical understanding:

- Cisco commonly describes EIGRP as an advanced distance-vector protocol.
- The term hybrid routing protocol is also commonly used.
- EIGRP uses DUAL for loop-free path calculation.
- EIGRP was developed by Cisco, and its protocol operation has been documented in RFC 7868.

RFC 7868 is an Informational RFC, not an Internet Standards Track specification.

## 16. BGP – Border Gateway Protocol

BGP is used to exchange routing information between autonomous systems.

It is commonly classified as a path-vector routing protocol.

For example:

```text
AS 100 ─── AS 200 ─── AS 300

AS 100 ─── AS 400 ─── AS 300
```

BGP exchanges network reachability information along with path attributes.

It can use attributes such as AS_PATH and routing policies to select routes.

Unlike RIP, BGP does not simply select a path based on hop count.

### 16.1 Where Is BGP Used?

BGP is important in:

- Internet Service Provider networks.
- Large enterprise networks.
- Internet routing.
- Multi-homed network environments.
- Connections between autonomous systems.
- Cloud connectivity scenarios involving BGP-based VPN or private network connections.

BGP helps different autonomous systems exchange routing information according to their routing policies.

## 17. Routing Protocol Comparison

| Protocol | Classification | Main Routing Metric / Method | Typical Role |
|---|---|---|---|
| RIP | Distance Vector | Hop count | Small or simple routing environments |
| OSPF | Link State | Cumulative cost and SPF | Internal enterprise routing |
| EIGRP | Advanced Distance Vector | Composite metric and DUAL | Internal routing, particularly in Cisco environments |
| BGP | Path Vector | Path attributes and routing policies | Inter-AS and Internet routing |

## 18. Routing in DevOps and Cloud Environments

Routing is not limited to physical routers. The same networking concepts are important when designing and troubleshooting cloud infrastructure.

### 18.1 Traditional Networking and AWS/Azure Mapping

| Traditional Networking | AWS | Azure |
|---|---|---|
| Network | VPC | VNet |
| Subnet | VPC Subnet | VNet Subnet |
| Routing table | VPC Route Table | Route Table |
| Static route | Manually configured VPC route | User-Defined Route (UDR) |
| Network connectivity | VPC Peering / Transit Gateway / VPN | VNet Peering / VPN Gateway / Virtual WAN |
| Network security | Security Groups / Network ACLs | Network Security Groups |

Cloud networking is not exactly the same as traditional physical-router networking. AWS and Azure manage the underlying network infrastructure, while administrators configure cloud networking resources and routing policies.

### 18.2 Practical DevOps Scenario

Imagine an application deployed in AWS with separate subnets:

```text
                 Internet
                    |
              Internet Gateway
                    |
              Public Subnet
                    |
             Load Balancer
                    |
              Private Subnet
                    |
             Application Server
                    |
              Database Subnet
                    |
                Database
```

If the application server needs to communicate with the database, several things must be correct:

1. The source and destination subnets must be configured correctly.
2. The route tables must provide the required network paths.
3. Security Groups and Network ACLs must permit the required traffic.
4. The database must accept connections from the application server.
5. The return path must be valid.

A routing problem can cause application communication failures even when the application itself is running correctly.

### 18.3 Useful Linux Networking Commands

These commands help inspect network configuration and troubleshoot connectivity.

**Display IP addresses:**

```bash
ip addr
```

**Display routing table:**

```bash
ip route
```

**Display neighbor / ARP information:**

```bash
ip neigh
```

**Test network connectivity:**

```bash
ping 8.8.8.8
```

**Check listening TCP and UDP ports:**

```bash
ss -tuln
```

**Trace the network path:**

```bash
traceroute 8.8.8.8
```

These commands are useful when troubleshooting connectivity between Linux servers, application instances, and cloud resources.

## 19. Important Learning Points

- Routing enables communication between different IP networks.
- Switches primarily forward Ethernet frames using MAC addresses.
- Routers forward IP packets using routing information.
- A default gateway provides a path to destinations outside the local subnet.
- ARP resolves IPv4 addresses to MAC addresses on the local network.
- Ethernet FCS detects corrupted frames; Ethernet does not normally request retransmission.
- TCP provides reliable data delivery using mechanisms such as retransmission.
- Routers maintain routing tables containing connected and remote routes.
- Static routes are configured manually.
- Dynamic routing protocols exchange route information and recalculate routes when necessary.
- RIP uses hop count.
- OSPF uses link-state information and SPF calculations.
- EIGRP is an advanced distance-vector protocol that uses DUAL.
- BGP is a path-vector protocol used for inter-AS routing.
- Longest prefix match, administrative distance, and routing metrics have different responsibilities.
- Cloud route tables are important for communication between subnets and networks.

## 20. Final Understanding

Routing is a fundamental networking concept that explains how data moves between different networks.

Understanding default gateways, ARP, routing tables, static routes, and dynamic routing provides the foundation for learning more advanced networking topics.

These concepts are directly useful when working with Linux servers, AWS VPC, Azure VNet, application connectivity, load balancers, firewalls, and multi-cloud infrastructure.

A DevOps engineer should be able to understand not only whether an application is running, but also whether the network path between its components is configured correctly.