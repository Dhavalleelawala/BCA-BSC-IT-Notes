# Unit 2: Internet and Intranet

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Internet — Concepts, Working & Architecture](#1-internet--concepts-working--architecture)
2. [Intranet — Concepts, Working & Architecture](#2-intranet--concepts-working--architecture)
3. [Network Devices](#3-network-devices)
4. [Types of Cables](#4-types-of-cables)
5. [Troubleshooting with Devices & Topologies (CO2)](#5-troubleshooting-with-devices--topologies-co2)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Explain Internet and Intranet architecture  
- Identify roles of Hub, Modem, Switch, Router, Gateway, Access Point  
- Compare Co-axial, UTP, Fiber cables  
- Relate devices to topology troubleshooting  

---

# 1. Internet — Concepts, Working & Architecture

## 1.1 Concept
The **Internet** is a worldwide system of interconnected computer networks using standard protocols (**TCP/IP**).

## 1.2 How Internet works (simple flow)
1. You type `www.example.com` in browser  
2. **DNS** finds IP address of the server  
3. Request travels via LAN → ISP → routers across networks  
4. Destination server responds (web page)  
5. Data returns in **packets** reassembled by your device  

```
PC → Modem/Router → ISP → Internet backbone → Web Server
```

## 1.3 Internet architecture (layers of providers)

| Level | Role |
|---|---|
| End users / orgs | Homes, colleges, offices |
| Access ISP | Connects users (broadband, fiber, mobile data) |
| Regional / Tier networks | Aggregate traffic |
| Backbone / Tier-1 | Large global interconnected providers |
| Content servers / CDN | Host websites, video, cloud apps |

### Key ideas
- **Packet switching** — data split into packets; may take different paths  
- **Routing** — routers choose next hop toward destination  
- **No single owner** — many networks peering together  

---

# 2. Intranet — Concepts, Working & Architecture

## 2.1 Concept
An **Intranet** is a **private** network that uses Internet technologies (IP, HTTP, browsers) for internal use.

Examples:
- College ERP / notice portal accessible only on campus  
- Company HR policies site for employees  

## 2.2 Working
- Users authenticate (login)  
- Access internal web apps, file shares, printers  
- May use **LAN/WLAN** inside building  
- Remote staff may connect via **VPN** (secure tunnel over Internet)

## 2.3 Intranet architecture (typical)

```
[Employees PCs] --- Switch --- [Servers: Web/File/Mail]
                     |
                  Firewall
                     |
                  Internet (optional, controlled)
```

| Component | Purpose |
|---|---|
| Core switches | High-speed backbone |
| Access switches | Connect end PCs |
| Servers | Web, database, file, mail |
| Firewall | Control in/out traffic |
| Directory service | Users/groups (e.g., AD) |

### Internet vs Intranet (revision)

| Feature | Internet | Intranet |
|---|---|---|
| Scope | Global | Organization |
| Access | Public-ish | Authorized only |
| Security focus | Wide threats | Perimeter + internal policy |
| Content | World information | Internal business data |

---

# 3. Network Devices

| Device | Layer (approx.) | Function | When used |
|---|---|---|---|
| **Modem** | — | Modulate/demodulate; connect to ISP (DSL/cable/fiber ONT related) | Home/office Internet access |
| **Hub** | Layer 1 | Broadcasts frame to all ports | Old LANs; avoid in modern nets |
| **Switch** | Layer 2 | Forwards using MAC address to correct port | Almost all LANs |
| **Access Point (AP)** | L2 wireless | Wi-Fi connectivity | Wireless LAN |
| **Router** | Layer 3 | Routes packets between networks using IP | LAN ↔ Internet; between subnets |
| **Gateway** | Various | Protocol/network entry point; may translate | Network edge; Internet gateway |

### Quick differences students must know

#### Hub vs Switch
| Hub | Switch |
|---|---|
| Shared bandwidth | Dedicated per port (usually) |
| More collisions | Fewer collisions |
| Sends to all ports | Sends to destination port |
| Cheap/old | Standard today |

#### Switch vs Router
| Switch | Router |
|---|---|
| Same network (LAN) | Between networks |
| MAC addresses | IP addresses |
| Creates larger LAN | Connects LANs / WAN |

#### Gateway
- A **gateway** is a node that connects dissimilar networks  
- Home “Wi-Fi router” often acts as modem+router+NAT gateway+AP  

#### Access Point
- Extends network over Wi-Fi  
- Clients get IP (often via DHCP from router)

---

# 4. Types of Cables

## 4.1 Co-axial cable
- Central conductor + insulation + metal shield + jacket  
- Used historically for bus Ethernet, cable TV  

**+** Shielding against noise  
**−** Bulkier; harder to install than UTP for LANs  

## 4.2 UTP (Unshielded Twisted Pair)
- Pairs of wires twisted to reduce interference  
- Categories: Cat5e, Cat6, Cat6a…  
- Connectors: **RJ-45**  
- Most common LAN cable  

**+** Cheap, easy, flexible  
**−** Distance ~100 m for Ethernet; susceptible to EMI vs fiber  

| Standard | Typical use |
|---|---|
| Cat5e | 1 Gbps (short) |
| Cat6 | 1 Gbps / 10 Gbps short |
| Cat6a | 10 Gbps |

## 4.3 Fiber Optic cable
- Glass/plastic fiber; data as **light**  
- Types: Single-mode (long distance), Multi-mode (shorter, LAN/campus)

**+** Very high bandwidth; long distance; immune to EMI; secure  
**−** Costlier; special tools/skills  

### Cable choice

| Scenario | Prefer |
|---|---|
| Office desks to switch | UTP |
| Between buildings / long run | Fiber |
| Cable TV plant | Co-axial |

---

# 5. Troubleshooting with Devices & Topologies (CO2)

| Symptom | Likely cause | Check |
|---|---|---|
| One PC offline (star) | Bad patch cable / NIC / switch port | Replace cable; try another port |
| Whole LAN down | Core switch / power / uplink | Check central device lights |
| No Internet, LAN OK | Modem/router/ISP/gateway | Ping gateway; reboot modem |
| Slow Wi-Fi | Interference / AP overload | Move closer; check AP |
| Collisions / chatter (old hub) | Hub shared medium | Replace hub with switch |
| Two offices can’t talk | Router/gateway misconfig | Check IP, subnet, route |

### Configuration basics (CO1 touch)
- Set IP / subnet / gateway / DNS on PC  
- Verify link lights on switch  
- Ping loopback → gateway → DNS → website  

---

# 6. Summary Cheat Sheet

| Device/Cable | One-liner |
|---|---|
| Modem | Analog/digital conversion for ISP link |
| Hub | Dumb repeater to all ports |
| Switch | Smart LAN forwarding by MAC |
| Router | Path between networks by IP |
| Gateway | Entry/exit; may translate |
| AP | Wireless access |
| UTP | Twisted pair LAN cable |
| Fiber | Light-based high-speed media |
| Co-axial | Shielded copper; TV/legacy |

---

# 7. Exam Practice Questions

## Short
1. Define Internet and Intranet.  
2. Hub vs Switch.  
3. Switch vs Router.  
4. What is an Access Point?  
5. UTP vs Fiber (any four points).  
6. What is a Gateway?  

## Long
1. Explain working and architecture of Internet.  
2. Explain Intranet architecture with diagram.  
3. Network devices: hub, switch, router, modem, gateway, AP.  
4. Types of cables with advantages/disadvantages.  
5. Troubleshooting case: “Lab PCs ping each other but no Google access.”  

---

**Prev:** [Unit 1](./Unit1-Introduction-to-Network.md) · **Next:** [Unit 3](./Unit3-Network-Layers-and-Protocols.md)
