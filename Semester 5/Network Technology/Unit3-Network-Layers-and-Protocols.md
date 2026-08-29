# Unit 3: Network Layers & Protocols

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [OSI Model](#1-osi-model)
2. [TCP/IP Model](#2-tcpip-model)
3. [Data Packets and Datagram](#3-data-packets-and-datagram)
4. [Selected Protocols (SSL, HTTP, FTP, Telnet)](#4-selected-protocols-ssl-http-ftp-telnet)
5. [Application Layer: SMTP, DNS, POP](#5-application-layer-smtp-dns-pop)
6. [IP Address Concepts](#6-ip-address-concepts)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- List OSI and TCP/IP layers with functions  
- Explain packet vs datagram (CO3)  
- State purpose of HTTP, FTP, Telnet, SSL  
- Explain email flow using SMTP and POP (CO4)  
- Describe DNS and IP addressing basics  

---

# 1. OSI Model

**OSI** = **Open Systems Interconnection** (not “Open Source”).  
7-layer reference model by ISO for understanding networking.

```
7 Application
6 Presentation
5 Session
4 Transport
3 Network
2 Data Link
1 Physical
```

Memory tip: **Please Do Not Throw Sausage Pizza Away** (Physical → Application)  
Or top-down: **All People Seem To Need Data Processing**

| Layer | Function | Examples / PDU |
|---|---|---|
| **7 Application** | User services / apps | HTTP, FTP, SMTP, DNS |
| **6 Presentation** | Format, encrypt, compress | SSL/TLS*, JPEG, ASCII |
| **5 Session** | Dialog control / sessions | RPC, NetBIOS names |
| **4 Transport** | End-to-end reliability / ports | TCP, UDP · Segment |
| **3 Network** | Logical addressing & routing | IP · Packet |
| **2 Data Link** | Framing, MAC, error detection | Ethernet · Frame |
| **1 Physical** | Bits on media | Cables, signals · Bits |

\*TLS/SSL often discussed at presentation/application boundary in exams.

### Why OSI matters (CO1)
- Standard way to teach/design networks  
- Helps **configure** and **troubleshoot** layer by layer  

---

# 2. TCP/IP Model

Practical model used on the Internet (usually 4 layers):

| TCP/IP Layer | Maps roughly to OSI | Examples |
|---|---|---|
| **Application** | 5–7 | HTTP, FTP, SMTP, DNS, Telnet |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP, ARP* |
| **Network Access / Link** | 1–2 | Ethernet, Wi-Fi |

\*ARP often placed at link/internet boundary depending on book.

### OSI vs TCP/IP

| Point | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (commonly) |
| Origin | ISO theoretical | Practical DoD/Internet |
| Usage today | Teaching / reference | Real Internet stack |

---

# 3. Data Packets and Datagram (CO3)

## 3.1 Why packets?
Large messages are split into smaller units so that:
- Links can be shared  
- Errors affect smaller pieces  
- Different paths can be used  

## 3.2 Packet
A **packet** is a formatted unit of data with:
- **Header** — control info (addresses, sequence, etc.)  
- **Payload** — actual user data  
- Sometimes **trailer** (e.g., Frame Check Sequence at Data Link)

```
+----------+------------------+
| Header   | Payload (data)   |
+----------+------------------+
```

At different layers names change:
- Transport: **segment** (TCP) / **datagram** (UDP)  
- Network: **packet**  
- Data link: **frame**  

## 3.3 Datagram
A **datagram** is a self-contained, independently routed packet (typical of **connectionless** service like **IP** / **UDP**).

| Point | Packet (general) | Datagram |
|---|---|---|
| Meaning | Generic chunk of data | Connectionless network/transport unit |
| Routing | May be connection-oriented or not | Each datagram routed independently |
| Example | IP packet | IP datagram; UDP datagram |

### Encapsulation (exam favourite)
```
Data → [TCP header + data] → [IP header + …] → [Ethernet header/trailer + …]
```

---

# 4. Selected Protocols (SSL, HTTP, FTP, Telnet)

Syllabus groups these near presentation/application purposes.

| Protocol | Full form | Purpose | Port (default) |
|---|---|---|---|
| **HTTP** | HyperText Transfer Protocol | Web page transfer | 80 |
| **HTTPS** | HTTP Secure (HTTP over TLS) | Secure web | 443 |
| **SSL/TLS** | Secure Sockets Layer / Transport Layer Security | Encryption & authentication for apps | — |
| **FTP** | File Transfer Protocol | Upload/download files | 21 (control) |
| **Telnet** | Telecommunication Network | Remote terminal login (clear text — insecure) | 23 |

### Notes
- **SSL** is older; **TLS** is modern replacement (exams still say SSL).  
- Prefer **SSH** over Telnet for secure remote admin.  
- FTP has Active/Passive modes; secure variants: FTPS/SFTP.  

---

# 5. Application Layer: SMTP, DNS, POP (CO4)

## 5.1 DNS — Domain Name System
- Translates **domain name** ↔ **IP address**  
- Example: `www.google.com` → `142.250.x.x`  

Without DNS users would remember numeric IPs.

## 5.2 Email protocols

| Protocol | Role | Direction |
|---|---|---|
| **SMTP** | Simple Mail Transfer Protocol | **Send** / transfer mail between servers (and client → server) |
| **POP** / POP3 | Post Office Protocol | **Download** mail from server to client (often deletes from server) |
| **IMAP** (extra) | Internet Message Access Protocol | Keep mail on server; sync folders |

### Email flow (simplified)
```
Sender client --SMTP--> Sender's mail server --SMTP--> Receiver's mail server
Receiver client <--POP3/IMAP-- Receiver's mail server
```

### SMTP vs POP

| Point | SMTP | POP3 |
|---|---|---|
| Main job | Send / relay mail | Retrieve mail |
| Port | 25 / 587 (submission) | 110 / 995 (secure) |
| Used by | Clients & servers | Mail clients |

---

# 6. IP Address Concepts

An **IP address** identifies a device on an IP network.

## IPv4
- 32-bit address → dotted decimal: `192.168.1.10`  
- Parts: **Network** + **Host** (depends on subnet mask)  

### Classes (classic teaching)

| Class | Range (first octet) | Default use idea |
|---|---|---|
| A | 1–126 | Very large nets |
| B | 128–191 | Medium |
| C | 192–223 | Small |
| D | 224–239 | Multicast |
| E | 240–255 | Experimental |

### Private IPv4 ranges (important)
- `10.0.0.0` – `10.255.255.255`  
- `172.16.0.0` – `172.31.255.255`  
- `192.168.0.0` – `192.168.255.255`  

### Other terms
| Term | Meaning |
|---|---|
| Subnet mask | Separates network/host (`255.255.255.0`) |
| Default gateway | Router IP to leave local network |
| Public IP | Routable on Internet |
| IPv6 | 128-bit next-gen addressing |

### Configuration checklist (CO1)
1. IP address  
2. Subnet mask  
3. Default gateway  
4. DNS server  

---

# 7. Summary Cheat Sheet

| Topic | Key |
|---|---|
| OSI | 7 layers Physical→Application |
| TCP/IP | 4 layers Application→Link |
| Packet | Header + payload |
| Datagram | Connectionless packet |
| HTTP/FTP/Telnet | Web / file / remote login |
| SSL/TLS | Security for data in transit |
| SMTP / POP | Send / receive email |
| DNS | Name → IP |
| IPv4 | 32-bit dotted decimal |

---

# 8. Exam Practice Questions

## Short
1. List seven OSI layers.  
2. TCP/IP vs OSI (three points).  
3. What is a data packet?  
4. Packet vs datagram.  
5. Purpose of DNS.  
6. SMTP vs POP.  
7. What is SSL?  
8. Define IP address; give one private IP example.  

## Long
1. Explain OSI model layer by layer.  
2. Encapsulation of data in TCP/IP.  
3. Explain email service architecture with SMTP and POP (CO4).  
4. HTTP, FTP, Telnet — purpose and ports.  
5. IPv4 addressing and classes.  

---

**Prev:** [Unit 2](./Unit2-Internet-and-Intranet.md) · **Next:** [Unit 4](./Unit4-Introduction-to-Adhoc-Network.md)
