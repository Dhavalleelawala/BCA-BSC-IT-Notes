# Unit 5: Network Security — Introductory Concepts and Terminologies

**Course:** Network Technology (006301509) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner–Intermediate  

---

## Table of Contents

1. [Why Network Security?](#1-why-network-security)
2. [Security Goals & Basic Terminologies](#2-security-goals--basic-terminologies)
3. [Various Types of Security](#3-various-types-of-security)
4. [Security with Certificates](#4-security-with-certificates)
5. [Firewalls](#5-firewalls)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- State CIA triad and basic security terms  
- Describe types of security (network, host, app, physical…)  
- Explain digital certificates and HTTPS trust  
- Explain firewall types and placement  

---

# 1. Why Network Security?

Networks face threats because data travels over shared/public media.

### Common threats
| Threat | Meaning |
|---|---|
| Eavesdropping | Listening to traffic |
| Spoofing | Faking identity/IP/MAC |
| MITM | Man-in-the-middle intercept/modify |
| Malware | Virus, worm, ransomware via net |
| DoS / DDoS | Overwhelm service |
| Phishing | Fake sites/mail to steal credentials |
| Unauthorized access | Intrusion into systems |

### Security is needed for
- Confidential business/student data  
- Online banking & passwords  
- Privacy  
- Service availability  

---

# 2. Security Goals & Basic Terminologies

### CIA Triad
| Goal | Meaning |
|---|---|
| **Confidentiality** | Only authorized can read |
| **Integrity** | Data not altered unnoticed |
| **Availability** | Systems usable when needed |

### Extra goals
- **Authentication** — verify identity  
- **Authorization** — verify permissions  
- **Non-repudiation** — cannot deny an action  
- **Accounting / Auditing** — log who did what  

### Useful terms
| Term | Meaning |
|---|---|
| Encryption | Scramble data with key |
| Decryption | Restore readable data |
| Plaintext / Ciphertext | Original / encrypted form |
| Hashing | Fixed fingerprint (integrity check) |
| Vulnerability | Weakness |
| Attack | Exploit of weakness |
| Policy | Rules for acceptable use & protection |

---

# 3. Various Types of Security

Introductory classification:

| Type | Focus | Examples |
|---|---|---|
| **Physical security** | Hardware & premises | Locks, CCTV, server room access |
| **Network security** | Protect traffic & perimeter | Firewall, VPN, IDS/IPS |
| **Host / Endpoint security** | Individual devices | Antivirus, patching, host firewall |
| **Application security** | Apps & APIs | Secure coding, input validation |
| **Data security** | Stored/transmitted data | Encryption at rest/in transit |
| **Operational security** | Processes & people | Passwords policy, training |
| **Cloud security** | Cloud resources | IAM, secure configs |
| **Wireless security** | Wi-Fi | WPA2/WPA3, hide weak open SSIDs |

### Security controls (idea)
1. **Preventive** — firewall rules, strong passwords  
2. **Detective** — logs, IDS alerts  
3. **Corrective** — patch, isolate infected host  

### Cryptography (intro)
| Kind | Use |
|---|---|
| Symmetric (one shared key) | Fast bulk encryption |
| Asymmetric (public/private key) | Key exchange, signatures, certificates |
| Hash (SHA family) | Integrity |

---

# 4. Security with Certificates

## 4.1 Problem
How does your browser know `https://bank.example.com` is really that bank and not an attacker?

## 4.2 Digital certificate
A **digital certificate** is an electronic document that binds:
- Identity (domain / organization)  
- **Public key**  
- Issuer information  
- Validity period  

Usually issued by a trusted **Certificate Authority (CA)**.

### Contents (typical)
- Subject name (e.g., website CN)  
- Public key  
- Issuer (CA)  
- Valid from / to  
- Digital signature of CA  

## 4.3 How HTTPS uses certificates (simple)
1. Browser connects to server on 443  
2. Server sends its certificate  
3. Browser checks: signed by trusted CA? expired? name matches?  
4. Secure session keys established (TLS)  
5. HTTP traffic encrypted  

```
Browser --(check cert)--> Server
        <==== TLS encrypted channel ====>
```

### Benefits
- Confidentiality (encryption)  
- Integrity  
- Authentication of server (and optionally client)  

### Related terms
| Term | Meaning |
|---|---|
| CA | Certificate Authority |
| TLS/SSL | Protocols for secure channel |
| Self-signed cert | Signed by itself (OK for lab; browsers warn) |
| PKI | Public Key Infrastructure |

---

# 5. Firewalls

A **firewall** is a security system that **monitors and filters** incoming/outgoing network traffic based on rules.

```
Internet  conf  Firewall  conf  Internal LAN
```

### What firewalls can do
- Allow / deny by IP, port, protocol  
- Block dangerous services  
- Log connection attempts  
- (Advanced) inspect application content  

### Types of firewalls

| Type | Working idea |
|---|---|
| **Packet filtering** | Check headers (IP, port); fast; limited context |
| **Stateful inspection** | Tracks connection state; smarter allow/deny |
| **Proxy / Application gateway** | Intermediate for apps (HTTP proxy etc.) |
| **Next-Gen (NGFW)** | Deep inspection, app awareness, threat intel |
| **Host-based** | Software on one PC/server |
| **Network-based** | At network boundary |

### Placement examples
1. Between Internet and office LAN  
2. Between student Wi-Fi and exam server VLAN  
3. On each laptop (Windows Defender Firewall)

### Limitations
- Cannot stop all insider attacks alone  
- Misconfiguration risk  
- Encrypted malware may bypass simple filters  
- Needs updates + monitoring  

### Firewall vs Antivirus (exam)
| Firewall | Antivirus |
|---|---|
| Filters network traffic | Detects malicious files/behavior |
| Perimeter/host network control | Endpoint malware focus |

---

# 6. Summary Cheat Sheet

| Topic | Key |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| Threats | Spoofing, MITM, malware, phishing, DoS |
| Certificate | Binds identity + public key; CA signed |
| HTTPS | HTTP + TLS + certificate trust |
| Firewall | Rule-based traffic filter |
| Packet filter | Header-based |
| Stateful | Tracks sessions |

---

# 7. Exam Practice Questions

## Short
1. What is network security?  
2. Explain CIA triad.  
3. What is a digital certificate?  
4. Role of Certificate Authority.  
5. Define firewall.  
6. Packet filtering vs stateful firewall.  
7. Any four types of security.  

## Long
1. Explain various types of security with examples.  
2. Security with certificates — how HTTPS builds trust.  
3. Firewalls: types, working, advantages, limitations.  
4. Discuss common network threats and basic countermeasures.  

---

**Prev:** [Unit 4](./Unit4-Introduction-to-Adhoc-Network.md) · **Assignments:** [Home-Assignments.md](./Home-Assignments.md)
