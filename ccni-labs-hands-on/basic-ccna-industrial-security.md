# Basic CCNA Industrial Security — Complete Study Guide (Logical Order)

> **Series:** CCNA Industrial / OT / SCADA / IoT Security — File 1 of 3
>
> **Prerequisites:** None — this is the entry point for the industrial track.
> Familiarity with Cisco IOS CLI modes (covered in
> `../cisco-network-packet-tracer/basic-device-security-day4.md`) is assumed.
>
> **Continuation:**
> - `advanced-ccna-industrial-security.md` — Purdue Model deep dive, industrial DMZ design,
>   protocol-aware security, ICS/SCADA threats, hardening sequence
> - `top-level-ccna-industrial-security.md` — Cisco IND/Cyber Vision, SD-WAN for OT,
>   Zero Trust, NERC CIP, full capstone lab

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNA Industrial lesson:

Before configuring anything in an OT network, always ask yourself:

1. What is the safety impact if this interface goes down?
2. Is this change authorized under the site's change-control procedure?
3. Does the protocol running on this segment tolerate a brief interruption?

---

## Recommend these rules

- `R1>` = Basic mode.
- `R1#` = Administrative mode.
- `R1(config)#` = Configuration mode.

---

## Where This File Sits in Your Study Path

```
cisco-network-packet-tracer/basic-device-security-day4.md   → IOS baseline you must already know
  ↓
basic-ccna-industrial-security.md   ← YOU ARE HERE
  ↓
advanced-ccna-industrial-security.md   → hardening, DMZ design, protocol-aware controls
  ↓
top-level-ccna-industrial-security.md  → Cisco IND, SD-WAN for OT, Zero Trust, capstone lab
```

```
Topic in this file                        OSI Layer        Builds on
──────────────────────────────────────────────────────────────────────
OT vs IT fundamentals                     All layers       None
Purdue Model / IEC 62443 overview         Concept          None
Industrial protocols (Modbus, DNP3, etc.) L2–L7            OT vs IT section
OSI model for industrial traffic          All 7 layers     Protocol section
IoT device categories                     L1–L7            OSI section
Network segmentation basics               L2–L3            Protocol section
Basic Cisco IOS for industrial ports      L1–L2            IOS CLI modes
Logical Order — setup sequence            All              All above
Hands-on Lab 1 — OT segmentation          L2–L3            Logical Order
```

---

# Part 1 — OT vs IT Networks: Why They Are Different

## Section 1A — The Core Difference

Information Technology (IT) and Operational Technology (OT) networks share the same underlying
Ethernet/IP stack, but they have fundamentally different priorities.

| Priority | IT (Corporate) | OT (Industrial) |
|---|---|---|
| **Confidentiality** | Highest — protect data | Lower — the data is real-time sensor values |
| **Integrity** | High | High — wrong sensor values cause physical damage |
| **Availability** | Important, but patching is routine | **Critical** — downtime can halt production or risk safety |
| **Safety** | Not a primary concern | First priority — above all three CIA properties |
| **Change tolerance** | Regular patching, upgrades | Multi-year lifecycles; patches tested for months |
| **Real-time requirements** | Best-effort acceptable | Deterministic timing is a hard requirement |
| **Device lifespan** | 3–5 years | 10–25 years |

The CIA triad in OT is often written as **AIC** — Availability, Integrity, Confidentiality —
because a PLC that goes offline can stop a water treatment plant, a power substation, or a
manufacturing line. That reprioritization drives every security decision in this file.

## Section 1B — The Purdue Model (IEC 62443 Zone Architecture)

The Purdue Model divides an industrial network into numbered levels. IEC 62443 and ISA-99
formalize this as "zones" (groups of assets with similar security requirements) and "conduits"
(the communications paths between zones that are strictly controlled).

```
Level 4  │  Enterprise/Business Network  │  ERP, email, corporate IT
─────────┼───────────────────────────────┼────────────────────────────
Level 3  │  Operations/Site Network      │  Historian, engineering workstations, patch servers
─────────┼───────────────────────────────┼────────────────────────────
Level 2  │  Control Network              │  SCADA servers, HMIs, operator consoles
─────────┼───────────────────────────────┼────────────────────────────
Level 1  │  Process Control              │  PLCs, RTUs, DCS controllers
─────────┼───────────────────────────────┼────────────────────────────
Level 0  │  Field Level                  │  Sensors, actuators, motors, valves
─────────┴───────────────────────────────┴────────────────────────────
                    ↑ Physical process (the real world) ↑
```

**Why the model matters for networking:** traffic should flow up and down adjacent levels only.
An enterprise workstation at Level 4 should never communicate directly with a PLC at Level 1.
The firewall/DMZ that sits between Level 3 and Level 4 is called the **IT/OT DMZ** (or
Industrial DMZ), covered fully in `advanced-ccna-industrial-security.md`.

**IEC 62443 / ISA-99 key terms to know for the exam:**

| Term | Meaning |
|---|---|
| Zone | A group of assets with the same security level and requirements |
| Conduit | A defined, controlled path between two zones |
| Security Level (SL) | 1–4 scale of protection strength required (SL-1 = basic, SL-4 = nation-state resistance) |
| Target Security Level | The SL the zone is designed to achieve |
| Achieved Security Level | The SL the zone actually achieves after implementing controls |

---

# Part 2 — Industrial Protocols and the OSI Model

## Section 2A — Why Industrial Protocols Matter for Security

Industrial protocols were designed for reliability on isolated serial or dedicated Ethernet
networks. Most were created before cybersecurity was a concern, so they typically have:

- No authentication (anyone on the wire can send commands)
- No encryption (all values and commands are visible in clear text)
- No integrity checking (a changed value looks identical to a legitimate one)
- Assumption of a trusted network (the "air-gap" assumption — now largely invalid)

Understanding what each protocol does and where it lives in the OSI model is the prerequisite
for the protocol-aware security controls in `advanced-ccna-industrial-security.md`.

## Section 2B — Protocol Quick Reference

| Protocol | Full Name | Transport | Primary Use | Security Concern |
|---|---|---|---|---|
| Modbus RTU | Modbus Remote Terminal Unit | Serial (RS-232/485) | PLC-to-sensor over serial | No auth, no encryption on serial link |
| Modbus TCP | Modbus over TCP/IP | TCP port **502** | PLC-to-SCADA over Ethernet | No auth; function codes accepted from any IP |
| DNP3 | Distributed Network Protocol 3 | TCP/UDP port **20000** | SCADA to RTU (utilities) | Spoofable; DNP3 Secure Auth v5 exists but rarely deployed |
| EtherNet/IP | Ethernet/Industrial Protocol | TCP **44818** / UDP **2222** | Rockwell/Allen-Bradley PLCs | Explicit messaging unencrypted; CIP protocol carries commands |
| PROFINET | Process Field Network | Ethernet (direct, no TCP overhead on RT frames) | Siemens/PROFINET devices | Real-time frames bypass TCP/IP stack; no built-in encryption |
| BACnet | Building Automation and Control network | UDP port **47808** | HVAC, lighting, access control | Minimal authentication; broadcast-based discovery is exploitable |

## Section 2C — The Full 7-Layer OSI Map for Industrial Protocols

This table is the foundation for all security analysis in this series. Every attack and every
control maps back to a layer.

| OSI Layer | Layer Name | General Function | Industrial Relevance |
|---|---|---|---|
| **7** | Application | Protocol semantics, user data | Modbus commands live here: function codes (Read Coil = 0x01, Write Multiple Registers = 0x10) are application-layer instructions |
| **6** | Presentation | Data formatting, encoding | Industrial protocols rarely use this layer independently; data encoding (IEEE 754 float, big-endian register values) is implicit in the application layer |
| **5** | Session | Session establishment/teardown | DNP3 and EtherNet/IP use session-layer concepts for multi-fragment message reassembly |
| **4** | Transport | End-to-end delivery, port numbers | Modbus TCP → TCP 502; DNP3 → TCP/UDP 20000; EtherNet/IP → TCP 44818; BACnet → UDP 47808 |
| **3** | Network | Logical addressing, routing | IP addresses of PLCs, RTUs, SCADA servers; ACLs filter here |
| **2** | Data Link | MAC addressing, frames, switching | PROFINET RT frames live at L2 (direct Ethernet); VLAN segmentation controls here |
| **1** | Physical | Bits on the wire | RS-232/485 serial (Modbus RTU); Ethernet 10/100/1000 copper/fiber |

### OSI Encapsulation Walkthrough — Industrial Traffic Example

A SCADA server at Level 3 sends a Modbus TCP "Read Holding Registers" request to a PLC at Level 1:

```
7 — Application:   Modbus function code 0x03, start address 0x0000, quantity 10 registers
                   ↓ encapsulated into →
5/4 — Transport:   TCP header, destination port 502, source port (ephemeral)
                   ↓ encapsulated into →
3 — Network:       IP header, source 10.1.3.100 (SCADA), destination 10.1.1.10 (PLC)
                   ↓ encapsulated into →
2 — Data Link:     Ethernet frame, source/dest MAC addresses, 802.1Q VLAN tag if trunked
                   ↓ encoded as →
1 — Physical:      Electrical signal (1s and 0s) on the copper Ethernet cable
```

On the return path (PLC response to SCADA), each layer strips its header as it passes upward —
bits → frame → packet → segment → data — until the SCADA application sees the register values.

> **The security insight:** an attacker who can inject at Layer 7 (forge a Modbus write command)
> can flip physical outputs on the PLC — opening a valve, tripping a breaker, or changing a
> setpoint. This is why Layer 7 controls (function-code whitelisting) matter more in OT than
> in IT.

---

# Part 3 — IoT Device Categories in Industrial Networks

## Section 3A — Device Types, Their Role, and Their Risk

Each device type in an industrial network presents a different risk profile based on its
network exposure, its ability to be patched, and the physical impact if it is compromised.

| Device Type | What It Does | OSI Interaction | Security Risk |
|---|---|---|---|
| **Sensor** | Measures a physical parameter (temperature, pressure, flow) | L1 (physical signal) → L2/L7 via gateway | Low individual risk; aggregated false data causes process errors |
| **Actuator** | Acts on a physical system (opens valve, starts motor) | Receives L7 commands from PLC/controller | High physical risk — compromised actuator can cause physical damage |
| **PLC** (Programmable Logic Controller) | Executes ladder-logic programs; reads sensors, drives actuators | L2–L7 (Modbus, EtherNet/IP, PROFINET) | Critical — the brain of the process; often unpatched for years |
| **RTU** (Remote Terminal Unit) | Like a PLC but designed for remote/field deployment, often over WAN | L2–L7 (DNP3 is common) | WAN exposure + limited physical security = high risk |
| **HMI** (Human-Machine Interface) | Operator touchscreen/display; runs Windows or embedded OS | L2–L7 (connects to PLC/SCADA via Modbus, EtherNet/IP) | Runs Windows; most likely to be patched but also most targeted |
| **Historian** | Collects and stores time-series data from PLCs/SCADA | L3–L7 (database server on OT-side) | Has one foot in OT (data collection) and one in IT (database queries from business) — dual-homed risk |
| **Engineering Workstation** | Used to program and configure PLCs; runs vendor software (TIA Portal, RSLogix) | L2–L7 | High value target — compromising it means compromising the PLC program |

## Section 3B — The Risk Pyramid

```
                 ▲ Physical Impact
                 │
      ───────────┼───────────
      │  Actuators / PLCs   │  ← highest physical impact if compromised
      ──────────────────────│
      │  RTUs / Controllers │
      ──────────────────────│
      │  HMIs / SCADA Srv   │
      ──────────────────────│
      │  Engineering WS     │  ← highest IT-style attack surface
      ──────────────────────│
      │  Historians         │
      ──────────────────────│
      │  Sensors            │  ← low individual impact
      ──────────────────────
```

---

# Part 4 — Network Segmentation Basics for OT

## Section 4A — Why Segmentation Is the First Control

An unsegmented industrial network — where PLCs, HMIs, engineers' laptops, and corporate email
all share the same broadcast domain — is the most common finding in OT security assessments.
In that flat topology:

- A ransomware infection on a corporate laptop spreads to the SCADA server in one hop
- An engineer accidentally misconfigures a PLC because there is no access control
- A Modbus scan from an IT diagnostic tool generates unexpected write commands on the OT segment

Segmentation does not require complex configuration. The minimum viable OT network has three
segments: Corporate (IT), Industrial DMZ, and OT Process Network.

## Section 4B — IT/OT DMZ Design

```
Internet
   │
[Firewall / Edge Router]
   │
[Corporate LAN — VLAN 10 — IT zone]
   │
[IT/OT DMZ — VLAN 20]  ← historian, patch server, remote-access gateway live here
   │
[OT Process Network — VLAN 30]  ← PLCs, RTUs, HMIs live here
```

The DMZ is a buffer zone. The historian is in the DMZ because it needs to receive data from
the OT zone AND serve queries to the IT zone — but it should never forward raw OT traffic
into IT or raw IT traffic into OT.

## Section 4C — Air-Gap vs Connected Networks

| Approach | Description | Benefit | Risk |
|---|---|---|---|
| True air-gap | No physical or logical connection between IT and OT | Maximum isolation | USB-borne malware (Stuxnet); no remote monitoring |
| Unidirectional gateway (data diode) | Hardware that allows data to flow ONE way only (OT → IT) | Maintains isolation; allows monitoring | Expensive; complex to manage |
| Firewall-connected | Firewall enforces strict ACLs/rules between IT and OT | Manageable; allows controlled access | Firewall misconfiguration is catastrophic |
| Flat network | No separation | Low cost (why it persists) | A single compromised host reaches everything |

The modern best practice is a **firewall-connected approach with strict default-deny rules** —
documented in the logical order below and the lab that follows.

## Section 4D — VLAN Separation for OT Zones

VLANs provide Layer 2 separation. Each Purdue level should map to a separate VLAN:

| VLAN | Level | Description |
|---|---|---|
| VLAN 10 | Level 4 | Corporate/IT |
| VLAN 20 | Level 3 (DMZ) | Historian, engineering workstations in the DMZ |
| VLAN 30 | Level 2–1 | SCADA/HMI and PLC/RTU control network |
| VLAN 99 | — | Management (network device management, out-of-band) |
| VLAN 999 | — | Parking/quarantine (unused ports) |

---

# Part 5 — Basic Cisco IOS Commands for Industrial Network Interfaces

## Section 5A — Interface Configuration

These commands apply to any Cisco router or switch interface in the industrial network. The
IOS mode and the reason for each command are annotated inline.

### Naming and describing an interface (documentation is security in OT)

```
Switch# configure terminal
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)#  description OT-VLAN30-PLC-Floor1   ! label every port; undescribed ports get shut
Switch(config-if)#  shutdown                            ! new ports start DOWN until explicitly enabled
Switch(config-if)#  exit
```

### Setting speed and duplex explicitly (avoid auto-negotiation on critical OT links)

```
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)#  speed 100                ! force 100 Mbps — many legacy OT devices top out here
Switch(config-if)#  duplex full              ! full-duplex required; half-duplex causes collisions and latency
Switch(config-if)#  no shutdown              ! bring the interface up after configuration is complete
Switch(config-if)#  exit
```

> **Why explicit speed/duplex in OT:** PLC and RTU devices with decade-old firmware sometimes
> mishandle auto-negotiation and settle on half-duplex, causing collisions and unpredictable
> latency. In a process control network, latency variance can trigger false alarms or cause
> safety systems to respond incorrectly. Locking speed and duplex removes that variable.

### Assigning a VLAN to an access port (the PLC-facing port)

```
Switch(config)# interface fastEthernet 0/5
Switch(config-if)#  switchport mode access              ! explicitly set as access (not trunk)
Switch(config-if)#  switchport access vlan 30           ! place this port in the OT process VLAN
Switch(config-if)#  description PLC-01-ModbusTCP        ! document the connected device
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
```

## Section 5B — Verification Commands

```
Switch# show interfaces gigabitEthernet 0/1
  ! Full interface statistics: speed, duplex, input/output errors, resets
  ! "input errors" or "CRC" on an OT port are signs of cabling issues or duplex mismatch

Switch# show interfaces status
  ! Summary table: port, name, status, VLAN, duplex, speed, type
  ! Shows all ports at once — fastest way to audit which ports are connected

Switch# show ip interface brief
  ! IP address and line/protocol status for each interface
  ! "up / up" = fully operational; "administratively down / down" = shutdown applied

Switch# show cdp neighbors
  ! Lists directly connected Cisco devices: device ID, interface, platform, capabilities
  ! Use this to discover what is physically cabled to each port
  ! CAUTION: CDP leaks device type and IOS version — disable it on untrusted OT ports:
  !   Switch(config-if)#  no cdp enable

Switch# show vlan brief
  ! All VLANs and which ports belong to each — confirm OT ports are in VLAN 30
```

---

# Part 6 — Logical Order: Setting Up a Basic Industrial Network Segment

This section is the heart of this file. Each step depends on the previous one — skipping or
reordering steps causes misconfiguration or false assumptions about network state.

## Step 1 — Plan and document before touching equipment

**What to do:**

Before any configuration:

- Draw the topology: identify every device, its Purdue level, and its IP addressing
- Document every protocol running in the OT zone (Modbus TCP, EtherNet/IP, etc.) and its port
- Identify which interfaces face the OT zone and which face IT
- Get change-control approval; in OT, unannounced changes risk safety incidents

**Why this step is first:** An unconfigured network is in a known state. A partially configured
network with incorrect VLANs or wrong IPs is in an unknown state. Plan first, configure once.

## Step 2 — Configure device identity (hostname and management IP)

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname OT-SW-Floor1          ! identity before anything else
Switch(config)# ip domain-name ot.plant.local  ! required for SSH key generation (Step 6)
Switch(config)# interface vlan 99              ! management VLAN interface
Switch(config-if)#  ip address 10.99.0.10 255.255.255.0
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
Switch(config)# ip default-gateway 10.99.0.1   ! management traffic route out
```

**Why before VLAN configuration:** hostname and domain are prerequisites for SSH key generation
in Step 6. Setting the management interface now ensures the switch is reachable for all
subsequent verification steps.

## Step 3 — Create the VLANs

```
OT-SW-Floor1(config)# vlan 10
OT-SW-Floor1(config-vlan)#  name IT-Corporate
OT-SW-Floor1(config-vlan)#  exit
OT-SW-Floor1(config)# vlan 20
OT-SW-Floor1(config-vlan)#  name OT-DMZ
OT-SW-Floor1(config-vlan)#  exit
OT-SW-Floor1(config)# vlan 30
OT-SW-Floor1(config-vlan)#  name OT-Process
OT-SW-Floor1(config-vlan)#  exit
OT-SW-Floor1(config)# vlan 99
OT-SW-Floor1(config-vlan)#  name Management
OT-SW-Floor1(config-vlan)#  exit
OT-SW-Floor1(config)# vlan 999
OT-SW-Floor1(config-vlan)#  name Quarantine-Unused
OT-SW-Floor1(config-vlan)#  exit
```

**Why before assigning ports:** a port configured for VLAN 30 before VLAN 30 exists stays
inactive. Creating all VLANs first ensures ports activate immediately when assigned.

## Step 4 — Assign access ports to VLANs

```
OT-SW-Floor1(config)# interface range fastEthernet 0/1 - 4    ! PLC and sensor gateway ports
OT-SW-Floor1(config-if-range)#  switchport mode access
OT-SW-Floor1(config-if-range)#  switchport access vlan 30      ! OT Process VLAN
OT-SW-Floor1(config-if-range)#  speed 100
OT-SW-Floor1(config-if-range)#  duplex full
OT-SW-Floor1(config-if-range)#  no shutdown
OT-SW-Floor1(config-if-range)#  exit

OT-SW-Floor1(config)# interface fastEthernet 0/5               ! historian / engineering WS port
OT-SW-Floor1(config-if)#  switchport mode access
OT-SW-Floor1(config-if)#  switchport access vlan 20            ! OT DMZ VLAN
OT-SW-Floor1(config-if)#  no shutdown
OT-SW-Floor1(config-if)#  exit

OT-SW-Floor1(config)# interface range fastEthernet 0/6 - 24   ! all other ports
OT-SW-Floor1(config-if-range)#  switchport mode access
OT-SW-Floor1(config-if-range)#  switchport access vlan 999     ! quarantine
OT-SW-Floor1(config-if-range)#  shutdown                       ! administratively down
OT-SW-Floor1(config-if-range)#  exit
```

**Why quarantine unused ports:** an unused port in VLAN 1 (IOS default) gives any device
plugged in a live connection in an uncontrolled broadcast domain. VLAN 999 + shutdown = nothing
active happens on that port.

## Step 5 — Configure the uplink trunk to the router/firewall

```
OT-SW-Floor1(config)# interface gigabitEthernet 0/1            ! uplink to the boundary router
OT-SW-Floor1(config-if)#  switchport mode trunk
OT-SW-Floor1(config-if)#  switchport trunk allowed vlan 20,30,99   ! only carry needed VLANs
OT-SW-Floor1(config-if)#  switchport trunk native vlan 99          ! never use VLAN 1 as native
OT-SW-Floor1(config-if)#  no shutdown
OT-SW-Floor1(config-if)#  exit
```

**Why limit trunk VLANs:** a trunk carrying all VLANs by default means a misconfigured port on
any VLAN can generate traffic that crosses into the OT zone. Explicitly listing VLANs 20, 30,
99 on the trunk means VLAN 10 (IT) traffic cannot flow on this trunk at all — the router is
the controlled crossing point.

## Step 6 — Identify protocols and document active flows

Before applying access control (which happens in `advanced-ccna-industrial-security.md`), you
must know exactly what traffic is legitimate in the OT zone.

```
OT-SW-Floor1# show interfaces status          ! which ports are up and in which VLAN
OT-SW-Floor1# show cdp neighbors              ! discover connected devices and their models
OT-SW-Floor1# show mac address-table          ! which MACs are on which port/VLAN
```

**Why before access control:** you cannot write a "permit known-good" ACL rule without first
knowing what known-good looks like. This is the **protocol baseline** step — take a snapshot
of normal traffic before applying any restrictions.

## Step 7 — Secure the management plane of the switch

```
OT-SW-Floor1(config)# enable secret Cl@ss-OT!2025         ! hashed privileged EXEC password
OT-SW-Floor1(config)# username ot-admin privilege 15 secret OTadm!nSec
OT-SW-Floor1(config)# crypto key generate rsa modulus 2048 ! SSH keys (needs hostname + domain from Step 2)
OT-SW-Floor1(config)# ip ssh version 2
OT-SW-Floor1(config)# line vty 0 4
OT-SW-Floor1(config-line)#  transport input ssh
OT-SW-Floor1(config-line)#  login local
OT-SW-Floor1(config-line)#  exec-timeout 5 0
OT-SW-Floor1(config-line)#  exit
OT-SW-Floor1(config)# no ip http server                    ! disable web management
OT-SW-Floor1(config)# no ip http secure-server
OT-SW-Floor1(config)# no cdp run                           ! optional: disable CDP globally...
! ...or selectively on OT-facing ports (preferred):
OT-SW-Floor1(config)# interface range fastEthernet 0/1 - 5
OT-SW-Floor1(config-if-range)#  no cdp enable              ! PLC/sensor ports don't need CDP
OT-SW-Floor1(config-if-range)#  exit
```

**Why management security at this step:** VLANs and trunks are now configured, so the management
path (VLAN 99) is active. Securing SSH and disabling Telnet/HTTP before the switch is in
production prevents initial access via clear-text protocols.

## Step 8 — Save the configuration

```
OT-SW-Floor1# copy running-config startup-config
  ! or shorthand:
OT-SW-Floor1# wr
```

**Why last:** a reboot before `wr` loses all configuration. Only save after verifying the entire
configuration is correct — an incorrect config saved to startup means the error persists through
reboots.

---

# Part 7 — Hands-on Lab 1: Basic OT Network Segmentation in Packet Tracer

## Lab Overview

| Item | Detail |
|---|---|
| **Goal** | Configure an OT-segmented network: IT, DMZ, and OT zones separated by VLANs and routed at a boundary router |
| **Difficulty** | Basic |
| **Packet Tracer version** | 8.x (8.2 or later recommended) |
| **Devices** | 1 × Cisco 2911 Router (`OT-GW-R1`), 2 × Cisco 2960 Switches (`IT-SW-1`, `OT-SW-1`), 1 × PC (HMI), 1 × PC (Engineering Workstation), 1 × Server (Historian) |

> **Packet Tracer Caveat:** Packet Tracer does not simulate actual industrial protocols
> (Modbus TCP, DNP3, EtherNet/IP). The HMI, PLC, and historian are simulated by generic PCs
> and servers using ICMP (ping) and HTTP to verify connectivity and segmentation. All IOS
> configuration commands in this lab are identical to those on real Cisco hardware.

## Lab Topology

```
[Corporate-PC] ─── [IT-SW-1] ─── [OT-GW-R1] ─── [OT-SW-1] ─── [HMI-PC]
                                                           └─── [Historian-Server]
                                                           └─── [Eng-WS-PC]
```

| Device | Interface | IP Address | VLAN | Simulates |
|---|---|---|---|---|
| OT-GW-R1 | Gi0/0.10 | 10.10.0.1/24 | VLAN 10 | IT gateway |
| OT-GW-R1 | Gi0/0.20 | 10.20.0.1/24 | VLAN 20 | DMZ gateway |
| OT-GW-R1 | Gi0/0.30 | 10.30.0.1/24 | VLAN 30 | OT gateway |
| IT-SW-1 | Fa0/1 | — | VLAN 10 | Corporate-PC port |
| OT-SW-1 | Fa0/1 | — | VLAN 30 | HMI port |
| OT-SW-1 | Fa0/2 | — | VLAN 20 | Historian port |
| OT-SW-1 | Fa0/3 | — | VLAN 20 | Engineering WS port |
| Corporate-PC | NIC | 10.10.0.100/24 | — | IT workstation |
| HMI-PC | NIC | 10.30.0.10/24 | — | HMI |
| Historian-Server | NIC | 10.20.0.50/24 | — | Historian |
| Eng-WS-PC | NIC | 10.20.0.60/24 | — | Engineering workstation |

## Step-by-Step Configuration

### Step 1 — Configure OT-GW-R1 (router-on-a-stick for VLAN routing)

```
Router> enable
Router# configure terminal
Router(config)# hostname OT-GW-R1
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#  no shutdown                              ! enable the physical interface
Router(config-if)#  exit
Router(config)# interface gigabitEthernet 0/0.10            ! VLAN 10 subinterface (IT)
Router(config-subif)#  encapsulation dot1Q 10
Router(config-subif)#  ip address 10.10.0.1 255.255.255.0
Router(config-subif)#  exit
Router(config)# interface gigabitEthernet 0/0.20            ! VLAN 20 subinterface (DMZ)
Router(config-subif)#  encapsulation dot1Q 20
Router(config-subif)#  ip address 10.20.0.1 255.255.255.0
Router(config-subif)#  exit
Router(config)# interface gigabitEthernet 0/0.30            ! VLAN 30 subinterface (OT)
Router(config-subif)#  encapsulation dot1Q 30
Router(config-subif)#  ip address 10.30.0.1 255.255.255.0
Router(config-subif)#  exit
```

### Step 2 — Configure IT-SW-1

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname IT-SW-1
Switch(config)# vlan 10
Switch(config-vlan)#  name IT-Corporate
Switch(config-vlan)#  exit
Switch(config)# interface fastEthernet 0/1               ! Corporate-PC port
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 10
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
Switch(config)# interface gigabitEthernet 0/1            ! uplink to OT-GW-R1
Switch(config-if)#  switchport mode trunk
Switch(config-if)#  switchport trunk allowed vlan 10
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
```

### Step 3 — Configure OT-SW-1

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname OT-SW-1
Switch(config)# vlan 20
Switch(config-vlan)#  name OT-DMZ
Switch(config-vlan)#  exit
Switch(config)# vlan 30
Switch(config-vlan)#  name OT-Process
Switch(config-vlan)#  exit
Switch(config)# interface fastEthernet 0/1               ! HMI-PC port
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 30
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
Switch(config)# interface fastEthernet 0/2               ! Historian-Server port
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 20
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
Switch(config)# interface fastEthernet 0/3               ! Engineering WS port
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 20
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
Switch(config)# interface gigabitEthernet 0/1            ! uplink to OT-GW-R1
Switch(config-if)#  switchport mode trunk
Switch(config-if)#  switchport trunk allowed vlan 20,30
Switch(config-if)#  no shutdown
Switch(config-if)#  exit
```

### Step 4 — Set IP addresses on end devices (via Packet Tracer GUI)

| Device | IP | Subnet Mask | Default Gateway |
|---|---|---|---|
| Corporate-PC | 10.10.0.100 | 255.255.255.0 | 10.10.0.1 |
| HMI-PC | 10.30.0.10 | 255.255.255.0 | 10.30.0.1 |
| Historian-Server | 10.20.0.50 | 255.255.255.0 | 10.20.0.1 |
| Eng-WS-PC | 10.20.0.60 | 255.255.255.0 | 10.20.0.1 |

### Step 5 — Verification

```
OT-GW-R1# show ip interface brief
  ! Gi0/0 should be up/up; all three subinterfaces should be up/up

OT-GW-R1# show ip route
  ! All three /24 networks (10.10.0.0, 10.20.0.0, 10.30.0.0) should appear as 'C' (Connected)

OT-SW-1# show vlan brief
  ! VLAN 20 and VLAN 30 should both show, with their respective fa0/x ports listed

OT-SW-1# show interfaces trunk
  ! Gi0/1 should appear as a trunk carrying VLANs 20 and 30
```

**Expected ping behavior (confirms correct segmentation):**

| Source | Destination | Expected | Reason |
|---|---|---|---|
| HMI-PC (10.30.0.10) | OT-GW-R1 Gi0/0.30 (10.30.0.1) | ✅ Success | Same VLAN, same subnet |
| HMI-PC (10.30.0.10) | Historian (10.20.0.50) | ✅ Success | Router routes VLAN 30 → VLAN 20 |
| HMI-PC (10.30.0.10) | Corporate-PC (10.10.0.100) | ✅ Success (no ACL yet) | Router routes VLAN 30 → VLAN 10 |
| Corporate-PC (10.10.0.100) | HMI-PC (10.30.0.10) | ✅ Success (no ACL yet) | The ACLs that restrict this come in Lab 2 |

> **Note:** At this stage the router routes all traffic between all VLANs. The fact that
> Corporate-PC can reach HMI-PC is correct behavior for now — it confirms routing works.
> The access control that restricts IT-to-OT traffic is the subject of Lab 2 in
> `advanced-ccna-industrial-security.md`.

---

# Part 8 — Command Quick-Reference Table

| Command | Mode | Purpose |
|---|---|---|
| `show interfaces status` | `R1#` | Summary of all ports: status, VLAN, speed, duplex |
| `show ip interface brief` | `R1#` | IP address and line/protocol status per interface |
| `show vlan brief` | `Switch#` | All VLANs and their member ports |
| `show interfaces trunk` | `Switch#` | Trunk ports and allowed VLANs |
| `show cdp neighbors` | `R1#` | Directly connected Cisco devices |
| `show mac address-table` | `Switch#` | MAC-to-port mappings in the CAM table |
| `show running-config` | `R1#` | Current configuration |
| `switchport mode access` | `Switch(config-if)#` | Set port as access (not trunk) |
| `switchport access vlan <id>` | `Switch(config-if)#` | Assign access port to a VLAN |
| `switchport mode trunk` | `Switch(config-if)#` | Set port as trunk |
| `switchport trunk allowed vlan <list>` | `Switch(config-if)#` | Restrict VLANs on a trunk |
| `encapsulation dot1Q <vlan-id>` | `Router(config-subif)#` | Tag subinterface with 802.1Q VLAN |
| `speed <value>` | `Switch(config-if)#` | Force interface speed |
| `duplex full` | `Switch(config-if)#` | Force full-duplex |
| `no cdp enable` | `Switch(config-if)#` | Disable CDP on a single interface |
| `shutdown` | `Switch(config-if)#` | Administratively disable the interface |
| `no shutdown` | `Switch(config-if)#` | Re-enable the interface |

---

# Part 9 — Golden Rules for Basic Industrial Network Security

1. **Availability beats confidentiality in OT.** A PLC going offline can be more dangerous than
   a PLC sending unencrypted data. Plan every change around "what if this interface bounces?"

2. **Never use VLAN 1.** It is the default VLAN on every Cisco switch. It is also the native
   VLAN on trunks by default. Attackers know it, and misconfiguration will put unknown devices
   on it. Always move OT ports to explicit VLANs and park unused ports in a quarantine VLAN.

3. **Lock speed and duplex on OT ports.** Auto-negotiation failures cause latency jitter that
   triggers false alarms in real-time control systems.

4. **Document before you configure.** Identify every protocol, every device, every port —
   before you touch anything. An undocumented change in an OT network can cause a process
   deviation hours later when a timer fires or a setpoint changes.

5. **The absence of authentication is not an air-gap.** Modbus TCP has no authentication.
   The only control is network-level: who can reach TCP port 502. VLAN segmentation and ACLs
   (covered in `advanced-ccna-industrial-security.md`) are the compensating controls.

6. **Secure the management plane first, then the data plane.** An unsecured switch management
   interface is a back door into the OT zone regardless of how well the OT VLANs are designed.

7. **Follow the Purdue Model.** Traffic flows between adjacent levels only — no direct IT-to-PLC
   communications. The historian and engineering workstations live in the DMZ (Level 3), not
   in the same VLAN as the PLCs (Level 1–2).

---

*Next in this series:* `advanced-ccna-industrial-security.md` — Purdue Model deep dive, industrial
DMZ firewall rules, protocol-aware ACLs, ICS/SCADA threats, and the full hardening sequence.
