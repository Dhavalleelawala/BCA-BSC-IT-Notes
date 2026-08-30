# Unit 3: Network Layers and Protocols

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  
**Study load:** ~8–10 printed pages · each major topic is a 2–3 page explanation  

---

## Table of Contents

1. [OSI Model](#1-osi-model) *(~2–3 pages)*
2. [TCP/IP Model](#2-tcpip-model) *(~2 pages)*
3. [Data Packets and Datagram](#3-data-packets-and-datagram) *(~2 pages)*
4. [Protocols: SSL, HTTP, FTP, Telnet](#4-protocols-ssl-http-ftp-telnet) *(~2 pages)*
5. [Application Layer: SMTP, DNS, POP](#5-application-layer-smtp-dns-pop) *(~2 pages)*
6. [IP Address Concepts](#6-ip-address-concepts) *(~2 pages)*
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- List OSI and TCP/IP layers with functions (CO1)  
- Explain packet vs datagram and encapsulation (CO3)  
- State the purpose of HTTP, FTP, Telnet and SSL  
- Explain email flow using SMTP and POP (CO4)  
- Describe DNS and IPv4 addressing basics  

---

# 1. OSI Model

## 1.1 What is OSI?

**OSI** = **Open Systems Interconnection**.

It is a **7-layer reference model** published by **ISO**. It is a **teaching and design map** of “who does what” in a network. Real Internet equipment follows **TCP/IP**, but examiners almost always ask OSI first.

> **Warning:** OSI is **not** “Open Source Interconnection”. Write **Open Systems Interconnection**.

> **Exam definition:** The OSI model is a seven-layer architecture that standardises network functions from the physical medium up to the user application.

## 1.2 The seven layers (bottom to top)

```
7  Application      ← user programs (browser, mail)
6  Presentation     ← format, encrypt, compress
5  Session          ← start / manage / end dialogue
4  Transport        ← ports, reliability (TCP) or not (UDP)
3  Network          ← IP address, routing
2  Data Link        ← MAC, framing, error detection
1  Physical         ← bits, cables, voltages, radio
```

**Memory tips**

- Bottom-up: **Please Do Not Throw Sausage Pizza Away**  
- Top-down: **All People Seem To Need Data Processing**

## 1.3 Layer-by-layer functions (write this in long answers)

### Layer 1 — Physical

Moves **raw bits** on a medium. Concerns: voltage, light pulses, connectors, hubs, cables, repeaters, bit rate.

**PDU name:** bits.

### Layer 2 — Data Link

Makes the physical link reliable enough for a **frame**. Adds **MAC addresses**, framing, and error **detection** (CRC). Switches work here. Ethernet is the common LAN example.

**PDU name:** frame.

### Layer 3 — Network

**Logical addressing** and **routing** between networks. **IP** lives here. Routers choose the next hop. This layer does **not** guarantee delivery (IP is best-effort).

**PDU name:** packet.

### Layer 4 — Transport

**End-to-end** communication between processes. Uses **port numbers** (e.g. 80 for HTTP). **TCP** is connection-oriented and reliable; **UDP** is connectionless and fast.

**PDU name:** segment (TCP) / datagram (UDP).

### Layer 5 — Session

Establishes, maintains and **terminates sessions** (dialogues). Checkpointing / dialog control in theory. In practice, many session jobs are done inside applications.

### Layer 6 — Presentation

**Syntax and semantics** of data: character encoding (ASCII/Unicode), **compression**, **encryption**. Exam papers often place **SSL/TLS** at this layer (even though implementations sit near the application).

### Layer 7 — Application

Services **closest to the user**: HTTP, FTP, SMTP, DNS, Telnet. This is **not** “MS Word”; it is the **network service** the application uses.

## 1.4 PDU summary table

| Layer | Name | PDU | Device / example |
|---|---|---|---|
| 7 | Application | Data / message | Browser, mail client |
| 6 | Presentation | Data | SSL/TLS, JPEG, ASCII |
| 5 | Session | Data | Session tokens, RPC idea |
| 4 | Transport | Segment / datagram | Firewall port rules |
| 3 | Network | Packet | **Router** |
| 2 | Data Link | Frame | **Switch** |
| 1 | Physical | Bits | Hub, cable, AP radio |

## 1.5 Why OSI matters (CO1 — configuration and troubleshooting)

Engineers **troubleshoot layer by layer**:

| Problem | Layer to suspect |
|---|---|
| Cable unplugged, no link light | Physical |
| Wrong VLAN / MAC filtering | Data Link |
| Wrong IP / no route | Network |
| Port 80 blocked | Transport / firewall |
| Page fails TLS | Presentation / certificates |
| DNS name wrong | Application (DNS) |

Without a layered model, “the Internet is down” is too vague to fix.

## 1.6 Data encapsulation (preview)

Each layer **adds a header** (Data Link also a trailer) when sending, and **removes** it when receiving. Details in Topic 3.

## 1.7 Peer-to-peer communication between layers

Layer *n* on the sender talks **logically** to layer *n* on the receiver (same language). Physically, data only moves down to Layer 1, across the wire, then up again.

```
App     <---------------- logical ---------------->     App
Trans   <---------------- logical ---------------->     Trans
Net     <---------------- logical ---------------->     Net
Link    <---------------- logical ---------------->     Link
Phys    ================= bits on media ==============  Phys
```

This is why you can say “TCP on both ends agrees the port numbers” even though bits only exist on the cable.

## 1.8 Devices mapped to OSI (exam favourite)

| Device | Main layer | Why |
|---|---|---|
| Hub / repeater | 1 | Copies bits; no addresses |
| Switch / bridge | 2 | MAC / frames |
| Router | 3 | IP / packets |
| Firewall | 3–4 (or 7 if proxy) | IP, ports, sometimes apps |
| Gateway | Various | May translate protocols |
| Host (PC) | 1–7 | Full stack |

**CO1 configuration example:** setting an IP is Layer 3; plugging a cable is Layer 1; choosing HTTPS is Layer 7 (with TLS near 6).

---

# 2. TCP/IP Model

## 2.1 What is TCP/IP?

**TCP/IP** is the **practical** protocol suite of the Internet, originally from U.S. DoD research. It is named after two core protocols: **TCP** (Transmission Control Protocol) and **IP** (Internet Protocol). The whole family includes UDP, ICMP, HTTP, and many more.

Exams usually show **4 layers** (some books use 5 by splitting Network Access).

## 2.2 Four layers and mapping to OSI

| TCP/IP layer | OSI layers | Job | Examples |
|---|---|---|---|
| **Application** | 5, 6, 7 | User services | HTTP, FTP, SMTP, DNS, Telnet, SSL/TLS |
| **Transport** | 4 | Host-to-host | TCP, UDP |
| **Internet** | 3 | Routing, logical address | IP, ICMP, (ARP at boundary) |
| **Network Access / Link** | 1, 2 | Physical + LAN | Ethernet, Wi-Fi |

```
OSI 7-6-5     →  TCP/IP Application
OSI 4         →  TCP/IP Transport
OSI 3         →  TCP/IP Internet
OSI 2-1       →  TCP/IP Network Access
```

## 2.3 TCP vs UDP (inside Transport)

| Point | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Acknowledgements, retransmission | Best effort |
| Order | Sequenced | No order guarantee |
| Speed | More overhead | Faster, lighter |
| Use | Web, mail, file transfer | DNS query, video, VoIP |

## 2.4 OSI vs TCP/IP (standard comparison)

| Point | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (commonly) |
| Origin | ISO, theoretical | Internet practice |
| Strictness | Model first, protocols later | Protocols first, model describes them |
| Session / Presentation | Separate | Folded into Application |
| Use today | Teaching, certification language | Real stack on PCs and routers |

**Exam line:** OSI is a **reference model**; TCP/IP is the **implemented** Internet model.

## 2.5 Why both are taught

You **configure** Windows/Linux with TCP/IP (IP, mask, gateway, DNS). You **explain** “switch vs router” using OSI layers 2 and 3. Both languages appear in papers.

## 2.6 TCP three-way handshake (short)

TCP is **connection-oriented**. Before data:

1. Client → Server: **SYN** (I want to connect)  
2. Server → Client: **SYN-ACK**  
3. Client → Server: **ACK**  

Then data flows. To end: **FIN** / **ACK** exchange (or **RST** to abort). UDP has **no** handshake — just send.

If a firewall blocks port 80, the SYN never completes and the website “hangs”. That is Layer 4 policy on a Layer 3/4 device.

## 2.7 Port numbers (application identity)

IP finds the **host**. The **port** finds the **program** on that host.

| Port | Service |
|---|---|
| 20 / 21 | FTP |
| 22 | SSH (not syllabus, but replaces Telnet) |
| 23 | Telnet |
| 25 / 587 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 443 | HTTPS |

Ports 0–1023 are **well-known**. A browser uses a random **ephemeral** source port.

---

# 3. Data Packets and Datagram (CO3)

## 3.1 Why not send the whole file at once?

If a 50 MB file occupied the cable as one block:

- One error would force a full resend  
- Other users would wait  
- A broken link would lose everything  

So data is cut into **small units** that can be queued, routed, and retried.

## 3.2 What is a packet?

A **packet** is a formatted block of data that travels on a packet-switched network.

```
+------------------+------------------------+
| HEADER           | PAYLOAD (user data)    |
| (addresses,      |                        |
|  numbers, flags) |                        |
+------------------+------------------------+
```

At Layer 2 a **trailer** (FCS/CRC) may be added after the payload.

| Part | Contains |
|---|---|
| **Header** | Source/destination, length, TTL, sequence, ports (depending on layer) |
| **Payload** | The actual message piece |
| **Trailer** | Error-check bits (frames) |

> **Exam definition:** A packet is a small unit of data with a header (control information) and a payload (user information) used to transfer data over a network.

## 3.3 Names at different layers (very important)

The “same” user data is wrapped again and again. Names change:

| Layer | Unit name |
|---|---|
| Application | Message / data |
| Transport | **Segment** (TCP) or **datagram** (UDP) |
| Network | **Packet** (IP packet / IP datagram) |
| Data Link | **Frame** |
| Physical | **Bits** |

Do not write “Ethernet packet” in a careful answer — Ethernet carries a **frame**.

## 3.4 What is a datagram?

A **datagram** is a **self-contained**, independently routed unit of a **connectionless** service. The network does **not** set up a dedicated path first. Each datagram carries enough address information to be delivered on its own.

**IP** offers a datagram service. **UDP** also uses datagrams.

| Point | Packet (general word) | Datagram |
|---|---|---|
| Meaning | Any packaged chunk | Connectionless independently routed unit |
| Connection | May be connection-oriented or not | Connectionless |
| Example | “IP packet” | IP datagram, UDP datagram |
| Order / reliability | Depends on upper protocol | Not guaranteed by IP itself |

**Exam line:** All datagrams are packets; not all packets are datagrams in the strict connectionless sense. TCP data is carried in IP packets, but TCP itself is connection-oriented.

## 3.5 Encapsulation and de-encapsulation (CO3 diagram)

**Sending PC (top → bottom)**

```
HTTP data
   → TCP header + data          (segment)
      → IP header + ...         (packet)
         → Ethernet header + ... + FCS   (frame)
            → bits on UTP/fibre/Wi-Fi
```

**Receiving host** peels headers in reverse (bottom → top).

**On the path:** a **router** typically strips the Layer-2 frame, looks at the **IP header**, chooses a new next hop, and builds a **new** Layer-2 frame for the next link. That is why MAC addresses change hop by hop, but **IP addresses** in the packet stay the same (unless NAT).

## 3.6 What is inside a typical IPv4 header? (intro)

Students need *ideas*, not every bit field:

- Version, header length  
- **TTL** (hop limit — prevents loops)  
- Protocol (TCP or UDP inside)  
- **Source IP** and **Destination IP**  
- Checksum  

TCP header adds **source port, destination port, sequence numbers, flags** (SYN, ACK, FIN).

---

# 4. Protocols: SSL, HTTP, FTP, Telnet

A **protocol** is a set of rules for format, timing and meaning of messages. Below are the syllabus protocols.

## 4.1 HTTP — HyperText Transfer Protocol

| Item | Detail |
|---|---|
| Job | Transfer web pages and related objects (HTML, CSS, images) |
| Model | Request–response (client browser ↔ web server) |
| Default port | **80** |
| Secure variant | HTTPS on port **443** |

Typical methods: **GET** (read a page), **POST** (submit a form). HTTP by itself is **clear text** — passwords on HTTP can be sniffed. Hence HTTPS.

**Simple flow:** browser sends `GET /index.html` → server replies `200 OK` plus the file, or `404` if missing.

## 4.2 SSL / TLS — security for applications

| Item | Detail |
|---|---|
| SSL | Secure Sockets Layer (older) |
| TLS | Transport Layer Security (**modern** name) |
| Job | **Encrypt** data, **authenticate** the server (certificates), protect **integrity** |
| Exam placement | Presentation layer / “secure HTTP” |

Exams still say **SSL**. In real life, HTTPS uses **TLS**. SSL provides:

1. Confidentiality (eavesdropper sees ciphertext)  
2. Integrity (tampering detected)  
3. Authentication (browser checks the server certificate — Unit 5)

**HTTPS = HTTP + TLS.**

## 4.3 FTP — File Transfer Protocol

| Item | Detail |
|---|---|
| Job | Upload and download **files** between client and server |
| Ports | **21** control; **20** data in active mode (passive uses a negotiated port) |
| Modes | Active / Passive (firewall-friendly = passive) |

FTP uses a **control** connection (commands like `USER`, `PASS`, `GET`, `PUT`) and a **data** connection (the file bytes).

**Problem:** classic FTP sends passwords in **plain text**. Prefer **FTPS** (FTP over TLS) or **SFTP** (SSH-based, different protocol) in real work. For exams, state FTP’s purpose and port 21.

## 4.4 Telnet — remote terminal

| Item | Detail |
|---|---|
| Full idea | Telecommunication Network — remote command-line login |
| Port | **23** |
| Job | Type commands on a distant host as if you were at its keyboard |

**Serious weakness:** Telnet is **unencrypted**. Usernames, passwords and all output can be captured. Production systems use **SSH (port 22)** instead. Exams still ask Telnet because it is in the syllabus.

## 4.5 Protocol comparison table

| Protocol | Full form | Purpose | Default port | Secure? |
|---|---|---|---|---|
| HTTP | HyperText Transfer Protocol | Web content | 80 | No (use HTTPS) |
| HTTPS | HTTP Secure | Web + TLS | 443 | Yes |
| SSL/TLS | Secure Sockets / TLS | Encryption & auth | — (wraps apps) | Yes |
| FTP | File Transfer Protocol | File upload/download | 21 | No (classic) |
| Telnet | Telecommunication Network | Remote login | 23 | No |

## 4.6 When would you use which?

| Need | Use |
|---|---|
| Open a website | HTTP/HTTPS |
| Copy a large dataset to a server (legacy) | FTP |
| Configure an old router from a PC | Telnet (lab) / SSH (real) |
| Protect HTTP | SSL/TLS (HTTPS) |

---

# 5. Application Layer: SMTP, DNS, POP (CO4)

## 5.1 DNS — Domain Name System

Humans remember **names** (`www.google.com`). Routers need **IP addresses**. **DNS** is the distributed database that translates between them.

| Item | Detail |
|---|---|
| Job | Name ↔ IP resolution |
| Port | **53** (UDP for typical queries; TCP for large/zone) |
| Without DNS | Users would type `142.250.x.x` |

**Simple resolution path (idea):**

1. Browser asks the OS.  
2. OS asks the configured DNS server (often the ISP or `8.8.8.8`).  
3. If unknown, that server asks others (root → TLD → authoritative).  
4. Answer is **cached** for a time (TTL) so the next lookup is faster.

**Record types (extra):** A (IPv4), AAAA (IPv6), MX (mail server for a domain). MX is useful when explaining email.

**Exam definition:** DNS is a hierarchical naming system that maps domain names to IP addresses.

## 5.2 SMTP — Simple Mail Transfer Protocol (sending)

**SMTP** **sends** and **relays** email between clients and servers, and between mail servers.

| Item | Detail |
|---|---|
| Direction | **Push** mail toward the destination |
| Ports | **25** (server-to-server), **587** (submission from client), 465 (legacy SSL) |
| Used by | Mail apps when you click **Send**; also server-to-server |

SMTP is not designed as the protocol you use to **read** an inbox on your laptop. That is POP or IMAP.

## 5.3 POP / POP3 — Post Office Protocol (receiving)

**POP3** **downloads** mail from the server to the client. Traditionally it **deletes** the copy on the server (options exist to leave a copy).

| Item | Detail |
|---|---|
| Direction | **Pull** mail to the PC |
| Ports | **110** (plain), **995** (POP3S) |
| Style | “Take letters home from the post office” |

**IMAP** (extra, often asked): keeps mail **on the server**, syncs folders across phone and PC. If the question says only POP, do not force IMAP — but a one-line extra can gain marks.

## 5.4 Email architecture (draw this — CO4)

```
[Sender's mail app]
        |  SMTP
        v
[Sender's mail server]  ----SMTP---->  [Receiver's mail server]
                                              |
                                         stored in mailbox
                                              |
                                    POP3 or IMAP
                                              v
                                    [Receiver's mail app]
```

**Story you should write**

1. Alice composes mail to `bob@college.edu`.  
2. Her client submits it with **SMTP** to her organisation’s mail server (after login).  
3. That server looks up **MX** records via **DNS** for `college.edu`.  
4. Servers **relay with SMTP** to Bob’s mail server.  
5. Bob’s server stores the message.  
6. Bob’s phone/PC uses **POP3** (or IMAP) to **retrieve** it.

If SMTP fails, the message is not delivered. If POP fails, the message may still sit safely on the server.

## 5.5 SMTP vs POP3

| Point | SMTP | POP3 |
|---|---|---|
| Main job | Send / relay | Receive / download |
| Mnemonic | **S**end Mail | **P**ick up mail |
| Port | 25 / 587 | 110 / 995 |
| Who uses it | Clients (send) and servers | Mail clients (read) |

## 5.6 Email addresses and DNS MX (CO4 extra)

An address `bob@college.edu` has:

- **Local part:** `bob` (mailbox name)  
- **Domain:** `college.edu` (where to deliver)

The sending server does **not** guess Bob’s IP. It queries DNS for **MX (Mail Exchanger)** records of `college.edu`, then SMTP-connects to that mail host. If MX is missing, some servers try the domain’s A record (less ideal).

**Spam note (one line):** open SMTP relays are abused; modern servers require **login (SMTP AUTH)** on port 587.

## 5.7 POP3 vs IMAP (if the paper asks “how do we read mail?”)

| POP3 (syllabus) | IMAP (extra) |
|---|---|
| Download to one PC | Keep on server; many devices |
| Often deletes server copy | Folders stay in sync |
| Simple, less server disk | Needs more server storage |

For **CO4**, stress: **SMTP sends, POP receives.** Draw the three-box diagram (client → sender server → receiver server → client).

---

# 6. IP Address Concepts

## 6.1 What is an IP address?

An **IP address** is a **logical address** that identifies a host (or interface) on an IP network so routers can deliver packets.

> It is logical (software-configured), unlike a MAC address which is burned into the NIC (with some exceptions).

## 6.2 IPv4 format

- **32 bits**  
- Written as four decimal numbers 0–255, separated by dots: **dotted decimal**  
- Example: `192.168.1.10`

The address is split into **network** part + **host** part using a **subnet mask** (e.g. `255.255.255.0` means the last octet is the host).

## 6.3 IPv4 classes (classic teaching)

| Class | First octet | Default idea | Default mask (classful) |
|---|---|---|---|
| **A** | 1–126 | Huge networks | 255.0.0.0 |
| **B** | 128–191 | Medium | 255.255.0.0 |
| **C** | 192–223 | Small | 255.255.255.0 |
| **D** | 224–239 | **Multicast** | — |
| **E** | 240–255 | Experimental | — |

`127.0.0.0`–`127.255.255.255` is **loopback** (your own PC). `127.0.0.1` is “ping myself”.

Modern networks use **CIDR** (e.g. `/24`) instead of strict classes, but classes still appear in BCA papers.

## 6.4 Public vs private IPv4

**Private** addresses are **not** routed on the public Internet. They are used on LANs; NAT maps them to a public IP.

| Range | Class-ish |
|---|---|
| `10.0.0.0` – `10.255.255.255` | A |
| `172.16.0.0` – `172.31.255.255` | B |
| `192.168.0.0` – `192.168.255.255` | C |

**Public IP:** unique on the Internet, assigned by ISP/RIR.

## 6.5 Other addresses students mix up

| Term | Meaning |
|---|---|
| **Subnet mask** | Marks network vs host bits |
| **Default gateway** | Router IP to leave the LAN |
| **DNS server** | Resolver IP (not the same as gateway, though home routers do both) |
| **MAC address** | 48-bit hardware address on the LAN |
| **IPv6** | 128-bit next generation (`2001:db8::1` style) |

## 6.6 Configuration checklist (CO1)

To put a PC on a network you need:

1. **IP address**  
2. **Subnet mask**  
3. **Default gateway**  
4. **DNS server(s)**  

DHCP can fill all four automatically.

**Quick test:** ping loopback → ping gateway → ping public IP → ping a domain name (tests DNS).

## 6.7 Worked example (Class C LAN)

Office uses `192.168.10.0` with mask `255.255.255.0` (`/24`).

| Item | Example value |
|---|---|
| Network address | `192.168.10.0` |
| Usable hosts | `192.168.10.1` – `192.168.10.254` |
| Broadcast | `192.168.10.255` |
| Gateway (router) | `192.168.10.1` |
| PC | `192.168.10.25` |
| DNS | `192.168.10.1` or `8.8.8.8` |

Two PCs with IPs `192.168.10.25` and `192.168.11.25` and mask `/24` are on **different networks** — they need a **router** to talk. Same mask `255.255.0.0` would put them on one bigger network (design choice).

## 6.8 Static vs DHCP addressing

| Static | DHCP |
|---|---|
| Typed by admin; does not change | Automatic lease |
| Good for servers, printers, gateway | Good for student laptops |
| Risk of duplicate IP if two people type the same | Server tracks leases |

**Duplicate IP** causes “IP conflict” — one or both PCs lose reliable access. Troubleshooting: check static overlap with DHCP pool.

---

# 7. Summary Cheat Sheet

| Topic | Key |
|---|---|
| OSI | 7 layers: Physical → Application |
| TCP/IP | 4 layers: Link, Internet, Transport, Application |
| Packet | Header + payload |
| Datagram | Connectionless independently routed packet |
| Encapsulation | App → TCP → IP → Ethernet |
| HTTP / FTP / Telnet | Web / files / remote login · 80 / 21 / 23 |
| SSL/TLS | Encryption + certificates |
| DNS | Name → IP · port 53 |
| SMTP / POP | Send mail / download mail · 25 / 110 |
| IPv4 | 32-bit dotted decimal; private 10/172.16/192.168 |

---

# 8. Exam Practice Questions

## Short

1. Expand OSI. List seven layers.  
2. TCP/IP vs OSI (three points).  
3. Define packet. Define datagram.  
4. Purpose and port of HTTP, FTP, Telnet.  
5. What is SSL? Why is Telnet insecure?  
6. Role of DNS.  
7. SMTP vs POP3.  
8. What is a private IP? Give one example.  
9. Default gateway vs DNS — difference in one line each.

## Long

1. Explain the OSI model layer by layer with functions and devices.  
2. Explain encapsulation of a web request in TCP/IP.  
3. **(CO4)** Email architecture with SMTP and POP — diagram and explanation.  
4. HTTP, FTP, Telnet and SSL — purpose, ports, security.  
5. IPv4 addressing: classes, private ranges, mask, gateway.  
6. **(CO3)** Packet vs datagram with examples.

---

**Prev:** [Unit 2](./Unit2-Internet-and-Intranet.md) · **Next:** [Unit 4](./Unit4-Introduction-to-Adhoc-Network.md)
