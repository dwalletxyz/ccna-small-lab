# Network Security Engineer — Complete Study Guide (Logical Order)

## What a Network Security Engineer Does

A Network Security Engineer designs, deploys, and operates the controls that protect a network from unauthorized access, data theft, service disruption, and misuse. Unlike a general network engineer who focuses on connectivity, a security engineer focuses on **what should be allowed, what should be denied, and how to detect when something goes wrong**.

Security is not a product you install — it is a layered architecture built on top of the networking foundation. Every security control maps directly to a layer of the OSI model and to protocols you already know from your networking studies.

---

## How This File Aligns With the Other Guides

This is the most important thing to understand before reading further:

```
loftsallLayers.md        ← THE FOUNDATION
  Teaches you what every OSI layer does, what normal traffic looks like,
  and how to verify that each layer is working.
  Security starts here: you cannot protect what you don't understand.
  EVERY security concept in this file attacks or defends a specific OSI layer.

ccnp.md                  ← THE BUILDING BLOCKS
  Teaches AAA, ACLs, Zone-Based Firewall, IPsec, DMVPN, 802.1X, QoS.
  These are the actual security tools. This file shows you how to deploy them
  at scale in an enterprise and how they fit into a security architecture.

ccie-expert.md           ← THE EXPERT LAYER
  Teaches CoPP, uRPF, MACsec, FlexVPN, TACACS+ deep config, SR-MPLS security.
  These are the hardening techniques applied to the network infrastructure
  itself — protecting the routers and switches, not just the traffic through them.

network_security_engineer.md   ← THIS FILE
  Takes everything from the three files above and organizes it into a
  security-first logical order. Adds threat modeling, attack types, detection,
  incident response, and compliance frameworks that pure networking guides skip.
```

**The alignment by OSI layer:**

| OSI Layer | loftsallLayers.md | ccnp.md | ccie-expert.md | This file |
|---|---|---|---|---|
| 1 — Physical | Cable types, interface states | — | UDLD, MACsec | Physical security, rogue device detection |
| 2 — Data Link | VLANs, ARP, STP | 802.1X, PVLAN | MACsec, Loop Guard | VLAN hopping, ARP spoofing, MAC flooding |
| 3 — Network | IP, routing, subnetting | ACLs, ZBF | uRPF, CoPP | IP spoofing, route injection, DDoS |
| 4 — Transport | TCP, UDP, ports | ACL port filtering | — | SYN flood, port scanning, session hijacking |
| 5 — Session | SSH, Telnet, NetBIOS | SSH config, AAA | TACACS+ | Credential attacks, session fixation |
| 6 — Presentation | TLS, encryption | — | MACsec | SSL stripping, certificate attacks |
| 7 — Application | DNS, DHCP, HTTP | ZBF application inspection | — | DNS poisoning, DHCP starvation, web attacks |

---

# Part 1 — Security Foundations and Threat Modeling

---

## Section 1A — The CIA Triad

Every security decision is evaluated against three properties. If any one is compromised, the system is insecure.

**Confidentiality:** Only authorized parties can read the data.
- Broken by: eavesdropping, packet capture, credential theft, misconfigured ACLs
- Controls: encryption (TLS, IPsec, MACsec), ACLs, VLANs, AAA

**Integrity:** Data has not been modified in transit or at rest without authorization.
- Broken by: man-in-the-middle attacks, ARP spoofing, BGP route injection, DNS cache poisoning
- Controls: digital signatures, hashing (SHA-256), PKI certificates, RPKI for BGP

**Availability:** Authorized users can access the system when needed.
- Broken by: DDoS attacks, SYN floods, broadcast storms, resource exhaustion
- Controls: CoPP, rate limiting, QoS, uRPF, anti-spoofing, redundancy

---

## Section 1B — Defense in Depth

Security is not one wall — it is multiple overlapping layers. If one layer fails, the next catches the threat.

```
Layer 1 — Perimeter (firewall, IPS, edge ACLs)
  ↓ if bypassed...
Layer 2 — Network segmentation (VLANs, internal firewalls, microsegmentation)
  ↓ if bypassed...
Layer 3 — Host-based controls (host firewall, endpoint detection)
  ↓ if bypassed...
Layer 4 — Data encryption (TLS, disk encryption)
  ↓ if bypassed...
Layer 5 — Detection and response (SIEM, IDS/IPS, logging, alerting)
  ↓ if bypassed...
Layer 6 — Recovery (backups, disaster recovery, incident response plan)
```

Each layer in this file maps to one or more of the above defense layers.

---

## Section 1C — Threat Modeling (STRIDE)

Before deploying any control, identify what you're defending against. STRIDE is a framework for categorizing threats:

| Letter | Threat | Example | CIA impact |
|---|---|---|---|
| **S** — Spoofing | Attacker pretends to be a legitimate user/device | IP spoofing, ARP spoofing | Confidentiality |
| **T** — Tampering | Modifying data in transit or at rest | BGP route injection, DNS poisoning | Integrity |
| **R** — Repudiation | Denying an action was taken | No logging, cleared logs | Integrity |
| **I** — Information Disclosure | Exposing data to unauthorized parties | Packet capture, misconfigured ACL | Confidentiality |
| **D** — Denial of Service | Making a system unavailable | DDoS, SYN flood, broadcast storm | Availability |
| **E** — Elevation of Privilege | Gaining unauthorized access level | Exploiting unpatched vulnerability | All three |

---

## Section 1D — Attack Surface and Zero Trust

**Attack surface:** Every port, protocol, service, and interface that an attacker could potentially reach. Reducing attack surface is the most effective security measure.

**Zero Trust Architecture:** "Never trust, always verify." Traditional security assumes everything inside the network is trusted. Zero Trust assumes the network is already compromised and requires explicit verification for every access attempt — even from inside.

**Zero Trust principles:**
1. Verify every user and device — not just at login but continuously
2. Use least privilege — grant only the minimum access needed
3. Assume breach — design systems to contain and detect, not just prevent
4. Microsegment the network — limit lateral movement if one segment is compromised

---

# Part 2 — Layer 1 and Layer 2 Security

---

## Section 2A — Physical Security

Physical access = game over. If an attacker can plug into a switch port, they can:
- Connect a rogue device to the network
- Capture all traffic on the segment
- Plug in a rogue access point (evil twin)

**Controls:**
- Lock network equipment in secured cabinets/data centers (access logs, cameras)
- Disable unused switch ports
- Use port security or 802.1X to prevent unauthorized devices
- Use tamper-evident seals on physical devices

**Disable unused ports:**
```
Switch(config)# interface range fa0/5 - 24
Switch(config-if-range)# shutdown
Switch(config-if-range)# switchport access vlan 999        ← put in unused/black hole VLAN
```

---

## Section 2B — VLAN Security and VLAN Hopping

VLANs provide Layer 2 segmentation — but they can be bypassed if misconfigured.

> **Foundation reference:** `loftsallLayers.md` Section E — VLANs. Understand VLANs before attacking or defending them.

### VLAN Hopping Attack — Switch Spoofing

**How it works:** If a switch port is configured as `dynamic auto` or `dynamic desirable` (the insecure defaults), an attacker can send DTP (Dynamic Trunking Protocol) negotiation frames from their PC. The switch negotiates a trunk with the attacker's machine — giving them access to all VLANs.

**Mitigation:** Disable DTP on all access ports. Explicitly set ports to access mode.
```
Switch(config-if)# switchport mode access                  ← explicit access mode
Switch(config-if)# switchport nonegotiate                  ← disable DTP
Switch(config-if)# switchport access vlan 10
```

### VLAN Hopping Attack — Double Tagging

**How it works:** Attacker sends a frame with two 802.1Q tags. The first tag matches the native VLAN (untagged VLAN on trunk). The switch strips the outer tag and forwards the frame with the inner tag — landing the frame in the target VLAN.

**Mitigation:**
1. Change the native VLAN to an unused VLAN that carries no real traffic
2. Tag the native VLAN explicitly on all trunks
3. Never put user devices in the native VLAN

```
Switch(config)# vlan 999
Switch(config-vlan)# name NATIVE-UNUSED

Switch(config-if)# switchport trunk native vlan 999        ← set native to unused VLAN
Switch(config)# vtp mode transparent                       ← disable VTP to prevent VTP attacks
```

---

## Section 2C — ARP Spoofing (ARP Poisoning)

> **Foundation reference:** `loftsallLayers.md` Section F — ARP. Understand ARP before this attack makes sense.

**How it works:** ARP has no authentication. An attacker sends gratuitous ARP replies claiming their MAC address is the IP of the default gateway. All devices on the segment update their ARP cache — now all traffic goes to the attacker first (man-in-the-middle), then to the real gateway. The attacker sees all traffic, can modify it, then forward it.

```
Normal:  PC → ARP → Gateway MAC → sends traffic to gateway
Attack:  PC → ARP → Attacker MAC → attacker sees all traffic → forwards to gateway
```

**Mitigation — Dynamic ARP Inspection (DAI):**
DAI intercepts all ARP packets and validates them against the DHCP snooping binding table (which records which IP was assigned to which MAC on which port). If the ARP doesn't match the binding, it's dropped.

```
Switch(config)# ip dhcp snooping                           ← must enable DHCP snooping first
Switch(config)# ip dhcp snooping vlan 10,20

Switch(config)# ip arp inspection vlan 10,20               ← enable DAI

Switch(config-if)# ip dhcp snooping trust                  ← trust the uplink to router/DHCP server
Switch(config-if)# ip arp inspection trust                 ← trust this port (uplink only)

Switch# show ip arp inspection vlan 10                     ← DAI statistics
Switch# show ip arp inspection statistics                  ← drops by VLAN
```

---

## Section 2D — MAC Address Flooding (CAM Overflow)

**How it works:** A switch's CAM (Content Addressable Memory) table that maps MAC addresses to ports has a limited size. An attacker floods the switch with frames from thousands of fake MAC addresses. The table fills up — the switch can no longer learn new MACs and starts flooding all frames to all ports (like a hub). Now the attacker sees all traffic on the segment.

**Mitigation — Port Security:**
Port security limits the number of MAC addresses learned on a port. If the limit is exceeded, the port shuts down or restricts the new address.

```
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security                        ← enable port security
Switch(config-if)# switchport port-security maximum 2              ← allow max 2 MACs
Switch(config-if)# switchport port-security mac-address sticky     ← learn and remember MACs
Switch(config-if)# switchport port-security violation restrict     ← drop violating frames, log

-- Violation modes --
-- shutdown:  port goes err-disabled (most secure, requires manual recovery)
-- restrict:  drop frames, increment violation counter, send SNMP trap
-- protect:   silently drop frames (no logging - least visible)

Switch# show port-security interface fa0/1
Switch# show port-security address
```

**Recover an err-disabled port after a violation:**
```
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
-- or automatically --
Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300               ← recover after 300 seconds
```

---

## Section 2E — STP Attacks and BPDU Guard

> **Foundation reference:** `loftsallLayers.md` Section G — STP. `ccie-expert.md` Section 1A — Root Guard, Loop Guard.

**STP manipulation attack:** An attacker connects a switch (or sends crafted BPDUs) with a low bridge priority. If the network isn't protected, the attacker's device becomes the Root Bridge — all traffic is redirected through it (man-in-the-middle at Layer 2).

**Mitigation:**
```
-- BPDU Guard: shut down port if any BPDU received (access ports only) --
Switch(config-if)# spanning-tree bpduguard enable

-- Root Guard: prevent this port from ever becoming a Root Port --
Switch(config-if)# spanning-tree guard root

-- Enable globally on all access ports --
Switch(config)# spanning-tree portfast bpduguard default
```

---

## Section 2F — DHCP Starvation and Rogue DHCP

**DHCP starvation:** Attacker floods the DHCP server with DISCOVER messages using fake MAC addresses — exhausting the IP pool. Legitimate devices can't get IPs (DoS attack against availability).

**Rogue DHCP server:** Attacker sets up their own DHCP server and responds to client requests before the legitimate server — assigning the attacker's IP as the default gateway (man-in-the-middle).

> **Foundation reference:** `loftsallLayers.md` Section L — DHCP. Understand DORA before this attack.

**Mitigation — DHCP Snooping:**
DHCP snooping marks switch ports as trusted (uplinks to real DHCP servers/routers) or untrusted (access ports to end devices). DHCP OFFER and ACK messages are only accepted from trusted ports. DISCOVER and REQUEST from untrusted ports are rate-limited.

```
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10,20
Switch(config)# no ip dhcp snooping information option    ← remove Option 82 if causing issues

Switch(config-if)# ip dhcp snooping trust                 ← uplink to router/DHCP server
Switch(config-if)# ip dhcp snooping limit rate 15         ← max 15 DHCP packets/sec on untrusted

Switch# show ip dhcp snooping binding                     ← binding table (IP, MAC, VLAN, port)
Switch# show ip dhcp snooping statistics                  ← dropped packets
```

---

# Part 3 — Layer 3 Security

---

## Section 3A — IP Spoofing and uRPF

> **Expert reference:** `ccie-expert.md` Section 4B — uRPF. Full commands there.

**How it works:** Attacker sends packets with a forged source IP. Used to:
- Bypass IP-based ACLs
- Launch DDoS reflection attacks (amplify traffic from many sources to victim)
- Hide the attacker's true location

**Mitigation — uRPF (Unicast Reverse Path Forwarding):**
If the routing table doesn't have a path back through the interface the packet arrived on (strict mode) or at all (loose mode), the packet is dropped.

```
Router(config-if)# ip verify unicast source reachable-via rx         ← strict (single-homed)
Router(config-if)# ip verify unicast source reachable-via any        ← loose (multi-homed)
```

---

## Section 3B — ACLs as a Security Tool

> **Foundation reference:** `loftsallLayers.md` Step 7 — Layer 4 (port blocking). `ccnp.md` Section 5C — Advanced ACLs.

ACLs are the most fundamental security tool. They filter traffic based on Layer 3 (IP) and Layer 4 (port) information.

### ACL Best Practices

**Place ACLs close to the source (extended ACLs) or close to the destination (standard ACLs):**
- Extended ACL near the source → blocks traffic early, saves bandwidth
- Standard ACL near the destination → limits which sources can reach the destination

**Always have an explicit deny all at the end (even though implicit deny exists — for logging):**
```
Router(config)# ip access-list extended INBOUND-FILTER
Router(config-ext-nacl)# remark Allow established TCP sessions back in
Router(config-ext-nacl)# permit tcp any any established
Router(config-ext-nacl)# remark Allow ICMP echo-reply only (block ping requests from outside)
Router(config-ext-nacl)# permit icmp any any echo-reply
Router(config-ext-nacl)# remark Allow specific services
Router(config-ext-nacl)# permit tcp any host 192.168.1.100 eq 443
Router(config-ext-nacl)# remark Block RFC 1918 addresses from the internet
Router(config-ext-nacl)# deny ip 10.0.0.0 0.255.255.255 any log
Router(config-ext-nacl)# deny ip 172.16.0.0 0.15.255.255 any log
Router(config-ext-nacl)# deny ip 192.168.0.0 0.0.255.255 any log
Router(config-ext-nacl)# deny ip any any log                ← explicit deny + log
```

### Anti-Spoofing ACLs on Edge Interfaces

Block packets arriving on the internet interface with private/reserved source IPs:
```
Router(config)# ip access-list extended ANTI-SPOOF-IN
Router(config-ext-nacl)# deny ip 10.0.0.0 0.255.255.255 any log       ← RFC 1918
Router(config-ext-nacl)# deny ip 172.16.0.0 0.15.255.255 any log      ← RFC 1918
Router(config-ext-nacl)# deny ip 192.168.0.0 0.0.255.255 any log      ← RFC 1918
Router(config-ext-nacl)# deny ip 127.0.0.0 0.255.255.255 any log      ← loopback
Router(config-ext-nacl)# deny ip 0.0.0.0 0.255.255.255 any log        ← this network
Router(config-ext-nacl)# deny ip 224.0.0.0 15.255.255.255 any log     ← multicast
Router(config-ext-nacl)# permit ip any any
Router(config-if)# ip access-group ANTI-SPOOF-IN in
```

---

## Section 3C — BGP Security and RPKI

**BGP route hijacking:** A malicious or misconfigured AS announces a prefix it doesn't own. Other ASes accept the route and send traffic to the attacker. This happened in 2010 when China Telecom accidentally (or intentionally) hijacked 15% of internet routes for 18 minutes.

**BGP prefix filtering with prefix lists:**
```
Router(config)# ip prefix-list ALLOWED-IN seq 5 permit 203.0.113.0/24
Router(config)# ip prefix-list ALLOWED-IN seq 10 permit 198.51.100.0/22 le 24
Router(config)# ip prefix-list ALLOWED-IN seq 100 deny 0.0.0.0/0 le 32  ← deny everything else

Router(config-router)# neighbor 203.0.113.1 prefix-list ALLOWED-IN in   ← filter inbound
```

**RPKI (Resource Public Key Infrastructure):**
RPKI cryptographically validates that an AS is authorized to announce a specific prefix. Each prefix owner creates a **ROA (Route Origin Authorization)** signed with their private key. Routers with RPKI validation reject routes from unauthorized origins.

```
Router(config)# router bgp 65001
Router(config-router)# bgp rpki server tcp 192.168.1.200 port 3323 refresh 600
Router(config-router)# neighbor 203.0.113.1 announce rpki state
Router# show bgp rpki servers
Router# show bgp rpki table
```

**Route filtering best practices (MANRS — Mutually Agreed Norms for Routing Security):**
- Filter prefixes smaller than /24 from customers (prefix length filtering)
- Filter your own prefixes on inbound (never accept your own routes back)
- Apply maximum prefix limits to neighbors (shut down if they send too many prefixes)

```
Router(config-router)# neighbor 203.0.113.1 maximum-prefix 1000 90   ← warn at 90%, shut at 1000
```

---

## Section 3D — DDoS Mitigation

**Types of DDoS attacks:**

| Attack type | Layer | Mechanism | Mitigation |
|---|---|---|---|
| Volumetric (UDP flood, ICMP flood) | 3 | Saturate bandwidth with junk traffic | Upstream scrubbing, ACLs, rate limiting |
| SYN flood | 4 | Exhaust TCP connection state table | SYN cookies, rate limiting, CoPP |
| Amplification (DNS, NTP, SSDP) | 7 | Small spoofed request → large response sent to victim | uRPF, rate limit UDP responses, BCP38 |
| Application layer (HTTP flood) | 7 | Legitimate-looking requests overwhelm web server | WAF, rate limiting, bot detection |

**SYN flood mitigation with TCP intercept:**
```
Router(config)# ip access-list extended SYN-PROTECT
Router(config-ext-nacl)# permit tcp any host 192.168.1.100 syn

Router(config)# ip tcp intercept list SYN-PROTECT
Router(config)# ip tcp intercept mode intercept                     ← router answers SYN, proxies
Router(config)# ip tcp intercept max-incomplete high 1100
Router(config)# ip tcp intercept max-incomplete low 900
```

> **Expert reference:** `ccie-expert.md` Section 4A — CoPP protects the router's own CPU from DDoS.

---

# Part 4 — Firewall Architecture and Zone-Based Firewall

---

## Section 4A — Stateless vs Stateful Firewalls

> **CCNP reference:** `ccnp.md` Section 5D — Zone-Based Firewall. Configuration commands are there.

**Stateless firewall (ACL-based):**
- Matches packets individually against rules
- Does not track connection state
- Must have explicit rules for both directions of traffic
- Fast but limited — cannot distinguish a new connection from return traffic

**Stateful firewall (ZBF, ASA):**
- Tracks the state of TCP/UDP connections in a state table
- Automatically allows return traffic for established sessions
- Understands application protocols — can inspect HTTP, FTP, DNS
- Drops packets that don't belong to any known session (even if they would match an ACL)

**Stateful table entry for a TCP connection:**
```
Src IP:Port       Dst IP:Port       Protocol  State      Timer
192.168.1.10:1024 → 8.8.8.8:443    TCP        ESTABLISHED 60s
```
When a packet arrives claiming to be from `8.8.8.8:443` to `192.168.1.10:1024`, the firewall checks the state table — if it matches an established session, it's allowed. If no matching entry exists, it's dropped.

---

## Section 4B — Firewall Deployment Models

**Single-tier (flat):** One firewall between internet and internal network. Simple but no segmentation inside.

**Two-tier (DMZ):** A DMZ (Demilitarized Zone) sits between two firewalls. Public-facing servers (web, email, DNS) live in the DMZ — reachable from the internet but isolated from the internal network.

```
Internet → [Outer Firewall] → DMZ (web/email/DNS servers)
                           → [Inner Firewall] → Internal LAN
```

**Three-tier (with server farm):** Adds a third layer for backend databases, separated from the web tier. A compromised web server cannot reach the database directly.

```
Internet → [Edge Firewall] → DMZ (web servers)
                          → [Internal Firewall] → App servers
                                               → [Core Firewall] → DB servers
```

---

## Section 4C — Cisco ASA Firewall Basics

The Cisco ASA (Adaptive Security Appliance) is a dedicated hardware/software firewall. It operates on security levels (0–100). Traffic from higher security to lower security is allowed by default. Traffic from lower to higher is denied by default.

```
interface GigabitEthernet 0/0
 nameif outside
 security-level 0
 ip address 203.0.113.1 255.255.255.252

interface GigabitEthernet 0/1
 nameif inside
 security-level 100
 ip address 192.168.1.1 255.255.255.0

interface GigabitEthernet 0/2
 nameif dmz
 security-level 50
 ip address 172.16.1.1 255.255.255.0
```

**Allow inbound traffic (lower to higher security):**
```
access-list OUTSIDE-IN extended permit tcp any host 172.16.1.10 eq 443
access-group OUTSIDE-IN in interface outside
```

**NAT on ASA:**
```
object network INTERNAL-NET
 subnet 192.168.1.0 255.255.255.0
 nat (inside,outside) dynamic interface    ← PAT using outside interface IP

object network WEB-SERVER
 host 172.16.1.10
 nat (dmz,outside) static 203.0.113.5     ← static NAT for DMZ server
```

**Verify:**
```
show conn                                  ← active connections in state table
show xlate                                 ← NAT translations
show access-list                           ← ACL hit counts
show asp drop                              ← accelerated security path drops (why packets were dropped)
```

---

## Section 4D — IDS and IPS

**IDS (Intrusion Detection System):** Monitors traffic and alerts on suspicious patterns. **Does not block** — it only alerts. Operates in promiscuous mode (copy of traffic).

**IPS (Intrusion Prevention System):** Sits inline in the traffic path. **Actively blocks** suspicious traffic. If the IPS fails, the network typically fails closed (traffic is blocked) or fails open (traffic passes through).

**Detection methods:**
| Method | How it works | Strength | Weakness |
|---|---|---|---|
| Signature-based | Matches known attack patterns | Low false positives | Misses new (zero-day) attacks |
| Anomaly-based | Establishes baseline, alerts on deviation | Catches unknown attacks | High false positives |
| Policy-based | Alerts on policy violations (e.g., P2P) | Precise | Requires detailed policy definition |
| Reputation-based | Blocks known bad IPs/domains | Easy to manage | Misses new malicious IPs |

**Cisco IOS IPS (basic inline IPS on a router):**
```
Router(config)# ip ips name IPS-RULE
Router(config)# ip ips signature-category
Router(config-ips-category)# category all
Router(config-ips-category-action)# retired true            ← retire all signatures
Router(config-ips-category)# category ios_ips basic
Router(config-ips-category-action)# retired false           ← enable just the basic IPS set

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip ips IPS-RULE in                       ← apply to inbound traffic

Router# show ip ips all                                     ← IPS status
Router# show ip ips statistics                              ← attack counts
```

---

# Part 5 — VPN and Encryption

---

## Section 5A — Encryption Fundamentals

> **Foundation reference:** `loftsallLayers.md` Section K — Layer 6 (SSL/TLS). `ccie-expert.md` Section 4C — FlexVPN.

**Symmetric encryption:** Same key encrypts and decrypts. Fast. Problem: how do you securely share the key with the other side?
- Algorithms: **AES-128, AES-256** (current standard), DES/3DES (legacy, avoid)

**Asymmetric encryption:** Public key encrypts, private key decrypts. Slow. Used to securely exchange symmetric keys.
- Algorithms: **RSA, ECDSA, Diffie-Hellman, ECDH**

**Hashing (integrity):** One-way function that produces a fixed-size fingerprint. Used to verify data hasn't been modified.
- Algorithms: **SHA-256, SHA-384, SHA-512** (current), MD5/SHA-1 (broken, avoid)

**Key exchange algorithms (DH groups):**
| DH Group | Algorithm | Key size | Status |
|---|---|---|---|
| Group 1 | DH | 768-bit | ❌ Broken |
| Group 2 | DH | 1024-bit | ❌ Weak |
| Group 5 | DH | 1536-bit | ❌ Avoid |
| Group 14 | DH | 2048-bit | ✅ Minimum acceptable |
| Group 19 | ECDH | 256-bit | ✅ Recommended |
| Group 20 | ECDH | 384-bit | ✅ Recommended |
| Group 21 | ECDH | 521-bit | ✅ Strong |

---

## Section 5B — PKI (Public Key Infrastructure)

PKI is the system of trusted authorities that issues and validates digital certificates. TLS, IPsec, and 802.1X all rely on PKI.

**Components:**
- **CA (Certificate Authority)** — trusted entity that signs certificates. If you trust the CA, you trust the certificates it signed.
- **Root CA** — the ultimate trust anchor. Usually kept offline (air-gapped) for security.
- **Intermediate CA** — signs end-entity certificates. Compromise of Intermediate CA is recoverable (revoke it).
- **Certificate** — contains: subject (who), public key (their key), issuer (who signed it), validity dates, signature.
- **CRL (Certificate Revocation List)** — list of revoked certificates. Checked before trusting a certificate.
- **OCSP (Online Certificate Status Protocol)** — real-time certificate status check (faster than CRL).

**Cisco IOS CA server (for internal PKI):**
```
Router(config)# ip http server
Router(config)# crypto pki server INTERNAL-CA
Router(cs-server)# no shutdown                              ← start the CA
Router(cs-server)# grant auto                              ← auto-approve certificate requests

Router# show crypto pki server
Router# show crypto pki certificates
```

**Enroll a device with the CA:**
```
Router(config)# crypto pki trustpoint INTERNAL-CA
Router(ca-trustpoint)# enrollment url http://192.168.1.1
Router(ca-trustpoint)# subject-name CN=R2,OU=LAB,O=COMPANY
Router(ca-trustpoint)# revocation-check none               ← skip CRL in lab
Router(config)# crypto pki authenticate INTERNAL-CA        ← download CA cert
Router(config)# crypto pki enroll INTERNAL-CA              ← request certificate
```

---

## Section 5C — IPsec VPN Deep Dive

> **CCNP reference:** `ccnp.md` Section 5E — IPsec VPN basic config. `ccie-expert.md` Section 4C — FlexVPN.

**IPsec modes:**
- **Transport mode** — encrypts only the payload. Original IP header is preserved. Used between two endpoints (host-to-host).
- **Tunnel mode** — encrypts the entire original packet and adds a new IP header. Used between gateways (site-to-site VPN).

**IPsec protocols:**
- **AH (Authentication Header)** — provides integrity and authentication only. No encryption. Rarely used.
- **ESP (Encapsulating Security Payload)** — provides encryption AND integrity. Always use ESP.

**IKE Phase 1 — ISAKMP SA (management channel):**
Establishes a secure, authenticated channel for IKE messages. Uses either:
- **Main Mode** — 6 messages, identity hidden, more secure
- **Aggressive Mode** — 3 messages, identity visible, faster but less secure

**IKE Phase 2 — IPsec SA (data channel):**
Negotiates the actual encryption parameters for data traffic. Uses **Quick Mode** (3 messages).

**Complete site-to-site IPsec VPN:**
```
-- Phase 1 policy --
Router(config)# crypto isakmp policy 10
Router(config-isakmp)# authentication pre-share
Router(config-isakmp)# encryption aes 256
Router(config-isakmp)# hash sha256
Router(config-isakmp)# group 14
Router(config-isakmp)# lifetime 86400
Router(config)# crypto isakmp key StrongKey123 address 203.0.113.2

-- Phase 2 transform set --
Router(config)# crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha256-hmac
Router(config-crypto-trans)# mode tunnel

-- Traffic to encrypt (crypto ACL) --
Router(config)# ip access-list extended VPN-TRAFFIC
Router(config-ext-nacl)# permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255

-- Crypto map --
Router(config)# crypto map VPNMAP 10 ipsec-isakmp
Router(config-crypto-map)# set peer 203.0.113.2
Router(config-crypto-map)# set transform-set TS-AES256
Router(config-crypto-map)# match address VPN-TRAFFIC
Router(config-crypto-map)# set pfs group14                 ← Perfect Forward Secrecy

Router(config)# interface gigabitEthernet 0/1
Router(config-if)# crypto map VPNMAP

-- Verify --
Router# show crypto isakmp sa                              ← Phase 1: should show QM_IDLE
Router# show crypto ipsec sa                               ← Phase 2: check encaps/decaps counters
Router# show crypto session                                ← active sessions
```

---

## Section 5D — SSL/TLS VPN (Remote Access)

SSL VPN provides remote access through a web browser or thin client — no pre-installed VPN software needed. The user authenticates to a web portal and can access internal resources over HTTPS.

**Cisco AnyConnect (SSL VPN):**
- Full tunnel: routes ALL traffic through the VPN (even internet traffic)
- Split tunnel: only routes corporate traffic through VPN, internet goes direct (more efficient)
- Clientless: browser-only access to web apps, RDP, SSH (no client install)

**ASA AnyConnect configuration:**
```
-- Enable webvpn --
webvpn
 enable outside
 anyconnect image disk0:/anyconnect-linux64-4.10.pkg 1
 anyconnect enable

-- IP pool for VPN clients --
ip local pool VPN-POOL 192.168.100.1-192.168.100.254 mask 255.255.255.0

-- Group policy --
group-policy VPN-POLICY internal
group-policy VPN-POLICY attributes
 vpn-tunnel-protocol ssl-client
 split-tunnel-policy tunnelspecified
 split-tunnel-network-list value SPLIT-TUNNEL-ACL
 dns-server value 192.168.1.53

-- Tunnel group --
tunnel-group VPN-USERS type remote-access
tunnel-group VPN-USERS general-attributes
 address-pool VPN-POOL
 default-group-policy VPN-POLICY
tunnel-group VPN-USERS webvpn-attributes
 group-alias Corporate_VPN enable
```

---

## Section 5E — MACsec (Layer 2 Encryption)

> **Expert reference:** `ccie-expert.md` Section 1B — Full MACsec configuration.

MACsec encrypts traffic between two directly connected devices (switch-to-switch or switch-to-host). Unlike IPsec which operates at Layer 3, MACsec encrypts the entire Ethernet frame at Layer 2 — including source and destination MAC addresses — providing true wire-level encryption.

**When to use MACsec vs IPsec:**
| Scenario | Use |
|---|---|
| Encrypting traffic on a campus LAN link | MACsec |
| Encrypting traffic across the internet | IPsec |
| Host-to-host within a data center | MACsec |
| Site-to-site across WAN | IPsec |
| Encrypting Layer 2 AND Layer 3 | MACsec (encrypts everything) |

---

# Part 6 — Identity and Access Management

---

## Section 6A — AAA Deep Dive

> **CCNP reference:** `ccnp.md` Section 5A — AAA. `ccie-expert.md` Section 4D — TACACS+ deep config.

**Authentication methods (from weakest to strongest):**

| Method | Strength | Notes |
|---|---|---|
| None | ❌ No security | Never use on production |
| Local username/password | Weak | No centralized management, passwords in config |
| TACACS+ / RADIUS with username/password | Medium | Centralized, encrypted |
| Certificate-based (PKI) | Strong | No passwords, cryptographic proof |
| Multi-factor (MFA) | Strong | Something you know + something you have |
| Certificate + MFA | Very strong | Used in Zero Trust architectures |

**Privilege levels on Cisco IOS (1–15):**
- Level 1 — User EXEC (`>` prompt) — show commands only
- Level 15 — Privileged EXEC (`#` prompt) — full access
- Levels 2–14 — Customizable

```
Router(config)# privilege exec level 5 show running-config  ← give level 5 access to show run
Router(config)# username operator privilege 5 secret Cisco123
```

**Role-Based Access Control (RBAC) with views:**
```
Router# enable view                                         ← enter root view
Router(config)# parser view HELPDESK
Router(config-view)# secret HelpDesk123
Router(config-view)# commands exec include ping
Router(config-view)# commands exec include traceroute
Router(config-view)# commands exec include show interfaces
```

---

## Section 6B — 802.1X and NAC (Network Access Control)

> **CCNP reference:** `ccnp.md` Section 5B — 802.1X configuration.

**NAC (Network Admission Control)** goes beyond 802.1X authentication — it also checks the **health** of the connecting device (posture assessment) before granting full network access.

**Posture checks can include:**
- Is antivirus installed and up to date?
- Is the OS patched to the required level?
- Is disk encryption enabled?
- Is the device joined to the corporate domain?

**Cisco ISE (Identity Services Engine)** is the enterprise platform for 802.1X, NAC, and guest access:
- Authenticates devices and users via 802.1X
- Checks device posture
- Assigns devices to VLANs or ACLs based on identity and posture
- Provides guest portal with self-registration or sponsor approval
- Logs every access attempt

**802.1X with MAB (MAC Authentication Bypass) for devices without 802.1X support (printers, cameras):**
```
Switch(config-if)# dot1x port-control auto
Switch(config-if)# mab                                     ← fall back to MAB if 802.1X fails
Switch(config-if)# authentication order dot1x mab          ← try 802.1X first, then MAB
Switch(config-if)# authentication priority dot1x mab
```

---

## Section 6C — RADIUS vs TACACS+ — When to Use Each

| Feature | RADIUS | TACACS+ |
|---|---|---|
| Standard | Open (RFC 2865) | Cisco proprietary |
| Transport | UDP 1812/1813 | TCP 49 |
| Encryption | Password only | Entire packet |
| AAA separation | Combined | Separate (can use different servers for A, A, A) |
| Command authorization | Limited | Full per-command authorization |
| Primary use | Network access (802.1X, VPN, Wi-Fi) | Device administration (router/switch login) |
| Accounting | Yes (less granular) | Yes (full command accounting) |

**Rule of thumb:**
- **RADIUS** for controlling **who can access the network** (endpoint authentication)
- **TACACS+** for controlling **what admins can do on network devices** (device administration)

---

# Part 7 — Wireless Security

---

## Section 7A — Wireless Threats

**Evil Twin (Rogue AP):** Attacker sets up an AP with the same SSID as a legitimate network. Users connect to the attacker's AP instead — their traffic is captured (man-in-the-middle).

**Deauthentication attack:** 802.11 management frames are unauthenticated by default. An attacker sends spoofed deauth frames — disconnecting all clients from an AP (DoS). **WPA3 addresses this with Protected Management Frames (PMF).**

**Passive eavesdropping:** 802.11 frames broadcast through the air. Without encryption, all traffic is readable.

**WPS PIN brute force:** WPS (Wi-Fi Protected Setup) has a known design flaw — the 8-digit PIN can be brute-forced in hours. **Always disable WPS.**

---

## Section 7B — Wireless Security Standards

> **CCNP reference:** `ccnp.md` Section 6C — WPA/WPA2/WPA3 comparison table.

**WPA2 Enterprise (802.1X) — required for corporate networks:**
```
WLC Configuration:
  SSID: Corp-WiFi
  Security: WPA2 Enterprise
  Auth server: RADIUS (Cisco ISE at 192.168.1.200)
  Encryption: AES-CCMP

Client:
  EAP method: EAP-TLS (certificate) or PEAP-MSCHAPv2 (username/password)
```

**Protected Management Frames (PMF/802.11w):**
Encrypts management frames (deauth, disassoc) to prevent spoofed deauth attacks.
```
WLC: WLAN → Security → Layer 2 → PMF: Required
```

**Rogue AP detection:**
- WLC passively scans all channels for unknown APs
- Classifies them as: Friendly (known), Rogue (unknown), Malicious (connected to our network)
- Can trigger containment (send deauth to rogue AP's clients)

```
WLC# show rogue ap summary
WLC# show rogue client summary
```

---

# Part 8 — Detection, Logging, and Response

---

## Section 8A — Logging Architecture

> **Foundation reference:** `loftsallLayers.md` Section L — Syslog. Configuration commands there.

Every security event must be logged. Without logs, you cannot detect attacks, investigate incidents, or prove compliance.

**Logging sources:**
| Source | What it logs | Protocol |
|---|---|---|
| Routers/switches | Interface events, ACL hits, routing changes, login attempts | Syslog |
| Firewalls | Allowed/denied connections, NAT translations | Syslog |
| IPS | Attack signatures triggered | Syslog |
| AAA server | Authentication success/failure, commands executed | TACACS+ accounting, RADIUS accounting |
| DNS server | All DNS queries (reveals malware C2 traffic) | DNS logging |
| DHCP server | IP assignments (maps MAC to IP to time) | DHCP snooping, DHCP logs |

**Configure comprehensive logging:**
```
Router(config)# logging 192.168.1.200                     ← syslog server
Router(config)# logging trap informational                 ← send level 6 and above
Router(config)# logging buffered 65536 informational       ← local buffer
Router(config)# logging source-interface loopback 0       ← consistent source IP
Router(config)# service timestamps log datetime msec       ← millisecond timestamps
Router(config)# service timestamps debug datetime msec
Router(config)# login on-success log                       ← log successful logins
Router(config)# login on-failure log                       ← log failed logins
Router(config)# archive
Router(config-archive)# log config
Router(config-archive-log-cfg)# logging enable
Router(config-archive-log-cfg)# notify syslog              ← log all config changes
```

**Log ACL hits (critical for security monitoring):**
```
Router(config-ext-nacl)# deny ip any any log               ← log everything that hits deny
Router(config-ext-nacl)# permit ip any any log             ← log permitted traffic too (verbose)
```

---

## Section 8B — SIEM (Security Information and Event Management)

A SIEM collects logs from all sources, correlates events, and generates alerts. It answers: "Is this sequence of events across multiple systems an attack?"

**Example correlation rule:**
```
IF: failed SSH login from same IP > 10 times in 60 seconds
THEN: alert "Brute force attack detected" + block IP at edge firewall
```

**Key SIEM capabilities:**
- Log aggregation from all sources
- Real-time correlation and alerting
- Long-term log retention for forensics and compliance
- Threat intelligence integration (known bad IPs, domains, file hashes)
- Dashboard and reporting for compliance (PCI-DSS, SOX, HIPAA)

---

## Section 8C — NetFlow for Security Monitoring

NetFlow records metadata about every flow through a router — source IP, destination IP, port, protocol, bytes, packets — without capturing the payload. Used to detect anomalies, identify heavy hitters, and investigate incidents.

```
Router(config)# ip flow-export version 9
Router(config)# ip flow-export destination 192.168.1.250 2055   ← send to NetFlow collector
Router(config)# ip flow-export source loopback 0

Router(config-if)# ip flow ingress                             ← capture inbound flows
Router(config-if)# ip flow egress                              ← capture outbound flows

Router# show ip flow export                                    ← export statistics
Router# show ip cache flow                                     ← flow cache (local)
```

**Security use cases for NetFlow:**
- Detect port scanning (one source → many destinations, many ports, few bytes)
- Detect data exfiltration (one source → one external destination, large byte count, long duration)
- Detect DDoS (many sources → one destination, same port, synchronized start)
- Detect C2 beaconing (periodic small flows to same external IP at regular intervals)

---

## Section 8D — Incident Response Process

**NIST Incident Response Framework (SP 800-61):**

```
1. PREPARATION
   - Security policies and procedures documented
   - Logging and monitoring in place
   - Incident response team trained
   - Contact lists, tools, and playbooks ready

2. DETECTION AND ANALYSIS
   - Alert fires in SIEM or IDS
   - Analyst reviews logs and determines if it's a real incident
   - Classify severity: low / medium / high / critical
   - Document timeline and affected systems

3. CONTAINMENT
   Short-term: isolate affected systems (block IP, disable account, quarantine endpoint)
   Long-term: implement permanent controls (patch, reconfigure, segment)
   Evidence preservation: take memory dumps and disk images BEFORE cleaning

4. ERADICATION
   - Remove malware, unauthorized access, compromised credentials
   - Patch the vulnerability that was exploited
   - Verify no persistence mechanisms remain

5. RECOVERY
   - Restore systems from clean backups
   - Gradually restore to production with monitoring
   - Verify systems are clean before bringing back online

6. POST-INCIDENT ACTIVITY (Lessons Learned)
   - Document what happened, timeline, root cause
   - What detection controls failed?
   - What response steps worked or didn't?
   - Update policies, monitoring, and playbooks
```

---

# Part 9 — Compliance and Security Frameworks

---

## Section 9A — Key Security Frameworks

**NIST Cybersecurity Framework (CSF):**
Five functions — Identify, Protect, Detect, Respond, Recover. Used to assess and improve security posture.

**CIS Controls (Center for Internet Security):**
18 prioritized controls. The first 6 (basic controls) provide the highest return on security investment:
1. Inventory of authorized and unauthorized devices
2. Inventory of authorized and unauthorized software
3. Secure configurations for hardware and software
4. Continuous vulnerability assessment and remediation
5. Controlled use of administrative privileges
6. Maintenance, monitoring, and analysis of audit logs

**ISO 27001:**
International standard for information security management systems (ISMS). Requires documented policies, risk assessment, and continuous improvement.

---

## Section 9B — Key Compliance Standards

| Standard | Industry | Key network requirements |
|---|---|---|
| **PCI-DSS** | Payment cards | Segment cardholder data, quarterly scans, no default passwords, encrypt data in transit |
| **HIPAA** | Healthcare | Encrypt PHI in transit and at rest, audit logs, access controls |
| **SOX** | Public companies | Audit trails for financial systems, change management |
| **GDPR** | EU personal data | Encrypt personal data, breach notification within 72 hours |
| **NIST 800-53** | US government | Comprehensive control catalog covering all security domains |

---

# Part 10 — Security Hardening Checklist

This checklist aligns with every file in this series:

```
-- Physical (Layer 1) --
[ ] Lock network equipment in secured cabinets
[ ] Disable all unused switch ports (shutdown + unused VLAN)
[ ] Enable UDLD on all fiber links           (ccie-expert.md Section 1A)

-- Layer 2 --
[ ] Disable DTP on all access ports (switchport nonegotiate)
[ ] Change native VLAN to unused VLAN (double-tag prevention)
[ ] Enable DHCP snooping on all VLANs       (this file Section 2F)
[ ] Enable Dynamic ARP Inspection           (this file Section 2C)
[ ] Enable port security or 802.1X          (ccnp.md Section 5B)
[ ] Enable BPDU Guard on all access ports   (loftsallLayers.md Section G)
[ ] Enable Root Guard on distribution ports (ccie-expert.md Section 1A)
[ ] Deploy MACsec on critical links         (ccie-expert.md Section 1B)

-- Layer 3 --
[ ] Enable uRPF on all external interfaces  (ccie-expert.md Section 4B)
[ ] Apply anti-spoofing ACLs on edge        (this file Section 3B)
[ ] Deploy RPKI for BGP validation          (this file Section 3C)
[ ] Apply maximum-prefix limits to BGP peers
[ ] Enable CoPP to protect router CPU       (ccie-expert.md Section 4A)

-- Remote Access --
[ ] Disable Telnet on all devices           (loftsallLayers.md Section J)
[ ] Enforce SSH v2 only (ip ssh version 2)  (loftsallLayers.md Section J)
[ ] Use RSA 2048-bit or ECDSA keys minimum
[ ] Configure exec-timeout on all VTY lines
[ ] Enable login block-for (brute force protection):
    Router(config)# login block-for 300 attempts 5 within 60
[ ] Log all logins (login on-success log / login on-failure log)
[ ] Use TACACS+ for device administration   (ccie-expert.md Section 4D)

-- Encryption --
[ ] Encrypt all management traffic (SSH, HTTPS, SNMPv3)
[ ] Deploy IPsec or FlexVPN for all site-to-site connectivity
[ ] Use AES-256 and SHA-256 minimum for IPsec
[ ] Use DH Group 14 minimum (Groups 19/20 preferred)
[ ] Deploy TLS 1.2 minimum (TLS 1.3 preferred) for all web services
[ ] Enable Perfect Forward Secrecy (PFS) on IPsec

-- Passwords and Accounts --
[ ] Enable password encryption: service password-encryption
[ ] Use enable secret (not enable password — MD5 vs clear text)
[ ] Remove all default accounts
[ ] Enforce minimum password complexity
[ ] Use AAA with centralized authentication (ISE/TACACS+)

-- Logging and Monitoring --
[ ] Send logs to centralized syslog server  (loftsallLayers.md Section L)
[ ] Enable NTP authentication and sync      (loftsallLayers.md Section L)
[ ] Log all ACL deny hits                   (this file Section 8A)
[ ] Log all config changes                  (this file Section 8A)
[ ] Enable NetFlow on edge interfaces       (this file Section 8C)
[ ] Configure SNMP v3 only (never v1/v2c)   (loftsallLayers.md Section L)
[ ] Deploy SIEM for log correlation         (this file Section 8B)

-- Device Hardening --
[ ] Remove unused services:
    no ip http server (unless needed)
    no cdp run (or limit to trusted ports)
    no ip proxy-arp
    no ip directed-broadcast
    no ip source-route
[ ] Enable Control Plane Policing           (ccie-expert.md Section 4A)
[ ] Set banners (legal notice before login):
    Router(config)# banner login ^Authorized access only. All activity logged.^
[ ] Disable unused routing protocols
[ ] Authenticate routing protocols (OSPF, EIGRP, BGP MD5/SHA keys)
```

**Routing protocol authentication (often skipped — attackers can inject fake routes):**
```
-- OSPF MD5 authentication --
Router(config-if)# ip ospf authentication message-digest
Router(config-if)# ip ospf message-digest-key 1 md5 OspfKey123

-- EIGRP authentication --
Router(config)# key chain EIGRP-KEYS
Router(config-keychain)# key 1
Router(config-keychain-key)# key-string EigrpKey123
Router(config-if)# ip authentication mode eigrp 100 md5
Router(config-if)# ip authentication key-chain eigrp 100 EIGRP-KEYS

-- BGP MD5 authentication --
Router(config-router)# neighbor 203.0.113.2 password BgpKey123
```

---

## Cross-Reference Index — Where to Find Everything

| Security topic | Primary file | Section |
|---|---|---|
| OSI layer understanding (foundation) | `loftsallLayers.md` | Parts 1–4 |
| VLANs, ARP, STP, EtherChannel | `loftsallLayers.md` | Part 3 |
| SSH, Telnet, VTY config | `loftsallLayers.md` | Section J |
| DNS, DHCP, NTP, SNMP, Syslog | `loftsallLayers.md` | Section L |
| ACLs (basic to advanced) | `loftsallLayers.md` Step 7 + `ccnp.md` Section 5C | — |
| Zone-Based Firewall | `ccnp.md` | Section 5D |
| AAA (RADIUS + TACACS+) | `ccnp.md` | Section 5A |
| 802.1X port authentication | `ccnp.md` | Section 5B |
| IPsec VPN | `ccnp.md` | Section 5E |
| DMVPN | `ccnp.md` | Section 5E |
| Wireless security | `ccnp.md` | Section 6C |
| CoPP | `ccie-expert.md` | Section 4A |
| uRPF | `ccie-expert.md` | Section 4B |
| FlexVPN (IKEv2) | `ccie-expert.md` | Section 4C |
| MACsec | `ccie-expert.md` | Section 1B |
| TACACS+ deep config | `ccie-expert.md` | Section 4D |
| RPKI (BGP security) | This file | Section 3C |
| VLAN hopping / DAI / DHCP snooping | This file | Sections 2B–2F |
| ARP spoofing | This file | Section 2C |
| Firewall architecture (ASA) | This file | Sections 4A–4D |
| IDS/IPS | This file | Section 4D |
| PKI and certificates | This file | Section 5B |
| SSL/TLS VPN (AnyConnect) | This file | Section 5D |
| Incident response | This file | Section 8D |
| Compliance frameworks | This file | Part 9 |
| Full hardening checklist | This file | Part 10 |

---

# Part 11 — Endpoint, Web, Email, and Cloud Security

Network security fails if the endpoints and the applications they use are wide open. This part covers the layers around the network: the devices themselves, the web and email channels attackers abuse most, and the cloud where most enterprises now run.

---

## Section 11A — Endpoint Security

The endpoint (PC, laptop, server, phone) is where attackers land after bypassing network controls. Endpoint security is the last line of defense — and often the first thing an attacker disables.

**Endpoint security layers:**

| Layer | Tool | What it stops |
|---|---|---|
| Prevention | Antivirus / NGAV | Known malware signatures, common malware behaviors |
| Detection | EDR (Endpoint Detection and Response) | Suspicious process chains, lateral movement, living-off-the-land attacks |
| Extended detection | XDR | Correlates endpoint, network, email, and cloud telemetry in one console |
| Hardening | Host firewall, application allowlisting, disk encryption | Exploitation, unknown payloads, data theft from stolen devices |
| Hygiene | Patch management, disabling legacy protocols (SMBv1, LLMNR) | Wormable exploits (WannaCry spread over SMBv1) |

**EDR capabilities a network security engineer should understand:**
- **Process tree visibility** — sees that `outlook.exe → word.exe → powershell.exe -enc ...` chain that signals a phishing payload
- **Behavioral detection** — flags a process that encrypts thousands of files in seconds (ransomware), regardless of signature
- **Rollback remediation** — undoes file changes made during an attack
- **Isolation** — cuts the endpoint off the network remotely while keeping the EDR agent connected

**Key endpoint attacks to know:**
| Attack | Mechanism | Endpoint control |
|---|---|---|
| Ransomware | Encrypts files, demands payment | EDR behavioral detection, offline backups |
| Trojan / RAT | Malware with remote access | NGAV, application allowlisting |
| Living-off-the-land | Attacker uses built-in tools (PowerShell, WMI) | Restrict PowerShell with Constrained Language Mode, script-block logging |
| Credential dumping | Reads passwords from memory (Mimikatz) | EDR memory protection, disable writable LSASS access |
| USB-borne malware | Spreads via removable media | Disable USB ports or enforce read-only |

**Hardening a Windows endpoint (representative checklist):**
```
[ ] BitLocker or equivalent full-disk encryption enabled
[ ] Host firewall on, default deny inbound
[ ] SMBv1 and LLMNR disabled
[ ] LAPS (Local Admin Password Solution) — unique local admin password per machine
[ ] PowerShell script-block logging + transcription enabled
[ ] Office macros blocked from the internet zone
[ ] Automatic patching (or defined patch SLA) for OS and browsers
[ ] EDR agent installed, reporting, and tamper-protected
```

---

## Section 11B — Web Security (WAF and Proxy)

**Web Application Firewall (WAF):**
A WAF inspects HTTP/HTTPS traffic at Layer 7 and blocks attacks that target the application itself — things a network firewall cannot see because the packets are perfectly legitimate HTTP.

**What a WAF stops (OWASP Top 10 highlights):**
| Attack | What it does | WAF defense |
|---|---|---|
| SQL injection | Malicious SQL in form fields to read/alter the database | Inspect and reject anomalous query strings |
| Cross-site scripting (XSS) | Injects attacker JavaScript into pages other users view | Sanitize/encode output, reject script payloads |
| Command injection | Tricks the server into running OS commands | Pattern-match dangerous strings (`;`, `&&`, `$(...)`) |
| File upload abuse | Uploads a web shell disguised as an image | Inspect file content, not just extension |
| Layer 7 DDoS | Floods expensive application endpoints (login, search) | Rate limit per source/session |

**Network firewall vs WAF:**
- Network firewall: decides based on IP, port, connection state — "is this valid TCP to port 443?"
- WAF: decides based on HTTP content — "is this a valid request for this application?"

**Proxy (forward and reverse):**
- **Forward proxy** — sits in front of your users. Enforces web policy: block malware domains, category filtering (gambling, social media), SSL inspection, authentication and logging of who went where.
- **Reverse proxy** — sits in front of your servers. Terminates TLS, load balances, hides server IPs, applies WAF rules.

**Proxy policy concepts:**
```
[ ] SSL inspection enabled (without it, 90% of traffic is a black box)
[ ] URL category filtering with an approved business-use baseline
[ ] Block known-bad domains via threat feeds
[ ] Enforce authentication (tie web access to AD/IdP identity)
[ ] Log all allowed and denied requests to the SIEM
[ ] Block anonymizers and unauthorized VPN/proxy evasion services
```

---

## Section 11C — Email Security

Email is the number one initial access vector in real breaches — most incidents start with a phishing message.

**Email attack types:**
| Attack | Description |
|---|---|
| Phishing | Mass fraudulent email harvesting credentials or delivering malware |
| Spear phishing | Targeted email using researched details (job title, projects) |
| Business Email Compromise (BEC) | Impersonates an executive or vendor to redirect payments — no malware, no links, pure social engineering |
| Account takeover (ATO) | Stolen mailbox used to launch internal phishing |

**Email authentication protocols — how receiving servers verify the sender:**

| Protocol | What it does | DNS record | Stops |
|---|---|---|---|
| **SPF** | Lists which servers may send mail for your domain | TXT | Direct spoofing of your domain |
| **DKIM** | Cryptographically signs each message so tampering breaks the signature | TXT (public key) | Message modification in transit |
| **DMARC** | Tells receivers what to do when SPF/DKIM fail (none/quarantine/reject) and where to send reports | TXT | Spoofed display-name and domain abuse |

**Example DNS records:**
```
example.com.   IN TXT  "v=spf1 ip4:203.0.113.10 include:_spf.provider.net -all"

selector._domainkey.example.com. IN TXT
  "v=DKIM1; k=rsa; p=MIIBIjANBgkqh..."

_dmarc.example.com. IN TXT
  "v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@example.com; pct=100"
```

**Reading `p=` policy strength:**
- `p=none` — monitor only (start here to tune records)
- `p=quarantine` — suspicious mail goes to junk
- `p=reject` — spoofed mail is dropped at the gateway

**Email security gateway controls:**
```
[ ] SPF + DKIM + DMARC enforced at p=reject for your own domain
[ ] Attachment sandboxing (detonate attachments before delivery)
[ ] Block macro-enabled attachments from external senders
[ ] Impersonation/lookalike-domain detection (paypa1.com, examp1e.com)
[ ] URL rewriting and time-of-click scanning
[ ] Outbound mail inspection (detect data exfiltration and internal compromise)
[ ] User reporting button for suspected phishing (feeds detection + training lists)
```

---

## Section 11D — Cloud Security

Most enterprises are hybrid — part on-premises, part cloud. The network security engineer must secure both and the connections between them.

**Shared Responsibility Model — who secures what:**

| Layer | On-premises | IaaS (EC2, VM) | PaaS (RDS, Lambda) | SaaS (M365) |
|---|---|---|---|---|
| Data classification/access | You | You | You | You |
| Identity and access | You | You | You | You |
| OS patching/hardening | You | You | Provider | Provider |
| Network controls (SG, firewall) | You | You | Provider | Provider |
| Physical hardware | You | Provider | Provider | Provider |

The higher up the stack you go, the more the provider owns — but **identity and data security are always yours**.

**Cloud network security objects (AWS examples — Azure/GCP equivalents exist):**

| Object | Purpose | Network analogy |
|---|---|---|
| **Security Group** | Stateful allow-list attached to an instance/subnet | Host firewall with default-deny inbound |
| **Network ACL** | Stateless filter on a subnet | Router ACL |
| **VPC** | Private isolated network in the cloud | Your LAN / VLAN space |
| **Transit Gateway** | Cloud router connecting VPCs and site VPNs | Core router |
| **Direct Connect / ExpressRoute** | Dedicated private circuit to your data center | Private WAN link |

**Cloud-specific risks:**
- **Public S3 buckets / open storage** — classic cause of data leaks; block public access at the account level
- **Over-permissive IAM** — wildcard policies (`Action: "*"`) grant attackers everything; enforce least privilege
- **Exposed management ports** — RDP/SSH open to `0.0.0.0/0`; require bastion hosts or VPN-only access
- **Unmonitored regions** — attackers cryptomine in regions nobody watches; enable global logging (CloudTrail/Activity Log)
- **Intermittent cross-connect trust** — site-to-Cloud VPN and Direct Connect must be encrypted, monitored, and treated as perimeter links

**Direct Connect IPsec — aligning with Part 5 of this file:**
Private circuits still need encryption where mandated. Use IPsec over Direct Connect exactly as in Section 5C — the network concepts translate directly.

---

# Part 12 — IPv6 Security and Firewall HA / NAT Deep Dive

---

## Section 12A — IPv6 Attacks and Defenses

> **Foundation reference:** `loftsallLayers.md` Section B — IPv6 addressing and NDP replacing ARP. Every attack here abuses NDP/DHCPv6 the same way its IPv4 twin abuses ARP/DHCP.

IPv6 is not automatically secure — it introduces its own Layer 2 attack surface, and many networks run dual-stack without realizing their IPv6 controls are missing.

**IPv6 attack map (with the IPv4 equivalent):**

| Attack | Mechanism | IPv4 equivalent | Defense |
|---|---|---|---|
| Rogue RA | Attacker sends router advertisements making themselves the default gateway | Rogue DHCP | RA Guard |
| NDP spoofing | Forged neighbor advertisements poison the neighbor cache | ARP spoofing | NDP inspection (where supported), RA Guard, cryptographic ND (SEND) |
| DHCPv6 rogue server | Attacker answers DHCPv6 solicit requests | Rogue DHCP | DHCPv6 Guard |
| IPv6 tunnel smuggling | Malware builds tunnels over IPv6 ( Teredo, ISATAP) to bypass IPv4-only monitoring | No direct equivalent | Block tunnel protocols at the edge; monitor IPv6 NetFlow |
| Dual-stack blind spot | IPv4 is firewalled and logged; IPv6 is neither | — | Apply identical ACL/firewall policy to both stacks |

**Configuring the defenses:**
```
-- RA Guard: block rogue router advertisements on access ports --
Switch(config)# ipv6 nd raguard policy HOST-POLICY
Switch(config-nd-raguard)# device-role host               ← ports face end hosts, not routers

Switch(config-if)# ipv6 nd raguard attach-policy HOST-POLICY

-- DHCPv6 Guard: block rogue DHCPv6 servers on access ports --
Switch(config)# ipv6 dhcp guard policy CLIENT-POLICY
Switch(config-dhcp-guard)# device-role client

Switch(config-if)# ipv6 dhcp guard attach-policy CLIENT-POLICY

-- Verify --
Switch# show ipv6 nd raguard statistics
Switch# show ipv6 dhcp guard statistics

-- Edge: filter IPv6 like IPv4 --
Router(config)# ipv6 access-list EDGE-IN-v6
Router(config-ipv6-acl)# deny ipv6 any 2001:db8::/32 log    ← block your own prefix from outside
Router(config-ipv6-acl)# permit tcp any any established
Router(config-ipv6-acl)# permit ipv6 any any
Router(config-if)# ipv6 traffic-filter EDGE-IN-v6 in
```

**Operational rule:** if you run dual-stack, audit both stacks with the same hardening checklist from Part 10 — the IPv6 path is routinely forgotten and is a favorite attacker pivot.

---

## Section 12B — Firewall and Edge High Availability

A security device that is a single point of failure is an availability problem (and attackers don't need to defeat a firewall that crashed).

**HA models:**
| Model | How it works | Failover speed |
|---|---|---|
| Active/standby (cold) | Standby boots when active dies | Minutes |
| Active/standby (hot) | Standby keeps synced state, takes over on failover | Sub-second |
| Active/active | Both firewalls forward traffic simultaneously | No failover needed; both degrade gracefully |

**Cisco ASA failover (hot standby):**
```
-- Primary (active) --
failover lan unit primary
failover lan interface FOCTRL gigabitEthernet 0/3
failover interface ip FOCTRL 10.255.255.1 255.255.255.252 standby 10.255.255.2
failover link FOCTRL
failover key SharedFailoverKey
failover

-- Secondary (standby): configure only the failover interface, then --
failover lan unit secondary
failover lan interface FOCTRL gigabitEthernet 0/3
failover interface ip FOCTRL 10.255.255.1 255.255.255.252 standby 10.255.255.2
failover key SharedFailoverKey
failover
```

**Verify:**
```
ASA# show failover state
ASA# show failover         ← active/standby role, sync status
ASA# show monitor-interface
```

**Design notes:**
- The failover link must be dedicated — never share it with data traffic
- State replication must cover the connection table or every failover drops user sessions
- Test failover deliberately in maintenance windows — untested HA is a rumor, not a control
- Pair HA with diverse ISP uplinks (and the FHRP technologies in `ccnp.md` Part 2 for gateway redundancy)

---

## Section 12C — NAT as a Security Boundary — and Its Limits

> **Foundation reference:** `loftsallLayers.md` Section B — private RFC 1918 ranges that NAT translates.

**What NAT genuinely does for security:**
- Hides internal addressing from outside observers
- Blocks unsolicited inbound sessions by default — a PAT translation only exists after an inside host initiates it
- Absorbs reconnaissance: external scans see the public IP, not your RFC 1918 layout

**What NAT does NOT do (a persistent misconception):**
- NAT is **not** encryption — internal traffic still needs TLS/IPsec
- NAT is **not** a firewall — it provides no application inspection, no rate limiting, no signature detection
- NAT does not stop outbound callbacks, credential phishing, or tunneling — an attacker inside initiates outbound, and NAT happily translates it

**NAT/PAT on IOS:**
```
-- PAT (many inside hosts share one public IP) --
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload
Router(config-if)# ip nat inside
Router(config-if)# ip nat outside

-- Static NAT (publish one internal server) --
Router(config)# ip nat inside source static tcp 192.168.1.100 443 203.0.113.5 443

-- Verify --
Router# show ip nat translations
Router# show ip nat statistics
Router# clear ip nat translation *
```

**Rule:** treat NAT as a convenience and a mild obscurity control. The actual boundary control is the stateful firewall policy (Part 4) applied alongside it — with `deny` inbound plus explicit `permit` for published services.

---

# Part 13 — Vulnerability Management, Penetration Testing, SOC Operations, and Threat Landscape

---

## Section 13A — Vulnerability Management

Vulnerability management is a continuous cycle, not a one-time scan. A security engineer runs it like a production pipeline.

**The cycle:**
```
Discover → Prioritize → Remediate/Mitigate → Verify → Report
   ↑                                                          |
   └────────────── continuous re-scanning ←───────────────────┘
```

**Scanning types:**
| Type | How it works | Coverage |
|---|---|---|
| Unauthenticated network scan | Probes ports/services from outside | Surface view only |
| Authenticated network scan | Logs into hosts, reads installed software/patch levels | Deep, accurate inventory |
| Web application scan | Crawls the app for injection/XSS/misconfig | Layer 7 |
| Agent-based reporting | Endpoint agents report software inventory continuously | Most complete, always on |

**CVSS scoring (how vulnerabilities are rated):**
Base Score 0–10, driven by metrics like attack vector (network/adjacent/local/physical), complexity, privileges required, user interaction, and impact on confidentiality/integrity/availability.

| CVSS band | Severity | Typical SLA to patch |
|---|---|---|
| 9.0–10.0 | Critical | 24–72 hours |
| 7.0–8.9 | High | 7–14 days |
| 4.0–6.9 | Medium | 30 days |
| 0.1–3.9 | Low | Next maintenance window |

**Prioritize beyond the raw score:**
- Is the asset internet-facing? A medium CVSS on the DMZ beats a critical CVSS on an isolated build server
- Is there a public exploit? Exploitability outranks theoretical severity
- Is the vulnerable service actually running? Compensating controls (ACL, config hardening) may downgrade urgency

---

## Section 13B — Penetration Testing Basics

Penetration testing ethically attacks your own environment to validate controls. **Authorization is everything — written scope and sign-off before any packet is sent.**

**The five phases:**
```
1. RECONNAISSANCE — gather target info
   Passive: WHOIS, certificate transparency logs, DNS records, job postings
   Active: port scanning, service fingerprinting, enumeration

2. SCANNING & ENUMERATION — map the attack surface
   nmap -sV -sC -p- target      ← version detection + scripts, all ports
   Identify versions against CVE feeds → candidate vulnerabilities

3. EXPLOITATION — prove the weakness is real
   Only with authorization; one controlled action at a time, fully logged

4. POST-EXPLOITATION — measure blast radius
   Privilege escalation? Lateral movement? What data was reachable?

5. REPORTING — the actual deliverable
   Executive summary, findings ranked by risk, reproduction steps, remediation plan
```

**Representative scanning commands (use only against assets you own or are authorized to test):**
```
nmap -sn 192.168.1.0/24            ← host discovery only (ping sweep)
nmap -sS -p 1-1024 target          ← TCP SYN scan, well-known ports
nmap -sV --version-intensity 5 target   ← service/version fingerprinting
nmap -O target                      ← OS detection
```

**Defense-side takeaway:** every finding maps back to controls in earlier parts — patching (11A), ACLs (3B), firewall rules (4A), WAF (11B), hardening checklist (10). The pentest report is a checklist audit by other means.

---

## Section 13C — SOC Operations

A Security Operations Center is where detections become responses. Network security engineers feed the SOC and consume its intelligence.

**SOC tiers:**
| Tier | Role | Examples of work |
|---|---|---|
| Tier 1 — Alert triage | Triage and initial investigation | "SIEM flagged 10 failed SSH logins — real brute force or a misconfigured script?" |
| Tier 2 — Incident investigation | Deep-dive confirmed alerts | Trace a compromised account's activity across VPN, firewall, and endpoint logs |
| Tier 3 — Threat hunting | Proactive, hypothesis-driven | "Assume BEC persistence — hunt for suspicious inbox rules across the estate" |
| Engineering/IR | Tooling and response | Tune detections, build playbooks, run incident response (Section 8D) |

**MITRE ATT&CK — the shared language of offense and defense:**
A knowledge base indexing real attacker behaviors into tactics (the goal) and techniques (how). Use it to map both your gaps and your detections.

| Tactic (attacker goal) | Example techniques | Detection/control points from this file |
|---|---|---|
| Initial access | Phishing, exploitation of public-facing app | Email security (11C), WAF (11B), patching (13A) |
| Execution | Malicious script interpreters, user execution | EDR behavioral rules (11A) |
| Persistence | New accounts, scheduled tasks, rogue devices | AAA/command accounting (`ccie-expert.md` 4D), config-change logging (8A) |
| Privilege escalation | Credential dumping, token manipulation | EDR memory protection, LAPS (11A) |
| Lateral movement | Credential reuse, exploiting flat networks | Segmentation/VLANs, PVLANs (`ccnp.md` 1B), ZBF (4) |
| Command & control | Encoded DNS/HTTP callbacks | NetFlow analytics (8C), egress filtering (3B) |
| Exfiltration | Upload to cloud storage, oversized transfers | NetFlow volume anomalies (8C), proxy logging (11B) |

**Threat hunting loop:**
```
Hypothesis ("C2 beacons at fixed intervals")
   → Pull data (NetFlow, DNS logs, proxy logs, EDR telemetry)
   → Analyze (periodicity, byte-size symmetry, JA3/TLS fingerprints)
   → Validate (pivot to endpoint, confirm benign or malicious)
   → Feed back (new SIEM rule, new blocklist entry)
```

---

## Section 13D — Threat Landscape: Ransomware, Phishing, and C2

**The ransomware kill chain — and where each link breaks:**

| Stage | Attacker action | Breaking the chain |
|---|---|---|
| Delivery | Phishing email / exposed service / VPN flaw | Email controls (11C), patching (13A), MFA on remote access (6A) |
| Execution | Macro or dropper runs | Endpoint hardening, block macros (11A) |
| Persistence | New accounts, scheduled tasks | Change logging (8A), tiered admin accounts (6A) |
| Lateral movement | Credential reuse over SMB/RDP | Segmentation (Part 2/VLANs), disable SMBv1 (11A) |
| Data theft (double extortion) | Exfiltration before encryption | Egress control (3B), NetFlow exfil detection (8C) |
| Encryption | Mass file encryption | EDR behavioral detection, application allowlisting |
| Extortion | Leak-site threat | Immutable offline backups, IR plan (8D) |

**Command-and-control (C2) traffic patterns to recognize:**
- **Beaconing** — small, regular-interval callbacks (detect via NetFlow periodicity, Section 8C)
- **DNS tunneling** — absurdly long, high-volume TXT/NULL queries to one domain (review DNS server logs, Section 8A)
- **Domain fronting / CDN abuse** — TLS sessions to legitimate-looking CDNs with anomalous SNI
- **Dead-drop resolvers** — malware reads encoded instructions from public services (social media posts, public paste sites)

**Anti-phishing program elements (technical + human):**
```
[ ] DMARC p=reject for owned domains (11C)
[ ] Attachment sandboxing and URL rewriting at the gateway
[ ] Lookalike-domain monitoring and takedown process
[ ] MFA on every external-facing login (phished password alone is then useless)
[ ] Simulation campaigns with targeted retraining — metrics over blame
[ ] One-click internal reporting button feeding SOC triage
```

---

# Part 14 — Career Roadmap and Certification Path for Network Security Engineers

---

## Section 14A — The Progression

```
Networking foundation        Security specialization         Expert practice
(loftsallLayers.md / CCNA)   (this file + certs below)       (ccie-expert.md + offense)
        │                            │                              │
        ├─ understand OSI, VLANs,   ├─ hardening, firewalls, VPNs, ├─ architecture ownership,
        │  routing, TCP/IP basics    │  identity, logging           │  IR leadership, hunting
        ▼                            ▼                              ▼
   0–2 years                  2–5 years                      5+ years
```

---

## Section 14B — Certification Ladder

| Stage | Certification | Why it belongs here |
|---|---|---|
| Entry | **CompTIA Security+** | Vendor-neutral vocabulary: CIA, threats, controls, compliance — matches Parts 1–5 of this file |
| Entry (hands-on) | **CompTIA Network+** *(optional)* | Only needed if skipping CCNA-level study |
| Associate | **CCNA** (200-301) | The network foundation every section of these files assumes |
| Professional | **CCNP Security** (SCOR 350-701 + concentration) | Deep dive aligned to Parts 4–6: firewalls, VPNs, identity, endpoint (Cisco Secure portfolio) |
| Professional | **CCNP Enterprise** (ENCOR + concentration) | The broader routing/switching depth — aligns with `ccnp.md` |
| Expert | **CCIE Security** | Lab-level mastery of security architecture and troubleshooting — pairs with `ccie-expert.md` methodology |
| Analyst track | **CySA+** | Blue-team/analyst skills — maps to Part 13 SOC content |
| Analyst track | **GIAC GCIH / GCFA** | Incident handling and forensics depth — extends Section 8D |
| Offensive | **OSCP** | Proves exploitation and post-exploitation competence — the mindset that improves Section 13B defenses |
| Offensive | **OSWE / CRTO** | Web exploitation / red-team operations — extends 11B |
| Cloud | **AWS Security Specialty / AZ-500** | Extends Part 11 cloud sections into credentialed skill |

---

## Section 14C — Skill Matrix by Career Stage

| Skill | Junior | Mid | Senior |
|---|---|---|---|
| Packet-level troubleshooting (tcpdump, Wireshark, SPAN) | Basic filters | Full-stream analysis | Attribution of anomalies to attack techniques |
| Firewall/ACL policy | Reads rules | Writes and tunes policy | Designs tiered zone architecture (4B) |
| VPN | Uses IPsec configs | Designs and debugs IPsec/FlexVPN | HA/overlay strategy including SD-WAN security |
| Identity | Administers AAA | Designs 802.1X/NAC rollout | Zero Trust architecture (1D) |
| Logging/monitoring | Reads logs | Builds dashboards, tunes SIEM rules | Hunts threats and engineers detections |
| Incident response | Follows playbook | Runs containment/eradication | Leads IR, interfaces with legal/comms |
| Automation | Runs scripts others wrote | Writes Python/Ansible for audits and config push | Idempotent hardening pipelines, drift detection |
| Cloud | Understands shared responsibility | Secures VPC design and IAM policy | Hybrid zero-trust network segmentation |

**Practical lab progression using these files:**
```
1. loftsallLayers.md Parts 1–4       → reproduce every show command in Packet Tracer/GNS3
2. loftsallLayers.md Parts 2–3       → build VLANs, STP, EtherChannel; break them; fix them
3. ccnp.md Part 2                    → build HSRP failover; pull cables mid-ping
4. ccnp.md Parts 3–5                 → multi-area OSPF + BGP + ZBF + IPsec between two labs
5. This file Parts 2–5               → launch each attack (in your own lab) and watch each
                                        defense block it — DAI vs ARP spoof, snooping vs rogue DHCP
6. ccie-expert.md Part 8             → timed fault drills: 10 injected faults, one change at a time
```

---

## Section 14D — Where a Network Security Engineer Goes Next

- **Security Architect** — owns design standards: segmentation strategy, Zero Trust roadmaps, cloud landing zones
- **Detection Engineer / Threat Hunter** — lives in SIEM/EDR telemetry, builds the rules Part 13 describes
- **Incident Response lead** — runs Section 8D methodology under real pressure, including forensics and legal coordination
- **Red teamer / Penetration tester** — professionalizes Section 13B with OSCP-level tradecraft
- **Cloud Security Engineer** — specializes in Part 11D, where identity replaces the perimeter as the primary control plane

---

## Final Cross-Reference — Completed Map of All Five Files

| File | Role in the learning path |
|---|---|
| `learning more on how to use packat tracer from cisco.md` | Tooling entry point — Packet Tracer commands and workflow |
| `osi-layer.md` / `loftsallLayers.md` | The network foundation: every layer, every verification command, every deep dive through Part 4 |
| `ccnp.md` | The professional toolkit: FHRP, advanced routing, QoS, security tools, WLAN, automation |
| `ccie-expert.md` | Expert infrastructure mastery: MPLS, Segment Routing, CoPP, telemetry, lab methodology |
| `network_security_engineer.md` | The security lens across all of the above — attack, defense, detection, response, compliance, career |
