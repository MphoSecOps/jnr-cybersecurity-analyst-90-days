# Day 5 — IP Addressing, Subnetting and CIDR

## Junior Cybersecurity Analyst — 82-Day Learning Journey

**Day:** 05 of 82  
**Topic:** IP Addressing, Subnetting and CIDR  
**Level:** Beginner  
**Status:** In Progress

---

## 1. Learning Objectives

By completing this lesson, I aim to:

- Understand what an IP address is.
- Explain the differences between IPv4 and IPv6.
- Distinguish between public and private IP addresses.
- Understand subnet masks.
- Explain CIDR notation.
- Calculate basic network and host ranges.
- Understand how subnetting supports network organisation and security.

## 2. Topics Covered

### IPv4 and IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Format | Decimal numbers | Hexadecimal groups |
| Example | `192.168.1.10` | `2001:db8::1` |
| Separator | Dots | Colons |

### Public and Private IPv4 Addresses

Private IPv4 address ranges:

| Private range | CIDR |
|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` |

Public IP addresses are globally routable addresses used for communication across the internet.

Other special IPv4 addresses:

- `127.0.0.1` — loopback address.
- `169.254.0.0/16` — link-local range.
- `0.0.0.0` — unspecified address.

## 3. Subnet Masks

A subnet mask identifies the network portion and host portion of an IPv4 address.

Example:

```text
IP address:  192.168.1.10
Subnet mask: 255.255.255.0
CIDR:        /24
Network:     192.168.1.0
```

## 4. CIDR Notation

Classless Inter-Domain Routing (CIDR) represents an IP network using a prefix length.

Example:

```text
192.168.1.0/24
```

The `/24` indicates that 24 bits represent the network portion.

### Common CIDR Prefixes

| CIDR | Subnet Mask | Total Addresses |
|---|---|---:|
| `/8` | `255.0.0.0` | 16,777,216 |
| `/16` | `255.255.0.0` | 65,536 |
| `/24` | `255.255.255.0` | 256 |
| `/25` | `255.255.255.128` | 128 |
| `/26` | `255.255.255.192` | 64 |
| `/27` | `255.255.255.224` | 32 |
| `/28` | `255.255.255.240` | 16 |
| `/30` | `255.255.255.252` | 4 |

For conventional IPv4 subnets, usable host addresses are normally the total addresses minus two, excluding the network and broadcast addresses.

## 5. Subnetting Example

Original network:

```text
192.168.1.0/24
```

Network details:

| Detail | Value |
|---|---|
| Network address | `192.168.1.0` |
| First usable host | `192.168.1.1` |
| Last usable host | `192.168.1.254` |
| Broadcast address | `192.168.1.255` |
| Total addresses | 256 |
| Usable host addresses | 254 |
| Subnet mask | `255.255.255.0` |

Dividing the `/24` into four equal `/26` subnets:

| Subnet | Network | Usable Host Range | Broadcast |
|---|---|---|---|
| 1 | `192.168.1.0/26` | `.1 – .62` | `.63` |
| 2 | `192.168.1.64/26` | `.65 – .126` | `.127` |
| 3 | `192.168.1.128/26` | `.129 – .190` | `.191` |
| 4 | `192.168.1.192/26` | `.193 – .254` | `.255` |

Each `/26` subnet contains 64 total addresses and 62 conventional usable host addresses.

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
hostname -I
```

Displays IP addresses assigned to the host.

```bash
nslookup google.com
```

Tests DNS name resolution.

```bash
ip -br addr
```

Displays network interface addresses in a brief format.

```bash
ip route | grep default
```

Displays the default route.

```bash
ip -4 addr show
```

Displays IPv4 interface information.

### Lab Notes

Record the following from my Ubuntu environment:

- My IPv4 address.
- My network interface name.
- My default gateway, if displayed.
- Whether my IPv4 address is private or public.

**Note:** WSL2 networking may differ from the Windows host network configuration.

## 7. Cybersecurity Relevance

Understanding IP addressing and subnetting helps cybersecurity analysts:

- Identify devices on networks.
- Understand network ranges.
- Investigate suspicious IP addresses.
- Understand network segmentation.
- Support firewall and access-control configuration.
- Separate guest, employee and server networks.
- Reduce unnecessary access between network segments.

Subnetting supports security, but it does not replace firewalls, access controls or network monitoring.

## 8. GitHub Project Structure

```text
Day-05-IP-Addressing-Subnetting-CIDR/
│
├── README.md
├── ipv4-and-ipv6.md
├── public-and-private-ip-addresses.md
├── subnet-masks-and-cidr.md
├── subnetting-exercises.md
├── linux-ip-addressing-lab.md
└── day-05-quiz.md
```

## 9. Key Takeaways

Today I learned that:

- IP addresses identify network interfaces.
- IPv4 uses 32-bit addresses.
- IPv6 uses 128-bit addresses.
- Private IP ranges are used inside private networks.
- Subnet masks separate network and host portions.
- CIDR represents network prefixes.
- Subnetting divides networks into smaller networks.
- Network segmentation can support better security.

## 10. Day 5 Completion Checklist

- [ ] Understand IPv4 and IPv6.
- [ ] Identify private and public IPv4 addresses.
- [ ] Understand subnet masks.
- [ ] Understand CIDR notation.
- [ ] Calculate basic network and host ranges.
- [ ] Complete the Linux IP addressing lab.
- [ ] Complete the Day 5 quiz.
- [ ] Upload all Day 5 files to GitHub.

## 11. Tools Used

- Windows 10
- Visual Studio Code
- WSL2
- Ubuntu Linux
- Git
- GitHub

## 12. Next Lesson

**Day 6 — Common Network Ports and Protocols**

I will continue developing my networking and cybersecurity knowledge through practical exercises and daily GitHub projects.

---

**Learning Journey:** Junior Cybersecurity Analyst — Day 5 of 82  
**Author:** MphoSecOps
