# Day 03 — Introduction to Networking for Cybersecurity

## 🎯 Learning Objectives

Today, I learned the fundamentals of computer networking and how networking knowledge supports cybersecurity investigations.

## 📚 Topics Covered

### 1. Computer Networking
- What is computer networking?
- LAN (Local Area Network)
- WAN (Wide Area Network)
- WLAN (Wireless Local Area Network)
- MAN (Metropolitan Area Network)

### 2. IP Addresses
- Understanding IPv4
- Understanding IPv6
- Private IP addresses
- Public IP addresses

### 3. MAC Addresses
- Understanding Media Access Control (MAC)
- Difference between IP addresses and MAC addresses

### 4. Network Services
- DNS (Domain Name System)
- DHCP (Dynamic Host Configuration Protocol)

### 5. Network Protocols
- TCP (Transmission Control Protocol)
- UDP (User Datagram Protocol)
- Understanding the differences between TCP and UDP

### 6. Common Network Ports

| Port | Protocol | Service |
|---|---|---|
| 20/21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 3389 | TCP/UDP | RDP |

## 🧪 Hands-On Practical Laboratory

**Linux Networking Investigation Using Ubuntu WSL2**

Practised the following Linux networking commands:

| Command | Purpose |
|---|---|
| `ip addr` | View network interfaces and IP addresses |
| `hostname -I` | Display assigned IP addresses |
| `ip route` | View network routing information |
| `ping -c 4 google.com` | Test network connectivity |
| `nslookup google.com` | Investigate DNS resolution |
| `dig google.com` | Perform DNS queries |
| `ss -tuln` | View listening TCP and UDP sockets |
| `curl -I https://example.com` | Inspect HTTP response headers |

**Laboratory Environment:**
- Operating System: Ubuntu Linux (WSL2)
- Code Editor: Visual Studio Code
- Terminal: Ubuntu Terminal
- Version Control: Git
- Repository Hosting: GitHub

## 🔐 Cybersecurity Relevance

Networking knowledge helps cybersecurity analysts:

- Investigate suspicious IP addresses.
- Analyse network connections.
- Understand DNS queries.
- Identify exposed network services.
- Investigate suspicious ports.
- Understand communication between devices.
- Support network security monitoring and incident investigations.

## 🧠 Key Takeaways

- IP addresses identify network interfaces for IP communication.
- MAC addresses support communication on local network links.
- DNS translates domain names into network records.
- DHCP automatically provides network configuration.
- TCP provides reliable, ordered data delivery.
- UDP provides connectionless communication.
- Network ports identify service endpoints.
- Linux networking commands help investigate network configurations and connections.

## 🛠️ Tools & Technologies

- Ubuntu Linux (WSL2)
- Visual Studio Code
- Linux Networking Commands
- Git
- GitHub
- Markdown

## 📈 Learning Progress

**Day:** 03 of 82

**Learning Path:** Junior Cybersecurity Analyst

**Topic:** Networking Fundamentals

**Status:** Completed

**Practical Project:** Linux Networking Investigation

## 🚀 Next Lesson

**Day 04 — OSI Model and TCP/IP Networking**

Topics:
- The seven OSI layers
- TCP/IP networking model
- Network protocols
- Data encapsulation
- How data travels across networks

---

*Building practical cybersecurity skills, one day at a time.*
