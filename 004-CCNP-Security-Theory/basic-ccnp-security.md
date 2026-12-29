# Basic CCNP Security — Complete Study Guide (Logical Order)

> **Series position:** This is **File 1 of 3** in the CCNP Security study trilogy.
>
> **Prerequisites:** Complete the CCNA security trilogy first:
> - `cisco-network-packet-tracer/basic-device-security-day4.md`
> - `cisco-network-packet-tracer/advanced_basic_device_security.md`
> - `cisco-network-packet-tracer/top-level-security.md`
>
> **Continuation:** `advanced-ccnp-security.md` (VPN deep-dive, ISE, advanced firewall, DMVPN)
>
> **Top level:** `top-level-ccnp-security.md` (HA, cloud, Zero Trust, automation, compliance)

---

## Recommend these rules

- `ASA(config)#` = Global configuration mode on ASA
- `ASA(config-if)#` = Interface configuration mode
- `ASA(config-cmap)#` = Class-map configuration mode (MPF)
- `ASA(config-pmap)#` = Policy-map configuration mode (MPF)

Before typing any command, ask yourself:
1. What mode am I currently in?
2. Is this command valid for ASA or IOS? (they differ)
3. Does this command change security behavior — and have I verified the dependency chain?

---

## How This File Fits in Your Study Path

```
CCNA trilogy (done)
  ↓
basic-ccnp-security.md              ← YOU ARE HERE
  ↓                                    ASA fundamentals, threat landscape, OSI at CCNP depth
advanced-ccnp-security.md           → VPN deep-dive, ISE, DMVPN, FlexVPN, SSL inspection
  ↓
top-level-ccnp-security.md          → HA, Zero Trust, cloud, automation, compliance
  ↓
CCIE Security                       → Full-lab depth, complex multi-vendor
```

```
How this file aligns with your other guides
────────────────────────────────────────────
kali-logical-order/Metasploit-logial-order.md  → the attacker side of everything in this doc
kali-logical-order/aircrack-ng-logical-order.md → wireless threat context (L1/L2)
cisco-network-packet-tracer/top-level-security.md → CCNA ACL/NAT/GRE baseline this builds above
```

| Topic in this file | OSI layer | Prerequisite |
|---|---|---|
| Threat landscape, kill chain | All layers | CCNA security trilogy |
| OSI-mapped attack/control table | L1–L7 | CCNA mode ladder, interface config |
| ASA security levels, interfaces | L3 | IP addressing on physical interfaces |
| ASA NAT (auto/manual) | L3 | Interface roles (inside/outside) set first |
| ASA ACLs | L3/L4 | NAT order in packet flow understood |
| Modular Policy Framework (MPF) | L4–L7 | Interface and NAT in place |
| Firepower / FTD overview | L3–L7 | ASA architecture understood |
| Hands-on Lab 1 | L1–L7 | All sections above |

---

# Part 1 — CCNP Security Exam Structure

## Section 1A — The Exam Landscape

CCNP Security requires two exams: a mandatory core and one concentration of your choice.

| Exam | Code | Focus |
|---|---|---|
| Core (required) | SCOR 350-701 | Threat landscape, cryptography, network security, cloud security, content security, endpoint protection, secure network access |
| Site-to-Site VPN | SVPN 300-730 | IKEv1/v2 IPsec, DMVPN, FlexVPN, GET VPN, SSL/TLS VPN |
| Secure Firewall & Content Security | SNCF 300-720 | Cisco Secure Email, Cisco Secure Web, Cisco Secure Firewall (FTD) |
| Security Automation | SAUTO 300-735 | APIs, Ansible, Python for security, SecureX, SOAR |
| SASE and Zero Trust | SASE 300-740 | Umbrella, cloud security, zero trust, CASB |
| Securing Email Cloud | SECS 300-710 | Cisco Secure Email Cloud, email threat defense |

**Study sequence this trilogy follows:**
- File 1 (this file): SCOR core — firewall, threat fundamentals, OSI security controls
- File 2: SVPN concentration — IKEv2, DMVPN, FlexVPN, AnyConnect, ISE
- File 3: SAUTO + SASE + advanced — automation, cloud, Zero Trust, HA, compliance

---

# Part 2 — Threat Landscape at CCNP Depth

## Section 2A — Threat Actors

Understanding *who* attacks and *why* shapes what controls you deploy.

| Actor type | Motivation | Sophistication | Typical tactics |
|---|---|---|---|
| Nation-state / APT | Espionage, sabotage, geopolitical goals | Extremely high — zero-days, custom malware, long dwell time | Supply-chain attacks, spear-phishing, persistent implants (Equation Group, APT41) |
| Organized crime | Financial gain | High — well-funded, professional | Ransomware, BEC (Business Email Compromise), credential theft |
| Hacktivist | Ideology, protest, public embarrassment | Medium | DDoS, website defacement, data leaks |
| Insider threat | Revenge, financial, coercion, negligence | Low to high — has valid credentials | Privilege abuse, data exfiltration, misconfiguration |
| Script kiddie | Fame, curiosity | Low — uses pre-built exploit kits | Public CVE exploits, port-scanning, website defacement |

## Section 2B — The Lockheed Martin Cyber Kill Chain

The kill chain describes an attacker's campaign in sequential phases. Breaking any link in the chain stops the attack. Each phase maps to OSI layers and to specific Cisco controls.

| Phase | What the attacker does | Cisco control that disrupts it | OSI layer |
|---|---|---|---|
| 1. Reconnaissance | OSINT, port scanning, DNS enumeration | Umbrella DNS blocking, Firepower IPS (network scan signatures) | L3/L7 |
| 2. Weaponization | Builds exploit/payload (payload + delivery method) | (Offline — not directly detectable) | — |
| 3. Delivery | Phishing email, malicious URL, infected USB | Cisco Secure Email (AMP), Umbrella, Secure Web | L7 |
| 4. Exploitation | Payload executes a vulnerability on the target | Firepower IPS/IDS, endpoint AMP | L4–L7 |
| 5. Installation | Installs backdoor, persistent malware | Endpoint AMP (Cisco Secure Endpoint), behavioral analysis | L7 |
| 6. Command & Control (C2) | Malware calls home; attacker gains interactive control | Umbrella DNS-layer blocking, Stealthwatch NetFlow analysis | L3/L7 |
| 7. Actions on Objectives | Data exfiltration, ransomware, lateral movement | DLP, Firepower access control, micro-segmentation (TrustSec) | L2–L7 |

## Section 2C — MITRE ATT&CK Overview

MITRE ATT&CK is a knowledge base of adversary tactics, techniques, and procedures (TTPs) derived from real-world observations. It goes one level deeper than the kill chain.

```
Kill chain phase → "Delivery"
ATT&CK tactic   → "Initial Access" (TA0001)
ATT&CK technique → T1566.001 Spearphishing Attachment
                   T1190 Exploit Public-Facing Application
```

**Why CCNP Security uses ATT&CK:**
- Threat hunting hypotheses are formed from ATT&CK technique IDs
- IPS signature tuning references ATT&CK to prioritize which techniques to detect
- Incident response playbooks map response steps to ATT&CK stages

**Key tactic categories and their network implications:**

| ATT&CK tactic | Network-visible indicator | Cisco detection |
|---|---|---|
| Reconnaissance | Port scans, service probes | Firepower pre-filter, Stealthwatch scan detection |
| Initial Access | Exploit traffic on web/email protocols | Firepower IPS, Cisco Secure Email |
| Lateral Movement | SMB, RDP, PsExec from internal hosts | Stealthwatch east-west analysis, ISE/TrustSec |
| Command & Control | Beaconing to external IP/domain | Umbrella DNS, Stealthwatch NetFlow |
| Exfiltration | Large outbound data transfers, DNS tunneling | Firepower file policy, Umbrella DNS inspection |

## Section 2D — Vulnerability, Exploit, and Risk

| Term | Definition | Example |
|---|---|---|
| Vulnerability | A flaw in software, hardware, or configuration that can be used to cause harm | CVE-2021-44228 (Log4Shell) — arbitrary code execution in Log4j |
| Exploit | The code or technique that takes advantage of a vulnerability | A Python script that sends a crafted JNDI string to trigger Log4Shell |
| Threat | A potential cause of harm (actor + intent) | An APT group with the capability and intent to use Log4Shell |
| Risk | Likelihood × Impact of a threat materializing | High risk if Log4j is exposed publicly and not patched |

**CVSS (Common Vulnerability Scoring System):**

| Score range | Severity | Action |
|---|---|---|
| 9.0–10.0 | Critical | Emergency patch — 24–48 hours |
| 7.0–8.9 | High | Patch within 7 days |
| 4.0–6.9 | Medium | Patch within 30 days |
| 0.1–3.9 | Low | Patch in next maintenance window |
| 0.0 | None | Informational |

---

# Part 3 — OSI Model at CCNP Security Depth

This is the core OSI integration section. For each layer: the attack vector an attacker uses, the Cisco security control that defends it, and the verification command that confirms the control is working.

## Section 3A — The Master OSI Security Table

| OSI Layer | Protocol/Technology | Attack Vector | Cisco Security Control | Verification Command | Exam Notes |
|---|---|---|---|---|---|
| **L1 — Physical** | Cables, fiber, RF | Physical tap, wiretapping, RF jamming | Port lock (port security on unused ports), physical access control, 802.11w PMF | `show port-security` | Physical security is out-of-band for most exams but appears in threat scenario questions |
| **L2 — Data Link** | Ethernet, 802.11, ARP, STP | ARP spoofing, MAC flooding, VLAN hopping, rogue AP, STP manipulation | DAI (Dynamic ARP Inspection), port security, DHCP snooping, BPDU Guard, 802.1X | `show ip arp inspection`, `show port-security`, `show spanning-tree` | DHCP snooping must be configured BEFORE DAI (dependency) |
| **L3 — Network** | IPv4, IPv6, ICMP, routing protocols | IP spoofing, ICMP floods, routing table poisoning, uRPF bypass | uRPF (Unicast Reverse Path Forwarding), CoPP, routing protocol authentication (MD5/SHA), Firepower access control | `show ip traffic`, `show cef interface`, `show ip bgp` | uRPF in strict mode drops packets whose source IP has no route back through the arriving interface |
| **L4 — Transport** | TCP, UDP | SYN flood (TCP state exhaustion), UDP amplification, port scanning | TCP Intercept (IOS), CoPP (rate-limit to CPU), Firepower pre-filter, ASA connection limits | `show tcp intercept statistics`, `show conn count`, `show policy-map control-plane` | ASA tracks state; `show conn` shows active connections per interface |
| **L5 — Session** | NetBIOS, RPC, SQL sessions | Session hijacking, replay attacks, session fixation | Stateful firewall inspection (ASA), SSL/TLS session renegotiation protection | `show conn detail`, `show asp table classify` | ASA MPF can inspect and enforce session state; `show asp` is the accelerated security path |
| **L6 — Presentation** | SSL/TLS, encoding | SSL stripping, certificate spoofing, downgrade attacks | SSL/TLS inspection (decrypt-resign on FTD), certificate validation, HSTS enforcement | `show ssl`, `show tls-proxy sessions` | SSL inspection requires a trusted CA cert — browsers must trust the inspection certificate |
| **L7 — Application** | HTTP, DNS, SMTP, FTP, etc. | XSS, SQLi, DNS poisoning, command injection, phishing | Firepower IPS (Snort rules), WAF, Cisco Secure Email, Umbrella (DNS-layer), application inspection | `show service-policy inspect`, `show dns-guard`, `show access-list` | App-layer inspection in MPF uses `inspect http`, `inspect smtp`, `inspect ftp` class-maps |

## Section 3B — OSI Layer Attack Examples in Packet Tracer Lab Context

```
L2 — ARP spoofing caught by DAI:
  Attacker sends gratuitous ARP: "192.168.1.1 is at attacker-MAC"
  Switch DAI checks DHCP snooping binding: 192.168.1.1 → legitimate-MAC → MISMATCH → DROP
  Verification: show ip arp inspection statistics vlan 10

L3 — IP spoofing caught by uRPF:
  Attacker sends packet: source 1.2.3.4, arriving on Gi0/1 (inside interface)
  Router checks FIB: best path to 1.2.3.4 goes out Gi0/0, NOT Gi0/1 → uRPF drops it
  Verification: show ip interface gigabitEthernet 0/1 | include verify

L4 — SYN flood mitigated by TCP Intercept:
  Attacker sends 50,000 SYN packets/sec to a web server behind the router
  TCP Intercept intercepts SYNs, sends SYN-ACK itself; completes the handshake
  only when the server responds — zombied half-open connections never reach the server
  Verification: show tcp intercept statistics

L7 — HTTP exploit caught by Firepower IPS:
  Attacker sends HTTP request with SQLi payload in the URL
  Snort rule (sid:1-99999) matches the pattern → event logged → connection reset
  Verification: FMC events dashboard → Intrusion Events
```

---

# Part 4 — Cisco ASA Fundamentals

## Section 4A — Security Levels: The Core ASA Concept

The ASA assigns every interface a security level from 0 (least trusted) to 100 (most trusted). Traffic flow rules derive from these levels:

| Security Level | Default interface name | Trust assumption | Default traffic rule |
|---|---|---|---|
| 100 | inside | Fully trusted internal network | Permitted outbound to lower levels |
| 50 | dmz | Semi-trusted (public-facing servers) | Permitted outbound to outside; inside can reach it via ACL |
| 0 | outside | Untrusted internet | Blocked inbound by default; must have explicit ACL to reach inside/DMZ |

**The fundamental rule:** by default, traffic from a **higher security level to a lower security level** is permitted (with NAT). Traffic from a **lower to a higher** is denied unless an explicit ACL permits it.

```
inside (100) → outside (0):  PERMITTED  (think: users browsing the internet)
outside (0) → inside (100):  DENIED     (think: internet cannot reach internal hosts by default)
outside (0) → dmz (50):      DENIED     (must have ACL — that ACL is what exposes the web server)
inside (100) → dmz (50):     PERMITTED  (inside users can reach DMZ servers by default)
dmz (50) → inside (100):     DENIED     (DMZ servers cannot initiate connections to internal hosts)
```

**Why this matters:** understanding security levels is what allows you to reason about whether an ACL is needed before writing one. A missing ACL on an outside→DMZ connection is why a web server is unreachable; an accidental ACL permit on a DMZ→inside direction is a security misconfiguration.

## Section 4B — ASA Interface Configuration

```
! ASA interface configuration syntax differs from IOS:

ASA(config)# interface GigabitEthernet 0/0
ASA(config-if)# nameif inside                   ! human-readable name used in NAT/ACL rules
ASA(config-if)# security-level 100              ! 100 = most trusted
ASA(config-if)# ip address 192.168.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# nameif outside
ASA(config-if)# security-level 0
ASA(config-if)# ip address 203.0.113.1 255.255.255.252   ! ISP-assigned public IP
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/2
ASA(config-if)# nameif dmz
ASA(config-if)# security-level 50
ASA(config-if)# ip address 172.16.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit
```

**Verification:**

```
ASA# show interface ip brief             ! interface states and IP addresses
ASA# show nameif                         ! nameif → security-level mapping
```

## Section 4C — NAT on the ASA

ASA NAT has two forms: auto-NAT (object-based, simpler, evaluated first within its section) and manual NAT (twice-NAT, more control, evaluated before auto-NAT when configured in Section 1).

### Auto-NAT (Object NAT)

```
! PAT from inside to outside using the outside interface IP:
ASA(config)# object network INSIDE-HOSTS
ASA(config-network-object)# subnet 192.168.1.0 255.255.255.0   ! the inside subnet
ASA(config-network-object)# nat (inside,outside) dynamic interface   ! PAT using outside IP
ASA(config-network-object)# exit

! Static NAT for DMZ web server (public IP 203.0.113.10 → private 172.16.1.10):
ASA(config)# object network DMZ-WEB-SERVER
ASA(config-network-object)# host 172.16.1.10                   ! the actual server IP
ASA(config-network-object)# nat (dmz,outside) static 203.0.113.10   ! the public IP
ASA(config-network-object)# exit
```

### Manual NAT (Twice-NAT — Section 1 or Section 3)

```
! Manual NAT for more complex scenarios (e.g., source AND destination translation):
ASA(config)# nat (inside,outside) source dynamic INSIDE-HOSTS interface
!             ^--- interface pair     ^--- direction    ^--- source pool    ^--- PAT overload
```

**NAT order of operations on ASA — memorize this for the exam:**

```
1. Section 1 (manual NAT, before auto-NAT)
2. Section 2 (auto-NAT / object NAT)
3. Section 3 (manual NAT, after auto-NAT)
```

A packet is evaluated against each section in order; the first matching rule wins. If NAT is not configured for a flow, the ASA applies the security-level default traffic rules.

**Why NAT order matters for security:** ACLs on the ASA are applied to the **post-NAT address** for outbound traffic and the **pre-NAT address** (the real translated IP) for inbound traffic. Getting this wrong means your ACL matches the wrong address and traffic passes or blocks unexpectedly.

**Verification:**

```
ASA# show xlate                          ! active NAT translation table (like show ip nat translations on IOS)
ASA# show xlate count                    ! total active translations
ASA# show nat                            ! NAT rules and hit counts
ASA# show nat detail                     ! verbose NAT rule display with counters
```

## Section 4D — ASA Access Control Lists

ASA ACLs differ from IOS ACLs in one key way: they **always** specify both source and destination (like extended ACLs in IOS). There is no standard ACL on ASA.

```
! Allow HTTP and HTTPS from the internet to the DMZ web server:
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 80
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 443
ASA(config)# access-list OUTSIDE-IN extended deny ip any any log
!             ^^^^^^^^^^^^ ACL name   ^^^^^^^^^^ type

! Apply the ACL inbound on the outside interface:
ASA(config)# access-group OUTSIDE-IN in interface outside
```

**ACL direction on ASA:**
- `in interface outside` — traffic arriving from the internet, destined for DMZ/inside
- `out interface inside` — traffic leaving toward the inside (less common; use with care)

**Verification:**

```
ASA# show access-list OUTSIDE-IN        ! rule-by-rule with hit counts
ASA# show access-group                  ! which ACLs are applied to which interfaces
```

---

# Part 5 — Modular Policy Framework (MPF)

## Section 5A — Why MPF Exists

Packet filtering with ACLs answers "should this packet be permitted?" MPF answers "how should this connection be treated?" — inspecting application protocols, enforcing connection rate limits, and applying QoS. MPF uses a three-layer hierarchy:

```
class-map      → defines WHAT to match (traffic classification)
policy-map     → defines WHAT TO DO with matched traffic (actions)
service-policy → defines WHERE to apply the policy-map (interface or global)
```

This three-layer model means you can reuse classification logic (class-maps) in multiple policies, and apply the same policy-map to multiple interfaces. It is the same MQC (Modular QoS CLI) model you used for CoPP in `top-level-security.md` Part 4B — the syntax is identical on ASA and IOS.

## Section 5B — MPF Configuration

```
! Step 1 — class-map: classify HTTP traffic (by ACL match):
ASA(config)# access-list HTTP-TRAFFIC extended permit tcp any any eq 80
ASA(config)# class-map HTTP-INSPECT
ASA(config-cmap)# match access-list HTTP-TRAFFIC   ! match traffic defined in the ACL
ASA(config-cmap)# exit

! Step 2 — policy-map: define the action (HTTP application inspection):
ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class HTTP-INSPECT
ASA(config-pmap-c)# inspect http                   ! enable HTTP deep packet inspection
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit

! Step 3 — service-policy: apply globally (to all interfaces):
ASA(config)# service-policy GLOBAL-POLICY global
!                                           ^^^^^^ 'global' applies to all interfaces
!                                           alternatively: 'interface outside' for one interface
```

**Other common inspection types in MPF:**

```
ASA(config-pmap-c)# inspect ftp              ! stateful FTP — opens secondary data connections
ASA(config-pmap-c)# inspect smtp             ! SMTP inspection — prevents command pipelining attacks
ASA(config-pmap-c)# inspect dns              ! DNS guard — prevents DNS cache poisoning / amplification
ASA(config-pmap-c)# inspect esmtp            ! extended SMTP inspection (modern mail)
ASA(config-pmap-c)# inspect sip              ! SIP VoIP inspection — opens RTP media pinholes
```

**Connection limiting (protects against SYN floods / connection exhaustion):**

```
ASA(config)# class-map ANY-TRAFFIC
ASA(config-cmap)# match any
ASA(config-cmap)# exit
ASA(config)# policy-map CONN-LIMIT
ASA(config-pmap)# class ANY-TRAFFIC
ASA(config-pmap-c)# set connection per-client-max 100     ! max 100 simultaneous connections per source IP
ASA(config-pmap-c)# set connection per-client-embryonic-max 20  ! max 20 half-open (SYN) per source
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit
ASA(config)# service-policy CONN-LIMIT interface outside  ! apply inbound on the outside only
```

**Verification:**

```
ASA# show service-policy                        ! all policies with match and action counters
ASA# show service-policy global                 ! global policy details
ASA# show service-policy interface outside      ! interface-specific policy
ASA# show conn                                  ! active connection state table
ASA# show conn count                            ! total active connections (useful for SYN flood detection)
```

---

# Part 6 — Network Security Zones: Inside / Outside / DMZ Design

## Section 6A — Why Zones Matter

A flat network (no segmentation) means a single compromised host can reach every other host. Zones enforce the principle of least privilege at the network level: a DMZ web server can receive HTTP from the internet and respond, but it cannot initiate connections to the internal database server.

```
Internet  ←(untrusted)→  [ASA outside / security 0]
                               ↓
        [ASA dmz / security 50]  ←  Web Server 172.16.1.10 (HTTP only, in from outside)
                               ↓
        [ASA inside / security 100]  ←  Internal hosts, DB server (not reachable from outside)
```

## Section 6B — Default Traffic Behavior Per Zone Pair

| Source Zone | Dest Zone | Default Behavior | Why |
|---|---|---|---|
| inside (100) | outside (0) | PERMITTED | Users browse internet — NAT translates address |
| inside (100) | dmz (50) | PERMITTED | Internal staff manage DMZ servers |
| outside (0) | inside (100) | DENIED | Internet must not reach internal hosts — requires explicit ACL |
| outside (0) | dmz (50) | DENIED | Internet cannot reach DMZ without ACL (the ACL is your controlled exposure) |
| dmz (50) | inside (100) | DENIED | A compromised DMZ server cannot initiate connections to the internal DB — this is the key protection |
| dmz (50) | outside (0) | PERMITTED | DMZ server can reach internet for updates (consider restricting with ACL) |

## Section 6C — The Three-Zone Design in Packet Tracer

```
Topology:
  PC (192.168.1.10/24)  ──── ASA Gi0/0 (inside, 192.168.1.1/24)
  Web Server (172.16.1.10/24) ── ASA Gi0/2 (dmz, 172.16.1.1/24)
  ISP Router (203.0.113.2) ──── ASA Gi0/1 (outside, 203.0.113.1/30)

Access model:
  Internet → DMZ web server: HTTP/HTTPS PERMITTED (via ACL OUTSIDE-IN on outside interface)
  Internet → Inside:         DENIED (no ACL, security level protects)
  Inside   → DMZ:            PERMITTED (security level difference allows it)
  DMZ      → Inside DB:      DENIED (security level 50 < 100; no ACL exists)
  Inside   → Internet:       PERMITTED via PAT (auto-NAT INSIDE-HOSTS object)
```

---

# Part 7 — Cisco Firepower / FTD Overview

## Section 7A — The Firepower Family

| Product | What it is | Management |
|---|---|---|
| Firepower NGFW (FTD) | Next-Generation Firewall — combines ASA firewall + Sourcefire IPS in one OS | FMC (Firepower Management Center) or FDM (on-box) |
| FMC (Firepower Management Center) | Centralized management platform for multiple FTD devices | Web GUI / REST API |
| FDM (Firepower Device Manager) | On-box management for single-device deployments | Web GUI on the device |
| Classic ASA with Firepower module | ASA running ASA OS + Sourcefire module as a separate process | ASDM for ASA; FMC for Firepower module |

**FMC vs FDM — when to use which:**

| Factor | FMC | FDM |
|---|---|---|
| Number of devices | Multiple (enterprise) | One device (small site) |
| Correlation / analytics | Yes — event correlation across devices | No |
| REST API access | Full API | Limited API |
| High availability | Supported | Not supported |
| Recommended for CCNP labs | Yes — richer feature set | Only for single-device basics |

## Section 7B — FTD Deployment Modes

| Mode | Traffic flow | Use case | ASA equivalent |
|---|---|---|---|
| Inline (IPS mode) | Traffic physically passes through the sensor | Detect AND block threats | Routed mode |
| Passive (IDS mode) | Traffic is copied to the sensor (SPAN port) | Detect only — no blocking | Transparent mode (monitoring) |
| Inline Tap | Hardware tap — traffic copies to FTD but original traffic is not disrupted | Zero-impact monitoring | — |

**Why mode matters for security design:**
- Inline mode can drop malicious traffic in real time — it actively protects
- Passive mode generates alerts but cannot block — a compromised session completes before the analyst sees the alert
- Choose inline for new deployments; passive for environments where any packet loss is unacceptable during the sensor validation phase

## Section 7C — FTD Policy Hierarchy

Policies are evaluated in this order on FTD:

```
1. Pre-Filter Policy      → Fast-path or tunnel rules evaluated before full inspection
                            (high-speed bypass for known-good traffic like encrypted VPN)
2. SSL Policy             → Decrypt or do-not-decrypt decisions for TLS traffic
3. Access Control Policy  → Core policy: permit/deny/inspect flows; calls IPS/file policies
   ├── Default action     → What happens to traffic matching no rule (usually "Block All Traffic")
   ├── Rules              → Permit/block based on zone, network, port, app, URL
   └── Associated policies:
       ├── Intrusion Policy  → Snort rules; which signatures are enabled and at what action
       └── File/Malware Policy → AMP file disposition; block by file type/malware verdict
4. Rate Limiting          → QoS applied post-access-control
```

---

# Part 8 — Logical Order: Deploying a Cisco ASA from Scratch

This is the dependency-ordered sequence for a complete basic ASA deployment. Each step depends on the ones before it. Skipping a step causes the next one to fail silently or behave unpredictably.

---

## Step 0 — Set Device Identity

```
ASA(config)# hostname ASA-LAB
ASA(config)# domain-name lab.local
```

**Why first:** hostname is embedded in syslog messages and certificates. Setting it now ensures every log entry and every certificate is correctly attributed. The domain name is needed if you generate certificates for SSL inspection (covered in File 2).

---

## Step 1 — Configure Interface Roles and Security Levels BEFORE NAT

```
ASA(config)# interface GigabitEthernet 0/0
ASA(config-if)# nameif inside
ASA(config-if)# security-level 100
ASA(config-if)# ip address 192.168.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# nameif outside
ASA(config-if)# security-level 0
ASA(config-if)# ip address 203.0.113.1 255.255.255.252
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/2
ASA(config-if)# nameif dmz
ASA(config-if)# security-level 50
ASA(config-if)# ip address 172.16.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit
```

**Why before NAT:** NAT rules reference interface names (`inside`, `outside`, `dmz`). If the nameif is not set, NAT configuration fails. Interface security levels define the default traffic rules that NAT supplements — set roles before writing traffic policy.

---

## Step 2 — Configure Default Route (so outside traffic can be forwarded)

```
ASA(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2
!             ^^^^^^ via which interface  ^^^^^^^^^^ next-hop (ISP router)
```

**Why before NAT testing:** PAT translates inside addresses to the outside interface IP, then forwards to the next-hop. Without a default route, the ASA translates but then drops the packet because it has no path to the internet.

---

## Step 3 — Configure NAT BEFORE ACLs

```
! PAT for inside hosts:
ASA(config)# object network INSIDE-HOSTS
ASA(config-network-object)# subnet 192.168.1.0 255.255.255.0
ASA(config-network-object)# nat (inside,outside) dynamic interface
ASA(config-network-object)# exit

! Static NAT for DMZ web server:
ASA(config)# object network DMZ-WEB
ASA(config-network-object)# host 172.16.1.10
ASA(config-network-object)# nat (dmz,outside) static 203.0.113.10
ASA(config-network-object)# exit
```

**Why NAT before ACLs:** On ASA, inbound ACLs on the outside interface match the **pre-NAT destination address** (the public IP, e.g., `203.0.113.10`), not the real inside address. If you write the ACL before understanding which public IP maps to the DMZ server, the ACL will reference the wrong address and traffic will be blocked or silently permitted to the wrong host.

---

## Step 4 — Configure ACLs for Inbound Traffic

```
! Allow HTTP and HTTPS from internet to DMZ web server (using its public IP):
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 80
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 443
ASA(config)# access-list OUTSIDE-IN extended deny ip any any log

ASA(config)# access-group OUTSIDE-IN in interface outside
```

**Why after NAT:** the ACL references the NAT-translated public address (`203.0.113.10`), which only makes sense after the static NAT in Step 3 creates that mapping.

---

## Step 5 — Configure MPF (class-map → policy-map → service-policy)

```
! Classify HTTP traffic:
ASA(config)# access-list HTTP-CLASS extended permit tcp any any eq 80
ASA(config)# class-map HTTP
ASA(config-cmap)# match access-list HTTP-CLASS
ASA(config-cmap)# exit

! Apply HTTP inspection:
ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class HTTP
ASA(config-pmap-c)# inspect http
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit

! Apply globally:
ASA(config)# service-policy GLOBAL-POLICY global
```

**Why class-map before policy-map:** the policy-map references the class-map by name. If the class-map does not exist when you write the policy-map, the class reference is rejected. The dependency chain is: classification first, then action, then binding.

**Why MPF after interfaces and NAT:** the global service-policy applies to all interfaces simultaneously. If interfaces are not fully configured before service-policy is applied, the inspection may be applied to traffic flows inconsistently.

---

## Step 6 — Verify Connectivity Before Adding Restrictive Rules

```
ASA# show interface ip brief              ! all interfaces up/up with correct IPs
ASA# show nameif                          ! verify nameif ↔ security-level mapping
ASA# show route                           ! default route via outside interface
ASA# show xlate                           ! translations after test traffic flows
ASA# show conn                            ! active connections (expect inside→outside after ping test)
ASA# show access-list OUTSIDE-IN          ! hit counts confirm ACL is matching traffic
ASA# show service-policy                  ! MPF inspection statistics
```

**Why verify before adding rules:** a misconfigured NAT or missing default route will appear as an ACL problem if you add restrictive ACLs first. Verify the baseline works (inside hosts can reach internet via PAT, outside can reach DMZ server via static NAT) before adding any additional deny rules. This is the same troubleshooting discipline as `loftsallLayers.md` — check each layer before moving up.

---

## Step 7 — Save the Configuration

```
ASA# write memory
! or:
ASA# copy running-config startup-config
```

**Why last:** save only after verification passes. Saving a misconfigured ASA means that misconfiguration survives a reload — debugging becomes much harder when the bad config is baked in as the startup config.

---

# Part 9 — Hands-on Lab 1: ASA Basic Configuration in Packet Tracer

> **Packet Tracer caveat:** Cisco ASA 5505/5506 is available in Packet Tracer. Many CCNP Security features (Firepower, FTD, FMC, MPF connection limits, full SSL inspection) require CML (Cisco Modeling Labs), GNS3 with qcow2 images, or real hardware. This lab covers what PT supports directly.

## Lab Topology

```
[Inside PC]  192.168.1.10/24 ──── ASA Gi0/0 (inside, 192.168.1.1)
                                        │
                                   ASA Gi0/1 (outside, 203.0.113.1/30)
                                        │
                               [Outside Router Gi0/0 (203.0.113.2/30)]
                                        │
                                   Outside Router Gi0/1 (8.8.8.1/24)
                                        │
                                  [Internet PC]  8.8.8.100/24

[DMZ Server] 172.16.1.10/24 ──── ASA Gi0/2 (dmz, 172.16.1.1)
  (HTTP server on port 80)
  (Public IP via static NAT: 203.0.113.10)
```

## Step-by-Step Configuration

### Step A — Configure the Inside PC

```
PC IP:      192.168.1.10
Subnet:     255.255.255.0
Gateway:    192.168.1.1  (ASA inside interface)
DNS:        8.8.8.100    (simulate DNS server for testing)
```

### Step B — Configure the DMZ Server

```
Server IP:  172.16.1.10
Subnet:     255.255.255.0
Gateway:    172.16.1.1   (ASA DMZ interface)
Enable HTTP service on the server (Services → HTTP → On)
```

### Step C — Configure the Outside Router

```
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 203.0.113.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 8.8.8.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# ip route 203.0.113.10 255.255.255.255 203.0.113.1
!              ^ route back to static NAT public IP via ASA
```

### Step D — Configure the ASA (follows the logical order from Part 8)

```
! Step 0 — Identity
ASA(config)# hostname ASA-LAB
ASA(config)# domain-name lab.local

! Step 1 — Interface roles
ASA(config)# interface GigabitEthernet 0/0
ASA(config-if)# nameif inside
ASA(config-if)# security-level 100
ASA(config-if)# ip address 192.168.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# nameif outside
ASA(config-if)# security-level 0
ASA(config-if)# ip address 203.0.113.1 255.255.255.252
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/2
ASA(config-if)# nameif dmz
ASA(config-if)# security-level 50
ASA(config-if)# ip address 172.16.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

! Step 2 — Default route
ASA(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2

! Step 3 — NAT
ASA(config)# object network INSIDE-HOSTS
ASA(config-network-object)# subnet 192.168.1.0 255.255.255.0
ASA(config-network-object)# nat (inside,outside) dynamic interface
ASA(config-network-object)# exit

ASA(config)# object network DMZ-WEB
ASA(config-network-object)# host 172.16.1.10
ASA(config-network-object)# nat (dmz,outside) static 203.0.113.10
ASA(config-network-object)# exit

! Step 4 — ACL for inbound to DMZ
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 80
ASA(config)# access-list OUTSIDE-IN extended deny ip any any log
ASA(config)# access-group OUTSIDE-IN in interface outside

! Step 5 — MPF (HTTP inspection)
ASA(config)# access-list HTTP-CLASS extended permit tcp any any eq 80
ASA(config)# class-map HTTP
ASA(config-cmap)# match access-list HTTP-CLASS
ASA(config-cmap)# exit
ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class HTTP
ASA(config-pmap-c)# inspect http
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit
ASA(config)# service-policy GLOBAL-POLICY global

! Step 7 — Save
ASA# write memory
```

## Verification Checklist

```
Test 1 — Inside PC pings ASA inside interface:
  PC> ping 192.168.1.1
  Expected: Success (direct L3 — no NAT needed)

Test 2 — Inside PC pings outside router:
  PC> ping 203.0.113.2
  Expected: Success (PAT translates 192.168.1.10 → 203.0.113.1:random-port)
  ASA# show xlate         ← should show TCP/UDP PAT entry

Test 3 — Inside PC opens HTTP to DMZ server via public IP:
  PC> web browser → http://203.0.113.10
  Expected: Web page loads (PAT from inside + static NAT inbound)

Test 4 — Internet PC opens HTTP to DMZ server:
  Internet PC> web browser → http://203.0.113.10
  Expected: Web page loads (ACL OUTSIDE-IN permits TCP port 80 to 203.0.113.10)

Test 5 — Internet PC tries to ping inside PC (should be blocked):
  Internet PC> ping 192.168.1.10
  Expected: Timeout (default ASA blocks outside→inside; no ACL permits ICMP)
  ASA# show access-list OUTSIDE-IN  ← hit count on deny ip any any log increments

Test 6 — Verify MPF inspection:
  ASA# show service-policy
  Expected: class HTTP shows match count incrementing after HTTP tests above

Test 7 — Verify conn table:
  ASA# show conn
  Expected: active TCP connections for inside→outside and outside→DMZ sessions
```

---

# Part 10 — Command Quick-Reference Table

| Category | Command | Mode | Purpose |
|---|---|---|---|
| **Interface** | `show interface ip brief` | Privileged | All interface IPs and states |
| **Interface** | `show nameif` | Privileged | nameif → security-level mapping |
| **Route** | `show route` | Privileged | Routing table including default route |
| **NAT** | `show xlate` | Privileged | Active NAT translation table |
| **NAT** | `show nat` | Privileged | NAT rules with hit counts |
| **NAT** | `show nat detail` | Privileged | Verbose NAT with section and counter |
| **ACL** | `show access-list` | Privileged | ACLs with per-rule hit counts |
| **ACL** | `show access-group` | Privileged | Which ACLs are bound to interfaces |
| **Conn** | `show conn` | Privileged | Active connection state table |
| **Conn** | `show conn count` | Privileged | Total active connections |
| **MPF** | `show service-policy` | Privileged | Policy-map hit counts globally |
| **MPF** | `show service-policy interface outside` | Privileged | Per-interface policy detail |
| **ASP** | `show asp table classify` | Privileged | ASA's internal ACL/NAT/inspect decisions |
| **SSH** | `show ssh` | Privileged | Active SSH sessions |
| **System** | `write memory` | Privileged | Save running config to NVRAM |

---

# Golden Rules — Basic CCNP Security

> **Set interfaces and security levels before writing NAT rules.** NAT references nameif names — a nameif that does not exist silently breaks NAT configuration.

> **NAT happens before ACLs evaluate inbound traffic (outside → inside direction).** Write ACLs against the post-NAT address (the public IP), not the inside IP, for inbound rules.

> **MPF dependency chain is always class-map → policy-map → service-policy.** The class-map must exist before the policy-map references it; the policy-map must exist before service-policy applies it.

> **Verify baseline connectivity before adding restrictive rules.** A missing default route looks like a firewall problem until you check `show route`. Always rule out Layer 3 before blaming Layer 4 or above.

> **Security levels enforce default traffic direction without ACLs — but do not replace them.** Use ACLs to explicitly permit specific inbound services rather than relying on security-level logic alone for anything production-facing.

> **Every ATT&CK technique has a Cisco control.** Study the Lockheed Martin kill chain alongside the OSI model: each phase maps to a layer, and each layer has a Cisco product that blocks at that layer.
