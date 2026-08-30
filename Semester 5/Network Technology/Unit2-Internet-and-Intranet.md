# Unit 2: Internet and Intranet

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner  
**Study load:** ~8–10 printed pages · each major topic is a 2–3 page explanation  

---

## Table of Contents

1. [Internet — Concepts, Working and Architecture](#1-internet--concepts-working-and-architecture) *(~2–3 pages)*
2. [Intranet — Concepts, Working and Architecture](#2-intranet--concepts-working-and-architecture) *(~2–3 pages)*
3. [Network Devices](#3-network-devices) *(~2–3 pages)*
4. [Types of Cables](#4-types-of-cables) *(~2 pages)*
5. [Troubleshooting with Devices and Topologies (CO2)](#5-troubleshooting-with-devices-and-topologies-co2)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Explain the concept, working and architecture of the Internet  
- Explain the concept, working and architecture of an Intranet  
- Identify Hub, Modem, Switch, Router, Gateway and Access Point  
- Compare coaxial, UTP and fibre-optic cables  
- Relate devices and cables to topology troubleshooting (CO2)  

---

# 1. Internet — Concepts, Working and Architecture

## 1.1 Concept of the Internet

The **Internet** is a worldwide system of **interconnected computer networks** that use a common set of protocols, mainly **TCP/IP**, to exchange information.

It is not one computer and not one company. It is **a network of networks**: home LANs, college LANs, company networks, ISP networks and backbone networks all join together.

> **Exam definition:** The Internet is a global public network of networks that communicate using the TCP/IP protocol suite.

**Key properties**

1. **Global** — a user in India can reach a server in the USA  
2. **Packet-switched** — data is cut into packets that may take different paths  
3. **Open standards** — HTTP, DNS, IP are published rules, not secret vendor languages  
4. **No single owner** — ISPs, governments and organisations cooperate (peering)  
5. **Always on (in principle)** — designed to survive failure of some links  

**Services people actually use on the Internet**

| Service | Protocol idea | User experience |
|---|---|---|
| World Wide Web | HTTP / HTTPS | Browser pages |
| Email | SMTP, POP, IMAP | Send / receive mail |
| File transfer | FTP / HTTP download | Get a PDF or installer |
| Name lookup | DNS | Type a name, not an IP |
| Remote login | SSH (Telnet historically) | Administer a server |

## 1.2 How the Internet works (step-by-step)

Take a simple action: you type `www.example.com` in a browser.

1. **Application:** Browser prepares an HTTP/HTTPS request.  
2. **DNS:** Your PC asks a DNS server, “What is the IP of www.example.com?” DNS replies with an address such as `93.184.216.34`.  
3. **Local network:** The PC sends packets to the **default gateway** (home/office router).  
4. **Access:** The router/modem puts traffic onto the **ISP** link (fibre, broadband, 4G/5G).  
5. **Routing:** ISP routers forward packets hop by hop toward the destination network. Each router looks at the **destination IP** and chooses a next hop.  
6. **Server:** The web server accepts the request and sends response packets (the page, images, scripts).  
7. **Return path:** Packets travel back (not always the same path). Your PC **reassembles** them into a page.

```
PC → Home/Office Router → Access ISP → Regional / backbone routers
                                              ↓
                                         Web server
                                              ↓
PC ← ……………… response packets ……………… ←
```

You do not need to know every hop. **IP** and **routing** hide that complexity. That is the power of Internet architecture.

## 1.3 Packet switching (why the Internet is robust)

Older telephone networks used **circuit switching**: a dedicated path for the whole call. The Internet uses **packet switching**:

- A message is split into packets.  
- Each packet has a header (source IP, destination IP, etc.).  
- Packets of the same file **may** travel different routes if a link is busy or down.  
- The destination rebuilds the message (TCP puts segments in order).

**Benefits:** many users share the same cables; if one router fails, another path can be used.  
**Cost:** variable delay; packets can arrive out of order (TCP fixes this).

## 1.4 Internet architecture (layers of providers)

Think of the Internet as **tiers** of organisations, not as OSI layers here.

| Level | Who | Role |
|---|---|---|
| **End users / organisations** | Homes, colleges, offices | Create and consume data |
| **Access ISP** | Local broadband / mobile operator | Connects you to the rest of the Internet |
| **Regional / Tier-2 networks** | Larger ISPs | Aggregate many access customers |
| **Backbone / Tier-1** | Global carriers | Very high-speed long-distance fibre |
| **Content / cloud / CDN** | Google, Netflix, college website host | Store and deliver pages and video |
| **IXP (Internet Exchange)** | Neutral meeting point | ISPs exchange traffic locally (faster, cheaper) |

```
[User LAN] -- [Access ISP] -- [Tier-2] -- [Tier-1 backbone] -- [Other ISP] -- [Server LAN]
                    \              /
                     \   IXP     /
```

### Architecture ideas students should write

- **Client–server:** browser is client; website is server.  
- **End-to-end:** intelligence is mostly in hosts; the network mainly forwards packets.  
- **Peering:** two ISPs agree to exchange traffic.  
- **DNS hierarchy:** root → TLD (`.com`) → authoritative server for the domain.  
- **IP addressing:** every public host needs a unique public IP (or shares one via NAT).

## 1.5 NAT — why home IPs look like 192.168.x.x

Most home PCs have a **private** IP. The router does **Network Address Translation (NAT)**: many internal PCs share **one public IP** on the Internet. This saves IPv4 addresses and hides internal hosts. Mention NAT when asked “how does a home network reach the Internet?”

## 1.6 Requirements to use the Internet

1. A device (PC/phone)  
2. A physical or wireless link to an ISP (modem/ONT/4G)  
3. IP configuration (often automatic via **DHCP**)  
4. DNS addresses  
5. Browser or other client software  

## 1.7 DHCP — how a PC gets an address automatically

**DHCP** (Dynamic Host Configuration Protocol) is how most homes and labs avoid typing IP settings by hand.

1. PC boots and broadcasts: “I need an IP.”  
2. DHCP server (often inside the home router) offers an address, mask, gateway and DNS.  
3. PC requests that offer; server acknowledges.  
4. The lease lasts a limited time and can be renewed.

If DHCP fails, a Windows PC may show an **APIPA** address (`169.254.x.x`) — it can talk only on the local link, **not** to the Internet. That is a useful troubleshooting clue.

## 1.8 Client–server vs peer-to-peer on the Internet

| Model | Idea | Example |
|---|---|---|
| **Client–server** | Many clients request a service from a server | Web, email, DNS |
| **Peer-to-peer (P2P)** | Hosts share roles | Some file-sharing / calling apps |

The architecture of the Internet **supports both**. Exams usually expect **client–server** for web and mail.

## 1.9 Advantages and issues of the Internet (exam list)

**Advantages:** worldwide information; e-commerce; distance education; cloud backup; communication at low cost.

**Issues:** security attacks; fake news / unreliable sites; privacy; dependence on ISP and electricity; unequal access (digital divide).

---

# 2. Intranet — Concepts, Working and Architecture

## 2.1 Concept of Intranet

An **Intranet** is a **private** network that uses **Internet technologies** (IP, HTTP, browsers, email) for people **inside one organisation**.

It looks like “a small Internet” that outsiders cannot freely enter.

> **Exam definition:** An Intranet is a private organisational network that uses TCP/IP and web technologies to share information and services among authorised users.

**Examples**

- College ERP / attendance / notices (only on campus or via VPN)  
- Company HR portal, leave application, internal wiki  
- Hospital internal patient-record system  
- Factory shop-floor terminals talking to an internal server  

## 2.2 How an Intranet works

1. Employee opens a browser and goes to an **internal URL** (or uses a desktop app that uses IP).  
2. The PC is on the organisation **LAN/WLAN** (or connected by **VPN** from home).  
3. **Authentication** proves identity (username/password, ID card, OTP).  
4. Internal **servers** provide web, file, mail, database.  
5. A **firewall** decides what may go out to the real Internet and what may come in.  
6. Policies control printing, USB, and which websites are allowed.

Remote staff: the Internet is only a **transport**. A **VPN** builds an encrypted tunnel so the laptop behaves as if it were on the office LAN.

```
[Home laptop] ==== Internet (VPN tunnel) ==== [Office firewall] — [Intranet servers]
```

## 2.3 Intranet architecture (typical campus / office)

```
                    +------------------+
                    |   Core switch    |
                    +--------+---------+
           +-----------------+------------------+
           |                 |                  |
     Access switch     Access switch      Server switch
      (labs)            (offices)         (data room)
           |                 |                  |
        PCs / APs         PCs              Web, file, mail,
                                           database, AD
                                                |
                                         Firewall / Router
                                                |
                                            Internet
```

| Component | Purpose |
|---|---|
| **Access switches** | Connect end PCs and APs (star topology) |
| **Core / distribution switches** | Fast backbone between floors/buildings |
| **Servers** | Web, file, mail, ERP, database |
| **Directory (e.g. Active Directory)** | Users, groups, login policy |
| **Firewall** | Filter Internet and sometimes internal zones |
| **Router / gateway** | Path to ISP / other campuses |
| **APs** | Wireless access to the same intranet |
| **Cabling** | UTP to desks; fibre between buildings |

Large organisations split the intranet into **zones**: student VLAN, staff VLAN, server VLAN, guest Wi-Fi. A guest should reach the Internet but **not** the exam server.

## 2.4 Internet vs Intranet vs Extranet

| Feature | Internet | Intranet | Extranet |
|---|---|---|---|
| Users | Public | Employees / students of one org | Selected partners |
| Access | Open (plus site logins) | Closed | Semi-closed |
| Example | Wikipedia | Internal HR site | Vendor order portal |
| Security focus | Wide attacks | Internal data leak + perimeter | Partner identity |

## 2.5 Advantages and limitations of Intranet

**Advantages:** faster internal communication; one place for notices and forms; uses familiar browsers; cheaper than custom non-IP systems; easier training.

**Limitations:** needs good LAN design; if the core switch or server fails, work stops; must still be secured (insiders can leak data); remote access needs VPN and policy.

## 2.6 Working comparison (one paragraph for exams)

The **Internet** connects independent networks across the world using public IP routing and DNS. An **Intranet** uses the same protocols **inside** a company so staff can share web apps and files, but a firewall and login system keep outsiders out. A user may use **both** in one day: ERP on the intranet, then Google on the Internet, through the same PC.

## 2.7 Services commonly hosted on an Intranet

| Service | What staff/students do |
|---|---|
| Internal website / wiki | Read policies, notices, SOPs |
| File server / NAS | Share assignments, department folders |
| Mail server | Official email (`@college.edu`) |
| Directory (AD / LDAP) | One login for PC + Wi-Fi + ERP |
| Print server | Queue jobs to lab printers |
| ERP / LMS | Attendance, marks, Moodle-like courses |

**Design rule:** guest Wi-Fi should reach the **Internet**, not the **marks database**. That is intranet **segmentation** (VLANs + firewall).

## 2.8 VPN in one exam paragraph

**VPN (Virtual Private Network)** creates an **encrypted tunnel** over the public Internet so a home laptop behaves as if it were on the campus LAN. It is how intranet services stay **private** while staff work remotely. VPN uses the Internet as a **pipe**, not as an open door to internal servers.

---

# 3. Network Devices

Devices are the “furniture” of a network. For CO2 (troubleshooting topologies) you must know **what each device does** and **what happens if it fails**.

## 3.1 Modem

**Modem** = **Mo**dulator–**Dem**odulator.

It converts the digital signal of a computer into a form that can travel on the ISP’s medium (historically telephone analogue; today often still called “modem” for cable/DSL; fibre homes may use an **ONT**).

| Point | Detail |
|---|---|
| Role | Connect a LAN/PC to the **ISP / WAN** |
| Typical place | Between wall socket / fibre and the router |
| Failure symptom | LAN works (PCs ping each other) but **no Internet** |

Home “Wi-Fi routers” often combine **modem + router + switch + AP** in one box.

## 3.2 Hub (Layer 1)

A **hub** is a multi-port repeater. Any bit that comes in one port is **copied to all other ports**. It does not read MAC addresses.

| Point | Detail |
|---|---|
| OSI layer | Physical (Layer 1) |
| Intelligence | None (shared collision domain) |
| Bandwidth | Shared among all ports |
| Use today | Almost obsolete; replaced by switches |

**Problem:** more collisions and less security (everyone sees all frames).  
**CO2:** If an old lab still has a hub and the network is slow, **replace the hub with a switch**.

## 3.3 Switch (Layer 2)

A **switch** forwards frames using **MAC addresses**. It learns which MAC sits on which port and sends the frame **only to the needed port** (unicast). Broadcasts still go to all ports in the VLAN.

| Point | Detail |
|---|---|
| OSI layer | Data Link (Layer 2) |
| Address used | MAC (physical address) |
| Collision | Each port is usually its own collision domain |
| Place | Centre of a **star** LAN |

**Managed vs unmanaged:** unmanaged is plug-and-play; managed adds VLANs, spanning tree, port security.

## 3.4 Router (Layer 3)

A **router** forwards **packets between different networks** using **IP addresses**. It chooses the best path from a **routing table**.

| Point | Detail |
|---|---|
| OSI layer | Network (Layer 3) |
| Address used | IP |
| Place | Between LAN and Internet; between two subnets |
| Extra jobs | NAT, DHCP, firewall features (on home routers) |

Without a router (or Layer-3 switch), two different IP networks cannot talk.

## 3.5 Gateway

A **gateway** is a node that connects **two different networks or protocol worlds**. It is the “door” to another system.

- The **default gateway** on a PC is usually the **router IP** used to leave the local subnet.  
- An **application gateway / proxy** may translate or filter HTTP.  
- Historically, gateways converted between unlike protocol stacks.

In exams: “Gateway is an entry/exit point; it may also convert protocols.” A home router is often called an **Internet gateway**.

## 3.6 Access Point (AP)

An **Access Point** gives **Wi-Fi** access to a wired LAN. Wireless clients associate with the AP; the AP bridges radio frames onto Ethernet.

| Point | Detail |
|---|---|
| Role | Wireless entry to the LAN |
| Related | SSID (network name), WPA2/WPA3 password |
| Failure | Wired PCs work; Wi-Fi users cannot connect |

A home router includes a built-in AP. A campus uses many APs with a controller.

## 3.7 Comparison tables (memorise)

### Hub vs Switch

| Hub | Switch |
|---|---|
| Layer 1 | Layer 2 |
| Floods all ports always | Forwards by MAC |
| Shared bandwidth | Per-port bandwidth (usually) |
| More collisions | Fewer collisions |
| Cheap / old | Standard today |

### Switch vs Router

| Switch | Router |
|---|---|
| Same network (LAN) | Between networks |
| MAC addresses | IP addresses |
| Builds a larger LAN | Connects LANs / WAN |
| Does not (by itself) give Internet | Provides path to other nets |

### Router vs Gateway

In many campus papers they are treated as close: the router **is** the default gateway. Strictly, **router** = IP forwarding device; **gateway** = any inter-network door (may include translation).

## 3.8 Device vs topology (CO2)

| Topology | Typical centre device | If centre fails |
|---|---|---|
| Star | Switch (or hub) | Whole star down |
| Tree | Root switch | Large branches down |
| Bus | (cable, not a device) | Backbone break kills all |
| Mesh | Multiple routers | One link loss: other paths remain |

## 3.9 Other devices you may see in papers / labs

| Device | One-line role |
|---|---|
| **NIC (Network Interface Card)** | Port in the PC; has a **MAC address** |
| **Repeater** | Amplifies a weak signal on a long cable (Layer 1) |
| **Bridge** | Joins two LAN segments using MAC (older; switch is a multi-port bridge) |
| **Layer-3 switch** | Switch that can also **route** between VLANs |
| **Firewall** | Filters traffic (detail in Unit 5) |
| **Load balancer** | Spreads web requests across servers (extra) |

**NIC vs switch vs router (one sentence each):** NIC is in the **end device**; switch connects those NICs in a **LAN**; router connects **different IP networks**.

## 3.10 Where each device sits in a home network (worked picture)

```
[PCs, phones] -- Wi-Fi AP --+
                            +-- [Home router] -- [Modem/ONT] -- ISP -- Internet
[Wired PC] ---- LAN switch -+         |
                                      +-- default gateway IP for all PCs
```

Write this diagram in exams when asked “explain devices in Internet access.”

---

# 4. Types of Cables

The syllabus names three: **coaxial, UTP, fibre optic**. Wireless is not a “cable” but is the other common medium.

## 4.1 Coaxial cable

**Construction (inside → outside):**

1. Inner copper conductor  
2. Insulating dielectric  
3. Metallic braid / foil shield  
4. Outer plastic jacket  

```
  [ jacket ] [ braid shield ] [ insulation ] [ copper core ]
```

The shield reduces **EMI** (electromagnetic interference).

| Point | Detail |
|---|---|
| Use historically | 10BASE2 / 10BASE5 Ethernet **bus** |
| Use today | Cable TV, some CCTV, broadband “cable Internet” last mile |
| Connectors | BNC (old LAN), F-type (TV) |

**Advantages:** good shielding; can run longer than simple UTP in some TV plants; familiar in CATV.

**Disadvantages:** thicker and less flexible than UTP for office LAN; harder to terminate; bus Ethernet is obsolete; one cable fault affected the whole bus.

## 4.2 UTP — Unshielded Twisted Pair

**UTP** is the standard **office LAN** cable. Four **pairs** of copper wires; each pair is **twisted** so noise on one wire cancels in the other.

Connector: **RJ-45** (8 pins). Maximum horizontal run in Ethernet standards: about **100 metres** (including patch cords — design for ~90 m in walls).

| Category | Typical Ethernet use |
|---|---|
| Cat5e | 1 Gbps |
| Cat6 | 1 Gbps; 10 Gbps over shorter length |
| Cat6a | 10 Gbps up to 100 m |
| Cat7 / Cat8 | Higher speed / data centre (less common in basic papers) |

**Straight-through vs crossover:** modern switches support Auto-MDIX; older exams still mention crossover for PC-to-PC without a switch.

**Advantages:** cheap, light, easy to pull in conduits, easy to punch down, supports PoE (power over Ethernet for APs/cameras).

**Disadvantages:** ~100 m limit; unshielded types pick up EMI near heavy motors; not for very long campus backbones.

**STP** (Shielded Twisted Pair) adds foil — used in noisy industrial areas. Extra knowledge.

## 4.3 Fibre-optic cable

Data travels as **light** in a glass (or plastic) core, not as electricity.

| Type | Core idea | Typical use |
|---|---|---|
| **Multi-mode** | Wider core, LED/VCSEL, shorter reach | Buildings, campus |
| **Single-mode** | Thin core, laser, very long reach | ISP, between cities |

**Advantages:** huge bandwidth; kilometres of reach; **immune to EMI**; difficult to tap secretly (more secure); no electrical spark (some hazardous areas).

**Disadvantages:** costlier cable and transceivers; needs skilled splicing/termination; bend radius must be respected; cannot carry PoE (power is separate).

## 4.4 Cable selection table

| Scenario | Prefer | Why |
|---|---|---|
| PC to nearby switch | **UTP Cat6** | Cheap, 1 Gbps, easy |
| Two buildings 400 m apart | **Fibre** | Distance + lightning isolation |
| Cable TV plant | **Coaxial** | Existing TV infrastructure |
| Factory with motors | Fibre or STP | EMI |
| Wi-Fi AP in ceiling | UTP (often PoE) | Data + power |

## 4.5 Media vs speed vs distance (revision)

| Media | Speed (typical teaching) | Distance idea |
|---|---|---|
| UTP | 1–10 Gbps | ~100 m |
| Coaxial | Mbps–Gbps depending on plant | Hundreds of m (system-dependent) |
| Fibre | Gbps–Tbps (backbone) | km to very long haul |

## 4.6 UTP colour codes (lab / extra marks)

Ethernet uses **T568A** or **T568B** pinouts. A **straight-through** cable uses the **same** standard on both ends (PC to switch). A **crossover** used opposite standards (older PC-to-PC). For exams: “Twisted pairs reduce crosstalk; RJ-45 has 8 pins; keep the same wiring standard at both ends unless making a crossover.”

## 4.7 Fibre vs copper — when lightning and earth loops matter

Fibre carries **light**, not current, so it **electrically isolates** two buildings. Campus designers prefer fibre between blocks to avoid **ground potential** differences and to survive **lightning** better than a long copper run. Mention this if the question is “why fibre between buildings?”

## 4.8 Wireless as a medium (not a cable, but compared)

| Point | UTP | Wi-Fi |
|---|---|---|
| Mobility | None | High |
| Interference | Low indoors | Neighbour APs, microwave |
| Security | Need physical jack | Need WPA2/WPA3 |
| Speed | Often higher and more stable | Shared radio |

Cables still matter: APs are usually fed by **UTP with PoE**.

---

# 5. Troubleshooting with Devices and Topologies (CO2)

Use a **layered** mindset: physical → local IP → gateway → DNS → website.

| Symptom | Likely cause | What to check |
|---|---|---|
| One PC offline (star) | Cable, NIC, switch port | Lights on NIC; try another cable/port |
| Whole lab down | Switch power / core / uplink | Switch LEDs; uplink fibre/UTP |
| PCs ping each other, no Google | Gateway, modem, ISP, DNS | `ping` gateway; reboot modem; try `8.8.8.8` |
| Slow Wi-Fi only | AP overload, interference, distance | Move closer; check AP |
| Random disconnects | Bad patch cord, duplex mismatch | Replace cable; check speed/duplex |
| Two departments cannot talk | Router / VLAN / ACL | IP, mask, gateway, routing |
| Old hub network crawls | Collisions | Replace hub with switch |

### Configuration checklist (CO1)

On a PC: **IP address, subnet mask, default gateway, DNS**.  
Then: ping `127.0.0.1` → ping gateway → ping DNS IP → ping website name.

---

# 6. Summary Cheat Sheet

| Item | One line |
|---|---|
| Internet | Global public TCP/IP network of networks |
| Intranet | Private org network using the same technologies |
| Packet switching | Data in packets; shared links; alternate paths |
| Modem | Connects to ISP; modulation |
| Hub | Dumb repeater; all ports |
| Switch | MAC forwarding; star centre |
| Router | IP routing between networks |
| Gateway | Door to another network / protocol |
| AP | Wi-Fi access |
| UTP | Twisted pair + RJ-45; ~100 m |
| Fibre | Light; long distance; no EMI |
| Coaxial | Shielded copper; TV / legacy bus |

---

# 7. Exam Practice Questions

## Short

1. Define Internet. How does DNS help a user?  
2. Define Intranet. Give two examples.  
3. Hub vs Switch (four points).  
4. Switch vs Router (four points).  
5. What is a Gateway? What is an Access Point?  
6. UTP vs Fibre (four points).  
7. Why is coaxial cable shielded?  
8. What is packet switching?

## Long

1. Explain working and architecture of the Internet with a diagram.  
2. Explain Intranet architecture for a college, with devices and security placement.  
3. Write notes on Hub, Switch, Router, Modem, Gateway and Access Point.  
4. Types of cables: construction, advantages, disadvantages, applications.  
5. **(CO2)** “Lab PCs ping each other but cannot open Google.” Explain possible causes and how you would troubleshoot using devices you know.

---

**Prev:** [Unit 1](./Unit1-Introduction-to-Network.md) · **Next:** [Unit 3](./Unit3-Network-Layers-and-Protocols.md)
