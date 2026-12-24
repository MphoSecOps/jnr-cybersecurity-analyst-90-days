# Day 6 — Common Network Ports and Protocols

## Junior Cybersecurity Analyst — 82-Day Learning Journey

**Day:** 06 of 82
**Topic:** Common Network Ports and Protocols
**Level:** Beginner
**Status:** In Progress

---

## 1. Learning Objectives

By completing this lesson, I aim to:

- Understand what network ports are.
- Explain the difference between TCP and UDP.
- Identify common network ports and protocols.
- Understand well-known, registered and dynamic port ranges.
- Recognise security risks associated with exposed services.
- Use Linux commands to inspect network ports and connections.
- Understand how port monitoring supports cybersecurity investigations.

## 2. What Is a Network Port?

A network port is a logical communication endpoint used by applications and services.

Example:

```text
IP address: 192.168.1.10
Port:       443
Protocol:   TCP
```

The IP address identifies a network interface, while the port identifies the application or service receiving the traffic.

## 3. TCP vs UDP

### TCP — Transmission Control Protocol

- Connection-oriented.
- Provides reliable data delivery.
- Uses acknowledgements and retransmissions.
- Maintains data order.
- Commonly used by HTTPS, SSH and email services.

### UDP — User Datagram Protocol

- Connectionless.
- Does not guarantee delivery or ordering.
- Has lower transport overhead.
- Commonly used by DNS queries, DHCP and streaming applications.

## 4. Common Network Ports

| Port | Protocol | Transport | Purpose                         |
| ---: | -------- | --------- | ------------------------------- |
|   20 | FTP      | TCP       | FTP data channel in active mode |
|   21 | FTP      | TCP       | FTP control                     |
|   22 | SSH      | TCP       | Secure remote access            |
|   23 | Telnet   | TCP       | Unencrypted remote access       |
|   25 | SMTP     | TCP       | Email transfer                  |
|   53 | DNS      | TCP/UDP   | Domain name resolution          |
|   67 | DHCP     | UDP       | DHCP server                     |
|   68 | DHCP     | UDP       | DHCP client                     |
|   80 | HTTP     | TCP       | Web traffic                     |
|  110 | POP3     | TCP       | Email retrieval                 |
|  123 | NTP      | UDP       | Time synchronisation            |
|  143 | IMAP     | TCP       | Email retrieval                 |
|  161 | SNMP     | UDP       | Network management              |
|  389 | LDAP     | TCP/UDP   | Directory services              |
|  443 | HTTPS    | TCP       | Secure web traffic              |
|  445 | SMB      | TCP       | Windows file sharing            |
| 3389 | RDP      | TCP/UDP   | Remote Desktop                  |

Port numbers are conventions; services can be configured to use different ports.

## 5. Port Number Ranges

| Range       | Category        | Description                                   |
| ----------- | --------------- | --------------------------------------------- |
| 0–1023      | Well-known      | Common standard services                      |
| 1024–49151  | Registered      | Registered application services               |
| 49152–65535 | Dynamic/private | Commonly used for temporary client-side ports |

## 6. Important Security Considerations

| Port | Security concern                                       |
| ---: | ------------------------------------------------------ |
|   21 | FTP may transmit credentials without encryption        |
|   22 | SSH may be targeted by brute-force login attempts      |
|   23 | Telnet communication is unencrypted                    |
|   53 | Suspicious DNS queries may indicate malicious activity |
|   80 | HTTP does not encrypt ordinary web traffic             |
|  445 | SMB exposure can increase network security risks       |
| 3389 | Exposed RDP can be targeted by attackers               |

Security controls include:

- Disable unnecessary services.
- Restrict access to required networks and users.
- Use secure protocols.
- Apply security updates.
- Monitor unusual network activity.
- Configure firewalls and access-control rules.
- Use multi-factor authentication where supported.

## 7. Practical Linux Network Ports Lab

**Environment:** Windows 10, WSL2 and Ubuntu.

### Commands practised

Display listening TCP and UDP ports:

```bash
ss -tuln
```

Display listening services with process information:

```bash
sudo ss -tulnp
```

Display active network connections:

```bash
ss -tun
```

Check an HTTPS response:

```bash
curl -I https://example.com
```

Test DNS resolution:

```bash
nslookup google.com
```

Display network sockets with numeric ports:

```bash
ss -tuna
```

Read the local service-name database:

```bash
cat /etc/services | head -30
```

### Lab Findings

Record:

- Listening TCP ports.
- Listening UDP ports.
- Associated processes, where available.
- HTTPS response results.
- DNS resolution results.
- What I learned from `/etc/services`.

**Safety:** Only inspect systems and networks I own or have permission to investigate.

## 8. Cybersecurity Relevance

Understanding network ports and protocols helps cybersecurity analysts:

- Investigate suspicious network connections.
- Identify services running on systems.
- Recognise potentially unsafe exposed services.
- Investigate repeated login failures.
- Understand network traffic.
- Support firewall configuration.
- Monitor network activity during security investigations.

## 9. GitHub Project Structure

```text
Day-06-Common-Network-Ports-and-Protocols/
│
├── README.md
├── tcp-vs-udp.md
├── common-network-ports.md
├── network-protocols.md
├── linux-network-ports-lab.md
├── cybersecurity-port-security.md
└── day-06-quiz.md
```

## 10. Key Takeaways

Today I learned that:

- Network ports identify communication endpoints.
- TCP provides reliable, ordered delivery.
- UDP is connectionless and has lower transport overhead.
- Different services use commonly assigned port numbers.
- SSH is a secure alternative to Telnet.
- HTTPS uses TLS to protect web communication.
- SMB and RDP require appropriate access restrictions.
- Linux `ss` helps inspect network sockets.
- Port monitoring is important for cybersecurity investigations.

## 11. Day 6 Completion Checklist

- [x] Understand network ports.
- [x] Explain TCP vs UDP.
- [x] Identify common network ports.
- [x] Understand port number ranges.
- [x] Understand security risks associated with exposed services.
- [x] Complete the Linux network ports lab.
- [x] Complete the Day 6 quiz.
- [x] Upload all Day 6 files to GitHub.

## 12. Tools Used

- Windows 10
- Visual Studio Code
- WSL2
- Ubuntu Linux
- Git
- GitHub

## 13. Next Lesson

**Day 7 — DNS, DHCP and Network Services**

I will continue developing my practical networking and cybersecurity knowledge as I work towards becoming a professional cybersecurity analyst.

---

**Learning Journey:** Junior Cybersecurity Analyst — Day 6 of 82
**Author:** MphoSecOps
