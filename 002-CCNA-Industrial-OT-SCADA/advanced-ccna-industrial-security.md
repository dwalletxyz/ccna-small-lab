# Advanced CCNA Industrial Security — Complete Study Guide (Logical Order)

> **Series:** CCNA Industrial / OT / SCADA / IoT Security — File 2 of 3
>
> **Prerequisites — read these first:**
> - `basic-ccna-industrial-security.md` — OT vs IT, Purdue Model overview, industrial protocols,
>   IoT device categories, VLAN segmentation basics, Lab 1 (basic OT topology)
> - `../cisco-network-packet-tracer/advanced_basic_device_security.md` — AAA, port security,
>   DHCP snooping/DAI, NTP/syslog, the full hardening checklist
>
> **Continuation:** `top-level-ccna-industrial-security.md` — Cisco IND/Cyber Vision,
> SD-WAN for OT, Zero Trust, NERC CIP compliance, capstone lab

---

## Recommend these rules

- `R1>` = Basic mode.
- `R1#` = Administrative mode.
- `R1(config)#` = Configuration mode.

One important OT security lesson:

Before applying any security control in an OT network, always ask yourself:

1. Can this control cause a denial of service to the controlled process?
2. Is there a fallback if this control fails open or fails closed?
3. Have the consequences been reviewed with the process engineer, not just the network team?

---

## Where This File Sits in Your Study Path

```
basic-ccna-industrial-security.md      → foundational OT topology, VLAN design, Lab 1
  ↓
advanced-ccna-industrial-security.md   ← YOU ARE HERE
  ↓
top-level-ccna-industrial-security.md  → Cisco IND, SD-WAN for OT, Zero Trust, capstone
```

```
Topic in this file                        OSI Layer        Builds on
──────────────────────────────────────────────────────────────────────────────
Purdue Model deep dive (Level 0–4)        Concept          Basic file: Purdue overview
Industrial DMZ design and firewall rules  L3–L4            Basic file: VLAN segmentation
Protocol-aware security (DPI, function    L7               Basic file: protocol section
  code whitelisting)
Cisco CIP security overview              L7               Protocol-aware section
ICS/SCADA-specific threats               All layers        All above
Network Access Control for OT            L2               Advanced device security file
Patch management in OT                   Concept          Asset inventory section
OSI perspective on OT attacks            All 7 layers      All above
Logical Order — hardening sequence        All              All above
Lab 2 — IT/OT firewall with ACLs          L3–L4            Lab 1 topology
Lab 3 — Protocol anomaly detection        L7               Lab 2 ACLs
```

---

# Part 1 — The Purdue Model: Deep Dive (Level 0 to Level 4)

## Section 1A — Each Level Explained

The Purdue Model (also called the Industrial Control System reference model, formalized in
IEC 62443) is the structural framework every OT security conversation references. Each level
has specific device types, specific communication patterns, and specific security controls.

### Level 0 — Field Level (The Physical Process)

| Attribute | Detail |
|---|---|
| **Devices** | Sensors (pressure, temperature, flow, level), actuators (valves, motors, relays), limit switches |
| **Communication** | Analog 4–20 mA signals, digital I/O, HART, Modbus RTU (serial), PROFIBUS DP |
| **OSI layers active** | Layer 1 (physical signals); serial protocols carry some L2/L7 semantics directly |
| **Security focus** | Physical access control; tamper detection; signal integrity |
| **Cisco/network role** | No IP networking at Level 0 itself; the Level 1 PLC acts as the gateway |

### Level 1 — Process Control Level

| Attribute | Detail |
|---|---|
| **Devices** | PLCs (Programmable Logic Controllers), Safety Instrumented Systems (SIS), DCS I/O modules |
| **Communication** | Modbus RTU to Level 0 devices; Modbus TCP, EtherNet/IP, PROFINET to Level 2 |
| **OSI layers active** | L1–L7 (IP-based protocols active here) |
| **Security focus** | No direct IT access; strict perimeter; patching requires process shutdown |
| **Cisco/network role** | Access ports on industrial switches (Cisco IE3400, IE3300); port security; VLAN isolation |

### Level 2 — Supervisory Control Level

| Attribute | Detail |
|---|---|
| **Devices** | SCADA servers, HMIs, operator consoles, historian clients |
| **Communication** | Modbus TCP, EtherNet/IP, DNP3 to Level 1; OPC-DA/OPC-UA to Level 3 historian |
| **OSI layers active** | L2–L7 |
| **Security focus** | HMIs run Windows — the most IT-like attack surface at the Level 1/2 boundary |
| **Cisco/network role** | VLAN separation from Level 1; ACLs allow SCADA→PLC only (not PLC→SCADA) |

### Level 3 — Operations / Site Level

| Attribute | Detail |
|---|---|
| **Devices** | Historians (OSIsoft PI, GE Proficy), engineering workstations, patch/update servers, MES |
| **Communication** | OPC-UA from Level 2 to historian; historian database queries from Level 4 |
| **OSI layers active** | L3–L7 (fully IP, often Windows servers) |
| **Security focus** | The IT/OT DMZ boundary; historian is the pivot point between IT and OT |
| **Cisco/network role** | Firewall/router at Level 3–4 boundary; ACLs on historian polling direction |

### Level 4 — Enterprise / Business Level

| Attribute | Detail |
|---|---|
| **Devices** | ERP systems (SAP), corporate email, corporate IT infrastructure, internet-facing services |
| **Communication** | Standard IT protocols: HTTP, HTTPS, SMTP, LDAP, database connectors |
| **OSI layers active** | All L1–L7 |
| **Security focus** | Standard IT security; must be isolated from OT via the IT/OT DMZ at Level 3 |
| **Cisco/network role** | The IT-side of the boundary firewall/router |

## Section 1B — Cisco Industrial Switches

| Product | Purpose | Key features |
|---|---|---|
| **Cisco ISA3000** | Industrial security appliance (firewall) | Designed for the IT/OT DMZ; runs IOS-XE with zone-based firewall; supports Cisco Cyber Vision |
| **Cisco IE3400** | Industrial Ethernet switch (rail-mount) | Level 1–2 access layer; extended temperature range (-40°C to +70°C); DIN-rail mounting; Cyber Vision sensor |
| **Cisco IE3300** | Industrial Ethernet switch | Similar to IE3400; supports PoE for IP cameras/sensors; hazardous location ratings |
| **Cisco IR1101** | Industrial router | Level 3 site router; LTE WAN backup; SD-WAN capable for remote OT sites |

> **Why industrial switches instead of standard Catalyst?** OT environments often have no
> climate control, may have vibration, corrosive atmospheres, or extreme temperatures. Standard
> Catalyst switches are rated to commercial temperatures (0°C–40°C) and require conditioned
> server rooms. Industrial Cisco switches mount directly on the DIN rail inside the PLC panel.

---

# Part 2 — Industrial DMZ Design

## Section 2A — Why the DMZ Exists

The IT/OT DMZ (sometimes called the Industrial DMZ or iDMZ) exists because:

- IT needs historian data for production reporting, yield analysis, and business intelligence
- OT needs patch/update packages from IT (vendor updates, antivirus signatures)
- Neither IT devices nor OT devices should ever communicate directly with the other zone

The historian is the legitimate traffic broker. All other IT→OT or OT→IT flows are unauthorized.

```
     IT Zone (VLAN 10)         IT/OT DMZ (VLAN 20)       OT Zone (VLAN 30)
  ┌─────────────────┐         ┌───────────────────┐      ┌─────────────────┐
  │  Corporate LAN  │◄──────► │  Historian        │ ◄──► │  PLC / RTU      │
  │  ERP, Email     │         │  Patch Server     │      │  HMI / SCADA    │
  │  Business Apps  │    ✖    │  Remote Access GW │  ✖   │  Sensors        │
  └─────────────────┘         └───────────────────┘      └─────────────────┘
     Direct IT→OT is BLOCKED              Only specific, controlled flows
```

## Section 2B — Firewall Rules Between IT and OT Zones

The firewall at the IT/OT boundary enforces a **default-deny** posture. Only explicitly defined
flows are permitted. This table is the reference for the ACL configuration in Lab 2.

| Direction | Source | Destination | Protocol/Port | Action | Reason |
|---|---|---|---|---|---|
| IT → DMZ | Corporate LAN | Historian | TCP 1433 (MSSQL) or TCP 5450 (PI) | **PERMIT** | Business queries to historian |
| IT → DMZ | Corporate LAN | Patch Server | TCP 80, 443 | **PERMIT** | Downloading updates |
| IT → OT | Any IT host | Any OT host | Any | **DENY** | Direct IT-to-OT is never allowed |
| OT → DMZ | HMI / SCADA | Historian | TCP 102 (OPC-UA) or UDP | **PERMIT** | OT sends data to historian |
| OT → IT | Any OT host | Any IT host | Any | **DENY** | OT must not initiate IT connections |
| DMZ → OT | Patch Server | HMI only | TCP 80, 443, 445 | **PERMIT** | Patch delivery to HMI (Windows) |
| Management | MGMT VLAN | All devices | TCP 22 (SSH) | **PERMIT** | Out-of-band management only |

## Section 2C — Stateful Inspection at the Conduit

A simple ACL (reviewed in `basic-ccna-industrial-security.md` Part 7 conceptually, configured
below in Lab 2) is stateless — it checks each packet independently. A stateful firewall tracks
connection state: a Modbus TCP request from the SCADA server creates a state entry; the return
packets from the PLC are permitted because they match the state, without an explicit inbound
ACL permit.

In Packet Tracer, ACLs on a router simulate stateless filtering. The extended ACL approach
(permit established, permit source-specific) is the closest approximation available in PT.

---

# Part 3 — Protocol-Aware Security

## Section 3A — Why Deep Packet Inspection Matters for OT

Standard ACLs filter by IP address and TCP/UDP port. They answer "who can talk to what on
which port." They cannot answer "is this Modbus command a Read or a Write?"

An attacker who has gained access to the SCADA VLAN and can reach a PLC on port 502 can:
- Send `FC 01` (Read Coil) — legitimate monitoring
- Send `FC 05` (Write Single Coil) — changes a physical output on the process
- Send `FC 08` (Diagnostics) — potential DoS on some PLC models

Standard ACL filtering allows all three because all three use TCP port 502. Protocol-aware
security distinguishes between them.

## Section 3B — Modbus Function Code Reference

| Function Code | Hex | Name | Direction | Legitimate Use | Risk |
|---|---|---|---|---|---|
| 01 | 0x01 | Read Coil Status | SCADA → PLC | Read digital output status | Low — read only |
| 02 | 0x02 | Read Discrete Inputs | SCADA → PLC | Read digital input status | Low — read only |
| 03 | 0x03 | Read Holding Registers | SCADA → PLC | Read process values | Low — read only |
| 04 | 0x04 | Read Input Registers | SCADA → PLC | Read analog inputs | Low — read only |
| 05 | 0x05 | Write Single Coil | SCADA → PLC | Turn on/off one output | **High — changes physical output** |
| 06 | 0x06 | Write Single Register | SCADA → PLC | Change one process setpoint | **High — changes setpoint** |
| 10 | 0x10 | Write Multiple Registers | SCADA → PLC | Change multiple setpoints | **Critical — bulk change** |
| 08 | 0x08 | Diagnostics | SCADA → PLC | Troubleshoot device | **Medium — can cause resets** |

**The security rule:** in a monitoring-only integration, only FC 01–04 should be permitted.
Any write function codes (05, 06, 0x10) originating from IT or the DMZ are anomalous.

## Section 3C — DNP3 Security Overview

DNP3 is used heavily in utilities (electric, water, oil/gas). Its security profile:

| Attribute | Detail |
|---|---|
| **Port** | TCP/UDP 20000 |
| **Authentication** | DNP3 Secure Authentication v5 (SA5) exists but is rarely deployed; most systems have no auth |
| **Encryption** | None by default |
| **Known attack** | Replay attacks: captured legitimate control messages can be replayed to trigger the same action |
| **Detection** | Monitor for unexpected source IPs sending DNP3 (port 20000) to RTU addresses |

## Section 3D — Cisco CIP (Common Industrial Protocol) Security

CIP is the application-layer protocol inside EtherNet/IP (Rockwell/Allen-Bradley systems). CIP
carries all command types: configuration reads/writes, I/O data transfer, diagnostics.

| Security Feature | Availability | Detail |
|---|---|---|
| CIP Security (TLS-based) | EtherNet/IP devices with firmware support | Encrypts CIP messages using DTLS; requires a PKI for certificates |
| CIP Authentication | CIP Security enabled devices | Device-to-device certificate authentication |
| Cisco ISA3000 DPI | Yes | Can inspect CIP messages and enforce function-code policies |
| Packet Tracer support | No | CIP DPI is not available in PT; concept understanding only |

---

# Part 4 — ICS/SCADA-Specific Threats

## Section 4A — Threat Landscape Overview

| Threat | OSI Layer Targeted | Description | Real-world Example |
|---|---|---|---|
| **Stuxnet-style firmware attack** | L7 (application/firmware) | Malware modifies PLC logic to cause physical damage while reporting normal to SCADA | Stuxnet (2010) — targeted Siemens S7 PLCs, destroyed centrifuges |
| **Man-in-the-Middle on serial-to-Ethernet converters** | L2–L7 | Attacker intercepts traffic at the serial/Ethernet boundary device | TRITON/TRISIS (2017) — targeted Schneider Triconex SIS |
| **Default credentials on PLCs/HMIs** | L7 (authentication) | Vendor default usernames/passwords never changed (admin/admin, admin/1234) | Multiple ICS attacks use this as the initial access vector |
| **Firmware tampering** | L7 / physical | Replace legitimate firmware with modified version; runs attacker code but reports normal | Industroyer (2016) — targeted Ukrainian power grid |
| **Protocol replay attacks** | L4–L7 | Capture and replay legitimate Modbus/DNP3 commands | DNP3 replication attacks against SCADA |
| **Engineering workstation compromise** | L7 | Compromise the engineering workstation used to program PLCs → compromise PLC logic | Spear-phishing targeting vendor-specific software |
| **HMI screen manipulation** | L7 | Modify HMI display while underlying process is in abnormal state | Hides real process conditions from operators |

## Section 4B — OSI Layer Attack Map for OT

This table maps each attack type to the OSI layer where it operates and the layer where
detection and control must be applied.

| OSI Layer | Attack at This Layer | Detection / Control |
|---|---|---|
| **L7 Application** | Malicious function codes (Modbus FC05 write), firmware replacement, default credential abuse | Protocol-aware DPI; function-code whitelisting; account management policies |
| **L6 Presentation** | Data encoding manipulation (changing float values in register data) | Integrity monitoring; historian anomaly detection |
| **L5 Session** | Session hijacking on Modbus TCP (no session tokens) | Stateful firewall; network segmentation limiting who can open sessions |
| **L4 Transport** | Port scanning for TCP 502/44818/20000; SYN flood against PLC TCP stack | ACLs on source IP; rate limiting; stateful inspection |
| **L3 Network** | IP spoofing from the OT zone; routing manipulation | Strict ACLs; RFC 1918 address enforcement; no dynamic routing into OT VLAN |
| **L2 Data Link** | VLAN hopping; ARP spoofing; rogue device on OT VLAN | DHCP snooping; DAI; port security; native VLAN hardening |
| **L1 Physical** | Rogue device physically plugged in; cable tap on serial link | Physical access control; surveillance; port security on switch |

---

# Part 5 — Network Access Control for OT

## Section 5A — The 802.1X Challenge in OT

802.1X (covered in `../cisco-network-packet-tracer/advanced_basic_device_security.md` Part 8E)
requires a supplicant software agent on the connecting device. PLCs and RTUs typically cannot
run a supplicant — they have embedded firmware with no 802.1X support.

| Limitation | Detail |
|---|---|
| **No supplicant on PLCs** | PLCs run deterministic firmware; adding a software agent risks timing issues |
| **Legacy devices** | Some PLC firmware predates 802.1X by a decade or more |
| **Re-auth disruption** | 802.1X re-authentication can briefly disconnect a PLC from the control network — unacceptable during active process control |

## Section 5B — Compensating Controls for OT NAC

Since 802.1X cannot be deployed on most OT devices, these compensating controls achieve
similar access restrictions:

| Control | How It Works | OSI Layer | IOS Commands |
|---|---|---|---|
| **MAC address port-security** | Only the known MAC of the PLC can communicate on that port | L2 | `switchport port-security mac-address <mac>` |
| **Static ARP entries** | Prevent ARP spoofing by locking IP-to-MAC on critical OT devices | L2–L3 | `arp 10.30.0.10 aabb.cc11.2233 arpa` |
| **VLAN isolation** | A PLC can only communicate within its VLAN; routing is strictly controlled | L2–L3 | VLAN assignments + ACLs |
| **IP Source Guard** | Binds source IP address to the port (uses DHCP snooping table) | L3 | `ip verify source` (requires DHCP snooping table first) |

```
Switch(config)# interface fastEthernet 0/1    ! PLC-01 port
Switch(config-if)#  switchport port-security
Switch(config-if)#  switchport port-security maximum 1           ! only one MAC allowed
Switch(config-if)#  switchport port-security mac-address aabb.cc11.2233   ! PLC-01 MAC
Switch(config-if)#  switchport port-security violation shutdown  ! err-disable on violation
Switch(config-if)#  exit
```

---

# Part 6 — Patch Management in OT

## Section 6A — Why You Cannot Simply Patch PLCs

| Challenge | Detail |
|---|---|
| **Process shutdown required** | Applying a firmware update typically requires stopping the PLC program and rebooting — this shuts down the controlled process |
| **Validation burden** | Every patch must be tested against the PLC's control program in a staging environment before production application |
| **Vendor dependency** | Only the PLC vendor (Siemens, Rockwell, Schneider) can release patches; the asset owner cannot patch independently |
| **Long patch cycles** | A utility or refinery might apply PLC patches quarterly or annually — not weekly like a Windows server |
| **Legacy end-of-life** | Many PLCs run firmware that is no longer supported; patches do not exist |

## Section 6B — Compensating Controls (Virtual Patching)

When a patch cannot be applied, compensating controls fill the gap:

| Control | Description | Implementation |
|---|---|---|
| **Network-based IPS** (virtual patching) | The IPS/IDS device in front of the PLC detects and blocks traffic that exploits the unpatched vulnerability — the PLC never sees the malicious packet | Cisco IPS or Snort rules specific to the PLC vulnerability |
| **ACL restriction** | Limit which hosts can even reach the PLC on its control port | Extended ACL on the OT boundary router (see Lab 2) |
| **Port security** | Only the known MAC of the SCADA server can send to the PLC port | Detailed in Part 5B above |
| **Network segmentation** | Attackers must already be in the OT VLAN to exploit the unpatched PLC | VLAN isolation from Part 1 of the basic file |
| **Monitoring** | Detect exploitation attempts even if they cannot be blocked | Cisco Cyber Vision (covered in top-level file) |

---

# Part 7 — Logical Order: Hardening an Industrial Network

This is the section everything else builds toward. Each step has an explicit prerequisite
reason. Never skip steps — the dependencies are real and the failure modes are silent.

## Step 1 — Asset inventory before anything else

**What to do:** Discover and document every device in the OT zone — IP address, MAC address,
device type, firmware version, running protocols, vendor.

```
Switch# show cdp neighbors detail
Switch# show mac address-table
Switch# show arp
```

Also use Cisco Cyber Vision or passive network discovery tools (not active scanners — Nmap on
a PLC can crash it).

**Why first:** You cannot design access controls, write ACLs, or build a patch plan without
knowing what exists. An unidentified device on the OT VLAN is a security risk and an
operational mystery.

## Step 2 — Zone and conduit design (before firewall rules)

**What to do:** Map every device to a Purdue level, assign each level a VLAN, draw the conduits
(which level talks to which, what protocol, what direction).

| Zone | VLAN | Devices | Allowed conduits |
|---|---|---|---|
| OT Process | 30 | PLC-01, PLC-02, RTU-01 | OT-Process → OT-DMZ (Modbus TCP port 502 only) |
| OT DMZ | 20 | Historian, Eng-WS | OT-DMZ ↔ IT (historian queries only) |
| IT | 10 | Corporate hosts | IT → OT-DMZ (historian queries only) |
| Management | 99 | Switch/router mgmt interfaces | Management VLAN → all (SSH only) |

**Why before firewall rules:** A firewall rule list written without a zone map is guesswork.
The zone/conduit model tells you exactly what pairs of addresses need which protocols — then the
ACL is mechanical.

## Step 3 — Protocol baseline (before anomaly detection)

**What to do:** With the OT network running normally, capture a baseline of legitimate traffic.
Document source IPs, destination IPs, protocols, ports, and — if DPI is available — function
codes.

```
Switch# show interfaces counters     ! packet counts per interface
Router# show ip access-lists         ! if any existing ACLs have counters
```

**Why before anomaly detection:** Anomaly detection is "alert on anything that deviates from
normal." Without a documented normal, every alert is a false positive and operators ignore them.

## Step 4 — Apply VLAN segmentation (from basic file logical order)

Apply the full VLAN configuration from `basic-ccna-industrial-security.md` Part 6 (Steps 1–8).
This must be done and verified before any ACLs are applied.

**Why before ACLs:** An ACL applied to an interface that has incorrect VLAN assignments will
silently permit or block traffic in unexpected ways. Verify `show vlan brief` and `show
interfaces trunk` before writing a single ACL line.

## Step 5 — Apply boundary ACLs (IT/OT firewall)

This is the Lab 2 configuration below. The ACL enforces the conduit rules from Step 2.

**Why after VLAN/routing:** ACLs are applied to routed interfaces. The router must have all
three subinterfaces up (`show ip interface brief` — all up/up) before ACLs on those interfaces
can pass or deny traffic correctly.

## Step 6 — Apply device-level controls (port security, management hardening)

Apply port security, CDP disable on OT-facing ports, SSH-only management, and static ARP
entries for critical PLCs (as described in Part 5B).

**Why after ACLs:** Management access via SSH is now restricted by the ACL (SSH from MGMT VLAN
permitted, everything else denied). Configure the management-plane controls in the same session
as the ACL so the access path is confirmed before you exit.

## Step 7 — Establish patch inventory and compensating controls

Document firmware versions for every PLC/HMI/RTU. For any device running end-of-life firmware:
apply the compensating controls from Part 6B — virtual patching via IPS rules, restrictive ACLs,
and enhanced monitoring.

**Why after segmentation and ACLs:** Compensating controls are most effective when the attack
surface is already minimized. An ACL that permits only the SCADA server to reach the PLC on
TCP 502 means a vulnerability on that PLC is only exploitable from one source IP — dramatically
reducing risk while the patch cycle completes.

## Step 8 — Verify, monitor, and document

```
Router# show ip access-lists          ! check hit counts on ACL entries — are permitted flows matching?
Switch# show port-security            ! check for violation counts
Switch# show ip dhcp snooping binding ! verify DHCP snooping table is populated
Router# show logging                  ! confirm syslog is capturing events
```

**Why last:** verification closes the loop. An ACL with zero hit counts may mean the traffic
is not flowing (misconfiguration) or the protocol is not what you expected. Monitoring without
a baseline (Step 3) generates noise. Verification completes only after all controls are in
place and generating expected hits.

---

# Part 8 — Hands-on Lab 2: Industrial Firewall/DMZ in Packet Tracer

## Lab Overview

| Item | Detail |
|---|---|
| **Goal** | Configure the OT boundary router with ACLs that implement IT/OT firewall rules — allow historian polling from IT, block all other IT-to-OT traffic |
| **Prerequisite** | Lab 1 complete (`basic-ccna-industrial-security.md` Part 7) — the base topology must be working |
| **New concept** | Extended named ACLs applied to the router subinterfaces |

> **Packet Tracer Caveat:** Packet Tracer uses stateless ACLs. The `established` keyword works
> for TCP in PT, but deep packet inspection, zone-based firewall, and stateful tracking are not
> available. The ACL configuration below is the correct IOS syntax for stateless filtering.

## Lab Topology (extends Lab 1)

Same topology as Lab 1. The boundary router `OT-GW-R1` gains ACLs on its subinterfaces:

- Gi0/0.10 (IT VLAN) → permits only outbound HTTP/HTTPS toward historian; denies all else to OT
- Gi0/0.20 (DMZ VLAN) → permits historian data from OT; permits patch traffic from IT
- Gi0/0.30 (OT VLAN) → permits SCADA→PLC Modbus TCP; permits OT→historian; denies OT→IT

## Step-by-Step Configuration

### Step 1 — Create the IT→OT boundary ACL

This ACL is applied inbound on the Gi0/0.10 (IT) subinterface. It controls what IT traffic
can enter the router from the IT VLAN.

```
OT-GW-R1# configure terminal
OT-GW-R1(config)# ip access-list extended IT-TO-OT-IN
!
! Permit IT hosts to reach the historian (VLAN 20) on the database port
OT-GW-R1(config-ext-nacl)#  permit tcp 10.10.0.0 0.0.0.255 host 10.20.0.50 eq 1433
!   Source: any IT host (10.10.0.0/24); Destination: historian only; Port: TCP 1433 (MSSQL)
!
! Permit return traffic for IT-initiated sessions (stateless TCP established match)
OT-GW-R1(config-ext-nacl)#  permit tcp any any established
!
! Explicitly deny IT to OT process zone (belt-and-suspenders before implicit deny)
OT-GW-R1(config-ext-nacl)#  deny ip 10.10.0.0 0.0.0.255 10.30.0.0 0.0.0.255
!   Block all IT direct access to OT process VLAN
!
! Implicit deny all — IOS adds this automatically; listed here for clarity
OT-GW-R1(config-ext-nacl)#  deny ip any any log
!   Log denied flows for syslog / troubleshooting
OT-GW-R1(config-ext-nacl)#  exit
```

### Step 2 — Create the OT→IT boundary ACL (applied inbound on OT subinterface)

```
OT-GW-R1(config)# ip access-list extended OT-TO-IT-IN
!
! Permit OT SCADA (10.30.0.X) to reach historian (10.20.0.50) on OPC-UA / Modbus
OT-GW-R1(config-ext-nacl)#  permit tcp 10.30.0.0 0.0.0.255 host 10.20.0.50 eq 102
!   Port 102 = OPC-UA (ISO-on-TCP); adjust if using UDP or a different port
OT-GW-R1(config-ext-nacl)#  permit tcp 10.30.0.0 0.0.0.255 host 10.20.0.50 eq 502
!   Port 502 = Modbus TCP — PLC data to historian (if historian polls directly)
!
! Permit return traffic
OT-GW-R1(config-ext-nacl)#  permit tcp any any established
!
! Deny all other OT to IT traffic
OT-GW-R1(config-ext-nacl)#  deny ip 10.30.0.0 0.0.0.255 10.10.0.0 0.0.0.255
OT-GW-R1(config-ext-nacl)#  deny ip any any log
OT-GW-R1(config-ext-nacl)#  exit
```

### Step 3 — Apply ACLs to the subinterfaces

```
OT-GW-R1(config)# interface gigabitEthernet 0/0.10
OT-GW-R1(config-subif)#  ip access-group IT-TO-OT-IN in     ! filter IT traffic coming in
OT-GW-R1(config-subif)#  exit

OT-GW-R1(config)# interface gigabitEthernet 0/0.30
OT-GW-R1(config-subif)#  ip access-group OT-TO-IT-IN in     ! filter OT traffic coming in
OT-GW-R1(config-subif)#  exit
```

### Step 4 — Verification

```
OT-GW-R1# show ip access-lists IT-TO-OT-IN
  ! Shows each rule with match count — after testing below, permit lines should have hits

OT-GW-R1# show ip access-lists OT-TO-IT-IN

OT-GW-R1# show running-config | section interface GigabitEthernet0/0.10
  ! Confirm ip access-group is applied in the right direction
```

**Expected test results:**

| Test | Command (from PT terminal) | Expected | Why |
|---|---|---|---|
| IT host pings historian | `ping 10.20.0.50` from Corporate-PC | ✅ Success (ICMP may be blocked — test TCP separately) | Historian in DMZ, ACL permits MSSQL; note ICMP is not in the ACL — implicit deny will block ping but TCP 1433 works |
| IT host pings HMI | `ping 10.30.0.10` from Corporate-PC | ❌ Fail | `deny ip 10.10.0.0 ... 10.30.0.0` explicitly blocks this |
| HMI pings historian | `ping 10.20.0.50` from HMI-PC | ✅ Success | OT→DMZ permitted on TCP 502/102 |
| HMI pings Corporate-PC | `ping 10.10.0.100` from HMI-PC | ❌ Fail | `deny ip 10.30.0.0 ... 10.10.0.0` blocks OT→IT |

> **Troubleshooting tip:** If ICMP pings fail when you expect them to succeed, add a temporary
> `permit icmp any any` above the deny statements during testing, then remove it. The lab goal
> is confirming TCP port 502/1433 flows work and that IT-to-OT is blocked; ICMP is a bonus.

---

# Part 9 — Hands-on Lab 3: Protocol Anomaly Detection via Extended ACLs

## Lab Overview

| Item | Detail |
|---|---|
| **Goal** | Simulate Modbus function-code whitelisting using extended ACLs — permit only TCP 502 from the SCADA server to PLC-01, and demonstrate that all other sources are blocked |
| **Concept** | In a real DPI environment, function codes would be inspected within the TCP payload. In PT, we simulate the concept by tightly controlling source/destination and port |
| **Prerequisite** | Lab 2 complete — OT-GW-R1 must have the basic boundary ACLs working |

## Context — What This Lab Proves

A real DPI system (Cisco ISA3000, Claroty, or Dragos Platform) can inspect the Modbus TCP
payload and block `FC 05 Write Single Coil` while permitting `FC 03 Read Holding Registers`.
Packet Tracer cannot inspect application payloads. What we can demonstrate:

- Only the SCADA server IP (10.30.0.100) can reach the PLC (10.30.0.10) on TCP 502
- No other host — including one that claims to be in the OT VLAN — can reach the PLC on 502
- This simulates the network-layer precondition that must be true before DPI is meaningful

## Step-by-Step Configuration

### Step 1 — Add a SCADA server to the Lab 1/2 topology

In Packet Tracer, add a PC to `OT-SW-1` port Fa0/4, set IP to 10.30.0.100/24, gateway
10.30.0.1. Assign Fa0/4 to VLAN 30 on OT-SW-1:

```
OT-SW-1# configure terminal
OT-SW-1(config)# interface fastEthernet 0/4
OT-SW-1(config-if)#  switchport mode access
OT-SW-1(config-if)#  switchport access vlan 30
OT-SW-1(config-if)#  no shutdown
OT-SW-1(config-if)#  exit
```

### Step 2 — Intra-VLAN ACL concept (OT-process internal control)

Since both the SCADA server (10.30.0.100) and PLC (10.30.0.10) are in VLAN 30, an ACL on
the router subinterface cannot filter intra-VLAN traffic — that traffic never leaves VLAN 30
to be routed. To simulate protocol control within the OT zone, we demonstrate the concept
using the router and a routed path, by temporarily placing SCADA and PLC in different subnets.

**Concept-only ACL (for understanding — applied at a router between SCADA and PLC subnets):**

```
Router(config)# ip access-list extended MODBUS-WHITELIST
Router(config-ext-nacl)#  permit tcp host 10.30.1.100 host 10.30.0.10 eq 502
!   Only the SCADA server (10.30.1.100) may send Modbus TCP to PLC-01 (10.30.0.10)
Router(config-ext-nacl)#  deny tcp any host 10.30.0.10 eq 502
!   Block any other host from sending anything on port 502 to PLC-01
Router(config-ext-nacl)#  permit ip any any
!   All other traffic (not to port 502 on PLC-01) is permitted
Router(config-ext-nacl)#  exit
```

### Step 3 — Verification of the concept

```
Router# show ip access-lists MODBUS-WHITELIST
  ! After running test pings/connections, the permit and deny counters should reflect hits

! Allowed test: from SCADA server host (10.30.1.100) to PLC on TCP 502 → PERMIT
! Blocked test: from Engineering WS (10.20.0.60) to PLC on TCP 502 → DENY + log
```

**What this demonstrates for the exam:**

The function-code distinction (`permit FC 03, deny FC 05`) happens at Layer 7 and requires DPI
hardware. The Layer 3/4 precondition — "only this source IP may reach this destination on this
port" — is achievable with standard IOS ACLs and is the minimum viable Modbus control. Any
access beyond this requires a dedicated industrial security platform.

> **Exam note:** The CCNA Industrial exam expects you to understand protocol-aware security
> conceptually and to demonstrate the IOS-level controls (extended ACLs by source/destination/
> port) that constitute the network-layer component of Modbus security.

---

# Part 10 — Command Quick-Reference Table

| Command | Mode | Purpose |
|---|---|---|
| `show ip access-lists` | `Router#` | All ACLs with match counters |
| `show interfaces` | `Router#` | Detailed interface stats including errors |
| `show ip interface <if>` | `Router#` | ACLs applied to an interface (in/out) |
| `show port-security` | `Switch#` | All ports' security settings and violation counts |
| `show port-security interface <if>` | `Switch#` | Detail for one port |
| `show mac address-table` | `Switch#` | MAC-to-port-to-VLAN table |
| `show logging` | `Router#` | Local log buffer (syslog messages) |
| `ip access-list extended <name>` | `Router(config)#` | Enter named extended ACL config mode |
| `permit tcp <src> <dst> eq <port>` | `Router(config-ext-nacl)#` | Permit TCP from source to dest on port |
| `deny ip <src> <dst> log` | `Router(config-ext-nacl)#` | Deny and log matched traffic |
| `ip access-group <name> in` | `Router(config-subif)#` | Apply ACL inbound on subinterface |
| `arp <ip> <mac> arpa` | `Router(config)#` | Static ARP entry (compensates for no 802.1X) |
| `switchport port-security mac-address <mac>` | `Switch(config-if)#` | Static MAC-based port security |
| `no cdp enable` | `Switch(config-if)#` | Disable CDP on one interface |

---

# Part 11 — Golden Rules for Advanced Industrial Security

1. **Zone and conduit before firewall rules.** Write down every allowed flow pair before
   typing a single ACL entry. An ACL written without a zone map produces gaps and double-negatives.

2. **Default-deny at the IT/OT boundary.** The IT/OT boundary ACL should explicitly permit
   only the historian polling flow and block everything else. When in doubt, deny.

3. **Function codes are application-layer security, not just port security.** TCP port 502 open
   is not the same as "Modbus reads permitted." Read vs write function codes require DPI.
   Document which function codes are legitimate; block all others at the DPI layer.

4. **Asset inventory before NAC.** You cannot write a MAC-whitelist port-security rule for a
   device you have not yet identified. Inventory is not optional — it is the prerequisite.

5. **Patch cycles are long; compensating controls fill the gap.** An unpatched PLC is not an
   excuse to leave the network open. ACL restriction + virtual patching + monitoring together
   reduce risk while the patch cycle runs.

6. **OSI layer targeting drives your control selection.** An L7 attack (Modbus write command)
   requires an L7 control (DPI/function-code whitelisting) for full defense. L3/L4 ACLs are
   necessary but not sufficient.

7. **Never scan OT devices with standard IT tools.** Nmap SYN scans, vulnerability scanners,
   and intrusion-detection traffic can crash PLCs and RTUs with fragile TCP stacks. Use passive
   discovery only (Cisco Cyber Vision, covered in the top-level file).

---

*Previous:* `basic-ccna-industrial-security.md` — foundational OT topology and segmentation.

*Next:* `top-level-ccna-industrial-security.md` — Cisco IND/Cyber Vision, SD-WAN for OT,
Zero Trust applied to OT, NERC CIP compliance, and the full capstone lab.
