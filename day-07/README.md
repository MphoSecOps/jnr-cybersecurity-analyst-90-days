# Day 7 — DNS, DHCP and Network Services

## Junior Cybersecurity Analyst — 82-Day Learning Journey

**Day:** 07 of 82
**Topic:** DNS, DHCP and Network Services
**Level:** Beginner
**Status:** In Progress

---

## 1. Learning Objectives

By completing this lesson, I aim to:

- Understand the purpose of DNS.
- Explain how DNS resolves domain names into IP addresses.
- Identify common DNS record types.
- Understand the purpose of DHCP.
- Explain the four stages of DHCP (DORA).
- Identify common network services and their ports.
- Use Linux commands to inspect DNS and network configuration.
- Recognise DNS and DHCP security risks.

## 2. Domain Name System (DNS)

DNS stands for Domain Name System.

DNS translates domain names into IP addresses so that devices can locate services on a network or the internet.

Example:

```text
Domain: www.google.com
Purpose: Resolve the domain name to an IP address.
```

### How DNS resolution works

1. A user enters a domain name.
2. The device checks available local DNS information.
3. The device sends a query to a DNS resolver if needed.
4. The resolver finds the answer, potentially querying other DNS servers.
5. The IP address is returned to the device.
6. The device can connect to the destination.

## 3. Common DNS Record Types

| Record | Purpose                                                                 |
| ------ | ----------------------------------------------------------------------- |
| A      | Maps a hostname to an IPv4 address                                      |
| AAAA   | Maps a hostname to an IPv6 address                                      |
| CNAME  | Creates an alias for another hostname                                   |
| MX     | Identifies mail servers                                                 |
| NS     | Identifies authoritative name servers                                   |
| TXT    | Stores text information, often used for verification and email security |
| PTR    | Supports reverse DNS lookups                                            |

## 4. Dynamic Host Configuration Protocol (DHCP)

DHCP stands for Dynamic Host Configuration Protocol.

DHCP automatically provides network configuration to devices.

It can provide:

- IP address
- Subnet mask
- Default gateway
- DNS server addresses
- Lease duration

### DHCP DORA Process

| Stage | Name        | Explanation                               |
| ----- | ----------- | ----------------------------------------- |
| D     | Discover    | Client searches for a DHCP server         |
| O     | Offer       | Server offers network configuration       |
| R     | Request     | Client requests the offered configuration |
| A     | Acknowledge | Server confirms the lease                 |

### DHCP Ports

| Port | Transport | Purpose     |
| ---- | --------- | ----------- |
| 67   | UDP       | DHCP server |
| 68   | UDP       | DHCP client |

## 5. DNS vs DHCP

| DNS                             | DHCP                                      |
| ------------------------------- | ----------------------------------------- |
| Resolves domain names           | Assigns network configuration             |
| Uses port 53 TCP/UDP            | Uses ports 67 and 68 UDP                  |
| Helps devices find destinations | Helps devices join and configure networks |

## 6. Other Network Services

| Service | Purpose                         | Common Port |
| ------- | ------------------------------- | ----------: |
| DNS     | Domain name resolution          |          53 |
| DHCP    | Automatic network configuration |       67/68 |
| SSH     | Secure remote access            |          22 |
| HTTP    | Web communication               |          80 |
| HTTPS   | Encrypted web communication     |         443 |
| NTP     | Time synchronisation            |         123 |
| SMTP    | Email transfer                  |          25 |
| LDAP    | Directory services              |         389 |
| SMB     | File sharing                    |         445 |
| RDP     | Remote desktop access           |        3389 |

## 7. DNS and DHCP Security Risks

### DNS security risks

- DNS spoofing
- DNS tunnelling
- Malicious domain resolution
- DNS hijacking

### DHCP security risks

- Rogue DHCP servers
- DHCP starvation
- Unauthorised gateway assignment
- Incorrect network configuration

### Defensive measures

- Use trusted DNS resolvers.
- Monitor unusual DNS queries.
- Restrict unauthorised DHCP servers.
- Use DHCP snooping where supported.
- Monitor network configuration changes.
- Apply network segmentation and access controls.

## 8. Practical Linux DNS and Network Lab

**Environment:** Windows 10, WSL2 and Ubuntu.

### Test DNS resolution

```bash
nslookup google.com
```

```bash
nslookup microsoft.com
```

### Use the system name-resolution service

```bash
getent hosts google.com
```

### Inspect DNS configuration

```bash
cat /etc/resolv.conf
```

### Inspect network interfaces

```bash
ip addr
```

### Inspect the routing table

```bash
ip route
```

### Display assigned IP addresses

```bash
hostname -I
```

### Check whether DNS tools are installed

```bash
which nslookup
which dig
```

If `dig` is installed:

```bash
dig google.com
```

**WSL2 note:** WSL2 manages parts of its network configuration through Windows. A normal DHCP client process or lease file may not be visible inside Ubuntu. Observe the configuration rather than attempting to renew or change the network lease.

### Lab Findings

Record:

- The DNS server configured in `/etc/resolv.conf`.
- Whether `nslookup google.com` succeeded.
- An IP address returned by the DNS lookup.
- The results from `ip addr`.
- The default route shown by `ip route`.
- What I learned about DNS and DHCP.

Only inspect networks and devices I own or am authorised to investigate.

## 9. Cybersecurity Relevance

Understanding DNS and DHCP helps cybersecurity analysts:

- Investigate suspicious domain lookups.
- Recognise potentially malicious DNS activity.
- Identify unauthorised DHCP servers.
- Investigate incorrect network configurations.
- Understand how devices receive network settings.
- Monitor network services during security investigations.

## 10. Key Takeaways

Today I learned that:

- DNS translates domain names into IP addresses.
- DHCP automatically provides network configuration.
- DORA stands for Discover, Offer, Request and Acknowledge.
- DNS commonly uses TCP and UDP port 53.
- DHCP uses UDP ports 67 and 68.
- DNS records provide different types of domain information.
- DNS and DHCP services can be abused by attackers.
- Linux commands can help investigate DNS and network configuration.

## 11. Day 7 Completion Checklist

- [x] Understand DNS fundamentals.
- [x] Identify common DNS record types.
- [x] Understand DHCP.
- [x] Explain the DORA process.
- [x] Identify common network services.
- [x] Understand DNS and DHCP security risks.
- [x] Complete the Linux DNS and network lab.
- [x] Complete the Day 7 quiz.
- [x] Upload all Day 7 files to GitHub.

## 12. Tools Used

- Windows 10
- Visual Studio Code
- WSL2
- Ubuntu Linux
- Git
- GitHub

## 13. Next Lesson

**Day 8 — Firewalls and Network Security Fundamentals**

I will continue building my networking and cybersecurity knowledge through practical exercises, assessments and daily GitHub projects.

---

**Learning Journey:** Junior Cybersecurity Analyst — Day 7 of 82
**Author:** MphoSecOps
