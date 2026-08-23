# Unit 4: Introduction to Ad hoc Network

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [What is an Ad hoc Network?](#1-what-is-an-ad-hoc-network)
2. [MANET — Mobile Ad hoc Network](#2-manet--mobile-ad-hoc-network)
3. [VANET — Vehicular Ad hoc Network](#3-vanet--vehicular-ad-hoc-network)
4. [SPAN — Smartphone Ad hoc Network](#4-span--smartphone-ad-hoc-network)
5. [FANET — Flying Ad hoc Network](#5-fanet--flying-ad-hoc-network)
6. [Comparison Table](#6-comparison-table)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Define ad hoc networks and contrast with infrastructure networks  
- Explain MANET, VANET, SPAN, FANET with uses and challenges  
- Compare these ad hoc types  

---

# 1. What is an Ad hoc Network?

An **ad hoc network** is a temporary, decentralized wireless network where nodes communicate **without a fixed infrastructure** (no mandatory central router/AP for the whole system).

| Feature | Infrastructure Wi-Fi | Ad hoc |
|---|---|---|
| Central AP/router | Required | Not required |
| Setup | Planned | On-the-fly / dynamic |
| Topology | Relatively stable | Highly dynamic |
| Routing | Via AP/router | Nodes may forward for others |

### Why ad hoc?
- Disaster rescue (infrastructure destroyed)  
- Military / battlefield  
- Vehicle safety messages  
- Drone swarms  
- Quick device-to-device sharing  

### Common challenges
1. Dynamic topology (nodes move)  
2. Limited battery/energy  
3. Security (open wireless medium)  
4. Routing complexity  
5. Variable link quality  

---

# 2. MANET — Mobile Ad hoc Network

**MANET** = network of **mobile** devices that form a wireless ad hoc network and can act as routers for each other.

```
PhoneA --- LaptopB --- TabletC
   \         |         /
        (multi-hop paths)
```

### Characteristics
- Self-organizing, self-configuring  
- Multi-hop communication  
- No fixed backbone required  
- Nodes join/leave freely  

### Applications
- Emergency / disaster communication  
- Military operations  
- Temporary conference networks  
- IoT / sensor field deployments (related ideas)

### Challenges
- Mobility → route breaks  
- Power limits  
- Scalability  
- Security (spoofing, eavesdropping)

### Routing idea (exam awareness)
- Proactive (table-driven) vs Reactive (on-demand) protocols  
- Examples often cited: AODV, DSR, OLSR (names enough for intro course)

---

# 3. VANET — Vehicular Ad hoc Network

**VANET** = ad hoc network among **vehicles** (and often roadside units).

### Communication types
| Type | Meaning |
|---|---|
| V2V | Vehicle to Vehicle |
| V2I | Vehicle to Infrastructure (RSU) |
| V2X | Vehicle to Everything |

### Applications
- Collision warning  
- Traffic density / jam alerts  
- Ambulance green corridor info  
- Infotainment / tolling (with infrastructure)

### Special challenges vs MANET
- **Very high mobility** (cars at speed)  
- Topology changes extremely fast  
- Strict **safety / latency** needs  
- Privacy of location  

```
Car1 <-> Car2 <-> Car3
          ^
         RSU (roadside unit) --- Traffic server
```

---

# 4. SPAN — Smartphone Ad hoc Network

**SPAN** (Smartphone Ad hoc Network) = phones form a peer network using Wi-Fi Direct / Bluetooth / similar, often without mobile operator infrastructure.

*(Syllabus text “SPANC” is treated here as **SPAN**.)*

### Features
- Uses smartphone radios (Wi-Fi, Bluetooth)  
- Useful when cellular network is down or congested  
- Can share messages/files hop-by-hop  

### Applications
- Crowded events (stadium) offload  
- Disaster SMS-like messaging apps  
- Local multiplayer / file share without Internet  

### Challenges
- OS restrictions on background ad hoc modes  
- Battery drain  
- Intermittent links  
- Security & spam  

---

# 5. FANET — Flying Ad hoc Network

**FANET** = ad hoc network of **UAVs / drones** (flying nodes).

### Features
- 3D mobility (altitude + speed)  
- Often needs line-of-sight awareness  
- May connect to ground control station  

### Applications
- Search and rescue aerial coverage  
- Military reconnaissance swarm  
- Agriculture / mapping  
- Temporary communication backbone after disaster  

### Challenges
- Extreme topology change  
- Energy + flight time limits  
- Weather / wind  
- Coordination & collision avoidance  

```
Drone1 --- Drone2 --- Drone3
    \         |         /
         Ground station
```

---

# 6. Comparison Table

| Type | Nodes | Mobility | Typical use |
|---|---|---|---|
| **MANET** | Laptops/phones/sensors | Medium–high | Temporary / emergency nets |
| **VANET** | Vehicles (+ RSU) | Very high | Road safety & traffic |
| **SPAN** | Smartphones | High | Peer phone nets without cell |
| **FANET** | Drones/UAVs | High (3D) | Aerial swarm / coverage |

### Shared properties
- Wireless  
- Decentralized / partially decentralized  
- Dynamic routing needs  
- Security is critical  

---

# 7. Summary Cheat Sheet

| Acronym | Expansion |
|---|---|
| Ad hoc | No fixed infrastructure; spontaneous net |
| MANET | Mobile Ad hoc Network |
| VANET | Vehicular Ad hoc Network |
| SPAN | Smartphone Ad hoc Network |
| FANET | Flying Ad hoc Network |
| V2V / V2I | Vehicle–Vehicle / Vehicle–Infrastructure |

---

# 8. Exam Practice Questions

## Short
1. What is an ad hoc network?  
2. Define MANET.  
3. What is VANET? Give two applications.  
4. What is FANET?  
5. SPAN vs infrastructure cellular network (two points).  
6. Any three challenges of ad hoc networks.  

## Long
1. Explain MANET characteristics, applications, challenges.  
2. VANET architecture: V2V and V2I with diagram.  
3. Compare MANET, VANET, SPAN, FANET.  
4. Why traditional wired routing ideas fail in ad hoc networks?  

---

**Prev:** [Unit 3](./Unit3-Network-Layers-and-Protocols.md) · **Next:** [Unit 5](./Unit5-Network-Security.md)
