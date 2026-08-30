# Unit 4: Introduction to Ad hoc Network

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  
**Study load:** ~8–10 printed pages · each major topic is a 2–3 page explanation  

---

## Table of Contents

1. [What is an Ad hoc Network?](#1-what-is-an-ad-hoc-network) *(~2 pages)*
2. [MANET — Mobile Ad hoc Network](#2-manet--mobile-ad-hoc-network) *(~2–3 pages)*
3. [VANET — Vehicular Ad hoc Network](#3-vanet--vehicular-ad-hoc-network) *(~2–3 pages)*
4. [SPAN — Smartphone Ad hoc Network](#4-span--smartphone-ad-hoc-network) *(~2 pages)*
5. [FANET — Flying Ad hoc Network](#5-fanet--flying-ad-hoc-network) *(~2 pages)*
6. [Comparison of Ad hoc Types](#6-comparison-of-ad-hoc-types)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Define ad hoc networks and contrast them with infrastructure Wi-Fi  
- Explain MANET, VANET, SPAN and FANET: idea, features, uses, challenges  
- Compare the four types in a table  

---

# 1. What is an Ad hoc Network?

## 1.1 Meaning of “ad hoc”

**Ad hoc** is Latin for “for this purpose” — a setup created **for the moment**, not a permanent planned campus network.

An **ad hoc network** is a **temporary, decentralised wireless** network in which nodes talk to each other **without depending on a fixed infrastructure** such as a dedicated access point, cell tower or core router **for the whole system**.

Nodes may:

- Discover neighbours  
- Forward packets for others (**multi-hop**)  
- Join and leave freely  

> **Exam definition:** An ad hoc network is a wireless network formed spontaneously by mobile (or movable) nodes without a pre-existing fixed infrastructure; nodes themselves perform routing.

## 1.2 Infrastructure network vs ad hoc network

| Point | Infrastructure (typical Wi-Fi / cellular) | Ad hoc |
|---|---|---|
| Central device | AP, tower, core router **required** | **Not** required as a permanent centre |
| Setup | Planned, cabled, powered | On the fly / disaster / battlefield |
| Topology | Relatively stable | Highly **dynamic** |
| Routing | Through AP / operator core | Nodes **forward** for each other |
| Failure of centre | Many clients lose service | Network may still work among remaining nodes |
| Example | College Wi-Fi with controller | Rescue team radios forming a mesh |

```
Infrastructure:     Phone --- AP --- Switch --- Internet

Ad hoc:             Phone A --- Phone B --- Phone C
                         \         |         /
                          (no AP in the middle)
```

**Important:** Some systems mix both (vehicles talk V2V *and* to a roadside unit). Pure ad hoc means the **network can exist even if the infrastructure is gone**.

## 1.3 Why ad hoc networks exist

Infrastructure is excellent when it works. It fails or is missing when:

- Earthquake / flood destroys towers and fibre  
- Military operation in unknown terrain  
- Vehicles need millisecond safety messages with nearby cars  
- Drones cover a forest with no base station  
- People in a stadium overload cellular; phones share data locally  

Ad hoc networking gives **connectivity without waiting** for an ISP.

## 1.4 Common characteristics

1. **Wireless** medium (radio)  
2. **Distributed** control (no single master, or only a weak one)  
3. **Multi-hop** paths (A → B → C if A cannot hear C)  
4. **Dynamic topology** (movement, on/off, obstacles)  
5. **Limited energy** on battery nodes (except cars, which have engines)  
6. **Shared, insecure radio** — easy to eavesdrop if not encrypted  

## 1.5 Common challenges (write in every long answer)

| Challenge | Why it hurts |
|---|---|
| Topology change | Routes break; packets drop |
| Routing overhead | Nodes must keep discovering neighbours |
| Energy | Phones/drones die; network partitions |
| Bandwidth | Radio is shared; congestion |
| Security | Spoofing, wormhole, selfish nodes |
| Scalability | Too many nodes → too many control messages |
| Quality of links | Fading, interference, weather |

## 1.6 Types in this syllabus

The course asks you to know four named families:

| Acronym | Full form | Typical node |
|---|---|---|
| **MANET** | Mobile Ad hoc Network | Laptops, phones, sensors on the move |
| **VANET** | Vehicular Ad hoc Network | Cars, buses + roadside units |
| **SPAN** | Smartphone Ad hoc Network | Smartphones |
| **FANET** | Flying Ad hoc Network | UAVs / drones |

---

# 2. MANET — Mobile Ad hoc Network

## 2.1 Definition

A **MANET** is a network of **mobile** devices that form a wireless ad hoc network. Each device may act as a **host and a router**: it sends its own data and **forwards** others’ data.

> **Exam definition:** MANET is a self-configuring infrastructure-less network of mobile devices connected by wireless links.

```
  [Laptop A] ~~~ [Phone B] ~~~ [Tablet C] ~~~ [Sensor D]
                    |
                 (B forwards A’s packets toward D)
```

If B moves away, A must find another path (maybe through a new node E).

## 2.2 Characteristics of MANET

1. **Self-organising and self-configuring** — no technician must draw a map first  
2. **Multi-hop** — coverage larger than one radio’s range  
3. **Peer-to-peer** — no mandatory client–server for connectivity  
4. **Autonomous nodes** — each has its own battery, CPU, radio  
5. **Frequent route changes** due to mobility  
6. **Bandwidth-constrained** wireless links  
7. May be **standalone** or have a **gateway** node to the Internet  

## 2.3 How routing works (intro level)

Wired campus routing assumes links stay up. MANET routing must **repair paths**.

| Style | Idea | Examples (names enough) |
|---|---|---|
| **Proactive / table-driven** | Always keep routes, like a city map | OLSR, DSDV |
| **Reactive / on-demand** | Find a route only when you need to send | **AODV**, **DSR** |
| **Hybrid** | Mix of both | ZRP |

You are **not** expected to code AODV. You **are** expected to say: *routes break because nodes move; protocols rediscover paths*.

## 2.4 Applications of MANET

- **Disaster rescue:** firefighters share maps when towers are down  
- **Military / battlefield:** units communicate without relying on enemy-visible base stations  
- **Conference / classroom:** temporary file sharing without IT setup  
- **Remote sensing:** wildlife or farm sensors forwarding to a sink  
- **Personal area meshes:** gadgets around a user (related to PAN)  

## 2.5 Challenges specific to MANET

| Issue | Detail |
|---|---|
| Mobility | Speed and direction unpredictable |
| Energy | Forwarding costs battery; selfish nodes may refuse to route |
| Hidden terminal | Two nodes both send to a middle node that hears both |
| Security | No physical building perimeter; anyone with a radio can try |
| Addressing | Nodes appear and disappear; DHCP-like ideas are harder |
| QoS | Voice/video is hard on unstable links |

## 2.6 Advantages and disadvantages

**Advantages:** fast deployment; no cabling; works where infrastructure is absent; can grow by adding nodes.

**Disadvantages:** unpredictable performance; complex routing; security and battery problems; not a replacement for a well-designed office LAN.

## 2.7 MANET architecture (flat vs hierarchical)

| Style | Idea |
|---|---|
| **Flat** | All nodes equal; any node may route |
| **Hierarchical / clustered** | Cluster heads aggregate traffic (saves energy in large nets) |

Intro courses usually assume a **flat** MANET. Clustering appears in advanced wireless papers.

## 2.8 Worked scenario (write in 5-mark answers)

A trekking team of 8 phones has **no** mobile signal. They enable a MANET/SPAN-style mesh. Phone A’s SOS message hops A→C→F to the team leader. When F walks behind a hill, the protocol finds A→D→F instead. That **route repair** is the essence of MANET. If all phones sleep to save battery, the mesh **partitions** — energy policy is part of network design.

## 2.9 Security issues in MANET (short list)

- **Eavesdropping** on radio  
- **Spoofed** routing messages (blackhole: a liar says “I have the best path” then drops packets)  
- **Selfish** nodes that receive but do not forward  
- No natural **firewall perimeter**

Mitigations (names only): encryption, authentication of routing, watchdog ideas. Detail is beyond this paper but listing threats scores marks.

---

# 3. VANET — Vehicular Ad hoc Network

## 3.1 Definition

**VANET** is an ad hoc network whose nodes are **vehicles** (and often **roadside infrastructure**). It is a **specialised MANET** with **high speed**, **predictable road constraints** (cars follow roads), and **safety-critical** timing.

> **Exam definition:** VANET is a mobile ad hoc network formed by vehicles (and roadside units) to exchange safety and traffic information.

## 3.2 Communication types

| Abbreviation | Meaning | Example |
|---|---|---|
| **V2V** | Vehicle to Vehicle | Brake warning to the car behind |
| **V2I** | Vehicle to Infrastructure | Talk to a **RSU** (Road Side Unit) / traffic light |
| **V2P** | Vehicle to Pedestrian | Warn a phone that a car is coming (research/apps) |
| **V2X** | Vehicle to Everything | Umbrella term for the above |

```
   Car1 <~~~> Car2 <~~~> Car3     ← V2V
                 ^
                 | V2I
              [ RSU ] ---- fibre ---- Traffic / cloud server
```

RSU is **optional** for pure V2V but common in smart-city designs.

## 3.3 Architecture (simple)

1. **OBU (On-Board Unit)** — radio + computer inside the vehicle  
2. **RSU** — pole-mounted unit along the road  
3. **Application unit** — navigation / safety software  
4. **Backend** — traffic control centre (when V2I exists)

Standards you may *name* only: IEEE 802.11p / C-V2X (do not over-explain).

## 3.4 Applications

**Safety (most important)**

- Forward collision / emergency electronic brake light  
- Intersection collision warning  
- Ambulance or fire engine **green corridor** (traffic lights turn green)  
- Wrong-way driver alert  

**Traffic efficiency**

- Jam ahead; suggest alternate route  
- Electronic toll (often more infrastructure than pure ad hoc)  

**Comfort**

- Nearby parking info, infotainment (lower priority than safety)

## 3.5 Why VANET is harder than a walking MANET

| MANET (people with laptops) | VANET (cars) |
|---|---|
| Walking speed | **50–120 km/h** typical |
| Topology changes slowly | Neighbours change **in seconds** |
| Delay of 1–2 s often OK | Safety needs **milliseconds** |
| Battery is critical | Engine/alternator: **power is richer** |
| Random movement | Movement **constrained by roads** |
| Privacy less discussed | **Location privacy** of drivers is sensitive |

Other issues: Doppler shift, dense urban canyons, tunnels (radio dead zones), certificate-based security so a fake “brake now” message cannot be injected easily.

## 3.6 Advantages and challenges (exam list)

**Advantages:** reduces accidents; improves traffic flow; works even if cellular is congested (for local V2V); can extend MANET ideas to intelligent transport.

**Challenges:** extreme mobility; strict latency; authentication of messages; privacy; deployment cost of RSUs; mixed old and new cars on the same road.

## 3.7 VANET characteristics (bullet list for 4 marks)

1. High but **road-constrained** mobility  
2. Enough **electrical power** compared with phones  
3. Possible **GPS** on every node (position-based routing is attractive)  
4. **Dense** networks in city jams; **sparse** on highways at night  
5. Mix of **safety** (high priority) and **comfort** traffic  
6. Need for **standard radios** so cars of different brands interoperate  

## 3.8 Privacy and security in VANET

A vehicle that broadcasts “I am at this junction” every 100 ms can be **tracked**. Systems use **changing identifiers (pseudonyms)** plus **certificates** so messages are authentic but not trivially linked to a driver’s name. Fake emergency messages are dangerous — **authentication** is mandatory, not optional.

---

# 4. SPAN — Smartphone Ad hoc Network

## 4.1 Definition

**SPAN** (**Smartphone Ad hoc Network**) is an ad hoc network whose nodes are **smartphones** (and similar handhelds) using **Wi-Fi Direct, Bluetooth, or Wi-Fi hotspot/mesh apps**, often **without** the mobile operator’s core network.

*(Some syllabus PDFs write **SPANC**; treat it as **SPAN**.)*

> **Exam definition:** SPAN is a peer-to-peer ad hoc network formed by smartphones to share data when cellular infrastructure is unavailable, congested, or not desired.

## 4.2 Why phones are special nodes

- Almost everyone carries one  
- Several radios: cellular, Wi-Fi, Bluetooth, NFC  
- Batteries and OS **power policies** limit background mesh  
- Users expect **apps**, not command-line routing  

SPAN is therefore “MANET with human-carried phones and app-level constraints”.

## 4.3 How SPAN typically works

1. Phones discover neighbours (Bluetooth scan / Wi-Fi Direct).  
2. A mesh or chain is formed (A ↔ B ↔ C).  
3. Messages (chat, SOS, small files) hop toward the destination or toward a phone that **still has Internet** (a **gateway** phone).  
4. When cellular returns, some apps flush queued messages to the cloud.

```
  [Phone A] ~~~ [Phone B] ~~~ [Phone C] ~~~ (C has 4G) ~~~ Internet
   (no signal)     (weak)        (gateway)
```

This is useful in **disasters** and **huge events** (New Year crowd, stadium).

## 4.4 Applications

- Offline messaging after earthquake (e.g. mesh-messenger style apps)  
- File sharing in a classroom without using mobile data  
- Local multiplayer games  
- Offloading: only one phone uses 4G; others piggyback (policy/legal issues exist)  
- Protest / remote area communication (also a **security and legal** topic — exams want *technical* uses)

## 4.5 Challenges of SPAN

| Challenge | Explanation |
|---|---|
| OS limits | iOS/Android restrict true background ad hoc |
| Battery | Radios always-on drain phones quickly |
| Intermittent links | People walk into lifts and buildings |
| Security | Spam, fake SOS, malware hopping |
| Privacy | Neighbour discovery reveals devices |
| Scalability | Bluetooth range is short; Wi-Fi Direct groups have limits |
| User behaviour | People will not enable mesh if the UI is hard |

## 4.6 SPAN vs ordinary cellular

| Cellular 4G/5G | SPAN |
|---|---|
| Needs operator towers + SIM | Can work **tower-down** |
| Managed QoS and billing | Best-effort among friends |
| Wide area | Local / multi-hop community |
| Strong identity (SIM) | Weaker unless the app adds crypto |

**Exam line:** SPAN does not replace telecom; it is a **backup and local** collaboration network.

## 4.7 SPAN as a type of MANET

Write this if asked “is SPAN different from MANET?”

SPAN **is** a MANET whose nodes are **smartphones** and whose radios are those already in the phone (Wi-Fi Direct, Bluetooth). Constraints come from **OS vendors** and **battery UX**, not from physics alone. VANET and FANET are also MANET families with **different mobility and power**.

## 4.8 Typical radio ranges (order of magnitude)

| Radio | Rough range | SPAN relevance |
|---|---|---|
| Bluetooth Classic / LE | ~10 m (class-dependent) | Indoor rooms, hop-heavy |
| Wi-Fi Direct | Tens of metres | Classroom / corridor |
| Cellular | km to tower | Not ad hoc; infrastructure |

Short range means **more hops** and **more failures** when people move. That is why SPAN works best in a **crowd** (many possible relays) and poorly in a **deserted street** (no neighbours).

---

# 5. FANET — Flying Ad hoc Network

## 5.1 Definition

**FANET** is an ad hoc network of **UAVs (Unmanned Aerial Vehicles)** — drones — that communicate in the **air**, often in 3D, and may also link to a **ground control station (GCS)**.

> **Exam definition:** FANET is a flying ad hoc network in which UAVs act as nodes that exchange data and may relay traffic without a full ground infrastructure.

FANET is often described as a **subclass of MANET** with **altitude, high speed, and line-of-sight** issues.

## 5.2 Features of FANET

1. **3D mobility** — not stuck to roads  
2. **High relative speed** — topology can change faster than VANET in some missions  
3. **Line-of-sight** radio works better in open sky; buildings still block  
4. **Energy + flight time** — battery minutes, not hours (unless tethered/solar)  
5. **Need for coordination** — collision avoidance, formation flight  
6. Possible **star to GCS** plus **mesh among drones**  

```
     Drone1 ~~~ Drone2 ~~~ Drone3
         \        |        /
          \       |       /
           Ground Control Station
                  |
              Satellite / 4G / fibre to HQ
```

## 5.3 Applications

- **Search and rescue:** scan a valley; relay video to camp  
- **Disaster communication backbone:** drones as temporary flying APs  
- **Agriculture:** swarm maps a field  
- **Military reconnaissance** (keep answers technical, not operational)  
- **Traffic / crowd monitoring**  
- **Delivery experiments** (limited, regulated)

## 5.4 Challenges of FANET

| Challenge | Detail |
|---|---|
| Topology | Extreme; nodes enter/leave radio range quickly |
| Energy | Flight motors consume far more than a laptop MANET |
| Weather | Wind, rain, temperature affect radio and flight |
| Routing | 3D; greedy geographic routing is sometimes used |
| Safety | Must not collide with aircraft or people |
| Regulation | Airspace law (mention only: networks must obey local rules) |
| Payload vs radio | Camera + mesh radio compete for weight and power |

## 5.5 FANET vs MANET vs VANET (one paragraph)

MANET nodes walk or sit; VANET nodes are constrained to roads and have vehicle power; FANET nodes **fly**, so links and energy budgets are different and routing must handle **three-dimensional** movement. All three share wireless, multi-hop, and security problems.

## 5.6 FANET communication links

| Link | Between | Use |
|---|---|---|
| UAV–UAV | Two drones | Mesh / formation / relay |
| UAV–GCS | Drone and ground station | Command, telemetry, video |
| UAV–satellite | High-altitude / remote | Extra; not always present |

A **star-only** design (every drone talks only to GCS) is **not** a rich FANET. FANET emphasises **UAV–UAV** so the swarm still shares data if one drone is far from the station.

## 5.7 Advantages of FANET

- Rapid coverage of large or dangerous areas  
- Relays over hills and floods where cars cannot go  
- Temporary **aerial backbone** for rescuers’ SPAN/MANET on the ground  
- Flexible altitude to improve line-of-sight  

**Disadvantages:** flight time; weather; regulation; cost of airframes; complex 3D routing; single GCS failure if poorly designed.

---

# 6. Comparison of Ad hoc Types

| Point | MANET | VANET | SPAN | FANET |
|---|---|---|---|---|
| Nodes | Laptops, phones, sensors | Vehicles + RSU | Smartphones | Drones / UAVs |
| Mobility | Medium–high | Very high (2D roads) | High (people) | High **3D** |
| Power | Battery-critical | Vehicle power | Battery-critical | Flight-time critical |
| Typical use | Emergency, military, temp net | Road safety, ITS | Peer phone mesh | Aerial coverage, SAR |
| Infrastructure | Optional gateway | Optional RSU | Optional 4G gateway | Optional GCS |
| Latency need | App-dependent | **Safety-critical** | Message apps | Video + control |

### Shared properties (conclusion sentence)

All four are **wireless**, largely **decentralised**, need **dynamic routing**, and must treat **security** as a first-class problem because the radio medium is open.

## 6.1 When to choose which (application mapping)

| Situation | Best-fit type | Why |
|---|---|---|
| Rescue team on foot, no towers | **MANET / SPAN** | Handhelds; multi-hop |
| Highway collision warning | **VANET** | Cars already have power + GPS |
| Stadium SMS when 4G is jammed | **SPAN** | Phones already in pockets |
| Search a flooded valley from air | **FANET** | 3D coverage, flying relays |
| Office of 200 desktops | **Not ad hoc** | Use infrastructure LAN (Units 1–2) |

**Exam warning:** Ad hoc is **not** “better Wi-Fi”. It is for **no infrastructure / high mobility**. A college lab should still use a **switch and AP**.

## 6.2 Why wired routing protocols (RIP/OSPF style) struggle here

Wired protocols assume **links stay up** for minutes or hours and that a router has **stable neighbours**. In ad hoc nets a neighbour may vanish in **seconds**. Flooding full topology too often **wastes battery and radio**. Hence **on-demand** routing (find a path when you send) is popular in MANET textbooks.

---

# 7. Summary Cheat Sheet

| Term | Remember |
|---|---|
| Ad hoc | No fixed infrastructure; spontaneous wireless net |
| MANET | Mobile nodes; each can route; AODV/DSR names |
| VANET | Vehicles; V2V / V2I / V2X; RSU; safety |
| SPAN | Smartphone peers; Wi-Fi Direct / Bluetooth; disaster SMS-like |
| FANET | Flying UAV mesh; 3D; GCS |
| vs Wi-Fi AP | AP is infrastructure; ad hoc is peer mesh |

---

# 8. Exam Practice Questions

## Short

1. What is an ad hoc network?  
2. Infrastructure vs ad hoc (four points).  
3. Define MANET. List two applications.  
4. Expand VANET. What is V2V and V2I?  
5. What is SPAN? When is it useful?  
6. What is FANET? List two challenges.  
7. Any three challenges common to all ad hoc nets.  
8. Why traditional wired routing fails in MANET.

## Long

1. Explain MANET: characteristics, applications, routing idea, challenges.  
2. VANET architecture with V2V and V2I diagrams and safety applications.  
3. Compare MANET, VANET, SPAN and FANET.  
4. Write notes on SPAN and FANET with real-world uses.  
5. “After a cyclone, cell towers are down.” How could MANET/SPAN/FANET help? (reasoned essay)

---

**Prev:** [Unit 3](./Unit3-Network-Layers-and-Protocols.md) · **Next:** [Unit 5](./Unit5-Network-Security.md)
