# Day 11 – Advanced Routing Concepts

## 1. Introduction to Routing

Routing is the process of forwarding IP packets from one network to another. When a source and destination belong to different IP networks, traffic normally passes through a router or another Layer 3 device.

In a cloud environment, the same principle applies even though the underlying routers are managed by the cloud provider. AWS VPC route tables and Azure route tables determine where traffic from a subnet should be sent.

It is useful to distinguish two related routing tables:

- **Linux routing table:** Controls how a Linux host or router sends packets from its network interfaces.
- **Cloud subnet route table:** Controls how traffic leaving a cloud subnet is directed to destinations such as local networks, internet gateways, NAT gateways, peering connections, VPN gateways, or virtual appliances.

Both are important when troubleshooting communication between application components.

## 2. Example Network Topology

Consider a network containing three routers and two end systems:

| Network | Connected devices / addresses |
|---|---|
| Network 1 – `192.168.1.0/24` | VM1: `192.168.1.10`, R1: `192.168.1.1` |
| Network 2 – `192.168.2.0/24` | R1: `192.168.2.1`, R2: `192.168.2.2` |
| Network 3 – `192.168.3.0/24` | R2: `192.168.3.2`, R3: `192.168.3.3` |
| Network 4 – `192.168.4.0/24` | R3: `192.168.4.3`, VM2: `192.168.4.10` |

The logical path is:

```text
VM1                 R1                 R2                 R3                 VM2
192.168.1.10        .1 / .2            .2 / .3            .3 / .4            192.168.4.10
   |                   |                  |                  |                    |
   +---- Network 1 ----+---- Network 2 ---+---- Network 3 ---+---- Network 4 -----+
```

Each router needs an interface in each network to which it is connected. For example, R1 has one interface in Network 1 and another in Network 2.

This topology helps demonstrate how a packet crosses multiple networks before reaching its destination. In cloud architecture, a similar design can represent separate web, application, and database subnets connected through cloud routing.

## 3. How a Router Forwards Packets

When a host sends traffic to an address outside its local subnet, it sends the packet to its configured default gateway.

The router then:

1. Receives the incoming Layer 2 frame.
2. Checks the frame and processes the network-layer packet.
3. Examines the destination IP address.
4. Looks up the destination in its routing table.
5. Selects the best matching route and next hop.
6. Decrements the IPv4 TTL and updates the IPv4 header checksum.
7. Resolves the next-hop MAC address when required.
8. Encapsulates the packet in a new Layer 2 frame and sends it through the outgoing interface.

During ordinary routing without NAT, the source and destination IP addresses generally remain the same from end to end. The source and destination MAC addresses are link-local and are rewritten for each routed Ethernet hop.

If NAT is applied, IP addresses and possibly transport-layer port numbers can also change.

## 4. Understanding a Routing Table

A routing table contains information that a system uses to decide where packets should be sent. A route commonly identifies:

- **Destination:** The network or host the route matches.
- **Next hop:** The router to which the packet should be forwarded.
- **Outgoing interface:** The local interface used to send the packet.
- **Protocol / route source:** How the route was learned or installed.
- **Metric:** A value used to compare otherwise relevant routes.

On Linux, display the routing table with:

```bash
ip route show
```

Example output:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

Meaning:

- `default`: The route used when no more specific route matches.
- `via 192.168.1.1`: Send the packet to this next-hop gateway.
- `dev eth0`: Use the `eth0` interface.
- `proto kernel`: The connected route was installed by the kernel.
- `scope link`: The destination is directly reachable on the link.
- `src 192.168.1.10`: Preferred source address for traffic using this route.

To see the route Linux would use for a particular destination:

```bash
ip route get 192.168.4.10
```

This is especially useful when a server has multiple interfaces or multiple possible routes.

### Administrative Distance and Metric

Administrative Distance (AD) is terminology commonly used in Cisco routing to express preference between routes learned from different sources. Typical Cisco defaults include connected routes at 0, static routes at 1, OSPF at 110, and RIP at 120.

Do not treat AD as a universal Linux or cloud routing-table field. Linux route selection commonly exposes route metrics and protocol information, while AWS and Azure use their own documented route-selection rules.

A metric is used to compare routes according to the routing implementation or protocol. A lower metric is generally preferred among equivalent Linux routes.

## 5. Longest Prefix Match

A destination address can match more than one route. The forwarding decision uses the most specific matching destination prefix. This is called **Longest Prefix Match (LPM)**.

Example routes:

```text
192.168.30.0/24  via 192.168.1.1
192.168.30.4/30  via 192.168.1.2
0.0.0.0/0       via 192.168.1.254
```

- Destination `192.168.30.5` matches both the `/24` and `/30` routes. The `/30` route is more specific, so it wins.
- Destination `192.168.30.20` matches the `/24` route.
- A destination outside those networks uses the default route, if one is available.

Check an actual Linux forwarding decision with:

```bash
ip route get 192.168.30.5
```

Keep the concepts separate:

- **Longest prefix match** selects the most specific matching destination route.
- **Administrative Distance** compares route sources in platforms that use AD.
- **Metric** compares routes according to the platform or routing protocol's rules.

## 6. Types of Routes

### 6.1 Default Route

A default route is used when no more specific route matches the destination. In IPv4, it is represented by `0.0.0.0/0`.

Example:

```bash
ip route add default via 192.168.1.1
ip route show
```

A Linux server commonly uses a default route to send internet-bound or otherwise unknown traffic to its upstream gateway.

### 6.2 Network Route

A network route specifies a destination subnet.

```bash
ip route add 192.168.30.0/24 via 192.168.1.254
```

This directs traffic for `192.168.30.0/24` to the next-hop router `192.168.1.254`.

### 6.3 Host Route

A host route matches one individual IPv4 address. A `/32` prefix represents one IPv4 address.

```bash
ip route add 192.168.30.10/32 via 192.168.1.254
```

Host routes are useful when a specific destination needs a path different from the rest of its subnet.

### 6.4 Specific / Summary Prefix

A prefix can represent a group of addresses. For example, `192.168.30.4/30` has subnet mask `255.255.255.252` and contains four addresses:

- `192.168.30.4`: Network address.
- `192.168.30.5` and `192.168.30.6`: Traditionally usable host addresses.
- `192.168.30.7`: Broadcast address.

A /30 therefore has four total addresses and traditionally two usable host addresses.

### 6.5 Floating Static Route / Backup Route

A backup static route can be configured with a higher metric so that a preferred equivalent route is selected first.

Example:

```bash
ip route add 192.168.30.0/24 via 192.168.1.254 metric 100
ip route add 192.168.30.0/24 via 192.168.2.254 metric 200
ip route show
```

For equivalent Linux routes, the lower metric is generally preferred. However, configuring a higher metric does not by itself guarantee reliable automatic failover. A mechanism must detect that the primary path has failed and withdraw or invalidate the preferred route. This may involve routing protocols, health checks, route tracking, or automation.

## 7. Next-Hop Address and Outgoing Interface

A route can identify a next-hop IP address, an outgoing interface, or both.

Using a next-hop gateway:

```bash
ip route add 192.168.4.0/24 via 192.168.2.2
```

Using an interface:

```bash
ip route add 192.168.4.0/24 dev eth1
```

The first example tells Linux to forward packets for the destination network to the gateway `192.168.2.2`. The second tells Linux that the destination is reachable directly through `eth1`.

For a normal Ethernet network with a router between networks, specifying the next-hop gateway is usually appropriate. An interface-only route is suitable when the destination is directly reachable on that link or when the link type supports that routing arrangement.

## 8. Configuring Static Routes on Linux

The following examples use the three-router topology introduced earlier. These commands are run on the Linux systems acting as routers. The next-hop addresses must be reachable through the relevant connected interface.

### 8.1 Configure Routes on R1

R1 needs a route to Network 4 through R2:

```bash
ip route add 192.168.4.0/24 via 192.168.2.2
```

### 8.2 Configure Routes on R2

R2 needs a route to Network 4 through R3 and a return route to Network 1 through R1:

```bash
ip route add 192.168.4.0/24 via 192.168.3.3
ip route add 192.168.1.0/24 via 192.168.2.1
```

### 8.3 Configure Routes on R3

R3 needs a route back to Network 1 through R2:

```bash
ip route add 192.168.1.0/24 via 192.168.3.2
```

### 8.4 Verify the Routes

Run these commands on each router:

```bash
ip route show
ip route get 192.168.4.10
```

The route lookup should show the expected next hop and outgoing interface.

### 8.5 Enable IPv4 Packet Forwarding

A Linux machine configured with multiple interfaces does not necessarily forward packets between them by default. To use it as an IPv4 router, enable IPv4 forwarding.

Check the current value:

```bash
sysctl net.ipv4.ip_forward
```

Enable it immediately:

```bash
sysctl -w net.ipv4.ip_forward=1
```

To make the setting persistent, add this line to `/etc/sysctl.conf`:

```text
net.ipv4.ip_forward = 1
```

Apply the configuration:

```bash
sysctl -p
```

**Important:** Changing `net.ipv4.ip_forward` can reset certain IPv4 kernel parameters to their host or router defaults. If other network sysctl values have been customized, review them after changing forwarding.

### 8.6 Delete a Route

Remove a route when it is no longer required:

```bash
ip route del 192.168.4.0/24
```

Routes added with `ip route add` are normally runtime configuration and may disappear after a reboot or network reconfiguration. For persistent routes, use the network configuration method supported by the Linux distribution and its network manager.

## 9. Why Return Routes Are Important

A successful network connection needs a valid path in both directions.

For the example topology, the forward path is:

```text
VM1 → R1 → R2 → R3 → VM2
```

The response must also have a route back:

```text
VM2 → R3 → R2 → R1 → VM1
```

If the forward route exists but the return route is missing, a request may reach the destination while the response never reaches the source.

The return path does not have to be identical to the forward path, but it must be valid and permitted by routing and security controls.

This is a common cause of failures in VPC/VNet connectivity, VPNs, hybrid networks, and environments that use firewalls or virtual network appliances.

## 10. Creating and Configuring Route Tables in Cloud Virtual Networks

Cloud route tables perform a role similar to routing tables in traditional networks, but they are managed at the cloud networking layer. They control how traffic leaving a subnet is directed.

A general workflow is:

1. Create a VPC in AWS or a VNet in Azure.
2. Define non-overlapping address ranges and create subnets.
3. Create or review the route tables associated with those subnets.
4. Add destination prefixes and their appropriate targets.
5. Associate the route tables with the intended subnets.
6. Configure the required gateways, peering, VPN connections, or network appliances.
7. Review security rules and network ACLs.
8. Test both the forward and return paths.

### 10.1 AWS VPC Route Table Examples

A VPC route table commonly includes a local route that allows communication within the VPC address range.

Example public-subnet route table:

| Destination | Target | Purpose |
|---|---|---|
| `192.168.0.0/16` | `local` | Route traffic within the VPC |
| `0.0.0.0/0` | Internet Gateway | Route IPv4 internet-bound traffic |

A route to an Internet Gateway is only one part of making a resource publicly reachable. The resource also needs an appropriate public IPv4 address or other supported public addressing arrangement, and security controls must allow the required traffic.

Example private-subnet route table:

| Destination | Target | Purpose |
|---|---|---|
| `192.168.0.0/16` | `local` | Route traffic within the VPC |
| `0.0.0.0/0` | NAT Gateway | Allow supported outbound internet access |

A NAT Gateway allows resources in a private subnet to initiate outbound connections to the internet without making those resources directly reachable from the internet through that NAT route. The NAT Gateway must be deployed and routed correctly, commonly in a public subnet with a route to an Internet Gateway.

For a VPC peering connection, a route is added for the peer VPC's CIDR with the peering connection as its target. The other VPC also needs a route back. VPC peering is not transitive: a VPC cannot use one peering connection to route through another VPC to reach a third VPC. AWS Transit Gateway is a common hub-and-spoke option for connecting multiple VPCs.

### 10.2 Azure Route Tables

Azure creates system routes for VNet address spaces and other platform-defined destinations. Normal communication between subnets in the same VNet generally uses system routes without requiring a user-defined route.

A **User-Defined Route (UDR)** allows an administrator to customize traffic paths. Depending on the scenario, a route can direct traffic to targets such as:

- Virtual appliance.
- Virtual network gateway.
- Internet.
- None (to discard traffic).

A UDR can be used to direct traffic through a network virtual appliance for inspection, filtering, or other network functions. The route table must be associated with the intended subnet, and the appliance and return path must be configured correctly.

### 10.3 Linux Routes vs Cloud Route Tables

| Linux routing table | Cloud subnet route table |
|---|---|
| Configured on an operating system | Configured in the cloud networking service |
| Controls packet forwarding by that host | Controls traffic leaving a subnet |
| Inspected with `ip route` | Inspected in AWS or Azure networking configuration |
| Can use Linux interfaces and next hops | Uses cloud-specific targets such as gateways, peering, and virtual appliances |

A correct route in the Linux operating system does not automatically correct a missing route in the cloud subnet route table. Both layers may need to be checked.

## 11. Inter-Network Routing

Consider two separate networks:

- Sales: `192.168.1.0/24`
- Marketing: `192.168.2.0/24`

A Layer 3 device has an interface in each network:

- Sales-facing interface: `192.168.1.1/24`
- Marketing-facing interface: `192.168.2.1/24`

Hosts use the router interface in their own subnet as their default gateway. The Layer 3 device can then route traffic between the two networks, subject to its routing and security configuration.

This is conceptually similar to communication between separate web, application, and database subnets in a cloud application. Network separation does not itself prevent communication; routes and security policies determine which paths and traffic are allowed.

## 12. VLANs and Broadcast Domains

A VLAN logically separates a Layer 2 network into different broadcast domains.

For example:

| Department | VLAN | Example subnet |
|---|---:|---|
| Sales | 10 | `192.168.1.0/24` |
| Marketing | 20 | `192.168.2.0/24` |

Devices in different VLANs are in separate Layer 2 broadcast domains. Communication between them requires Layer 3 routing, along with appropriate security rules.

Cloud VPC/VNet subnet segmentation is related in purpose because it separates network areas, but cloud subnets are not the same thing as configuring physical switch VLANs. In cloud environments, the provider manages the underlying network fabric and exposes subnet and routing resources through its cloud networking service.

## 13. ARP – Address Resolution Protocol

ARP resolves an IPv4 address to a MAC address on the local network.

When a host needs to send a packet to another host on its local subnet, it must discover the destination host's MAC address. When the destination is on a remote subnet, the host instead resolves the MAC address of its local default gateway. It does not ARP for the remote host across the router.

Example: the client's default gateway is `192.168.1.1`. If the client does not know the gateway MAC address, it broadcasts an ARP request asking who owns `192.168.1.1`. The gateway replies with its MAC address, and the client can send the Ethernet frame to that gateway.

Useful Linux commands:

**Display the neighbor table:**

```bash
ip neigh show
```

**Send ARP requests to check a local IPv4 neighbor:**

```bash
arping -I eth0 192.168.1.1
```

**Capture ARP packets:**

```bash
tcpdump -i eth0 arp
```

**Capture ICMP packets:**

```bash
tcpdump -i eth0 icmp
```

The Linux neighbor table can contain IPv4 neighbor information and IPv6 Neighbor Discovery information. `arping` is specifically used for IPv4 ARP.

## 14. ICMP and Ping – Testing Network Connectivity

ICMP is used for network control and diagnostic messages. The `ping` command commonly uses ICMP Echo Request and Echo Reply messages to test whether a destination responds.

A successful ping indicates that ICMP echo traffic can travel to the destination and a reply can return. It does not prove that an application port such as TCP 80, 443, or 3306 is reachable.

Likewise, a failed ping does not always mean that the host is down. A firewall, security group, network ACL, or operating-system policy may block ICMP while allowing application traffic.

### 14.1 Essential Ping Commands

Test connectivity to another host:

```bash
ping -c 4 192.168.4.10
```

Test the local default gateway:

```bash
ping -c 4 192.168.1.1
```

Test external IP connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution and connectivity using a hostname:

```bash
ping -c 4 google.com
```

The `-c 4` option sends four echo requests and then stops.

### 14.2 Commonly Used Options

Set a per-packet timeout:

```bash
ping -W 2 -c 4 192.168.4.10
```

Use a specific source interface:

```bash
ping -I eth0 -c 4 192.168.4.10
```

These options are useful when testing a specific route or interface on a multi-homed server.

### 14.3 Situational Ping Options

Specify the ICMP payload size:

```bash
ping -s 1400 -c 4 192.168.4.10
```

Test IPv4 Path MTU behavior without allowing fragmentation:

```bash
ping -M do -s 1472 -c 4 192.168.4.10
```

For a typical 1500-byte IPv4 MTU, the calculation is:

- ICMP payload: 1472 bytes.
- IPv4 header: 20 bytes.
- ICMP header: 8 bytes.
- Total: 1500 bytes.

This example assumes a standard 20-byte IPv4 header without options. A smaller path MTU may require a smaller payload.

Send requests at a chosen interval:

```bash
ping -i 2 -c 5 192.168.4.10
```

### 14.4 IPv6 Ping

Test IPv6 connectivity:

```bash
ping -6 -c 4 2001:4860:4860::8888
```

The destination must be reachable over IPv6 from the host and network.

### 14.5 Real-World Connectivity Troubleshooting

If a Linux application server cannot reach a database server, troubleshoot in a logical order:

1. Check the application server's IP address and subnet.
2. Check its route table and the selected route to the database.
3. Test the local gateway.
4. Test the database host's IP address with ping, if ICMP is permitted.
5. Check the return route from the database side.
6. Review cloud security groups, NSGs, network ACLs, and host firewalls.
7. Test the actual application port separately.

For example, if the database listens on TCP port 3306, inspect TCP connectivity rather than relying only on ping:

```bash
ss -tulnp
```

A successful ICMP test and a successful TCP connection test answer different questions.

## 15. Linux Routing and Network Troubleshooting Commands

The following commands are grouped by how commonly they are used during everyday Linux and cloud network troubleshooting.

### 15.1 Essential Commands

| Command | Purpose |
|---|---|
| `ip addr show` | Display IP addresses assigned to interfaces |
| `ip link show` | Display network interface state |
| `ip route show` | Display the routing table |
| `ip route get <IP>` | Show the route selected for a destination |
| `ping -c 4 <IP>` | Test ICMP reachability |

### 15.2 Commonly Used Commands

| Command | Purpose |
|---|---|
| `ip route add` | Add a route at runtime |
| `ip route del` | Delete a route |
| `ip neigh show` | Display neighbor / ARP information |
| `traceroute <IP>` | Trace the path toward a destination |
| `tracepath <IP>` | Trace a path and help investigate path MTU |

### 15.3 Situational Commands

| Command | Purpose |
|---|---|
| `sysctl net.ipv4.ip_forward` | Check IPv4 forwarding |
| `ss -tulnp` | Inspect listening TCP/UDP sockets and associated processes where permissions allow |
| `tcpdump -i eth0` | Capture packets on a specific interface |
| `mtr <IP>` | Combine path tracing with repeated measurements |

### 15.4 Advanced or Specialized Commands

| Command | Purpose |
|---|---|
| `arping -I eth0 <IP>` | Test IPv4 ARP resolution on a local link |
| `ping -M do -s 1472 <IP>` | Test an IPv4 packet size without fragmentation |
| `tcpdump -i any` | Capture packets across available interfaces |
| `ip route flush` | Remove routes matching specified criteria; use with caution |

Some commands may require root privileges or installation of an additional package. Be particularly careful with route deletion and route-flush operations on remote servers because they can interrupt connectivity or disconnect an active management session.

## 16. Introduction to Dynamic Routing

Static routing requires an administrator to configure routes manually. Dynamic routing allows routers to exchange route information using a routing protocol.

With dynamic routing, participating routers can learn about remote networks and update their routing information when the topology changes. The exact behavior depends on the routing protocol, its configuration, and how quickly it detects a failure.

| Static routing | Dynamic routing |
|---|---|
| Routes are configured manually | Routes are learned through routing protocols |
| Suitable for simple or stable paths | Useful in larger or changing networks |
| Changes require manual updates or automation | Routers can exchange updates and recalculate paths |
| Does not inherently detect a failed path | Protocol mechanisms can detect certain failures and converge |

BGP is especially relevant to cloud and hybrid connectivity. Examples include AWS Site-to-Site VPN, Direct Connect, and supported Transit Gateway attachments, as well as Azure VPN Gateway, ExpressRoute, and Virtual WAN scenarios. BGP availability and configuration depend on the specific cloud service and connection type; it should not be assumed that every cloud connection automatically uses BGP.

## 17. Routing Troubleshooting in Real-World DevOps Scenarios

### Scenario 1: Application Server Cannot Connect to the Database

Possible causes include a missing route, incorrect subnet association, blocked security rule, database listener issue, or missing return route.

A useful investigation sequence is:

```bash
ip addr show
ip route show
ip route get <DATABASE_PRIVATE_IP>
ping -c 4 <DATABASE_PRIVATE_IP>
ss -tulnp
```

Then verify the database port, cloud security rules, host firewall, and return path. A failed ping alone is not enough to identify the cause.

### Scenario 2: A Private VM Cannot Access the Internet

Check:

1. The VM has the expected private IP and subnet.
2. The subnet's route table has the intended default route.
3. In AWS, the private subnet's default route points to a correctly configured NAT Gateway when that is the chosen design.
4. The NAT Gateway's subnet and its route to the Internet Gateway are configured correctly.
5. Security rules, network ACLs, and DNS configuration permit the required traffic.

On the VM, inspect:

```bash
ip route show
ping -c 4 8.8.8.8
ping -c 4 google.com
```

If the IP test succeeds but the hostname test fails, investigate DNS resolution.

### Scenario 3: Two Cloud Networks Cannot Communicate

For VPC or VNet connectivity, check:

- The address ranges do not overlap where the connectivity service requires non-overlapping ranges.
- The peering, VPN, or transit connectivity is established.
- The source subnet route table contains the route to the destination network.
- The destination side has a valid return route.
- Security groups, NSGs, and network ACLs permit the traffic.
- The design does not assume unsupported transitive peering behavior.

### Scenario 4: A Linux VM Has Multiple Network Interfaces

A multi-homed server may select an unexpected interface or source address.

Inspect its addresses and routes:

```bash
ip addr show
ip route show
ip route get <DESTINATION_IP>
```

If necessary, test through a specific interface:

```bash
ping -I eth0 -c 4 <DESTINATION_IP>
```

Check route specificity, metrics, policy-routing rules, and the expected return path before changing configuration.

### Scenario 5: Ping Works but the Application Connection Fails

ICMP and application traffic use different protocols. A successful ping does not establish that the application port is open.

Check whether the service is listening:

```bash
ss -tulnp
```

Then test the required TCP port using an appropriate client tool, and review host firewall rules, cloud security groups or NSGs, network ACLs, and application binding configuration.

## 18. Key Takeaways

- Routing forwards packets between IP networks.
- A Linux host uses its routing table to select a next hop and outgoing interface.
- A cloud subnet route table controls where traffic leaving that subnet is directed.
- Longest Prefix Match selects the most specific matching destination prefix.
- Administrative Distance and metric are different concepts and are not universal across Linux and cloud platforms.
- Default, network, host, and more-specific routes serve different purposes.
- A higher-metric backup route does not by itself provide reliable failure detection or automatic failover.
- Linux routers need IPv4 forwarding enabled to forward IPv4 packets between interfaces.
- Routes must be valid in both directions for end-to-end communication.
- AWS route targets such as Internet Gateway, NAT Gateway, and VPC peering serve different purposes.
- Azure system routes provide default connectivity, while UDRs customize selected traffic paths.
- VLANs separate Layer 2 broadcast domains; communication between separate IP networks requires Layer 3 routing.
- ARP resolves the local next-hop IPv4 address to a MAC address.
- ICMP and ping help test reachability, but do not prove application-port connectivity.
- Linux commands such as `ip addr`, `ip route`, `ip route get`, `ip neigh`, `ping`, `traceroute`, `ss`, and `tcpdump` are valuable troubleshooting tools.
- Dynamic routing protocols exchange route information; BGP is important in supported cloud and hybrid connectivity designs.

## 19. Final Understanding

Routing is not only about configuring a router. It is about understanding the complete network path between a source and destination.

When troubleshooting a DevOps application, I need to consider the route on the Linux host, the cloud subnet route table, the next-hop gateway or network appliance, security controls, and the return path. Understanding these layers makes it easier to identify whether a connectivity problem is caused by the operating system, cloud network configuration, or application service.
