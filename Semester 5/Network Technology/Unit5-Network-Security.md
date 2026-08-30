# Unit 5: Network Security — Introductory Concepts and Terminologies

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner–Intermediate  
**Study load:** ~8–10 printed pages · each major topic is a 2–3 page explanation  

---

## Table of Contents

1. [Why Network Security? Threats and Need](#1-why-network-security-threats-and-need) *(~2 pages)*
2. [Security Goals and Basic Terminologies](#2-security-goals-and-basic-terminologies) *(~2 pages)*
3. [Various Types of Security](#3-various-types-of-security) *(~2–3 pages)*
4. [Security with Certificates](#4-security-with-certificates) *(~2–3 pages)*
5. [Firewalls](#5-firewalls) *(~2–3 pages)*
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Explain why networks need security and name common threats  
- State the CIA triad and related terms (authentication, encryption, …)  
- Describe types of security (physical, network, host, application, …)  
- Explain digital certificates, CA and HTTPS trust  
- Explain firewall types, placement, uses and limits  

---

# 1. Why Network Security? Threats and Need

## 1.1 What is network security?

**Network security** is the set of policies, tools and practices that **protect** the confidentiality, integrity and availability of data and systems as information **travels across** or **is accessed through** a network.

It is not only “antivirus”. It includes firewalls, encryption, passwords, certificates, user training and physical locks on the server room.

> **Exam definition:** Network security is the process of protecting data, devices and resources on a computer network from unauthorised access, misuse, modification or denial of service.

## 1.2 Why networks are easy to attack

- Data travels on **shared** cables and **open** radio (Wi-Fi).  
- The **Internet** connects you to millions of unknown machines.  
- Users click phishing links and reuse passwords.  
- Software always has **bugs** (vulnerabilities).  
- Insider employees may leak data accidentally or on purpose.

A standalone PC in a locked room is simpler to protect than a college with 2000 Wi-Fi users.

## 1.3 Common threats (learn with one-line meaning)

| Threat | Meaning | Simple example |
|---|---|---|
| **Eavesdropping / sniffing** | Reading others’ traffic | Catching HTTP passwords on open Wi-Fi |
| **Spoofing** | Faking identity (IP, MAC, email) | Fake bank website |
| **MITM** | Man-in-the-middle intercepts and maybe changes data | Fake Wi-Fi hotspot |
| **Malware** | Virus, worm, trojan, ransomware | Email attachment encrypts files |
| **DoS / DDoS** | Flood a service so nobody can use it | Website goes down during an attack |
| **Phishing** | Trick humans into giving secrets | Fake “reset password” mail |
| **Unauthorised access** | Login without permission | Stolen password |
| **Replay** | Re-send a captured valid message | Repeat a payment request |
| **SQL injection / web attacks** | Abuse of applications | Extra topic; app security |
| **Insider threat** | Abuse by authorised user | Copying student database to USB |

## 1.4 What we are trying to protect

- Student / customer **personal data**  
- Passwords and **session cookies**  
- Exam servers and **availability** of ERP  
- Organisation **reputation** and legal duty (privacy laws)  
- **Banking** and payment traffic  

## 1.5 Security is a balance

Perfect security that nobody can use is useless. Good security is:

**Usable + reasonably strong + monitored + updated.**

A firewall with a password of `1234` fails. An HTTPS site with an expired certificate also fails user trust.

## 1.6 Attack sources (where threats come from)

| Source | Example |
|---|---|
| **External** | Scanner on the Internet, DDoS botnet |
| **Internal** | Infected student laptop on LAN |
| **Physical** | Someone plugging a rogue AP |
| **Supply chain** | Malicious USB “gift” |
| **Social** | Phone call pretending to be IT support |

Exams like the line: “The weakest link is often the **user**, not the router.”

## 1.7 Security services vs mechanisms (short)

**Service** = what you want (secrecy, authenticity).  
**Mechanism** = how you get it (AES encryption, password, firewall rule).

CIA are **services**. TLS, firewalls and CCTV are **mechanisms**.

---

# 2. Security Goals and Basic Terminologies

## 2.1 CIA triad (must write in every intro answer)

| Goal | Meaning | Attack that breaks it | Typical control |
|---|---|---|---|
| **Confidentiality** | Only authorised people can **read** | Sniffing, stolen laptop | Encryption, access control |
| **Integrity** | Data is not **changed** unnoticed | MITM altering a marksheet | Hashing, signatures, checksums |
| **Availability** | Systems work **when needed** | DDoS, ransomware, cut fibre | Backups, redundant links, DDoS protection |

Memory: **CIA** = Confidentiality, Integrity, Availability.

## 2.2 Extra goals (AAA and friends)

| Term | Meaning |
|---|---|
| **Authentication** | Prove **who you are** (password, OTP, biometrics, certificate) |
| **Authorisation** | Prove **what you may do** (student cannot edit marks) |
| **Accounting / Auditing** | **Log** who did what, when |
| **Non-repudiation** | You cannot deny sending a signed message |
| **Privacy** | Personal data is used only as allowed |

AAA = Authentication, Authorisation, Accounting.

## 2.3 Cryptography terms (introductory)

| Term | Meaning |
|---|---|
| **Plaintext** | Readable original data |
| **Ciphertext** | Scrambled output of encryption |
| **Encryption** | Plaintext → ciphertext using a **key** |
| **Decryption** | Reverse, with the correct key |
| **Key** | Secret (or key pair) that controls the cipher |
| **Symmetric crypto** | **Same** key to lock and unlock (fast; AES) |
| **Asymmetric crypto** | **Public** key encrypts / verifies; **private** key decrypts / signs (RSA, ECC) |
| **Hash** | One-way fingerprint (SHA-256); used for integrity and password storage |
| **Digital signature** | Hash of message encrypted with sender’s **private** key |

**How HTTPS uses both:** asymmetric crypto to authenticate the server and agree a session key; then **symmetric** crypto for the bulk of the page (faster).

## 2.4 Vulnerability, threat, attack, risk

| Word | Meaning |
|---|---|
| **Vulnerability** | Weakness (unpatched software, default password) |
| **Threat** | Potential danger (hacker, fire, insider) |
| **Attack** | Actual attempt to exploit a weakness |
| **Risk** | Chance × impact |
| **Policy** | Written rules (password length, USB banned) |
| **Control / countermeasure** | Firewall rule, training, backup |

## 2.5 Password and access basics (practical)

- Unique passwords; password **manager**; **MFA** (OTP)  
- Least privilege: give only needed rights  
- Disable unused accounts (passed-out students)  
- Update OS and firmware  

These are “operational security” as much as technology.

## 2.6 Hash vs encryption (students mix these)

| Encryption | Hashing |
|---|---|
| Reversible with a key | One-way (no “decrypt”) |
| Goal: secrecy | Goal: integrity / store passwords |
| AES, RSA | SHA-256, SHA-3 |

If the question is “how do we check a file was not changed?”, answer **hash**. If “how do we hide a message on the wire?”, answer **encryption**.

## 2.7 Identification vs authentication vs authorisation (three lines)

1. **Identification:** “I claim I am `student123`.”  
2. **Authentication:** “Here is my password/OTP — the system believes me.”  
3. **Authorisation:** “As a student I may view marks, not edit them.”

Skipping step 2 (trusting a typed name only) is a classic failure.

---

# 3. Various Types of Security

Security is **layered**. One lock is not enough. Exams ask you to **classify** types and give examples.

## 3.1 Physical security

Protects **buildings and hardware**.

Examples: locks, CCTV, visitor badges, server-room access, fire suppression, preventing someone from plugging a rogue laptop into a switch.

Without physical security, an attacker can steal a disk or reset a router.

## 3.2 Network security

Protects **traffic and the perimeter**.

Examples: **firewall**, VPN, IDS/IPS, network segmentation (VLANs), secure Wi-Fi (**WPA3**), disabling unused ports, switch port security.

This is the heart of this unit, together with certificates and firewalls.

## 3.3 Host / endpoint security

Protects **each PC, phone, server**.

Examples: antivirus / EDR, host firewall, patching, disk encryption, disabling USB boot.

A perfect perimeter fails if a student’s laptop is already infected.

## 3.4 Application security

Protects **software** (web ERP, mobile app).

Examples: input validation, secure session cookies, HTTPS only, least-privilege database accounts.

## 3.5 Data security

Protects **information** itself, at rest and in transit.

Examples: encrypt database backups, HTTPS, classify data (public / internal / confidential), proper disposal of old hard disks.

## 3.6 Operational / human security

Protects against **process and people** failures.

Examples: security policy, awareness training (“don’t open unknown zip files”), incident response plan, background checks for admins.

Most breaches involve a human click.

## 3.7 Wireless security

Wi-Fi is radio: anyone nearby can try to join.

Examples: WPA2/WPA3-Enterprise in college; no open SSID for exams; guest network isolated from servers; disable WPS if weak.

## 3.8 Cloud security (short extra)

If ERP is hosted on the cloud: identity management, encrypted connections, correct sharing settings. Same CIA goals, different location.

## 3.9 Summary table of types

| Type | Focus | Example control |
|---|---|---|
| Physical | Premises, hardware | Locked rack |
| Network | Packets, perimeter | Firewall, VPN |
| Host | One device | Antivirus, patches |
| Application | Software logic | Secure coding |
| Data | Stored/transmitted info | Encryption |
| Operational | People and process | Training, policy |
| Wireless | Radio LAN | WPA3 |
| Cloud | Rented infrastructure | IAM, HTTPS |

## 3.10 Types of controls (another classification)

| Class | When it acts | Example |
|---|---|---|
| **Preventive** | Stops incident | Firewall deny, strong password |
| **Detective** | Notices incident | Logs, IDS alert |
| **Corrective** | Recovers | Restore backup, isolate PC |
| **Deterrent** | Discourages | Warning banner, CCTV visible |

Good design uses **defence in depth**: many layers so one failure is not total failure.

## 3.11 Types of cryptography (tied to “types of security”)

| Kind | Keys | Use |
|---|---|---|
| Symmetric | One shared secret | Fast bulk data (VPN tunnel traffic) |
| Asymmetric | Public + private | Certificates, key exchange, signatures |
| Hash | No decryption | Integrity, password hashes |

## 3.12 VPN as a network-security tool (short)

A **VPN** encrypts traffic between a remote user and the organisation (or between two sites). It supports **confidentiality** and can support **authentication**. It does **not** replace a firewall: it is a **secure path**, while the firewall is a **policy gate**. Together they are common in intranet remote access (Unit 2).

## 3.13 Wireless security checklist (college Wi-Fi)

1. Use **WPA2 or WPA3**; never open exam Wi-Fi  
2. Separate **guest** SSID (Internet only) from **staff** SSID  
3. Prefer **802.1X** (college ID login) over a single shared password  
4. Change default AP admin passwords  
5. Place APs so rogue “free campus Wi-Fi” APs are noticed  

Open Wi-Fi + HTTP passwords = textbook **eavesdropping**.

---

# 4. Security with Certificates

## 4.1 The problem certificates solve

When you visit `https://bank.example.com`, two questions matter:

1. Is the data **encrypted** so a café Wi-Fi spy cannot read it?  
2. Are you really talking to **that bank**, not a criminal laptop?

Encryption without identity is dangerous: you might encrypt beautifully **to the attacker**. **Digital certificates** bind a **name** (the website) to a **public key**, and a trusted **Certificate Authority (CA)** **signs** that binding.

## 4.2 What is a digital certificate?

A **digital certificate** is an electronic document (commonly **X.509**) that contains:

| Field | Meaning |
|---|---|
| **Subject** | Who it belongs to (e.g. `www.college.edu`) |
| **Public key** | The subject’s public key |
| **Issuer** | The CA that signed it |
| **Validity** | Not-before and not-after dates |
| **Serial number** | Unique ID at that CA |
| **Signature** | CA’s digital signature over the contents |
| **Key usage** | What the key is allowed to do |

> **Exam definition:** A digital certificate is a digitally signed document that binds a public key to an identity and is issued by a trusted Certificate Authority.

## 4.3 Certificate Authority (CA) and PKI

**CA** = trusted organisation that **verifies** identity (at some level) and **issues** certificates.

**PKI (Public Key Infrastructure)** = CAs, certificates, policies, and **revocation** (CRL / OCSP) so stolen certificates can be cancelled.

Your browser and OS ship with a list of **trusted root CAs**. If a certificate chains up to a trusted root, the browser accepts it (unless expired, revoked, or name mismatch).

## 4.4 How HTTPS uses certificates (step-by-step)

```
Browser                         Web server
   |                                 |
   |  1. TCP connect to port 443     |
   |  2. TLS handshake starts        |
   |<---- 3. Server certificate -----|
   |  4. Check: CA? dates? name?     |
   |  5. Agree session keys          |
   |======== encrypted HTTP =========|
```

1. Client connects to port **443**.  
2. Server sends its **certificate** (and chain).  
3. Browser checks:  
   - Signed by a **trusted CA**?  
   - **Not expired** / not used too early?  
   - **Domain name** matches the URL?  
   - **Not revoked** (when checked)?  
4. Browser uses the **public key** in the certificate as part of key agreement (modern TLS uses ECDHE; older stories said “encrypt the session key with the public key” — both ideas show *asymmetric crypto starts the session*).  
5. Further HTTP is **encrypted** with fast symmetric keys.  
6. User may see a padlock; warnings appear if the check fails.

## 4.5 Self-signed certificates

A **self-signed** certificate is signed by **itself**, not by a public CA. Useful in a **lab**. Browsers show a warning on the public Internet because **anyone** can self-sign the name `bank.com`.

## 4.6 Client certificates (optional extra)

Servers can also demand a **client certificate** (rare for public websites; used in some VPNs and government portals). Same idea: prove the **user/device** identity.

## 4.7 Benefits of certificate-based security

- **Confidentiality** of the session  
- **Integrity** of the bytes  
- **Authentication** of the server (and optionally client)  
- Users do not have to phone the bank to ask for a raw public key  

## 4.8 Limitations

- Users click through warnings (human failure)  
- Stolen private key + not-yet-revoked cert is dangerous  
- Fake CAs or compromised CAs are catastrophic (rare)  
- Certificates do not stop a **phishing** site that has its **own** valid cert for `bankk.com` (look-alike name)

**Always check the spelling of the domain**, not only the padlock.

## 4.9 Types of certificates you may hear about

| Type | Who is checked | Typical use |
|---|---|---|
| **DV** (Domain Validation) | Control of the domain | Most websites |
| **OV** (Organisation Validation) | Company identity too | Corporate sites |
| **EV** (Extended Validation) | Stricter checks | Some banks (UI hints have changed over years) |
| **Wildcard** | `*.college.edu` | Many hostnames, one cert |
| **Code signing** | Software publisher | OS warns if unsigned apps |

For this course, **DV + HTTPS** is enough; others are extra marks.

## 4.10 What a browser warning means (practical)

| Warning | Likely cause | Student action |
|---|---|---|
| Certificate expired | Server admin forgot renewal | Do not enter passwords; tell admin |
| Name mismatch | Cert is for another hostname | Check URL |
| Unknown CA / self-signed | Lab server or attacker | Lab: teacher may ask you to proceed; public net: **stop** |
| Revoked | Key compromised | Stop |

---

# 5. Firewalls

## 5.1 Definition and idea

A **firewall** is a security system — hardware, software, or both — that **monitors and filters** incoming and outgoing **network traffic** according to a **rule set**, allowing or blocking packets/connections.

```
   Untrusted Internet  ----  [ FIREWALL ]  ----  Trusted LAN
                              allow / deny
                              log
```

> **Exam definition:** A firewall is a network security device or software that sits between networks and permits or denies traffic based on predetermined security rules.

It is a **checkpoint**, not a full antivirus and not a complete IDS (though next-gen boxes combine features).

## 5.2 What firewalls can do

- Allow/deny by **IP address, port, protocol** (TCP/UDP)  
- Block dangerous services (e.g. Telnet from Internet)  
- Hide internal IPs (**NAT** often on the same box)  
- **Log** connection attempts for audit  
- Advanced: inspect HTTP, block malware URLs, control apps (WhatsApp vs banking)

## 5.3 Types of firewalls

### Packet-filtering firewall

Looks at **headers only**: source/dest IP, port, protocol, some flags.

**+** Fast, cheap, simple  
**−** No deep understanding of “is this part of a real web session?”; cannot easily stop application attacks  

### Stateful inspection firewall

Remembers **connection state**. If you started a TCP session out to port 443, related return packets are allowed. Random incoming SYN to your PC can be denied.

**+** Smarter than simple filters; standard in routers  
**−** Still limited against encrypted malware and web bugs  

### Proxy / application gateway

The firewall **terminates** the client connection and opens a **new** one to the server (HTTP proxy). It can cache, authenticate users, and filter URLs.

**+** User-level control, content checks  
**−** Slower; must support each application  

### Next-Generation Firewall (NGFW)

Adds **application awareness**, intrusion prevention, threat intelligence. Mention as “modern enterprise firewall”.

### Host-based vs network-based

| Host-based | Network-based |
|---|---|
| Software on **one** PC (Windows Defender Firewall) | Appliance / router at the **boundary** |
| Protects that endpoint even on a café network | Protects the whole office LAN |
| User might disable it | Centrally managed |

Good practice: **both** (defence in depth).

## 5.4 Placement examples

1. **Perimeter:** Internet ↔ college LAN  
2. **DMZ:** public web server in a middle zone; database stays internal  
3. **Internal:** student Wi-Fi VLAN cannot reach exam VLAN  
4. **Host:** laptop firewall in addition to the perimeter  

```
Internet -- Border FW -- [DMZ: web] 
                |
            Internal FW -- [LAN: PCs, DB]
```

## 5.5 Sample rules (teaching only)

| Rule | Action | Meaning |
|---|---|---|
| LAN → Internet TCP 443 | Allow | HTTPS browsing |
| Internet → LAN TCP 23 | Deny | No Telnet from outside |
| Internet → DMZ TCP 443 | Allow | Public website |
| Internet → LAN any | Deny | Default deny inbound |

**Default deny** (block unless allowed) is safer than default allow.

## 5.6 Advantages

- Central control of traffic  
- Reduces exposure of internal hosts  
- Logging for incidents  
- NAT hides internal addressing  
- Can enforce policy (no peer-to-peer, etc.)

## 5.7 Limitations (must mention in long answers)

- **Misconfiguration** is common (“allow any any”)  
- Does not stop **encrypted** bad traffic if it only sees TLS  
- **Insiders** already inside the LAN  
- **Phishing** on allowed HTTPS  
- Needs **updates** and monitoring  
- Not a substitute for patching and backups  

## 5.8 Firewall vs antivirus vs certificate (exam trap)

| Tool | Job |
|---|---|
| **Firewall** | Filter **network** flows |
| **Antivirus** | Detect **malicious files/behaviour** on a host |
| **Certificate / TLS** | **Encrypt** and **authenticate** a channel |

You need all three in a real organisation.

## 5.9 Firewall vs IDS vs IPS (extra comparison)

| Tool | Behaviour |
|---|---|
| **Firewall** | Allow/deny by policy (door) |
| **IDS** | Intrusion **Detection**: **alerts** (CCTV) |
| **IPS** | Intrusion **Prevention**: **blocks** suspicious patterns inline |

NGFW often includes IPS features. If the paper only says firewall, do not spend the whole answer on IDS.

## 5.10 DMZ in one paragraph

A **DMZ (Demilitarised Zone)** is a **semi-trusted** network segment for servers that **must** be reachable from the Internet (college website). The **database** stays on a more private LAN. If the website is hacked, the firewall still stands between the attacker and student records. Draw two firewalls or one firewall with three interfaces: WAN, DMZ, LAN.

## 5.11 Best practices (conclusion list)

1. Default **deny** inbound from Internet  
2. Allow only needed ports (443, maybe 22 from admin IPs)  
3. Separate student / staff / server **VLANs**  
4. Combine perimeter firewall + **host** firewall  
5. Read **logs**; unused rules rot  
6. Pair with **TLS**, **patches**, **backups**, **user training**

---

# 6. Summary Cheat Sheet

| Topic | Key |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| AuthN / AuthZ | Who you are / what you may do |
| Threats | Sniffing, spoofing, MITM, malware, phishing, DoS |
| Types | Physical, network, host, app, data, operational, wireless |
| Certificate | Binds identity + public key; CA signed |
| HTTPS | HTTP + TLS + cert check on 443 |
| PKI | CAs, certs, revocation |
| Firewall | Rule-based traffic filter |
| Packet filter | Headers only |
| Stateful | Tracks sessions |
| Proxy | Application middlebox |
| Host FW | On the PC; Network FW at the edge |

---

# 7. Exam Practice Questions

## Short

1. Define network security.  
2. Explain CIA triad with one example each.  
3. Authentication vs authorisation.  
4. List any four types of security.  
5. What is a digital certificate?  
6. Role of a Certificate Authority.  
7. Define firewall. Packet filter vs stateful.  
8. Firewall vs antivirus (two points).  
9. What is a self-signed certificate?  
10. Name four common network threats.

## Long

1. Explain various types of security with examples.  
2. Security with certificates: how HTTPS builds trust. Draw handshake outline.  
3. Firewalls: working, types, placement, advantages, limitations.  
4. Discuss common threats and map each to a countermeasure (encryption, firewall, training, …).  
5. “Padlock in the browser means the site is safe.” Discuss (certificates vs phishing).

---

**Prev:** [Unit 4](./Unit4-Introduction-to-Adhoc-Network.md) · **Assignments:** [Home-Assignments.md](./Home-Assignments.md)
