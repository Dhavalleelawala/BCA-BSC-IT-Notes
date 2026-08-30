# Unit 1: Introduction to Network

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner  
**Study load:** ~8–10 printed pages · each major topic is a 2–3 page explanation  

---

## Table of Contents

1. [Basics of Network](#1-basics-of-network) *(~2–3 pages)*
2. [Types of Networks — LAN, MAN, WAN](#2-types-of-networks--lan-man-wan) *(~2–3 pages)*
3. [Network Topologies](#3-network-topologies) *(~2–3 pages)*
4. [Important Terminologies](#4-important-terminologies) *(~2 pages)*
5. [Summary Cheat Sheet](#5-summary-cheat-sheet)
6. [Exam Practice Questions](#6-exam-practice-questions)

---

## Learning Outcomes

- Define a computer network and explain why networks are needed  
- List components of a network and the elements of data communication  
- Compare LAN, MAN and WAN with examples  
- Draw and compare Bus, Ring, Star, Mesh and Tree topologies  
- Explain Intranet, Internet, Unicast, Broadcast and Multicast  

---

# 1. Basics of Network

## 1.1 What is a computer network?

A **computer network** is a collection of two or more computers and related devices that are linked together so they can **exchange data** and **share resources**.

The link may be a wire (copper or fibre) or a wireless medium (Wi-Fi, Bluetooth, radio). Devices follow common **protocols** (rules) so that a message sent by one machine is understood by another.

> **Exam definition:** A computer network is a group of interconnected computers and peripheral devices that share resources and communicate using a common set of protocols.

A single PC working alone is a **standalone** system. The moment two or more systems are connected for sharing, a **network** is formed.

### Everyday examples

| Situation | What is being shared |
|---|---|
| College computer lab | Printers, Internet, files on a server |
| Home Wi-Fi | Internet connection, printer, media files |
| Bank branches | Customer accounts across cities |
| Mobile phone + laptop | Hotspot / Bluetooth file transfer |
| Hospital | Patient records between departments |

## 1.2 Need / goals of networking

Networking is not only “connecting wires”. Organisations use networks to achieve these goals:

| Goal | Meaning | Example |
|---|---|---|
| **Resource sharing** | Costly devices used by many users | One laser printer for a whole lab |
| **Information sharing** | Files, databases, web pages | Student notices on a college portal |
| **Communication** | People talk through the network | Email, chat, video class |
| **Reliability** | Backup copies / alternate paths | If one server fails, another continues |
| **Scalability** | Network can grow | Add more PCs to a switch |
| **Cost reduction** | Share Internet, software, storage | One ISP link for the whole office |
| **Centralised management** | Admin controls users and policy | Login, antivirus, backup from a server |

Without a network, every user would need a separate printer, a separate Internet link, and would copy files on USB drives. That is slower, costlier and less secure.

## 1.3 Characteristics of a good network

1. **Performance** — high speed, low delay, enough bandwidth for users  
2. **Reliability** — few failures; data arrives correctly  
3. **Security** — only authorised users access data  
4. **Scalability** — new nodes can be added without redesigning everything  
5. **Availability** — service is usable when needed (office hours / 24×7)  
6. **Manageability** — faults can be found and fixed (CO2)  

## 1.4 Elements of data communication

Any communication, even a simple chat message, needs five elements:

```
Source  →  Transmitter  →  Transmission medium  →  Receiver  →  Destination
                (message + protocol)
```

| Element | Role |
|---|---|
| **Sender (source)** | Device that generates the data (PC, phone) |
| **Receiver (destination)** | Device that accepts the data |
| **Message** | The actual information (text, image, voice, video) |
| **Medium** | Path: cable, fibre, radio wave |
| **Protocol** | Agreed rules (format, timing, error handling) |

If any one of these is missing, communication fails. For example, two PCs with a cable but **no protocol** (different languages) cannot talk.

## 1.5 Basic components of a network

| Component | What it is | Examples |
|---|---|---|
| **End devices (hosts)** | Start or end of communication | PC, laptop, phone, printer, server |
| **Intermediary devices** | Forward / control traffic | Hub, switch, router, AP, firewall |
| **Transmission media** | Physical or wireless path | UTP, coaxial, fibre, Wi-Fi |
| **Network software** | OS + protocol stack | Windows/Linux TCP/IP, browser |
| **Protocols** | Communication rules | HTTP, IP, Ethernet |

### Simple communication model

```
  [PC-A] ---- cable/Wi-Fi ---- [Switch] ---- [PC-B]
     |                                           |
  Sender                                      Receiver
            Message travels in packets
```

PC-A does not send the whole file as one giant block. Data is split into **packets**, each with address information, so many users can share the same cable fairly.

## 1.6 Transmission modes (direction of data)

These terms appear in many papers even if they sit slightly beside the core syllabus.

| Mode | Direction | Example |
|---|---|---|
| **Simplex** | One way only | Keyboard → CPU; radio broadcast |
| **Half-duplex** | Both ways, **not** at the same time | Walkie-talkie |
| **Full-duplex** | Both ways **at the same time** | Telephone; modern Ethernet |

## 1.7 How two computers actually talk (beginner view)

1. User on PC-A saves a file to a shared folder / sends a message.  
2. The **operating system** and **network software** break data into packets.  
3. Each packet gets a **destination address**.  
4. Packets travel on the **medium** through switches/routers.  
5. PC-B receives packets, checks they are correct, and rebuilds the file.  
6. If a packet is lost, it may be **retransmitted** (depending on the protocol).

This is why a network needs both **hardware** (cables, switches) and **rules** (protocols).

## 1.8 Uses of computer networks (applications)

- **Business:** email, ERP, video conference, cloud storage  
- **Education:** e-learning, online exams, digital library  
- **Banking:** ATM, core banking, UPI  
- **Healthcare:** hospital information systems  
- **Entertainment:** streaming, online games  
- **Government:** e-governance portals  

## 1.9 Advantages and disadvantages of networking

**Advantages**

- Share hardware and software  
- Faster communication than physical files  
- Central backup and easier administration  
- Access from many locations (with proper design)

**Disadvantages / issues**

- Setup and maintenance cost  
- Security threats (virus, hacking, data leak)  
- If the central server/switch fails, many users suffer  
- Needs trained staff to configure and troubleshoot  

---

# 2. Types of Networks — LAN, MAN, WAN

Networks are classified mainly by **geographical area** (how far they spread). The syllabus names three: **LAN, MAN, WAN**. Related terms **PAN** and **CAN** are useful extras.

## 2.1 LAN — Local Area Network

**LAN** covers a **small** area: a room, a floor, a building, or a campus.

| Point | Detail |
|---|---|
| Full form | Local Area Network |
| Coverage | Metres to a few kilometres |
| Typical owner | One organisation (college, office, home) |
| Speed | High (100 Mbps, 1 Gbps, 10 Gbps common) |
| Medium | UTP, fibre, Wi-Fi |
| Error rate | Low (short cables, controlled environment) |
| Examples | Computer lab, office floor, home Wi-Fi |

### Features of LAN

1. High data rate compared with WAN  
2. Limited geographic scope  
3. Usually privately owned  
4. Easy to manage (one admin team)  
5. Common topologies: **star** (today), historically bus  

### How a typical college LAN looks

```
  Lab PCs ---- Access Switch ---- Core Switch ---- Server / Internet router
  Staff PCs -- Access Switch --------↑
  Wi-Fi APs -------------------------↑
```

Students in a lab print to one printer, save files on a server, and share one Internet link. That is a LAN.

## 2.2 MAN — Metropolitan Area Network

**MAN** covers a **city** or a large metropolitan area. It is bigger than a LAN and smaller than a WAN.

| Point | Detail |
|---|---|
| Full form | Metropolitan Area Network |
| Coverage | A city / metro region (tens of km) |
| Typical owner | ISP, municipal body, large campus group |
| Speed | High to medium |
| Medium | Fibre optic backbone, sometimes microwave |
| Examples | Cable TV city network, city-wide Wi-Fi, connecting two college campuses in the same city |

A university with buildings in different parts of the same city, linked by fibre leased from an ISP, is using a MAN.

### Why MAN is needed

A LAN cannot legally or practically run a private copper cable across a whole city. A MAN uses **service-provider fibre** or similar to join several LANs inside one metro area.

## 2.3 WAN — Wide Area Network

**WAN** covers a **large** area: a state, a country, or the whole world.

| Point | Detail |
|---|---|
| Full form | Wide Area Network |
| Coverage | Hundreds to thousands of kilometres |
| Typical owner | Mix of organisations + ISPs + telecom |
| Speed | Variable (depends on link: broadband, leased line, 4G/5G) |
| Medium | Fibre backbone, satellite, microwave, undersea cables |
| Error / delay | Higher than LAN (long distance) |
| Examples | **The Internet**, bank branch network, railway reservation |

The **Internet** is the largest WAN: many networks joined by routers.

### How WAN differs in feeling from LAN

On a LAN, opening a file from a nearby server feels almost instant. On a WAN, delay (**latency**) is higher because packets travel farther and pass many routers. That is why video calls sometimes freeze on a poor Internet link but work well on a local LAN.

## 2.4 Comparison table (must for exams)

| Point | LAN | MAN | WAN |
|---|---|---|---|
| Full form | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Area | Room / building / campus | City | Country / world |
| Distance | Small | Medium | Very large |
| Speed | Very high | High–medium | Variable, often lower than LAN |
| Ownership | Usually private | Private + public mix | Many owners / ISPs |
| Cost | Lower setup | Medium | Higher (long links) |
| Error rate | Low | Medium | Higher |
| Maintenance | Easy | Moderate | Complex |
| Example | College lab | City cable network | Internet, multi-city bank |

## 2.5 Extra types (short — for extra marks)

| Type | Full form | Coverage | Example |
|---|---|---|---|
| **PAN** | Personal Area Network | Around one person (~10 m) | Bluetooth headset, smartwatch |
| **CAN** | Campus Area Network | Several buildings of one campus | University fibre between blocks |
| **WLAN** | Wireless LAN | Same as LAN but radio | Wi-Fi |
| **VPN** | Virtual Private Network | Logical private path over public WAN | Work-from-home into office |

## 2.6 Classification by transmission / connection (supporting idea)

| Type | Idea | Example |
|---|---|---|
| **Point-to-point** | Dedicated link between two nodes | Two routers on a leased line |
| **Multipoint / broadcast** | Shared medium; many nodes | Old bus Ethernet; Wi-Fi cell |

LAN/MAN/WAN is the classification the syllabus emphasises. Use this extra table only if the question asks “types of networks” in a broader sense.

## 2.7 Choosing LAN vs MAN vs WAN (practical)

| Need | Choose |
|---|---|
| Connect 30 lab PCs and a printer | LAN |
| Join two offices in the same city | MAN (or WAN service inside the city) |
| Join Ahmedabad office to Delhi office | WAN |
| Connect phone to earbuds | PAN |

---

# 3. Network Topologies

## 3.1 Meaning of topology

**Topology** is the **arrangement** of computers (nodes) and connecting links in a network.

There are two views:

| View | Meaning |
|---|---|
| **Physical topology** | How cables and devices are actually laid |
| **Logical topology** | How data *appears* to flow (who talks to whom) |

Example: a modern Ethernet LAN is **physically a star** (cables to a switch) but **logically a bus** in the old shared-medium sense is no longer accurate — today’s switched Ethernet is unicast to the correct port.

> **Exam definition:** Topology is the geometric arrangement of nodes and links in a computer network.

The syllabus topologies are: **Bus, Ring, Star, Mesh, Tree**.

## 3.2 Bus topology

```
  PC1 ---- PC2 ---- PC3 ---- PC4
              |
        shared backbone cable
         (terminators at both ends)
```

All devices share **one backbone cable**. A signal sent by one PC travels along the cable. Devices that are not the destination ignore the data. Ends of the cable need **terminators** so the signal does not reflect and create noise.

**Working:** When PC1 wants to send to PC3, it puts the frame on the bus. Every NIC “hears” it; only PC3 accepts it (matching address). If two PCs send at the same time, a **collision** can occur (classic CSMA/CD Ethernet).

| | |
|---|---|
| **Advantages** | Cheap (less cable); simple for a very small network; easy to understand |
| **Disadvantages** | Cable break affects **all**; collisions; hard to find faults; poor performance as nodes increase |
| **Use today** | Rare in new LANs; historically 10BASE2 thin Ethernet |

**CO2 troubleshooting:** If the whole bus is down, check backbone cable, terminators, and T-connectors — not a single PC.

## 3.3 Ring topology

```
   PC1 → PC2
    ↑      ↓
   PC4 ← PC3
```

Each node connects to **two neighbours**, forming a closed loop. Data travels in one direction (or two directions in a **dual ring**). Often a **token** (permission packet) is passed; only the token holder may send. This avoids collisions.

| | |
|---|---|
| **Advantages** | Orderly access; performance more predictable than a busy bus; dual ring can survive one break |
| **Disadvantages** | One break in a single ring can stop the network; adding a node means breaking the ring; more complex than star |
| **Use today** | Legacy Token Ring / FDDI ideas; not common in new office LANs |

**CO2 troubleshooting:** A single failed NIC or cable in a **unidirectional ring** can isolate the whole ring. Dual-ring designs wrap traffic the other way.

## 3.4 Star topology

```
           PC1
            |
   PC4 -- SWITCH -- PC2
            |
           PC3
```

Every node has a **dedicated cable** to a **central device** (hub or, today, a **switch**). Data from PC1 to PC3 goes: PC1 → switch → PC3. Other PCs are not flooded (with a switch).

| | |
|---|---|
| **Advantages** | Easy to add/remove a PC; fault on one cable affects **one** node; easy to troubleshoot; standard for Ethernet |
| **Disadvantages** | If the **central switch fails**, the whole star is down; more cable than bus; switch cost |
| **Use today** | **Most home and office LANs** |

> This is the topology students should draw first in exams unless the question names another.

**CO2 troubleshooting**

| Symptom | Likely cause |
|---|---|
| One PC offline | Bad patch cord, NIC, or that switch port |
| All PCs offline | Switch power, core switch, or uplink |
| Slow only on one PC | Duplex mismatch, bad cable |

## 3.5 Mesh topology

Every node connects to **many** (or **all**) other nodes.

```
Full mesh (4 nodes):  n(n-1)/2 = 6 links

  A --------- B
  | \       / |
  |   \   /   |
  |     X     |
  |   /   \   |
  | /       \ |
  D --------- C
```

| Type | Meaning |
|---|---|
| **Full mesh** | Every node linked to every other |
| **Partial mesh** | Important nodes have extra redundant links |

Number of links in full mesh for *n* nodes = **n(n − 1) / 2**.

| | |
|---|---|
| **Advantages** | Very reliable; multiple paths; failure of one link does not stop communication |
| **Disadvantages** | Costly cables and ports; complex wiring and routing; hard to expand |
| **Use today** | WAN between routers; data-centre / core networks; not for every desktop |

## 3.6 Tree topology (hierarchical)

Tree is a **hierarchy of stars**. A root (core) switch connects to branch switches, which connect to PCs.

```
              [Root / Core switch]
              /        |         \
        [Sw-A]      [Sw-B]      [Sw-C]
        /  |         /  \         |
      PCs  PCs     PCs  PCs      PCs
```

| | |
|---|---|
| **Advantages** | Scales to a large organisation; easy to group departments; mix of star benefits |
| **Disadvantages** | If the **root** fails, large parts of the network fail; more planning needed |
| **Use today** | Campus / multi-floor offices (access–distribution–core) |

## 3.7 Topology comparison (exam table)

| Point | Bus | Ring | Star | Mesh | Tree |
|---|---|---|---|---|---|
| Cable length | Least | Moderate | More | Most | High |
| Expansion | Hard | Hard | Easy | Hard | Easy at leaves |
| Fault isolation | Poor | Poor (single ring) | Good | Excellent | Medium |
| Central failure | Backbone | Any node (single) | Hub/switch | None (full) | Root |
| Cost | Low | Medium | Medium | High | Medium–high |
| Modern LAN | Rare | Rare | **Common** | Core/WAN | Campus |

## 3.8 How to choose a topology (CO2)

| Requirement | Prefer |
|---|---|
| Home / small office / lab | **Star** |
| Maximum reliability between routers | **Mesh** / partial mesh |
| Multi-building campus | **Tree** (stars joined) |
| Very cheap tiny old network | Bus (historical) |
| Token-controlled access | Ring (historical) |

---

# 4. Important Terminologies

## 4.1 Internet

The **Internet** is a **global public** network of networks. Millions of private and public networks interconnect using the **TCP/IP** protocol family. No single company owns the whole Internet; ISPs, governments, universities and companies **peer** (connect) with each other.

**Properties**

- Worldwide reach  
- Uses standard protocols (IP, TCP, HTTP, DNS…)  
- Users connect through an **ISP**  
- Content is public or login-protected by each website  
- Needs strong **security** because anyone can try to attack

**Examples:** browsing Google, YouTube, online banking (over the public Internet with HTTPS).

## 4.2 Intranet

An **Intranet** is a **private** network that uses the **same technologies** as the Internet (IP, HTTP, browsers) but is limited to an organisation.

Employees open a browser and visit `http://intranet.college.edu` — that site is **not** meant for the whole world. Access is controlled by login, firewall, and sometimes only from campus IP addresses.

**Examples:** HR policy portal, internal notice board, college ERP, company wiki.

| Point | Internet | Intranet |
|---|---|---|
| Access | Public (anyone with a link / ISP) | Only authorised members |
| Scale | Global | One organisation |
| Security | Exposed to the world | Perimeter + internal policy |
| Content | World information and services | Internal data and apps |
| Owner | No single owner | The organisation |
| Address example | `www.google.com` | `hr.internal.company.com` |

**Extranet (extra):** a controlled extension of the intranet for **partners / vendors** (suppliers see order status). Mention only if asked.

## 4.3 Unicast, Broadcast, Multicast

These terms describe **how many receivers** get a copy of a transmission.

### Unicast — one to one

```
Sender S  -------->  Receiver R1
```

One sender, **one** specific receiver. Most normal traffic is unicast: opening a website, sending an email to one person, SSH to one server.

**Advantage:** does not disturb other hosts.  
**Use:** web, file download, private chat.

### Broadcast — one to all (on a segment)

```
Sender S  ---->  R1, R2, R3, R4  (every node on that LAN segment)
```

One sender, **all** devices on the local network (or broadcast domain) receive the frame/packet.

**Example:** ARP request — “Who has IP 192.168.1.10? Tell me your MAC.”  
IPv4 limited broadcast: `255.255.255.255`.

**Advantage:** finds a host without knowing its MAC.  
**Disadvantage:** wastes bandwidth; every host must look at the packet; can be used in attacks (broadcast storms). Switches still flood broadcasts; **routers normally do not forward** broadcasts to other networks.

### Multicast — one to a selected group

```
Sender S  ---->  only members of Group G  (R2, R4)
                 R1 and R3 do not want it
```

One sender, **many interested receivers**, not necessarily all. Receivers **join a group**. Used for IPTV, stock tickers, some online classes, routing protocol updates.

IPv4 multicast range: **Class D** `224.0.0.0` – `239.255.255.255`.

**Advantage:** more efficient than sending N separate unicasts for the same live video.  
**Need:** multicast-aware network (IGMP, etc.) — details are beyond this intro course.

### Comparison table

| Point | Unicast | Broadcast | Multicast |
|---|---|---|---|
| Receivers | Exactly one | All on segment | Members of a group |
| Bandwidth | One copy of data | One copy, all must process | One copy on shared links (ideally) |
| Example | HTTPS to a server | ARP | Live lecture stream |
| Router behaviour | Routed normally | Not forwarded (usually) | Forwarded only if multicast routing is on |

### Memory trick

- **Uni** = one  
- **Broad** = everyone in the “room” (LAN)  
- **Multi** = a **club** of interested listeners  

---

# 5. Summary Cheat Sheet

| Topic | Remember this |
|---|---|
| Network | Interconnected devices sharing data/resources using protocols |
| Goals | Share, communicate, reliability, scale, lower cost |
| Components | End devices, intermediary devices, media, protocols |
| LAN / MAN / WAN | Building / city / country-or-world |
| Star | Central switch; most common LAN; centre failure = all down |
| Bus | Shared backbone; cheap; one cable fault affects all |
| Ring | Loop; token idea; single break can stop a simple ring |
| Mesh | Many paths; costly; high reliability |
| Tree | Hierarchical stars; campus scale; root is critical |
| Internet | Public global TCP/IP network |
| Intranet | Private org network using Internet technology |
| Unicast / Broadcast / Multicast | 1–1 / 1–all / 1–group |

---

# 6. Exam Practice Questions

## 2-mark / short

1. Define computer network.  
2. List any four goals of networking.  
3. Name the five elements of data communication.  
4. What is topology?  
5. Differentiate LAN and WAN (any four points).  
6. What is an Intranet? Give one example.  
7. Define Unicast and Broadcast.  
8. Why is star topology preferred in modern LANs?  
9. Full form of LAN, MAN, WAN.  
10. What is full mesh? Write the formula for number of links.

## 5–8 mark / long (draw diagrams)

1. Explain the need of computer networks with advantages and disadvantages.  
2. Compare LAN, MAN and WAN with a table and examples.  
3. Explain Bus, Ring, Star, Mesh and Tree topologies with diagrams, advantages and disadvantages.  
4. Differentiate Internet and Intranet.  
5. Explain Unicast, Broadcast and Multicast with diagrams and one example each.  
6. **(CO2)** In a star-topology lab, only one PC has no network. List the steps you would take to troubleshoot.

## Answer-writing tip

For topology questions, **always draw**. Label devices. Write 3 advantages + 3 disadvantages. End with “used in …”.

---

**Next:** [Unit 2 — Internet and Intranet](./Unit2-Internet-and-Intranet.md)
