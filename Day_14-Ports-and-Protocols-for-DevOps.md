# Day 14 – Ports and Protocols Required for a Junior DevOps Engineer

## 1. Learning Objective

As a junior DevOps engineer, I should understand commonly used network ports, their protocols, and the services that depend on them.

This knowledge is important when:
- Configuring Linux servers and cloud networking.
- Managing application connectivity.
- Working with Docker and Kubernetes.
- Configuring AWS Security Groups and Azure Network Security Groups (NSGs).
- Troubleshooting connection failures.
- Connecting to databases, monitoring tools, and CI/CD platforms.

The objective is not to memorize every registered port. It is to recognize frequently used ports, understand their purpose, and know how to troubleshoot them.

## 2. Understanding Port Numbers

A port number identifies a particular communication endpoint on a host.

For example:
- An IP address identifies a host.
- A port number identifies a service or application endpoint on that host.
- A protocol such as TCP or UDP defines how communication takes place.

### Port Number Ranges

| Port Range | Category | Description |
|---|---|---|
| 0–1023 | Well-Known Ports | Commonly assigned to standard services |
| 1024–49151 | Registered Ports | Assigned to applications and services |
| 49152–65535 | Dynamic/Private Ports | Commonly used for temporary client-side connections |

Note: Operating systems may use different ephemeral port ranges. TCP and UDP also maintain separate port namespaces.

## 3. Essential Network and Infrastructure Ports

These are the ports I should recognize early in my DevOps career.

| Port | Protocol | Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 20 | TCP | FTP Data | Transfers FTP data in active mode | Legacy file transfer troubleshooting | Learn when needed |
| 21 | TCP | FTP | FTP control connection | Understanding legacy file transfer | Learn when needed |
| 22 | TCP | SSH / SFTP | Secure remote access and file transfer | Connecting to Linux servers, Git over SSH | Must Know |
| 23 | TCP | Telnet | Unencrypted remote terminal access | Legacy troubleshooting; avoid for secure administration | Recognize |
| 25 | TCP | SMTP | Mail server communication and relay | Application email delivery | Recognize |
| 53 | TCP/UDP | DNS | Resolves domain names to IP addresses | Troubleshooting DNS and application connectivity | Must Know |
| 67 | UDP | DHCP Server | Assigns network configuration to clients | Understanding network address assignment | Recognize |
| 68 | UDP | DHCP Client | Receives DHCP configuration | Linux network troubleshooting | Recognize |
| 80 | TCP | HTTP | Unencrypted web traffic | Web applications, reverse proxies, load balancers | Must Know |
| 110 | TCP | POP3 | Retrieves email | Understanding mail services | Learn when needed |
| 123 | UDP | NTP | Network time synchronization | Server clock synchronization and log correlation | Should Know |
| 143 | TCP | IMAP | Retrieves and manages email | Understanding mail services | Learn when needed |
| 161 | UDP | SNMP | Network monitoring and management | Monitoring network devices | Recognize |
| 162 | UDP | SNMP Trap | Receives monitoring notifications | Network monitoring systems | Learn when needed |
| 389 | TCP/UDP | LDAP | Directory service communication | Enterprise authentication integration | Recognize |
| 443 | TCP | HTTPS | Secure web communication | APIs, websites, cloud services, ingress | Must Know |
| 445 | TCP | SMB | Windows file sharing | Accessing shared files in Windows environments | Recognize |
| 465 | TCP | SMTP over TLS | Secure email submission | Application email configuration | Learn when needed |
| 587 | TCP | SMTP Submission | Email submission, commonly with STARTTLS | Application email integration | Recognize |
| 636 | TCP | LDAPS | Secure LDAP communication | Secure directory integration | Learn when needed |
| 993 | TCP | IMAPS | Secure IMAP | Secure email services | Learn when needed |
| 995 | TCP | POP3S | Secure POP3 | Secure email services | Learn when needed |
| 2049 | TCP/UDP | NFS | Network file sharing | Linux shared storage | Recognize |
| 3389 | TCP/UDP | RDP | Remote Desktop Protocol | Connecting to Windows servers | Should Know |

## 4. Database Ports

A DevOps engineer frequently works with application-to-database connectivity.

| Port | Protocol | Database / Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 1433 | TCP | Microsoft SQL Server | Database connections | Application database connectivity | Should Know |
| 1521 | TCP | Oracle Database | Database connections | Enterprise application infrastructure | Recognize |
| 3306 | TCP | MySQL / MariaDB | Database connections | Connecting applications to MySQL | Must Know |
| 5432 | TCP | PostgreSQL | Database connections | Application and backend connectivity | Must Know |
| 6379 | TCP | Redis | In-memory data store | Caching, sessions, queues | Should Know |
| 11211 | TCP/UDP | Memcached | Distributed caching | Application caching infrastructure | Recognize |
| 27017 | TCP | MongoDB | Database connections | NoSQL application connectivity | Should Know |

Important:
- Database ports should not normally be exposed publicly.
- Applications should connect through private networking wherever possible.
- Access should be restricted to approved application servers and services.

## 5. DevOps Tools and CI/CD Ports

These ports are particularly useful when working with automation and deployment infrastructure.

| Port | Protocol | Tool / Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 22 | TCP | Git over SSH | Secure repository communication | Cloning and pushing Git repositories | Must Know |
| 80/443 | TCP | GitLab / GitHub access | Web interface and HTTPS communication | Source code management | Must Know |
| 5000 | TCP | Docker Registry | Container image registry communication | Pulling and pushing container images | Should Know |
| 8080 | TCP | Jenkins | Jenkins web interface by default | Accessing CI/CD pipelines | Must Know |
| 50000 | TCP | Jenkins inbound agents | Optional inbound agent communication | Jenkins controller-agent connectivity | Recognize |
| 9000 | TCP | SonarQube | Web interface and API by default | Code quality analysis | Should Know |
| 8081 | TCP | Nexus Repository | Web interface and repository access by default | Artifact management | Should Know |
| 8082 | TCP | JFrog Artifactory | Common default web interface port | Artifact repository management | Recognize |

Important:
- Tool ports can be changed during installation or configuration.
- Jenkins inbound agent communication on port 50000 depends on the agent connection method and configuration.
- GitHub and GitLab do not require one universal application port for every integration.

## 6. Docker and Container Networking

| Port | Protocol | Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 2375 | TCP | Docker Remote API | Unencrypted Docker daemon communication | Remote Docker administration; avoid exposing it | Recognize |
| 2376 | TCP | Docker Remote API over TLS | Secure Docker daemon communication | Remote Docker administration with TLS | Recognize |
| 5000 | TCP | Docker Registry | Container image registry | Private image repositories | Should Know |

Example:

```bash
docker run -d -p 8080:80 nginx
```

Meaning:
- `8080` is the host port.
- `80` is the container port.
- Requests to host port 8080 are forwarded to port 80 inside the container.

Important: Never expose the Docker daemon's remote API publicly without appropriate security controls.

## 7. Kubernetes Ports

Kubernetes uses several ports for communication between control-plane components and worker nodes.

| Port | Protocol | Component | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 6443 | TCP | Kubernetes API Server | Kubernetes API communication | kubectl and cluster management | Must Know |
| 2379 | TCP | etcd Client API | etcd client communication | Cluster state storage | Recognize |
| 2380 | TCP | etcd Peer Communication | Communication between etcd members | Control-plane infrastructure | Recognize |
| 10250 | TCP | Kubelet | Node management and API communication | Control-plane-to-node communication | Should Know |
| 10257 | TCP | kube-controller-manager | Controller manager secure endpoint by default | Control-plane monitoring and administration | Recognize |
| 10259 | TCP | kube-scheduler | Scheduler secure endpoint by default | Control-plane monitoring and administration | Recognize |
| 30000–32767 | TCP/UDP | NodePort Services | Exposes services through node ports | Accessing applications through Kubernetes nodes | Must Know |

Important:
- Kubernetes port requirements depend on the cluster architecture and enabled components.
- NodePort's default range is configurable.
- Control-plane ports should be restricted to trusted cluster components and administrators.

## 8. Monitoring and Logging Ports

Monitoring and logging are important parts of production DevOps operations.

| Port | Protocol | Tool / Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 3000 | TCP | Grafana | Dashboard interface by default | Monitoring dashboards | Must Know |
| 5044 | TCP | Logstash Beats Input | Common Beats input listener configuration | Collecting logs | Recognize |
| 5601 | TCP | Kibana | Web interface by default | Log analysis and visualization | Should Know |
| 9090 | TCP | Prometheus | Web interface and API by default | Metrics collection and querying | Must Know |
| 9093 | TCP | Alertmanager | Web interface and API by default | Alert management | Should Know |
| 9100 | TCP | Prometheus Node Exporter | Linux host metrics | Monitoring CPU, memory, and disk metrics | Should Know |
| 9200 | TCP | Elasticsearch HTTP API | Search and indexing API | Log and data analysis | Should Know |
| 9300 | TCP | Elasticsearch Transport | Internal node-to-node communication | Elasticsearch cluster communication | Recognize |

Note: Some monitoring ports are defaults or common configuration choices. Actual ports depend on deployment configuration.

## 9. Windows Server and Remote Administration

| Port | Protocol | Service | Purpose | DevOps Usage | Priority |
|---|---|---|---|---|---|
| 3389 | TCP/UDP | RDP | Remote Desktop | Windows server administration | Should Know |
| 5985 | TCP | WinRM HTTP | Windows remote management | Automation and remote administration | Recognize |
| 5986 | TCP | WinRM HTTPS | Secure Windows remote management | Secure automation | Recognize |

## 10. Ports to Prioritize as a Junior DevOps Engineer

It is not necessary to memorize all ports immediately.

### Level 1 – Must Know

| Port | Service | Why It Matters |
|---|---|---|
| 22 | SSH | Linux server administration |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web application access |
| 443 | HTTPS | Secure application and API access |
| 3306 | MySQL | Database connectivity |
| 5432 | PostgreSQL | Database connectivity |
| 6443 | Kubernetes API | Cluster administration |
| 8080 | Jenkins | CI/CD access |
| 3000 | Grafana | Monitoring dashboards |
| 9090 | Prometheus | Metrics monitoring |
| 30000–32767 | Kubernetes NodePort | Application exposure |

### Level 2 – Should Recognize

| Port | Service |
|---|---|
| 123 | NTP |
| 1433 | Microsoft SQL Server |
| 1521 | Oracle |
| 6379 | Redis |
| 27017 | MongoDB |
| 5000 | Docker Registry |
| 5601 | Kibana |
| 8081 | Nexus |
| 9000 | SonarQube |
| 9100 | Node Exporter |
| 9200 | Elasticsearch |
| 9093 | Alertmanager |
| 10250 | Kubernetes Kubelet |

### Level 3 – Learn When Needed

| Port | Service |
|---|---|
| 20, 21 | FTP |
| 23 | Telnet |
| 25, 465, 587 | SMTP |
| 110, 143, 993, 995 | POP3 / IMAP |
| 161, 162 | SNMP |
| 389, 636 | LDAP / LDAPS |
| 445 | SMB |
| 2049 | NFS |
| 2375, 2376 | Docker Remote API |
| 2379, 2380 | etcd |
| 3389 | RDP |
| 5985, 5986 | WinRM |

## 11. Practical Linux Commands for Port Troubleshooting

### Check Listening Ports

```bash
sudo ss -tulnp
```

- `-t`: TCP sockets
- `-u`: UDP sockets
- `-l`: Listening sockets
- `-n`: Numeric addresses and ports
- `-p`: Process information

### Check a Specific Port

```bash
sudo ss -tulnp | grep :8080
```

### Check Whether a Remote TCP Port Is Reachable

```bash
nc -zv server-ip 22
```

Example:

```bash
nc -zv 192.168.1.10 8080
```

### Test an HTTP Service

```bash
curl -I http://server-ip:8080
```

### Check DNS Resolution

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

### Check Network Connectivity

```bash
ping server-ip
```

Note: A failed ping does not necessarily mean the server is unavailable. ICMP traffic may be blocked.

## 12. Real-World DevOps Troubleshooting Scenarios

| Scenario | Possible Port / Protocol | What to Check |
|---|---|---|
| Cannot connect to a Linux server | TCP 22 | SSH service, firewall, Security Group or NSG |
| Website is unavailable | TCP 80/443 | Web server, load balancer, firewall, TLS |
| Domain name is not resolving | TCP/UDP 53 | DNS configuration and resolver connectivity |
| Application cannot connect to MySQL | TCP 3306 | Database listener, credentials, network rules |
| Application cannot connect to PostgreSQL | TCP 5432 | PostgreSQL listener and access rules |
| Jenkins UI is unavailable | TCP 8080 by default | Jenkins service, listening port, firewall |
| Grafana dashboard is unavailable | TCP 3000 by default | Grafana service and network rules |
| Prometheus cannot scrape a Linux server | TCP 9100 by default | Node Exporter and Prometheus target configuration |
| kubectl cannot reach the cluster | TCP 6443 | API server health and network access |
| Kubernetes application is inaccessible through NodePort | Configured NodePort | Service configuration, node firewall, routing |
| Container image cannot be pulled | Registry endpoint | Registry connectivity, DNS, authentication, TLS |

## 13. Cloud Networking – AWS and Azure

Port knowledge is essential when configuring cloud firewalls.

### AWS

In AWS, Security Groups control inbound and outbound traffic for supported resources.

Example rules:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | Approved administrator IP | Linux server access |
| HTTP | TCP | 80 | As required | Web traffic |
| HTTPS | TCP | 443 | As required | Secure web traffic |
| Jenkins | TCP | 8080 | Approved administrator network | Jenkins access |
| MySQL | TCP | 3306 | Application Security Group | Application-to-database communication |

### Azure

In Azure, Network Security Groups (NSGs) contain inbound and outbound security rules.

Example rules:

| Service | Protocol | Destination Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | Approved administrator IP | Linux VM access |
| HTTP | TCP | 80 | As required | Web traffic |
| HTTPS | TCP | 443 | As required | Secure web traffic |
| PostgreSQL | TCP | 5432 | Approved application network | Database access |

Important cloud security practices:
- Do not expose database ports to the entire internet.
- Restrict SSH and RDP access to approved sources.
- Allow only required inbound and outbound traffic.
- Prefer private networking for internal services.
- Remember that allowing a port in a cloud firewall does not guarantee that the application is listening on that port.

## 14. Important Concepts to Remember

1. A port number alone does not identify a running service with certainty.
2. TCP and UDP are different transport protocols.
3. DNS uses both TCP and UDP, depending on the operation and response.
4. HTTPS commonly uses TCP port 443; HTTP/3 uses QUIC over UDP port 443.
5. A service must be listening on the expected interface and port.
6. A firewall rule must permit the required traffic.
7. Source and destination ports are different.
8. Client applications commonly use temporary ephemeral source ports.
9. Database ports should be protected from public access.
10. Port numbers may be changed by application configuration.

## 15. Interview Preparation

1. What is a port number?
2. What is the difference between an IP address and a port number?
3. What is the difference between TCP and UDP?
4. What is the default SSH port?
5. Which ports are commonly used by HTTP and HTTPS?
6. Which port does DNS commonly use?
7. What is the difference between port 3306 and port 5432?
8. Which port is used by Jenkins by default?
9. Which port is used by the Kubernetes API server?
10. What is the Kubernetes NodePort range by default?
11. How do you check listening ports in Linux?
12. How do you check whether a remote TCP port is reachable?
13. Why should database ports not be exposed publicly?
14. What is the difference between a listening port and an open firewall port?
15. What would you check if an application cannot connect to a database?

## 16. Day 14 Learning Outcome

After studying these notes, I should be able to:
- Recognize commonly used ports and protocols.
- Identify the purpose of important DevOps service ports.
- Understand the basic networking requirements of CI/CD tools.
- Recognize database, container, Kubernetes, and monitoring ports.
- Check listening ports in Linux.
- Perform basic connectivity troubleshooting.
- Understand how AWS Security Groups and Azure NSGs control network access.

The goal is to build practical networking knowledge that I can use when working with Linux servers, cloud infrastructure, applications, containers, and CI/CD environments.
