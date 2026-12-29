# Top-Level CCNA Industrial Security — Complete Study Guide (Logical Order)

> **Series:** CCNA Industrial / OT / SCADA / IoT Security — File 3 of 3
>
> **Prerequisites — read these first (in order):**
> - `basic-ccna-industrial-security.md` — OT vs IT, Purdue Model, industrial protocols,
>   IoT device categories, VLAN segmentation, Lab 1
> - `advanced-ccna-industrial-security.md` — Purdue Level deep dive, industrial DMZ design,
>   protocol-aware security, ICS threats, hardening logical order, Labs 2 and 3
>
> **This file covers everything not already in those two docs.** Cross-references point back to
> them rather than repeating content.

---

## Recommend these rules

- `R1>` = Basic mode.
- `R1#` = Administrative mode.
- `R1(config)#` = Configuration mode.

One important top-level OT lesson:

Before you deploy any centralized security tool (IND, Cyber Vision, SIEM), always ask:

1. Does the tool use active probing or passive monitoring? (Active probes can crash PLCs.)
2. Where does the management traffic for this tool flow — through the OT network or out-of-band?
3. What is the incident response plan when this tool detects an anomaly at 2 AM?

---

## Where This File Sits in Your Study Path

```
basic-ccna-industrial-security.md      → foundational segmentation, protocol basics, Lab 1
  ↓
advanced-ccna-industrial-security.md   → hardening, DMZ design, ACLs, Labs 2–3
  ↓
top-level-ccna-industrial-security.md  ← YOU ARE HERE
  ↓
../ccne-labs-hands-on/                 → CCNP Enterprise track (SD-WAN, BGP, QoS, wireless)
../CCNP Security/                      → CCNP Security track (Cisco ISE, Firepower, encryption)
```

```
Topic in this file                           OSI Layer        Builds on
──────────────────────────────────────────────────────────────────────────────
Cisco IND and Cyber Vision                   L2–L7            Advanced: asset inventory
SD-WAN for OT connectivity                   L3               Basic: routing overview
Cloud-connected OT (IIoT)                    L3–L7            Advanced: DMZ design
Incident Response for ICS                    Concept          Advanced: threat landscape
NERC CIP compliance overview                 Regulatory       All above
Zero Trust for OT                            L2–L7            All above
Full OSI security map (all 7 layers)         All 7 layers      All above
Logical Order — end-to-end sequence           All              All above
Lab 4 — Secure GRE tunnel for remote OT      L3–L4            Advanced: ACLs
Lab 5 — Full OT hardening capstone            All              All above
Exam quick reference                          Reference        All three files
Series summary and study path                 —                —
```

---

# Part 1 — Cisco Industrial Network Director (IND) and Cyber Vision

## Section 1A — Cisco Industrial Network Director (IND)

Cisco IND is a network management platform built specifically for industrial Ethernet deployments.
It manages Cisco industrial switches (IE3400, IE3300, IE4000 series) and industrial routers in
an OT environment.

| Feature | Detail |
|---|---|
| **Topology visualization** | Discovers and maps the OT network; shows device relationships and VLAN assignments |
| **Passive discovery** | Does not send active probes into the OT network; learns topology from LLDP/CDP and traffic observation |
| **Configuration management** | Push configuration templates to multiple IE switches simultaneously |
| **Firmware management** | Schedules and tracks firmware updates for industrial switches |
| **Alert management** | Generates alerts for topology changes, link failures, unauthorized VLANs |
| **OSI layer relevance** | L2 (topology, VLANs) through L3 (IP addressing, routing) |

**Where IND fits the architecture:**

```
     Corporate Network
           │
   [Cisco IND Server]  ← web-based management console (accessed by network engineers)
           │ (management traffic, out-of-band preferred)
   [IE3400 OT Switches]  ← IND manages these; switches forward management data to IND server
           │
   [PLCs, RTUs, HMIs]
```

## Section 1B — Cisco Cyber Vision

Cisco Cyber Vision is an OT security monitoring platform that uses sensor software embedded in
Cisco industrial switches and the ISA3000 to passively inspect OT network traffic without
touching the OT devices themselves.

| Feature | Detail |
|---|---|
| **Passive DPI** | Traffic mirroring inside the IE switch chip; sensor sees all frames without injecting any |
| **Asset inventory** | Automatically builds and maintains an inventory of all OT devices, firmware versions, and protocols observed |
| **Protocol awareness** | Understands Modbus, DNP3, EtherNet/IP, PROFINET, BACnet — identifies function codes, register addresses, device models |
| **Anomaly detection** | Baselines normal behavior; alerts on deviations (new device, new function code, new data flow) |
| **Vulnerability reporting** | Cross-references observed firmware versions against CVE database; reports unpatched vulnerabilities without probing |
| **Integration** | Integrates with Cisco SecureX, Cisco Stealthwatch/Secure Network Analytics, and third-party SIEMs |
| **OSI layer relevance** | Operates at L2–L7; the most complete OT-visible layer coverage available in Cisco's portfolio |

**How Cyber Vision data flows:**

```
[PLC traffic] ──► [IE3400 Cyber Vision sensor — passive tap, L2 copy]
                              │
                        [Cyber Vision Center] ← web dashboard; asset map; alerts
                              │
                        [SecureX / SIEM]  ← enterprise security operations integration
```

> **Exam note:** The CCNA Industrial exam does not require IND/Cyber Vision CLI configuration.
> You must understand what these tools do, where they fit the security architecture, and that
> Cyber Vision uses passive monitoring (not active probing) to avoid disrupting OT processes.

---

# Part 2 — SD-WAN for OT Connectivity

## Section 2A — Why OT Sites Need WAN

Industrial companies operate multiple facilities: refineries, substations, water treatment plants,
manufacturing lines. Each facility has its own OT network. The enterprise WAN connects them to
a central operations center. The same Purdue Model applies — the WAN link is a conduit between
the remote site's Level 3/4 and the central Level 3/4.

## Section 2B — MPLS vs SD-WAN for OT Sites

| Attribute | MPLS | SD-WAN (Cisco Catalyst SD-WAN / Viptela) |
|---|---|---|
| **Reliability** | High — dedicated bandwidth, guaranteed QoS | High — multi-path with automatic failover |
| **Latency** | Predictable — good for OT monitoring traffic | Low — WAN optimization available |
| **Cost** | High — carrier-managed, premium pricing | Lower — runs over internet/4G/5G links |
| **Security** | Isolated L3VPN — traffic does not traverse the internet | Requires IPsec tunnels; encryption is part of the design |
| **Flexibility** | Low — provider-managed, slow to change | High — centrally managed via vManage |
| **OT suitability** | Traditional choice for utilities and critical infrastructure | Growing adoption for remote sites, especially with LTE backup |

## Section 2C — Secure Remote Access to OT

Remote access to OT networks is high-risk. An engineer connecting from a hotel to reprogram a
PLC must go through a controlled path, not direct VPN into the OT VLAN.

**Secure remote access architecture:**

```
[Engineer laptop] ──SSL VPN──► [IT DMZ Jump Server] ──SSH/RDP──► [Engineering Workstation in OT DMZ]
                                                                              │
                                                               [PLC configuration software]
                                                                              │
                                                                         [PLC in OT VLAN]
```

The engineer never gets a direct network path to the OT VLAN. The jump server is the only
authorized bridge, and it is audited and monitored.

---

# Part 3 — Cloud-Connected OT (IIoT)

## Section 3A — IIoT Platform Overview

Industrial IoT (IIoT) connects OT data to cloud platforms for analytics, predictive maintenance,
and asset performance monitoring. The two dominant platforms:

| Platform | Vendor | OT relevance |
|---|---|---|
| **AWS IoT Greengrass** | Amazon | Edge compute at the OT site; data preprocessing before cloud upload; local rule evaluation |
| **Azure IoT Hub** | Microsoft | Centralized device management; bi-directional messaging with OT gateway devices |

**Security concern:** cloud-connected OT means OT data leaves the controlled network. The
direction and control of that data flow is critical.

## Section 3B — Data Diodes and Unidirectional Gateways

A **data diode** (unidirectional security gateway) is a hardware device that enforces one-way
data flow at the physical layer — it is physically impossible for data to travel in the blocked
direction because there is no return path at the hardware level.

```
OT Network ──[data diode transmitter]──►──[data diode receiver]──► Cloud/IT Network
                     │                              │
              Optical transmit only           Optical receive only
              (no receive hardware)           (no transmit hardware)
```

| Property | Detail |
|---|---|
| **Guarantee** | Hardware-enforced — not software policy that can be misconfigured |
| **Use case** | Sending historian data to IT/cloud while preventing any return path |
| **Trade-off** | No bi-directional management; expensive; software updates to OT devices require physical media or separate path |
| **OSI layer** | Physical — the guarantee is at L1 |

---

# Part 4 — Incident Response for ICS

## Section 4A — How ICS Incident Response Differs from IT IR

Standard IT incident response focuses on containing a compromised system quickly — isolate it,
image it, remediate it. In an OT environment, containment has physical consequences.

| Phase | IT IR Approach | ICS IR Approach |
|---|---|---|
| **Detection** | SIEM alerts, AV alerts, user reports | Cyber Vision anomaly, historian data deviations, process alarm co-occurrence |
| **Containment** | Isolate the host from the network | **Safety first:** assess process state before isolating; a sudden PLC isolation during active process can cause physical incident |
| **Eradication** | Remove malware, patch, rebuild | Cannot patch PLC during production; use compensating controls (virtual patching, ACL restriction) |
| **Recovery** | Restore from backup, re-image | PLC logic must be restored from golden backup; validation cycle required |
| **Post-incident** | Forensics, lessons learned | Root-cause analysis shared with engineering; regulatory reporting (NERC CIP Requirement R6) |

## Section 4B — Safety-First Response Framework

The ICS-CERT (now CISA) and ISA-99 frameworks share one principle: **human safety and process
integrity before containment**.

```
Incident detected
      │
      ▼
1. Assess safety impact — is the process in a safe state?
      │ yes → continue response  │ no → engage safety team first; notify process engineer
      ▼
2. Notify OT stakeholders (operations manager, process engineer, plant safety)
      │
      ▼
3. Assess containment options — can the network segment be isolated without safety impact?
      │
      ▼
4. Apply network-level controls (ACL, VLAN isolation of affected segment)
      │
      ▼
5. Preserve evidence (packet captures, historian logs, switch logs)
      │
      ▼
6. Eradicate and remediate with engineering team involved
      │
      ▼
7. Validate process restored to normal before resuming production
      │
      ▼
8. Document and report (ICS-CERT, NERC CIP R6 if applicable)
```

---

# Part 5 — NERC CIP Compliance Overview (Energy Sector)

## Section 5A — What NERC CIP Is

NERC CIP (North American Electric Reliability Corporation Critical Infrastructure Protection)
is a mandatory compliance framework for organizations that operate or support the North American
bulk electric system (BES). Non-compliance carries fines of up to $1 million per day per violation.

## Section 5B — Key NERC CIP Requirements

| Requirement | Title | What it requires |
|---|---|---|
| **CIP-002** | BES Cyber System Categorization | Identify and categorize all Bulk Electric System Cyber Systems (BES Cyber Systems) by impact level (High, Medium, Low) |
| **CIP-003** | Security Management Controls | Security policies, delegation of authority, physical and electronic access controls |
| **CIP-005** | Electronic Security Perimeters | Define Electronic Security Perimeters (ESPs); control all ingress/egress; monitor for unauthorized access |
| **CIP-006** | Physical Security of BES Cyber Systems | Physical access controls to High and Medium impact assets; visitor controls |
| **CIP-007** | Systems Security Management | Patch management within 35 days (High) or 35 days (Medium) of release; disable unnecessary ports/services; malware prevention |
| **CIP-010** | Configuration Change Management | Baseline configurations; change control; vulnerability assessments every 15 months |
| **CIP-013** | Supply Chain Risk Management | Vendor risk assessment; software integrity verification |

## Section 5C — NERC CIP Network Architecture Mapping

| NERC CIP Concept | Maps to Purdue Model |
|---|---|
| Electronic Security Perimeter (ESP) | The boundary around Level 1–2 OT zones |
| Electronic Access Point (EAP) | The firewall/router at the IT/OT boundary |
| BES Cyber System (BCS) | Devices in Level 1–2 that affect BES operation |
| Intermediate System | The jump server or remote access gateway in the DMZ (Level 3) |

---

# Part 6 — Zero Trust Applied to OT

## Section 6A — What Zero Trust Means in OT

The traditional OT security model is "trust everything inside the perimeter." Zero Trust
replaces that with "never trust, always verify" — every device, every user, and every session
must be authenticated and authorized regardless of its network location.

In OT, Zero Trust is applied incrementally because full Zero Trust (every PLC authenticating
with a certificate) is not achievable with today's legacy devices. The practical OT Zero Trust
model has four components:

| Component | Implementation in OT | Cisco Tool |
|---|---|---|
| **Micro-segmentation** | VLANs per Purdue level + ACLs that enforce minimum-necessary flows | Cisco IE switches + IOS ACLs |
| **Identity for machines** | Device certificates for HMIs and engineering workstations (not PLCs — they cannot support PKI yet) | Cisco ISE (CCNP Security scope) |
| **Certificate-based device auth** | 802.1X with EAP-TLS on devices that support it (HMIs, engineering WS) | Cisco ISE + Catalyst switches |
| **Continuous monitoring** | Cyber Vision anomaly detection = "verify" at the session and transaction level | Cisco Cyber Vision |

## Section 6B — Micro-Segmentation in Practice

Micro-segmentation goes beyond VLAN-per-level. It applies access control at the individual
device level: PLC-01 may only communicate with SCADA-Server on TCP 502; it cannot communicate
with PLC-02, the historian, or any other device.

```
Router(config)# ip access-list extended PLC01-MICRO-SEG
Router(config-ext-nacl)#  permit tcp host 10.30.0.10 host 10.30.0.100 eq 502
!   PLC-01 may send Modbus TCP only to SCADA-Server
Router(config-ext-nacl)#  permit tcp host 10.30.0.100 host 10.30.0.10 eq 502
!   SCADA-Server may send Modbus TCP only to PLC-01
Router(config-ext-nacl)#  deny ip host 10.30.0.10 any
!   PLC-01 cannot initiate any other connections
Router(config-ext-nacl)#  deny ip any host 10.30.0.10
!   Nobody else can reach PLC-01
Router(config-ext-nacl)#  permit ip any any
!   Other OT traffic unaffected
Router(config-ext-nacl)#  exit
```

---

# Part 7 — Full OSI Model Integration for OT Security

This consolidated table ties together all three files in this series. For each of the 7 OSI
layers: the OT protocols active there, the attack vectors at that layer, the Cisco/IOS control
that defends it, and the verification command.

| OSI Layer | OT Protocols | Attack Vector | Cisco/IOS Control | Verification Command |
|---|---|---|---|---|
| **L7 Application** | Modbus (function codes), DNP3 (application objects), EtherNet/IP (CIP), OPC-UA | Malicious function codes (FC 05 Write Coil), firmware replacement, replay attacks, default credential abuse | DPI (Cyber Vision / ISA3000), function-code ACL, `enable secret`, `login local` | `show ip access-lists`, Cyber Vision dashboard |
| **L6 Presentation** | Data encoding within Modbus/EtherNet/IP (IEEE 754 float, big-endian registers) | Register value manipulation (change setpoint in transit) | CIP Security (TLS/DTLS encryption), network segmentation limiting who can inject | Cyber Vision anomaly detection |
| **L5 Session** | Modbus TCP session (no session tokens), EtherNet/IP explicit messaging | Session hijacking (Modbus has no session tokens); forged session IDs in EtherNet/IP | Stateful inspection (ISA3000); strict source-IP ACLs limit session origination | `show ip access-lists` (match counts) |
| **L4 Transport** | TCP 502 (Modbus), TCP/UDP 20000 (DNP3), TCP 44818 (EtherNet/IP), UDP 47808 (BACnet) | Port scanning, SYN flood against PLC TCP stack, unauthorized port 502 connections | Extended ACLs (source/destination/port), rate-limiting, ACL `log` keyword | `show ip access-lists`, `show interfaces` (input rate) |
| **L3 Network** | IP (all OT protocols run over IP when on Ethernet) | IP spoofing, unauthorized routing into OT VLAN, ICMP redirect manipulation | ACLs on subinterfaces, no dynamic routing into OT zone, RFC 1918 enforcement | `show ip route`, `show ip interface brief` |
| **L2 Data Link** | PROFINET RT (native Ethernet), Modbus RTU-to-Ethernet conversion, 802.1Q VLANs | VLAN hopping, ARP spoofing, MAC flooding, rogue device on OT VLAN, BPDU injection | DHCP snooping, DAI, port security (static MAC), PortFast + BPDU Guard, native VLAN hardening | `show vlan brief`, `show port-security`, `show ip dhcp snooping binding`, `show ip arp inspection` |
| **L1 Physical** | Copper Ethernet, fiber, RS-232/485 serial, 4–20 mA analog | Rogue device physically plugged in, cable tap, connector manipulation | Physical access control, locked panels, port shutdown on unused ports, surveillance | `show interfaces status` (look for unexpected `connected` status) |

---

# Part 8 — Logical Order: End-to-End OT Security Sequence

This is the complete, dependency-ordered sequence from first device discovery to active incident
response capability. Each step states what must be true before it can run.

## Step 1 — Asset discovery (passive only)

**Prerequisite:** None — this is always the starting point.

```
Switch# show cdp neighbors detail    ! discover Cisco-to-Cisco connections
Switch# show mac address-table       ! every MAC seen on every port
Switch# show ip arp                  ! IP-to-MAC mappings known to the router
```

Supplement with Cisco Cyber Vision (passive DPI) or IND topology discovery. Never use
active scanners (Nmap) in an OT environment.

## Step 2 — Zone and conduit design

**Prerequisite:** Complete asset inventory (Step 1). You cannot zone what you haven't found.

Draw the zone diagram. Assign every discovered device to a Purdue level. Define every conduit
(allowed traffic pair with protocol and direction). Get sign-off from operations and safety teams.

## Step 3 — VLAN segmentation (from basic file logical order)

**Prerequisite:** Zone design (Step 2). VLANs implement zones — the zone map is the blueprint.

Apply the full VLAN configuration from `basic-ccna-industrial-security.md` Part 6. Verify:

```
Switch# show vlan brief              ! all VLANs present, correct ports assigned
Switch# show interfaces trunk        ! correct VLANs on each trunk
```

## Step 4 — Boundary ACLs (IT/OT firewall)

**Prerequisite:** VLANs verified (Step 3) and routing confirmed (`show ip route` shows all subnets).

Apply the ACLs from `advanced-ccna-industrial-security.md` Lab 2. Verify:

```
Router# show ip access-lists         ! check for hit counts after test traffic
Router# show ip interface Gi0/0.10   ! confirm ACL applied inbound
```

## Step 5 — Internal OT segmentation (micro-segmentation)

**Prerequisite:** Boundary ACLs working (Step 4). Internal controls only matter after the
boundary prevents external bypasses.

Apply port security (static MAC), CDP disable on OT-facing ports, micro-segmentation ACLs
from Part 6B. Verify:

```
Switch# show port-security           ! no violations; correct MACs learned
Switch# show cdp neighbors           ! no CDP on OT-facing ports
```

## Step 6 — Establish remote access controls

**Prerequisite:** Internal segmentation (Step 5). Remote access is the highest-risk conduit;
it must be established after all internal controls limit its blast radius.

Configure GRE + ACL for controlled remote access (Lab 4 below). Enable jump server. Disable
direct VPN into OT VLAN.

## Step 7 — Patch inventory and compensating controls

**Prerequisite:** Asset inventory (Step 1) and monitoring in place (Step 8 — start monitoring
before applying compensating controls so you can verify they work).

Firmware versions from Step 1 → cross-reference against vendor CVEs → apply compensating
controls (virtual patching ACLs, restrictive port security) for unpatched devices.

## Step 8 — Monitoring and anomaly detection

**Prerequisite:** Protocol baseline (all prior steps running normally for at least 24–48 hours
before activating anomaly detection thresholds). Without a baseline, every alert is noise.

```
Router# show logging                 ! local syslog buffer — confirm events are logged
Router# show ip access-lists         ! ACL logs hitting? Expected flows matching?
```

Deploy Cyber Vision; set alert thresholds based on the baseline. Configure SIEM integration.

## Step 9 — Incident response plan

**Prerequisite:** Monitoring active (Step 8) and all controls verified. The IR plan is useless
without the ability to detect and act.

Document the IR playbook following the safety-first framework in Part 4B. Test a tabletop
exercise. Confirm notification chains (operations, safety, IT, management, regulators if NERC CIP).

---

# Part 9 — Hands-on Lab 4: Secure Remote Access to OT via GRE+ACL in Packet Tracer

## Lab Overview

| Item | Detail |
|---|---|
| **Goal** | An engineer's laptop on the IT network reaches a PLC-simulating host on the OT network only through a controlled GRE tunnel with ACLs restricting traffic to port 502 (Modbus) |
| **New concept** | GRE tunnel interface configuration; tunnel-specific ACL; GRE as a controlled conduit |
| **Prerequisite** | Lab 2 complete — boundary ACLs working; Labs 1 and 2 topology in place |

> **Packet Tracer Caveat:** Packet Tracer supports GRE tunnel interfaces and basic ACLs on
> tunnel interfaces. IPsec encryption for the GRE tunnel is not fully supported in PT — this
> lab demonstrates GRE + ACL as the access-control mechanism. In production, GRE is always
> combined with IPsec (`tunnel protection ipsec profile`) for encryption.

## Lab Topology

```
[Eng-Laptop]─────[OT-GW-R1]─────GRE Tunnel─────[OT-GW-R1]─────[PLC-Host]
   10.10.0.200     (IT VLAN 10)                  (OT VLAN 30)   10.30.0.10
```

Since Lab 1–2 uses a single router (OT-GW-R1) with subinterfaces, the GRE tunnel will be
configured between two loopback addresses on the same router to simulate the concept in PT.
In a real deployment, the GRE tunnel connects the engineer's VPN gateway (IT-side router)
to the OT-side router.

## Step-by-Step Configuration

### Step 1 — Add an engineering laptop to the IT VLAN

Add a PC to IT-SW-1, set IP 10.10.0.200/24, gateway 10.10.0.1. Confirm VLAN 10 on that port.

### Step 2 — Configure the GRE tunnel on OT-GW-R1

```
OT-GW-R1# configure terminal
OT-GW-R1(config)# interface tunnel 0
OT-GW-R1(config-if)#  ip address 172.16.100.1 255.255.255.252   ! tunnel IP address (point-to-point /30)
OT-GW-R1(config-if)#  tunnel source 10.10.0.1                   ! source = IT VLAN interface
OT-GW-R1(config-if)#  tunnel destination 10.10.0.200            ! destination = engineer laptop
!                                                                 ! In PT: tunnel to same router (loopback)
OT-GW-R1(config-if)#  no shutdown
OT-GW-R1(config-if)#  exit
```

> **Production note:** In a real deployment, the tunnel source/destination are the public IPs
> (or private WAN IPs) of both routers. The GRE tunnel carries the engineer's traffic as the
> payload, and ACLs on the tunnel interface control what that traffic can do once inside.

### Step 3 — ACL restricting tunnel traffic to Modbus TCP only

```
OT-GW-R1(config)# ip access-list extended TUNNEL-MODBUS-ONLY
OT-GW-R1(config-ext-nacl)#  permit tcp 172.16.100.0 0.0.0.3 host 10.30.0.10 eq 502
!   Only tunnel-sourced traffic to PLC-01 on port 502 (Modbus TCP) is allowed
OT-GW-R1(config-ext-nacl)#  permit tcp any any established
!   Return traffic for established sessions
OT-GW-R1(config-ext-nacl)#  deny ip any any log
!   Block and log everything else — no ping, no SSH, no HTTP from the tunnel to OT
OT-GW-R1(config-ext-nacl)#  exit

OT-GW-R1(config)# interface tunnel 0
OT-GW-R1(config-if)#  ip access-group TUNNEL-MODBUS-ONLY in     ! filter traffic entering from tunnel
OT-GW-R1(config-if)#  exit
```

### Step 4 — Route traffic to PLC via the tunnel

```
OT-GW-R1(config)# ip route 10.30.0.0 255.255.255.0 tunnel 0
!   Traffic destined for OT VLAN 30 uses the tunnel interface
```

### Step 5 — Verification

```
OT-GW-R1# show interfaces tunnel 0
  ! Tunnel0 should be up/up; shows tunnel source and destination

OT-GW-R1# show ip route
  ! 10.30.0.0/24 should show as a static route via Tunnel0

OT-GW-R1# show ip access-lists TUNNEL-MODBUS-ONLY
  ! After test traffic, the permit tcp ... eq 502 line should show hits
  ! The deny ip any any log should show hits for all other traffic types

! Test from Eng-Laptop: HTTP to PLC host → blocked (not port 502)
! Test from Eng-Laptop: TCP port 502 to 10.30.0.10 → permitted
```

**Expected behavior:**

| Test | Expected Result |
|---|---|
| Eng-Laptop pings PLC-Host | ❌ Blocked — ICMP is not TCP 502 |
| Eng-Laptop SSH to PLC-Host | ❌ Blocked — not port 502 |
| Eng-Laptop TCP 502 to PLC-Host | ✅ Permitted — Modbus TCP allowed |

---

# Part 10 — Hands-on Lab 5: Full OT Hardening Capstone

## Lab Overview

| Item | Detail |
|---|---|
| **Goal** | Apply all controls from all three files in dependency order on a 4-device topology; verify end-to-end |
| **Prerequisite** | Labs 1, 2, 3, and 4 complete |
| **Devices** | OT-GW-R1 (router), OT-SW-1 (switch), 1 × PLC-Host, 1 × SCADA-Host |

## Topology

```
[SCADA-Host]─[OT-SW-1]─[OT-GW-R1]─[IT-SW-1]─[Corporate-PC]
                  │
             [PLC-Host]
```

## End-to-End Verification Checklist

Apply each control, then confirm it works with the listed verification command and expected
output. Check each box only after verification passes.

| # | Control Applied | Verification Command | Expected Output |
|---|---|---|---|
| ☐ 1 | Hostname and domain name set on all devices | `show running-config \| include hostname` | Correct hostname visible |
| ☐ 2 | VLANs 20, 30, 99, 999 created and named | `show vlan brief` | All VLANs present; correct port assignments |
| ☐ 3 | Unused ports in VLAN 999 and shutdown | `show interfaces status` | Unused ports show `disabled` or `notconnected` |
| ☐ 4 | PLC port: access VLAN 30, speed 100, duplex full, port-security static MAC | `show port-security interface Fa0/1` | 1 MAC allowed; 0 violations |
| ☐ 5 | CDP disabled on PLC and SCADA ports | `show cdp neighbors` | Only router/switch management adjacencies visible |
| ☐ 6 | Native VLAN changed from 1 to 99 on trunks | `show interfaces trunk` | Native VLAN shows 99 |
| ☐ 7 | Boundary ACL IT-TO-OT-IN applied inbound on Gi0/0.10 | `show ip interface Gi0/0.10` | `Inbound access list is IT-TO-OT-IN` |
| ☐ 8 | Boundary ACL OT-TO-IT-IN applied inbound on Gi0/0.30 | `show ip interface Gi0/0.30` | `Inbound access list is OT-TO-IT-IN` |
| ☐ 9 | SCADA-Host can reach PLC on TCP 502 | `show ip access-lists OT-TO-IT-IN` | Permit TCP 502 line has hits |
| ☐ 10 | Corporate-PC cannot ping PLC | Ping from Corporate-PC to PLC-Host IP | ❌ Request timed out |
| ☐ 11 | SSH-only management; Telnet disabled | `show ip ssh` | SSH 2.0 enabled; no Telnet sessions accepted |
| ☐ 12 | Enable secret (not password) set | `show run \| include enable` | `enable secret 5 $1$...` (hash, not clear text) |
| ☐ 13 | Syslog / logging configured | `show logging` | Log buffer entries present; logging host configured |
| ☐ 14 | GRE tunnel restricts engineer access to TCP 502 only | `show ip access-lists TUNNEL-MODBUS-ONLY` | Deny ip any any line has hits from non-502 tests |
| ☐ 15 | Configuration saved | `show startup-config \| include hostname` | Hostname present in startup config |

---

# Part 11 — CCNA Industrial Exam Quick-Reference Table

This table consolidates the key commands from all three files, organized by domain. Use it
as a final review before the exam.

## Domain 1 — OT Fundamentals

| Concept | Key fact |
|---|---|
| OT priority order | Availability → Integrity → Confidentiality (AIC, not CIA) |
| Purdue Level 0 | Sensors and actuators; physical process |
| Purdue Level 1 | PLCs, SIS, RTUs |
| Purdue Level 2 | SCADA, HMI, operator consoles |
| Purdue Level 3 | Historian, engineering workstations, patch servers (the IT/OT DMZ) |
| Purdue Level 4 | Enterprise IT, ERP, corporate network |
| IEC 62443 term: Zone | Group of assets with the same security requirements |
| IEC 62443 term: Conduit | Controlled path between two zones |

## Domain 2 — Industrial Protocols

| Protocol | Port | OSI Layer | No-auth/no-encrypt? |
|---|---|---|---|
| Modbus RTU | Serial | L1–L7 | Yes |
| Modbus TCP | TCP 502 | L4–L7 | Yes |
| DNP3 | TCP/UDP 20000 | L4–L7 | Yes (SA5 exists but rare) |
| EtherNet/IP | TCP 44818 / UDP 2222 | L4–L7 | Yes (CIP Security optional) |
| PROFINET | Direct Ethernet (L2) | L2–L7 | Yes |
| BACnet | UDP 47808 | L4–L7 | Yes |

## Domain 3 — Key IOS Commands for OT Networks

| Command | Mode | Purpose |
|---|---|---|
| `switchport access vlan <id>` | `Switch(config-if)#` | Assign access port to OT VLAN |
| `switchport trunk allowed vlan <list>` | `Switch(config-if)#` | Restrict trunked VLANs |
| `switchport trunk native vlan 99` | `Switch(config-if)#` | Change native VLAN away from 1 |
| `encapsulation dot1Q <vlan-id>` | `Router(config-subif)#` | Tag router subinterface |
| `ip access-list extended <name>` | `Router(config)#` | Create named extended ACL |
| `permit tcp <src> <dst> eq 502` | `Router(config-ext-nacl)#` | Allow Modbus TCP specifically |
| `ip access-group <name> in` | `Router(config-subif)#` | Apply ACL inbound |
| `interface tunnel 0` | `Router(config)#` | Create GRE tunnel |
| `tunnel source <ip>` | `Router(config-if)#` | GRE tunnel source address |
| `tunnel destination <ip>` | `Router(config-if)#` | GRE tunnel destination address |
| `no cdp enable` | `Switch(config-if)#` | Disable CDP on one interface |
| `switchport port-security mac-address <mac>` | `Switch(config-if)#` | Static MAC port security |
| `ip arp inspection vlan <id>` | `Switch(config)#` | Enable DAI on VLAN |
| `ip dhcp snooping vlan <id>` | `Switch(config)#` | Enable DHCP snooping on VLAN |
| `show ip access-lists` | `Router#` | ACLs with match counters |
| `show interfaces status` | `Switch#` | All port statuses |
| `show vlan brief` | `Switch#` | All VLANs and member ports |
| `show port-security` | `Switch#` | Port security status |
| `show ip dhcp snooping binding` | `Switch#` | DHCP snooping table |

## Domain 4 — Security Architecture

| Concept | Key fact |
|---|---|
| Cisco Cyber Vision | Passive DPI embedded in IE switches; never probes OT devices |
| Cisco IND | Network management for IE switches; topology visualization |
| Cisco ISA3000 | Industrial security appliance at the IT/OT DMZ; zone-based firewall; supports Cyber Vision |
| Data diode | Hardware-enforced unidirectional flow; L1 guarantee; OT→IT only |
| 802.1X in OT | Cannot be deployed on PLCs; use static MAC port-security as compensating control |
| NERC CIP ESP | Electronic Security Perimeter = boundary around BES Cyber Systems |
| Zero Trust in OT | Micro-segmentation (VLANs + ACLs) + identity for HMIs/EWS + Cyber Vision monitoring |

---

# Part 12 — Series Summary and Study Path

## What You Have Covered Across All Three Files

```
basic-ccna-industrial-security.md
  ✓ OT vs IT: AIC priority, 25-year device lifecycles, real-time requirements
  ✓ Purdue Model zones (L0–L4) and IEC 62443 conduit model
  ✓ Industrial protocols: Modbus TCP/RTU, DNP3, EtherNet/IP, PROFINET, BACnet
  ✓ Full 7-layer OSI map for industrial traffic with encapsulation walkthrough
  ✓ IoT device categories: sensors, actuators, PLCs, RTUs, HMIs, historians, EWS
  ✓ VLAN segmentation for OT zones; IT/OT DMZ design
  ✓ Basic IOS: access ports, trunks, speed/duplex, CDP disable
  ✓ Lab 1: 5-device OT topology in Packet Tracer

advanced-ccna-industrial-security.md
  ✓ Purdue Level deep dive (L0–L4): devices, protocols, Cisco IE switch family
  ✓ Industrial DMZ design: firewall rules, what to permit/deny, stateful inspection concept
  ✓ Protocol-aware security: Modbus function codes, DPI concept, CIP Security
  ✓ ICS/SCADA threats: Stuxnet, TRITON, default credentials, replay attacks
  ✓ OT attack map: OSI layer per attack type with controls and detection
  ✓ 802.1X limitations in OT; MAC-based compensating controls
  ✓ Patch management challenge; virtual patching via ACL/IPS
  ✓ 8-step hardening logical order
  ✓ Lab 2: IT/OT boundary ACLs in Packet Tracer
  ✓ Lab 3: Protocol anomaly detection concept via ACLs

top-level-ccna-industrial-security.md
  ✓ Cisco IND and Cyber Vision: passive monitoring, asset inventory, anomaly detection
  ✓ SD-WAN for OT: MPLS vs SD-WAN, secure remote access architecture
  ✓ Cloud-connected OT: IIoT platforms, data diodes, unidirectional gateways
  ✓ ICS Incident Response: safety-first framework vs standard IT IR
  ✓ NERC CIP: BES Cyber Systems, ESPs, CIP-005/007/010 key requirements
  ✓ Zero Trust for OT: micro-segmentation, certificate auth, Cyber Vision continuous verify
  ✓ Consolidated 7-layer OSI security table: protocol + attack + control + command per layer
  ✓ 9-step end-to-end logical order
  ✓ Lab 4: GRE+ACL remote access control in Packet Tracer
  ✓ Lab 5: Full OT hardening capstone checklist
  ✓ Exam quick-reference tables: concepts, protocols, commands, architecture
```

## Where to Go Next

| Track | Folder | Focus |
|---|---|---|
| **CCNP Enterprise** | `../ccne-labs-hands-on/` | SD-WAN deep dive, BGP multi-area OSPF, QoS for OT traffic, enterprise wireless |
| **CCNP Security** | `../CCNP Security/` | Cisco ISE (802.1X at scale), Firepower NGFW, encrypted traffic analysis, Cisco Umbrella |
| **CCNA Industrial Lab Practice** | This folder | Repeat Labs 1–5; extend Lab 5 to include DHCP snooping + DAI on the OT switch |
| **CCIE (Expert)** | Beyond CCNP | Multi-vendor automation, full lab depth, complex OT+IT integration |

The industrial security track you have completed here maps to the **Cisco Certified CyberOps
Associate** and **Cisco CyberOps Professional** certifications for the operations monitoring
side, and to **CCNP Security** for the firewall/ISE/Firepower implementation depth.

---

*This file is the conclusion of the CCNA Industrial security series.*
*Return to `basic-ccna-industrial-security.md` to restart the series from the beginning.*
