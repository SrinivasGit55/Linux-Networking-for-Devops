# Linux Networking for DevOps

## Network Ports and Protocols

This document brings together my learning notes on network ports, sockets, transport protocols, application protocols, and the practical networking tasks that appear in Linux and DevOps environments.

Understanding these concepts helps me investigate application connectivity, configure cloud firewalls, expose containerized services, and troubleshoot communication between systems.

## Table of Contents

- [1. Network Communication Basics](#1-network-communication-basics)
- [2. Network Ports](#2-network-ports)
- [3. Port vs Socket](#3-port-vs-socket)
- [4. Network Protocols](#4-network-protocols)
- [5. TCP and the TCP/IP Model](#5-tcp-and-the-tcpip-model)
- [6. UDP](#6-udp)
- [7. HTTP and HTTPS](#7-http-and-https)
- [8. FTP, FTPS, and SFTP](#8-ftp-ftps-and-sftp)
- [9. Email Protocols](#9-email-protocols)
- [10. TLS and SSL](#10-tls-and-ssl)
- [11. WebSocket](#11-websocket)
- [12. QUIC and HTTP/3](#12-quic-and-http3)
- [13. BGP](#13-bgp)
- [14. ICMP](#14-icmp)
- [15. Common Ports Reference](#15-common-ports-reference)
- [16. DevOps and Cloud Networking Examples](#16-devops-and-cloud-networking-examples)
- [17. Linux Networking Commands](#17-linux-networking-commands)
- [18. Troubleshooting Scenarios](#18-troubleshooting-scenarios)
- [19. Important Comparisons](#19-important-comparisons)
- [20. Interview Questions](#20-interview-questions)
- [21. Key Takeaways](#21-key-takeaways)

---

## 1. Network Communication Basics

When one application communicates with another system over a network, several networking components work together:

- **IP address:** Identifies a network interface or destination for IP communication.
- **Port number:** Identifies a communication endpoint within a transport protocol such as TCP or UDP.
- **Protocol:** Defines the rules and format used to exchange data.

For example, when a browser connects to a web server, IP addressing helps deliver packets to the server, the transport protocol carries the communication, and the destination port identifies the service endpoint.

These concepts are used throughout DevOps workflows, including cloud networking, load balancers, container networking, firewall configuration, and application troubleshooting.

## 2. Network Ports

### 2.1 What is a port?

A network port is a logical number used by transport protocols to identify application communication endpoints on a device.

A server application listens on a port so that clients can connect to the service. Multiple applications can use the same IP address while listening on different ports.

For example:

- Server IP: `192.168.1.10`
- Service port: `8080`
- Transport protocol: TCP

A port number alone does not prove which application is running. The service configuration and listening process must also be checked.

### 2.2 Why are ports needed?

Imagine a server hosting a web application, an API, and a database. All services may use the same server IP address. Ports allow the operating system to direct incoming TCP or UDP traffic to the appropriate communication endpoint.

### 2.3 Port number ranges

Port numbers range from 0 to 65535 and are divided into three IANA categories:

| Range | Category | Typical use |
|---|---|---|
| 0–1023 | System / Well-Known | Commonly assigned services |
| 1024–49151 | User / Registered | Registered application services |
| 49152–65535 | Dynamic / Private | Commonly used for temporary client-side ports |

The ephemeral port range selected by an operating system can differ from this general dynamic/private range.

### 2.4 Source and destination ports

A client commonly uses a temporary source port when connecting to a server's destination port.

Example:

```text
Client: 192.168.1.20:51500
Server: 192.168.1.10:8080
Protocol: TCP
```

- **Source port:** Identifies the client's communication endpoint.
- **Destination port:** Identifies the server-side endpoint being contacted.

TCP and UDP maintain separate port namespaces. The same numerical port can be used independently by TCP and UDP.

## 3. Port vs Socket

### 3.1 What is a socket?

A socket is an operating-system communication abstraction that applications use to send and receive data.

An Internet socket endpoint commonly includes an IP address and port, while the address family, socket type, and transport protocol provide additional context.

Example endpoint:

```text
192.168.1.10:8080
```

A socket is not simply another name for a port. A port is a number; a socket is the communication interface or endpoint used by an application.

### 3.2 Comparison

| Port | Socket |
|---|---|
| A logical number used by a transport protocol. | An operating-system communication abstraction or endpoint. |
| Helps identify an application endpoint. | Provides the interface applications use to communicate. |
| Example: TCP port 8080. | Example: A TCP socket bound to port 8080. |

Unix domain sockets are another socket type used for local inter-process communication; they do not require IP addresses or network port numbers.

### 3.3 TCP four-tuple

A TCP connection is identified by four values:

1. Source IP address.
2. Source port.
3. Destination IP address.
4. Destination port.

For example, multiple clients can connect to the same server IP and TCP port because their source IP addresses or source ports differ.

## 4. Network Protocols

A network protocol is a set of rules that defines how devices or applications communicate. Protocols describe message formats, communication behavior, error handling, and other details.

Protocols operate at different networking layers. Examples include:

| Protocol | Purpose |
|---|---|
| IP | Addressing and packet delivery across networks |
| TCP | Reliable, ordered byte-stream transport |
| UDP | Datagram-based transport |
| HTTP | Web request and response communication |
| TLS | Protects application communication |
| FTP | File transfer |
| SMTP | Sending and relaying email |
| WebSocket | Persistent, two-way application communication |
| QUIC | Modern transport protocol built on UDP |
| BGP | Routing information exchange between autonomous systems |
| ICMP | Network control and diagnostic messages |

## 5. TCP and the TCP/IP Model

### 5.1 TCP/IP overview

TCP/IP is the family of protocols used for communication across interconnected networks.

- **IP:** Handles logical addressing and packet forwarding.
- **TCP:** Provides reliable, ordered byte-stream communication between endpoints.

IP can use IPv4 or IPv6 addressing.

### 5.2 What is TCP?

TCP (Transmission Control Protocol) is a connection-oriented transport protocol. It provides a reliable, ordered byte stream between two endpoints.

TCP is commonly used by applications that require reliable transport, including many web, SSH, and database connections.

### 5.3 TCP three-way handshake

TCP establishes a connection using a three-way handshake:

1. **SYN:** The client requests a connection.
2. **SYN-ACK:** The server acknowledges the request and responds.
3. **ACK:** The client acknowledges the server's response.

```text
Client                         Server
  | -------- SYN --------------> |
  | <------ SYN-ACK ------------ |
  | -------- ACK --------------> |
  |       Connection Ready       |
```

### 5.4 TCP reliability mechanisms

TCP uses several mechanisms to support reliable delivery:

- **Sequence numbers:** Track byte positions in the stream.
- **Acknowledgments:** Confirm receipt of data.
- **Retransmission:** Sends data again when required.
- **Checksums:** Help detect corruption.
- **Flow control:** Helps prevent a sender from overwhelming the receiver.
- **Congestion control:** Adjusts transmission behavior based on network congestion.

TCP provides transport-level delivery guarantees; it does not guarantee that the receiving application successfully processes the data.

## 6. UDP

UDP (User Datagram Protocol) is a connectionless transport protocol that sends data as individual datagrams.

Characteristics:

- No TCP-style connection establishment.
- No built-in delivery acknowledgments or retransmission.
- No guarantee of packet ordering.
- Lower basic protocol overhead than TCP.
- Applications can implement their own reliability mechanisms.

UDP is used by DNS, real-time communication, online games, and QUIC-based applications.

UDP is not automatically faster than TCP. Actual performance depends on application behavior, network conditions, and protocol implementation.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable, ordered byte stream | Datagram-based delivery |
| Uses acknowledgments and retransmissions | No built-in TCP-style retransmission |
| Provides flow and congestion control | Does not provide TCP-style built-in flow control |
| More transport overhead | Lower basic transport overhead |

## 7. HTTP and HTTPS

### 7.1 HTTP

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers.

It commonly follows a request-response model:

1. The client sends a request.
2. The server processes the request.
3. The server returns a response.
4. The client uses the response.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request resource creation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without the response body |

Common status codes:

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### 7.2 HTTPS

HTTPS is HTTP protected using TLS (Transport Layer Security). TLS provides confidentiality through encryption, integrity protection, and authentication using certificates.

| HTTP | HTTPS |
|---|---|
| HTTP alone does not provide TLS protection. | HTTP communication is protected using TLS. |
| Common default port: TCP 80. | Common default port: 443. |
| Data is not protected by HTTP itself. | TLS protects the communication when correctly configured. |

### 7.3 HTTP versions and transport

| HTTP version | Common transport |
|---|---|
| HTTP/1.1 | TCP |
| HTTP/2 | TCP |
| HTTP/3 | QUIC over UDP |

This distinction matters when configuring firewalls: allowing TCP 443 does not automatically allow UDP 443, which is used by HTTP/3.

## 8. FTP, FTPS, and SFTP

### 8.1 FTP

FTP (File Transfer Protocol) transfers files between a client and a server. Traditional FTP uses separate control and data connections.

- **Control connection:** Exchanges commands and responses; commonly uses TCP port 21.
- **Data connection:** Transfers files and directory listings.

### 8.2 Active and passive FTP

**Active mode:**
1. The client establishes the control connection.
2. The client tells the server where it expects the data connection.
3. The server initiates the data connection toward the client.

**Passive mode:**
1. The client establishes the control connection.
2. The client requests passive mode.
3. The server provides a data port.
4. The client initiates the data connection to the server.

Passive mode is often easier to use through client-side firewalls because the client initiates both connections.

### 8.3 FTP vs FTPS vs SFTP

| Protocol | Description |
|---|---|
| FTP | Traditional file transfer protocol; not encrypted by default |
| FTPS | FTP secured using TLS |
| SFTP | Separate SSH File Transfer Protocol that uses SSH |

FTPS and SFTP are different protocols. Secure transfer methods should be used when credentials or files are sensitive.

## 9. Email Protocols

Email systems use different protocols for sending and retrieving messages.

### 9.1 SMTP

SMTP (Simple Mail Transfer Protocol) is used to send and relay email.

| Port | Common purpose |
|---:|---|
| 25 | Mail server-to-server relay |
| 587 | Message submission, commonly using STARTTLS |
| 465 | Message submission using implicit TLS |

### 9.2 POP3

POP3 (Post Office Protocol version 3) retrieves email from a mail server.

- TCP 110: POP3.
- TCP 995: POP3 over implicit TLS.

Depending on client configuration, POP3 may download messages and optionally remove them from the server.

### 9.3 IMAP

IMAP (Internet Message Access Protocol) provides access to and synchronization of messages stored on a mail server.

- TCP 143: IMAP.
- TCP 993: IMAP over implicit TLS.

| Protocol | Main purpose |
|---|---|
| SMTP | Sending and relaying email |
| POP3 | Retrieving email |
| IMAP | Accessing and synchronizing email |

## 10. TLS and SSL

SSL (Secure Sockets Layer) is an older security protocol and is obsolete. It should not be enabled in modern configurations.

TLS (Transport Layer Security) is the modern protocol used to protect communication between applications.

TLS provides:

- **Confidentiality:** Encryption helps prevent unauthorized reading of data.
- **Integrity:** Helps detect unauthorized modification.
- **Authentication:** Certificates help verify server identity.

TLS 1.0 and TLS 1.1 are deprecated. TLS 1.2 and TLS 1.3 are modern protocol versions; the versions and cipher suites enabled should follow current security requirements.

## 11. WebSocket

WebSocket enables persistent, two-way communication between a client and server.

It is useful for:

- Chat applications.
- Live notifications.
- Online gaming.
- Real-time dashboards.
- Monitoring interfaces.

With the traditional HTTP/1.1 approach, the client requests a protocol upgrade and the server accepts it. The connection then carries WebSocket messages in both directions.

- `ws://`: WebSocket without TLS.
- `wss://`: WebSocket protected using TLS.

WebSocket can also be established over HTTP/2 using Extended CONNECT.

## 12. QUIC and HTTP/3

QUIC is a modern transport protocol built on UDP. HTTP/3 uses QUIC as its transport.

Important QUIC features:

- Runs over UDP.
- Integrates TLS 1.3.
- Supports reliable streams and multiplexing.
- Includes flow control and congestion control.
- Supports connection migration.
- Can reduce connection establishment latency.

QUIC supports multiple streams within one connection. Packet loss affecting one stream does not necessarily block delivery on other streams, reducing a form of head-of-line blocking found in traditional TCP-based multiplexing.

A new QUIC connection typically uses a one-round-trip handshake. Eligible resumed connections can use 0-RTT data, which has replay-related security considerations.

QUIC does not eliminate all network delays or congestion. Because HTTP/3 uses QUIC over UDP, network rules may need to allow UDP 443 in addition to TCP 443.

## 13. BGP

BGP (Border Gateway Protocol) exchanges routing information between autonomous systems on the Internet.

An autonomous system (AS) is a network or group of networks operated under a common routing policy. It is identified by an Autonomous System Number (ASN).

A simplified BGP process:

1. BGP routers establish a session.
2. They exchange routing information.
3. They advertise reachable network prefixes.
4. Routers evaluate available routes.
5. Routing policies and BGP path attributes influence route selection.

BGP does not simply choose the geographically shortest or fastest route. Routing policy is an important part of route selection.

### RPKI

Resource Public Key Infrastructure (RPKI) supports Route Origin Validation. It helps determine whether an autonomous system is authorized to originate a particular IP prefix.

Route Origin Validation does not validate the entire AS path.

BGP is relevant to Internet routing, ISP connectivity, and large-scale network infrastructure.

## 14. ICMP

ICMP (Internet Control Message Protocol) is used for IP network control and diagnostic messages. It is not a TCP or UDP transport protocol, so it does not use TCP or UDP port numbers.

Examples of ICMP messages include:

- Echo request and echo reply.
- Destination unreachable.
- Time exceeded.

### Ping

The `ping` command commonly uses ICMP Echo Request and Echo Reply messages:

```bash
ping google.com
```

A successful reply indicates that the destination or a responding network endpoint is reachable through the tested ICMP path. A failed ping does not prove that a host is offline because firewalls may block ICMP while allowing application traffic.

### Traceroute

Traceroute tools use TTL or hop-limit behavior and network responses to help identify the path toward a destination.

```bash
traceroute google.com
tracepath google.com
```

ICMP results should be considered alongside application-level tests and routing information.

## 15. Common Ports Reference

| Service / Protocol | Port | Transport | Purpose |
|---|---:|---|---|
| FTP control | 21 | TCP | FTP commands and control |
| SSH | 22 | TCP | Secure remote administration |
| SMTP relay | 25 | TCP | Mail server relay |
| DNS | 53 | TCP/UDP | Domain name system queries and transfers |
| DHCP server | 67 | UDP | DHCP server communication |
| DHCP client | 68 | UDP | DHCP client communication |
| HTTP | 80 | TCP | Web traffic |
| POP3 | 110 | TCP | Email retrieval |
| NTP | 123 | UDP | Time synchronization |
| IMAP | 143 | TCP | Email access |
| HTTPS | 443 | TCP | HTTPS over TCP |
| HTTPS / HTTP/3 | 443 | UDP | QUIC-based HTTP/3 |
| SMTP submission | 465 | TCP | Submission using implicit TLS |
| SMTP submission | 587 | TCP | Message submission, commonly STARTTLS |
| IMAPS | 993 | TCP | IMAP over implicit TLS |
| POP3S | 995 | TCP | POP3 over implicit TLS |

Port assignments are conventional defaults. A service can be configured to use a different port, and the port number alone does not identify the process.

## 16. DevOps and Cloud Networking Examples

### 16.1 AWS Security Groups

AWS Security Groups act as virtual firewalls for supported resources such as EC2 instances. They control inbound and outbound traffic using rules.

Example web-server requirements:

| Traffic | Protocol | Port | Purpose |
|---|---|---:|---|
| HTTP | TCP | 80 | Web traffic |
| HTTPS | TCP | 443 | Secure web traffic |
| SSH administration | TCP | 22 | Remote administration |

Rules should follow least privilege. Administrative access should be restricted to trusted source addresses instead of being exposed unnecessarily.

### 16.2 Azure Network Security Groups

Azure Network Security Groups (NSGs) filter inbound and outbound traffic using rules that include:

- Source and destination.
- Source and destination ports.
- Protocol.
- Direction.
- Priority.
- Allow or deny action.

For example, an application server can accept HTTPS traffic while database access is restricted to the application subnet.

### 16.3 Docker port mapping

A container application may listen on an internal port. Docker port publishing maps a host port to a container port.

```bash
docker run -d -p 8080:80 nginx
```

In this example:

- `8080`: Port on the Docker host.
- `80`: Port inside the container.
- `nginx`: Container image.

The application inside the container must listen on the expected port and a suitable network interface.

### 16.4 Example application traffic flow

```text
Internet Client
      |
      v
Cloud Security Group / NSG
      |
      v
Virtual Machine Host Port 8080
      |
      v
Docker Port Mapping
      |
      v
Container Port 80
      |
      v
Nginx
      |
      v
Application
```

For this flow to work, the cloud firewall must allow the required traffic, the host must expose the port, Docker must map the ports correctly, and the application must listen on the expected interface and port.

## 17. Linux Networking Commands

### 17.1 Show listening TCP and UDP sockets

```bash
ss -tuln
```

Options:

- `-t`: TCP sockets.
- `-u`: UDP sockets.
- `-l`: Listening sockets.
- `-n`: Numerical addresses and ports.

### 17.2 Show listening TCP sockets

```bash
ss -tl
```

### 17.3 Show listening UDP sockets

```bash
ss -ul
```

### 17.4 Show process information

```bash
sudo ss -tulpn
```

This displays listening TCP and UDP sockets and associated process information where available.

### 17.5 Check whether TCP port 8080 is listening

```bash
sudo ss -lntp | grep ':8080'
```

### 17.6 Test local HTTP connectivity

```bash
curl -I http://localhost:8080
```

### 17.7 Test HTTPS connectivity

```bash
curl -I https://example.com
```

### 17.8 Test ICMP reachability

```bash
ping google.com
```

### 17.9 Inspect the network path

```bash
traceroute google.com
```

These commands help inspect listening services, test application responses, and investigate network reachability. A single command rarely identifies every cause of a connectivity problem.

## 18. Troubleshooting Scenarios

### Scenario 1: Application is not accessible

Possible causes:

- The application is not running.
- The application listens on a different port.
- A host firewall blocks traffic.
- An AWS Security Group or Azure NSG blocks traffic.
- Docker port mapping is incorrect.
- The application listens only on loopback.

Useful checks:

```bash
sudo ss -tulpn
curl -I http://localhost:8080
```

Check the application status, listening port, bind address, host firewall, cloud security rules, and routing.

### Scenario 2: Port is not listening

Check:

```bash
sudo ss -lntp | grep ':8080'
```

If there is no matching listening socket, verify that the application started successfully and is configured to listen on the expected port.

### Scenario 3: Docker application is not reachable

Inspect running containers:

```bash
docker ps
```

Inspect published ports:

```bash
docker port <container_id>
```

Verify the host-to-container port mapping, application bind address, and host/cloud firewall rules.

### Scenario 4: Ping works but the application does not

Ping tests ICMP behavior, not whether a web or database service is healthy. The application may be stopped, listening on another port, blocked by a firewall, or returning an application error.

Test the actual service with a tool such as `curl` and inspect its listening socket.

### Scenario 5: Application works locally but not remotely

One possible cause is that the application listens only on `127.0.0.1`, the loopback interface. Remote clients cannot normally connect through that loopback binding.

Check the application's bind address and configure it to listen on an appropriate network interface. Also verify firewall rules, routing, and cloud security policies.

## 19. Important Comparisons

### IP address vs port

| IP address | Port |
|---|---|
| Identifies a network interface or destination. | Identifies a transport-layer communication endpoint. |
| Used for network addressing and routing. | Used by transport protocols to deliver traffic to the appropriate endpoint. |
| Example: `192.168.1.10` | Example: `8080` |

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable, ordered byte stream | Datagram-based |
| Acknowledgments and retransmissions | No built-in TCP-style retransmission |
| Flow and congestion control | No TCP-style built-in flow control |
| Used by HTTP/1.1 and HTTP/2 | Used by DNS and QUIC |

### FTP vs FTPS vs SFTP

| FTP | FTPS | SFTP |
|---|---|---|
| Traditional file transfer | FTP secured with TLS | SSH File Transfer Protocol |
| Not encrypted by default | Uses TLS | Uses SSH |
| Separate control and data connections | Retains FTP connection behavior | SSH-based communication |

### HTTP vs WebSocket

| HTTP | WebSocket |
|---|---|
| Commonly uses request-response communication | Supports persistent, two-way communication |
| Used for websites and APIs | Used for chat, live updates, and real-time applications |

### TLS vs SSL

| TLS | SSL |
|---|---|
| Modern transport security protocol | Obsolete predecessor |
| Used in modern secure communication | Should not be enabled |
| TLS 1.2 and 1.3 are modern versions | Has known security weaknesses |

## 20. Interview Questions

**1. What is a network port?**

A logical number used by transport protocols such as TCP and UDP to identify communication endpoints on a device.

**2. What is the difference between an IP address and a port?**

An IP address identifies a network interface or destination, while a port identifies a transport-layer communication endpoint.

**3. What is the difference between a port and a socket?**

A port is a logical number. A socket is an operating-system communication abstraction that applications use to exchange data.

**4. Why does TCP use a three-way handshake?**

To establish a TCP connection and synchronize connection state between the client and server.

**5. What is the main difference between TCP and UDP?**

TCP provides reliable, ordered byte-stream communication. UDP provides datagram-based communication without built-in TCP-style delivery guarantees.

**6. Why is HTTPS more secure than HTTP?**

HTTPS uses TLS to provide encryption, integrity protection, and server authentication.

**7. What is the difference between FTP and SFTP?**

FTP is a traditional file transfer protocol. SFTP is a separate file transfer protocol that uses SSH.

**8. What is the purpose of SMTP?**

SMTP sends and relays email messages.

**9. What is the difference between POP3 and IMAP?**

POP3 retrieves email from a server. IMAP supports accessing and synchronizing messages stored on a server.

**10. What is WebSocket used for?**

It provides persistent, two-way communication between clients and servers, useful for chat applications and real-time dashboards.

**11. What is QUIC?**

QUIC is a transport protocol built on UDP that integrates TLS 1.3 and supports reliable streams and multiplexing. HTTP/3 uses QUIC.

**12. What is BGP?**

BGP exchanges routing information between autonomous systems.

**13. Does ICMP use TCP or UDP ports?**

No. ICMP is an IP control and diagnostic protocol, not a TCP or UDP transport protocol.

**14. How can I check listening ports in Linux?**

Use `ss -tuln` to display listening TCP and UDP sockets.

**15. Why might an application work locally but not remotely?**

Possible reasons include an incorrect bind address, firewall restrictions, cloud security rules, incorrect port mapping, or routing problems.

## 21. Key Takeaways

- IP addresses identify network interfaces and destinations.
- Ports help transport protocols identify communication endpoints.
- Sockets provide applications with communication interfaces.
- TCP provides reliable, ordered byte-stream delivery.
- UDP provides datagram-based communication without TCP-style delivery guarantees.
- HTTP and HTTPS are application-layer protocols.
- TLS protects communication through encryption, integrity, and authentication.
- FTP, FTPS, and SFTP are different file-transfer approaches.
- SMTP sends and relays email; POP3 and IMAP support email retrieval and access.
- WebSocket enables persistent, two-way communication.
- QUIC is a modern transport protocol used by HTTP/3.
- BGP supports routing information exchange between autonomous systems.
- ICMP supports network control and diagnostics.
- Cloud firewalls, Docker port mapping, and Linux networking commands all depend on understanding ports and protocols.

These concepts provide a foundation for troubleshooting application connectivity, configuring cloud networking, deploying containerized applications, and securing communication in DevOps environments.
