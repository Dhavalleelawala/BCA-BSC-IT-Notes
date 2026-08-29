# Unit 1: Introduction to Network

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Basics of Network](#1-basics-of-network)
2. [Types of Networks (by scale)](#2-types-of-networks-by-scale)
3. [Network Topologies](#3-network-topologies)
4. [Important Terminologies](#4-important-terminologies)
5. [Summary Cheat Sheet](#5-summary-cheat-sheet)
6. [Exam Practice Questions](#6-exam-practice-questions)

---

## Learning Outcomes

- Define computer network and its goals  
- Compare LAN, MAN, WAN  
- Draw and compare Bus, Ring, Star, Mesh, Tree topologies  
- Explain Intranet, Internet, Unicast, Broadcast, Multicast  

---

# 1. Basics of Network

A **computer network** is a group of interconnected computers and devices that share resources and exchange data.

### Goals / need of networking
1. **Resource sharing** — printers, files, internet  
2. **Communication** — email, chat, video  
3. **Reliability** — backup paths / multiple servers  
4. **Cost saving** — share expensive devices  
5. **Scalability** — add more devices over time  

### Basic components
| Component | Role |
|---|---|
| End devices | PC, laptop, phone, server |
| Intermediary devices | Switch, router, hub, AP |
| Media | Copper cable, fiber, wireless |
| Protocols | Rules for communication (TCP/IP, HTTP…) |

### Simple communication model
```
Sender → Message → Medium → Receiver
         (+ protocols at each step)
```

---

# 2. Types of Networks (by scale)

| Type | Full form | Coverage | Example |
|---|---|---|---|
| **LAN** | Local Area Network | Room / building / campus | College lab network |
| **MAN** | Metropolitan Area Network | City / metro area | Cable TV / city ISP network |
| **WAN** | Wide Area Network | Country / world | Internet, bank branches |

### Comparison

| Point | LAN | MAN | WAN |
|---|---|---|---|
| Distance | Small | Medium | Large |
| Speed | Very high | High–medium | Variable |
| Ownership | Usually private | Private/public mix | Often mixed / ISP |
| Error rate | Low | Medium | Higher (longer paths) |
| Cost | Lower setup | Medium | Higher |

### Other related terms (extra useful)
- **PAN** — Personal Area Network (Bluetooth)  
- **CAN** — Campus Area Network  

---

# 3. Network Topologies

**Topology** = arrangement of nodes and links (physical or logical).

## 3.1 Bus Topology
```
PC--PC--PC--PC
      |
   (shared backbone cable)
```
- All devices share one backbone  
**+** Cheap, easy for small nets  
**−** Cable fault affects all; collisions; hard to troubleshoot  

## 3.2 Ring Topology
```
PC → PC → PC → PC → (back to first)
```
- Data travels in one (or two) directions around ring  
**+** Orderly access (token ring idea)  
**−** One break can stop network (unless dual ring)  

## 3.3 Star Topology
```
      PC
       |
PC — Switch/Hub — PC
       |
      PC
```
- All nodes connect to central device  
**+** Easy to add devices; fault isolation good  
**−** Center failure = whole network down; more cable  

> Most modern Ethernet LANs use **star** (with switches).

## 3.4 Mesh Topology
- Every node connects to many/all others  

| Type | Meaning |
|---|---|
| Full mesh | Every node to every other |
| Partial mesh | Some redundant links |

**+** High reliability; multiple paths  
**−** Costly cables/ports; complex  

## 3.5 Tree Topology
- Hierarchical combination of stars  
```
        Root switch
       /     |     \
    Star   Star   Star
```
**+** Scalable for large orgs  
**−** Root/backbone failure impacts large part  

### Topology selection tips (CO2)

| Need | Prefer |
|---|---|
| Home/small office | Star |
| High reliability | Mesh / partial mesh |
| Simple old thin-net style | Bus (rare now) |
| Hierarchical campus | Tree |

---

# 4. Important Terminologies

## 4.1 Internet
- Global public network of interconnected networks  
- Uses TCP/IP  
- Open access (with ISP)

## 4.2 Intranet
- Private network using Internet technologies (HTTP, IP…)  
- Limited to organization (employees)  
- Example: company internal portal  

| Point | Internet | Intranet |
|---|---|---|
| Access | Public | Private |
| Security | Varies; needs strong controls | Controlled inside org |
| Users | Anyone (generally) | Authorized staff |

## 4.3 Transmission modes by receivers

| Term | Meaning | Example |
|---|---|---|
| **Unicast** | One sender → **one** receiver | Browse a website; private chat |
| **Broadcast** | One sender → **all** on network segment | ARP request in LAN |
| **Multicast** | One sender → **selected group** | IPTV / online class stream to subscribers |

```
Unicast:    S ----> R1
Broadcast:  S ----> R1, R2, R3, ... (all)
Multicast:  S ----> (group G only)
```

---

# 5. Summary Cheat Sheet

| Topic | Key |
|---|---|
| Network | Interconnected devices sharing data/resources |
| LAN/MAN/WAN | Local / city / wide |
| Star | Center device; most common LAN |
| Mesh | High redundancy |
| Internet | Public global net |
| Intranet | Private org network |
| Unicast / Broadcast / Multicast | 1–1 / 1–all / 1–group |

---

# 6. Exam Practice Questions

## Short
1. Define computer network.  
2. LAN vs WAN (any four points).  
3. What is topology?  
4. Advantage and disadvantage of star topology.  
5. Intranet vs Internet.  
6. Unicast vs Multicast.  

## Long / diagrams
1. Explain Bus, Ring, Star, Mesh, Tree with diagrams.  
2. Types of networks LAN/MAN/WAN with examples.  
3. If a lab switch fails in star topology, what happens? How would you troubleshoot? (CO2)

---

**Next:** [Unit 2 — Internet and Intranet](./Unit2-Internet-and-Intranet.md)
