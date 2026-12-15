# Day 4 — OSI Model and TCP/IP Networking

## Junior Cybersecurity Analyst — 82-Day Learning Journey

**Day:** 04 of 82  
**Topic:** OSI Model and TCP/IP Networking  
**Level:** Beginner  
**Status:** In Progress

---

## 1. Learning Objectives

By completing this lesson, I aim to:

- Understand the purpose of the OSI model.
- Identify and explain all seven OSI layers.
- Understand the four layers of the TCP/IP model.
- Compare the OSI and TCP/IP models.
- Explain encapsulation and decapsulation.
- Identify common networking protocols.
- Use Linux commands to investigate network connectivity.
- Understand how networking models support cybersecurity troubleshooting.

## 2. Topics Covered

### OSI Model — Seven Layers

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Handles data formatting, encryption and compression |
| 5 | Session | Manages communication sessions |
| 4 | Transport | Provides end-to-end data delivery |
| 3 | Network | Handles IP addressing and routing |
| 2 | Data Link | Handles frames and MAC addressing |
| 1 | Physical | Transmits bits through physical media |

### TCP/IP Model — Four Layers

| Layer | Name | Main Function |
|---|---|---|
| 4 | Application | Application-level network services |
| 3 | Transport | TCP and UDP communication |
| 2 | Internet | IP addressing and routing |
| 1 | Network Access | Local network communication and physical transmission |

## 3. OSI vs TCP/IP

The OSI model contains seven layers, while the commonly taught TCP/IP model contains four layers.

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

## 4. Networking Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web content |
| HTTPS | Secure web communication |
| DNS | Resolves domain names to IP addresses |
| DHCP | Assigns network configuration |
| TCP | Reliable, connection-oriented communication |
| UDP | Connectionless communication |
| IP | Logical addressing and routing |
| ICMP | Network diagnostics and error reporting |
| SSH | Secure remote access |

## 5. Encapsulation and Decapsulation

Encapsulation occurs when data moves down the networking layers before transmission.

The simplified data journey is:

1. Application data
2. TCP segment or UDP datagram
3. IP packet
4. Network frame
5. Bits transmitted over the network

Decapsulation is the reverse process performed by the receiving device.

## 6. Practical Linux Networking Lab

**Environment:** Windows 10, WSL2 and Ubuntu.

Commands practised:

```bash
ip addr
```

Displays network interfaces and IP addresses.

```bash
ip route
```

Displays the routing table.

```bash
nslookup google.com
```

Tests DNS name resolution.

```bash
ping -c 4 google.com
```

Tests network connectivity using ICMP.

```bash
curl -I https://example.com
```

Displays HTTP response headers from an HTTPS request.

```bash
ss -tuln
```

Displays listening TCP and UDP sockets.

```bash
tracepath google.com
```

Investigates the network path to a destination.

**Security note:** Only investigate systems and networks that I own or have permission to test.

## 7. Cybersecurity Relevance

Understanding the OSI and TCP/IP models helps cybersecurity analysts:

- Troubleshoot network connectivity problems.
- Understand how network traffic moves between devices.
- Investigate suspicious network communication.
- Understand IP addresses, ports and protocols.
- Identify possible network-level security issues.
- Understand where firewalls and other security controls operate.

## 8. GitHub Project Structure

```text
Day-04-OSI-and-TCP-IP-Networking/
│
├── README.md
├── osi-model.md
├── tcp-ip-model.md
├── osi-vs-tcp-ip.md
├── encapsulation-and-decapsulation.md
├── linux-networking-lab.md
└── day-04-quiz.md
```

## 9. Key Takeaways

Today I learned that:

- The OSI model has seven layers.
- The TCP/IP model is commonly represented using four layers.
- Each networking layer has a specific responsibility.
- Encapsulation prepares data for transmission.
- Decapsulation processes received data.
- TCP, UDP, IP, DNS and HTTPS are important networking protocols.
- Linux provides useful commands for network troubleshooting.

## 10. Day 4 Completion Checklist

- [ ] Understand the seven OSI layers.
- [ ] Understand the four TCP/IP layers.
- [ ] Compare OSI and TCP/IP.
- [ ] Understand encapsulation and decapsulation.
- [ ] Identify common networking protocols.
- [ ] Complete the Linux networking lab.
- [ ] Complete the Day 4 quiz.
- [ ] Upload all Day 4 files to GitHub.

## 11. Tools Used

- Windows 10
- Visual Studio Code
- WSL2
- Ubuntu Linux
- Git
- GitHub

## 12. Next Lesson

**Day 5 — IP Addressing, Subnetting and CIDR**

I will continue building my networking knowledge and practical cybersecurity skills as I work towards becoming a professional cybersecurity analyst and, eventually, a DevSecOps Engineer.

---

**Learning Journey:** Junior Cybersecurity Analyst — Day 4 of 82  
**Author:** MphoSecOps
