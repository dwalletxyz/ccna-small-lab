# Basic CCNP Data Center — Complete Study Guide (Logical Order)

> **Series:** CCNP Data Center Study Path — File 1 of 3
>
> **Prerequisites:** CCNA-level comfort with VLANs, subnetting, switching fundamentals, and
> the OSI model. If you need to review the OSI model in depth, see
> `resources/osi-layer.md` and `resources/loftsallLayers.md` before continuing.
>
> **Continuation:**
> - `advanced-ccnp-data-center.md` — VXLAN BGP EVPN, Cisco ACI, UCS, storage networking
> - `top-level-ccnp-data-center.md` — ACI Multi-Site, Intersight, automation, Hyperflex,
>   full capstone lab

---

## Recommended Rules (NX-OS Mode Ladder)

- `switch>` = User EXEC — read-only, limited visibility
- `switch#` = Privileged EXEC — verification, file operations
- `switch(config)#` = Global Configuration — feature enables, VDCs, global settings
- `switch(config-if)#` = Interface Configuration
- `switch(config-vpc-domain)#` = vPC Domain sub-mode

One critical NX-OS lesson:

Before typing any command, ask yourself:

1. What mode am I in?
2. Is the required **feature** enabled? (`feature vpc`, `feature lacp`, etc.)
3. Does this command require additional sub-mode arguments?

---

## How This File Fits in the Study Path

```
resources/osi-layer.md                  → OSI foundation — every DC technology maps here
resources/loftsallLayers.md             → frame/encapsulation intuition applied to DC traffic
  ↓
basic-ccnp-data-center.md               ← YOU ARE HERE
  ↓
advanced-ccnp-data-center.md            → VXLAN, ACI, UCS, storage (builds on this file)
  ↓
top-level-ccnp-data-center.md           → ACI Multi-Site, automation, capstone lab
```

```
Topic in this file                        OSI Layer    Prerequisites
──────────────────────────────────────────────────────────────────────────────────
DC architecture (spine-leaf)              L1–L3        Subnetting, routing concepts
Nexus switch families                     L1–L2        VLAN/STP knowledge
NX-OS vs IOS fundamentals                L2–L3        IOS CLI experience
VDC (Virtual Device Contexts)            L2–L3        Nexus hardware knowledge
vPC (virtual Port Channel)               L2            LAG/LACP concepts
FEX (Fabric Extender)                    L1–L2        Nexus 5K/6K topology
Logical Order: vPC deployment            L2            All sections above
Hands-on Lab 1: vPC in CML              L2            NX-OS feature commands
```

---

# Part 1 — CCNP Data Center Exam Structure

## Section 1A — The Certification Path

The CCNP Data Center certification requires two exams: a mandatory core exam and one
concentration exam of your choice.

| Exam | Code | Focus |
|---|---|---|
| Core (required) | DCCOR 350-601 | Networking, storage, compute, automation, security in the DC |
| Concentration — ACI | DCACI 300-620 | Cisco Application Centric Infrastructure |
| Concentration — Design | DCDCI 300-610 | DC infrastructure design principles |
| Concentration — Automation | DCAUI 300-635 | DC automation with APIs and programmability |
| Concentration — Troubleshooting | DCIT 300-615 | Troubleshooting DC infrastructure |
| Concentration — Nexus | DCNX 300-615 | Advanced NX-OS, Nexus platforms |

> **OSI Layer callout:** The DCCOR 350-601 covers all 7 OSI layers as they appear in the DC:
> L1 (cabling and optics), L2 (vPC, FabricPath, VXLAN), L3 (BGP underlay, OSPF), L4
> (load balancing), and L5–L7 (application delivery, ACI policy). Every topic in this
> file series maps to at least one OSI layer.

**Study tip:** Most engineers pursuing CCNP Data Center choose DCACI 300-620 as their
concentration because ACI is Cisco's dominant DC platform. This series covers DCACI topics
heavily alongside DCCOR.

---

# Part 2 — Data Center Architecture

## Section 2A — The Three-Tier Architecture (Legacy)

The traditional enterprise design that many existing DCs still run:

```
┌──────────────────────────────────────────────────────────┐
│  CORE LAYER          → high-speed backbone routing        │
│  (Nexus 7000/9000)                                        │
│           ↕ L3 routed links                               │
│  DISTRIBUTION LAYER  → aggregation, policy, L3 boundary  │
│  (Nexus 7000/5000)                                        │
│           ↕ L2 trunk links                                │
│  ACCESS LAYER        → server connectivity                │
│  (Nexus 5000/2000 FEX)                                    │
└──────────────────────────────────────────────────────────┘
```

**Problem with 3-tier in modern DCs:**
- North-south traffic (client → server through core) flows well.
- East-west traffic (server ↔ server, as in modern microservices and virtualization) must
  traverse multiple hops up to distribution and back down — adding latency and creating
  bottlenecks exactly where modern workloads need throughput.

## Section 2B — Spine-Leaf Architecture (Modern Standard)

```
┌──────────────────────────────────────────────────────────┐
│  SPINE LAYER    Spine-1    Spine-2                        │
│  (Nexus 9000)      ↕    ✕    ↕    (every leaf connects   │
│                    ↕    ✕    ↕     to every spine —       │
│  LEAF LAYER   Leaf-1 Leaf-2 Leaf-3  no leaf-to-leaf link)│
│  (Nexus 9000) [Srv] [Srv] [Border]                        │
└──────────────────────────────────────────────────────────┘
```

| Property | 3-Tier | Spine-Leaf |
|---|---|---|
| East-west path | 4–6 hops | Always exactly 2 hops |
| Scaling | Add distribution blocks (complex) | Add a leaf (new server rows) or a spine (bandwidth) |
| Oversubscription | Variable by layer | Predictable, engineered per leaf |
| Loop prevention | STP (blocking ports) | No STP — every link active (L3 routed or VXLAN) |
| Typical protocol | STP + L2 access, L3 at distribution | BGP underlay, VXLAN EVPN overlay (see File 2) |

> **OSI Layer 1–3 callout:** Spine-leaf operates L3 routing (BGP) on every link between spine
> and leaf. There are no L2 loops because all inter-switch links are routed — STP is irrelevant
> at the spine-leaf boundary. VXLAN stretches L2 segments logically over this L3 fabric.

**Rule of thumb:** in a spine-leaf design, any server can reach any other server in exactly
two hops — leaf → spine → leaf. This is deterministic and measurable.

## Section 2C — Cisco Nexus Switch Families

| Family | Role | Key Features |
|---|---|---|
| **Nexus 9000** | Spine and leaf in ACI or standalone NX-OS | ASIC-based, 10/25/40/100GbE, ACI mode or NX-OS mode |
| **Nexus 7000** | Large enterprise core/aggregation | VDC support, 10/40GbE, legacy large DC core |
| **Nexus 5000/6000** | Access/aggregation, FCoE capable | FEX parent, Unified ports (Ethernet + FC), 10GbE |
| **Nexus 3000** | Low-latency leaf, financial trading | Ultra-low-latency ASIC, 10/25/40/100GbE |
| **Nexus 2000** | Fabric Extender (FEX) | No local switching — all traffic forwarded to parent |

> **CML note:** Cisco Modeling Labs (CML) provides Nexus 9000v virtual images for lab practice.
> Download from [Cisco DevNet CML](https://developer.cisco.com/modeling-labs/) with a valid
> license. The Nexus 9000v supports most NX-OS features used in CCNP labs including vPC, VXLAN,
> and BGP.

---

# Part 3 — OSI Model in the Data Center (Full 7-Layer Table)

The OSI model does not change in a data center — but the technologies at each layer are
different from a campus network. This table is the foundation every section in this series
builds on.

| OSI Layer | DC Technology / Protocol | CCNP Data Center Relevance |
|---|---|---|
| **L1 — Physical** | 10/25/40/100GbE, Single-mode/multi-mode fiber, DAC cables, BiDi optics, breakout cables | Cabling standards, optics compatibility, oversubscription ratios |
| **L2 — Data Link** | vPC, 802.3ad LACP, FabricPath, VXLAN encapsulation (inner L2 frame), FCoE, 802.1Q trunking | Redundancy, loop prevention, L2 extension across L3 fabric |
| **L3 — Network** | BGP (underlay routing), OSPF (underlay alternative), ECMP, VXLAN outer IP/UDP header | Spine-leaf routing, VTEP reachability, traffic load distribution |
| **L4 — Transport** | TCP/UDP for overlay protocols, server load balancing (Cisco ACE, F5 BIG-IP), ACLs | Application delivery, flow affinity, health checks |
| **L5 — Session** | NFS sessions, iSCSI sessions, storage protocol state | Storage connectivity, session persistence |
| **L6 — Presentation** | SSL/TLS offload on load balancers, data format translation | Application delivery controllers |
| **L7 — Application** | Cisco ACI application profiles, EPGs, contracts, microsegmentation policy | Policy-driven forwarding, tenant isolation |

> **Physical layer detail (L1):**
> - **10GbE:** SFP+ modules — SR (multi-mode, 300m), LR (single-mode, 10km)
> - **25GbE:** SFP28 — the modern server NIC standard; more bandwidth per port than 10GbE at
>   similar cost
> - **40GbE:** QSFP+ — common on spine uplinks
> - **100GbE:** QSFP28 — modern spine-to-spine and spine-to-leaf uplinks
> - **BiDi optics:** bidirectional optics that use a single fiber strand for both Tx and Rx;
>   used to reuse existing multi-mode fiber runs at 40GbE
> - **DAC (Direct Attach Copper):** passive copper cables for short runs (≤5m) between
>   adjacent racks; cheaper than optics; useful for leaf-to-FEX connections

---

# Part 4 — NX-OS Fundamentals

## Section 4A — NX-OS vs IOS: Key Differences

NX-OS is a separate OS from IOS, designed specifically for data center Nexus switches. The CLI
is familiar to IOS users, but several critical differences will catch you if you assume IOS
behavior.

| Concept | IOS | NX-OS |
|---|---|---|
| Feature enablement | Most features on by default | **Features must be explicitly enabled** (`feature vpc`, `feature bgp`, etc.) |
| Configuration modes | `configure terminal` | Same — `configure terminal` |
| Interface naming | `GigabitEthernet0/0` | `Ethernet1/1` (slot/port format) |
| Port channels | `interface port-channel 1` | Same, plus vPC layer on top |
| Copy running-config startup | `copy run start` or `write memory` | `copy run start` (write memory also works) |
| Virtual routing instances | VRF | VRF (same concept, same syntax) |
| Virtual device separation | None in standard IOS | **VDC** (Virtual Device Contexts) — Nexus 7000 |
| Default gateway for mgmt | `ip default-gateway` (L2) or routing | `ip route 0.0.0.0/0` via mgmt VRF |
| Syslog/NTP | `logging host`, `ntp server` | Same commands, plus `ntp authentication` features |
| HSRP/VRRP | Supported | Supported; also **vPC peer-gateway** as alternative |

**The single most important NX-OS habit:** before configuring anything, check whether the
required feature is enabled.

```
N9K# show feature                          ! list all features and their enabled/disabled status
```

## Section 4B — Enabling Features

```
N9K# configure terminal
N9K(config)# feature vpc                   ! enable vPC — required before any vpc commands
N9K(config)# feature lacp                  ! enable LACP — required for 802.3ad port channels
N9K(config)# feature bgp                   ! enable BGP routing (required for VXLAN BGP EVPN)
N9K(config)# feature ospf                  ! enable OSPF
N9K(config)# feature interface-vlan        ! enable SVI (L3 interface VLAN) creation
N9K(config)# feature hsrp                  ! enable HSRP (or use vPC peer-gateway instead)
N9K(config)# feature nv overlay            ! enable VXLAN overlay (covered in File 2)
```

> **OSI Layer 2–3 callout:** Features in NX-OS align directly to OSI layers. `feature vpc` is
> L2 redundancy. `feature bgp` is L3 routing. `feature nv overlay` is the L2-over-L3 VXLAN
> encapsulation covered in `advanced-ccnp-data-center.md`.

## Section 4C — VDC (Virtual Device Contexts) — Nexus 7000

A VDC partitions a single physical Nexus 7000 chassis into multiple logical switches, each
with its own NX-OS instance, configuration, interfaces, and admin context.

```
Physical Nexus 7000
├── VDC 1 (default) — spine role, L3 routing
├── VDC 2           — access layer role, L2 switching
└── VDC 3           — out-of-band management
```

| VDC property | Detail |
|---|---|
| Administrative separation | Each VDC has its own admin login, running-config, and hostname |
| Interface allocation | Physical interfaces are assigned to one VDC at a time |
| Failure isolation | A software failure or feature issue in one VDC does not affect others |
| Resource limits | Memory and CPU can be capped per VDC |
| Supported on | Nexus 7000 and 7700 series only |

**Verification commands:**

```
N7K# show vdc                              ! list all VDCs, status, and resource allocation
N7K# show vdc current-vdc                  ! which VDC you are currently in
N7K# switchto vdc VDC2                     ! jump into another VDC context
```

> **CML note:** The Nexus 9000v in CML does not support VDC (VDC is a Nexus 7000 feature).
> VDC concepts are exam-relevant for DCCOR but practiced on real Nexus 7000 hardware or
> GNS3 with the N7K image.

---

# Part 5 — vPC (Virtual Port Channel)

## Section 5A — Why vPC Exists

Traditional port channels (LACP 802.3ad) bundle multiple physical links between two devices
into one logical link. The limitation: both sides of the port channel must connect to the
same switch. This means a server or downstream switch connecting to two different upstream
switches for redundancy cannot use a port channel — it must use an active/standby design that
wastes bandwidth.

vPC solves this by making two separate physical Nexus switches appear as a single logical
switch to the downstream device. The downstream device runs a standard port channel (LACP)
while the two Nexus switches coordinate over a dedicated peer-link to present a unified
control plane.

```
Server / Downstream Switch
       ║  LACP Port Channel (sees one logical switch)
  ┌────╨────┐
  │  Po1    │
  ▼         ▼
N9K-1 ════ N9K-2       ← vPC peer-link (high-bandwidth trunk, 2×40GbE minimum)
  ║                    ← vPC peer-keepalive (mgmt-port or dedicated OOB link)
  ╚═══ Spine ══════════
```

## Section 5B — vPC Components

| Component | Purpose | Physical requirement |
|---|---|---|
| **vPC domain** | Logical pairing of two Nexus switches; identified by domain ID (1–1000) | Same number on both peers |
| **vPC peer-link** | The switch-to-switch trunk that carries synchronization traffic, BPDUs, and traffic for orphan ports | Dedicated high-bandwidth link (2×40GbE min); should not carry user VLANs only |
| **vPC peer-keepalive** | An independent path (IP reachability) used to verify the peer is alive before taking over as primary | Separate link or OOB management; must NOT use the peer-link |
| **vPC member ports** | Downstream port-channel interfaces configured as vPC members | Standard LACP port-channel on both switches |
| **Consistency check** | Automatic validation that configuration matches between peers | Performed automatically; mismatches cause type-1 (operational) or type-2 (warning) inconsistencies |

> **OSI Layer 2 callout:** vPC operates purely at L2. The peer-link carries L2 BPDUs, ARP
> entries, and MAC address table synchronization. The downstream server or switch sees a
> single L2 domain. L3 routing above the vPC pair is unaffected.

## Section 5C — vPC Configuration Deep Dive

The annotated configuration below deploys vPC between two Nexus 9000 switches (N9K-1 and
N9K-2). Follow the exact order — each step depends on the previous one.

**N9K-1 configuration:**

```
! ── STEP 1: Enable required features ──────────────────────────────────────────
N9K-1(config)# feature vpc                ! vPC feature must be on before domain config
N9K-1(config)# feature lacp               ! LACP needed for port-channel negotiation

! ── STEP 2: Configure the vPC domain ──────────────────────────────────────────
N9K-1(config)# vpc domain 10
!                        ^^ domain ID — must match on both peers
N9K-1(config-vpc-domain)# peer-keepalive destination 192.168.100.2 source 192.168.100.1
!                                              ^^ N9K-2 keepalive IP   ^^ N9K-1 keepalive IP
!              Uses management VRF (or dedicated OOB subnet) — NOT the data-plane
N9K-1(config-vpc-domain)# role priority 100
!                                       ^^^ lower number = primary vPC role
!              Primary role handles STP and ARP synchronization decisions
N9K-1(config-vpc-domain)# peer-gateway
!              Allows N9K-1 to forward traffic destined for N9K-2's MAC
!              Required for traffic from hosts that ARP-resolve to the peer's MAC
N9K-1(config-vpc-domain)# ip arp synchronize
!              Synchronizes ARP table between peers — reduces flooding after failover
N9K-1(config-vpc-domain)# exit

! ── STEP 3: Configure the vPC peer-link ───────────────────────────────────────
N9K-1(config)# interface ethernet 1/1 - 2
N9K-1(config-if-range)#  switchport                         ! ensure ports are in switchport mode
N9K-1(config-if-range)#  switchport mode trunk              ! peer-link is always a trunk
N9K-1(config-if-range)#  channel-group 1 mode active        ! LACP active on both member ports
N9K-1(config-if-range)#  exit
N9K-1(config)# interface port-channel 1
N9K-1(config-if)#  switchport                               ! port-channel in trunk mode
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  vpc peer-link
!                       ^^^^^^^^^ designates Po1 as the vPC peer-link — only one per domain
N9K-1(config-if)#  exit

! ── STEP 4: Configure vPC member port-channel (downstream to server/switch) ───
N9K-1(config)# interface ethernet 1/10
N9K-1(config-if)#  switchport
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  switchport trunk allowed vlan 10,20,30   ! VLANs on this vPC
N9K-1(config-if)#  channel-group 10 mode active             ! LACP active toward downstream
N9K-1(config-if)#  exit
N9K-1(config)# interface port-channel 10
N9K-1(config-if)#  switchport
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  switchport trunk allowed vlan 10,20,30
N9K-1(config-if)#  vpc 10
!                      ^^ vPC number — same number on both peers for the same downstream device
N9K-1(config-if)#  exit
```

**N9K-2 configuration (mirror with reversed keepalive IPs):**

```
N9K-2(config)# feature vpc
N9K-2(config)# feature lacp

N9K-2(config)# vpc domain 10                                ! same domain ID as N9K-1
N9K-2(config-vpc-domain)# peer-keepalive destination 192.168.100.1 source 192.168.100.2
!                                              ^^ N9K-1 IP             ^^ N9K-2 IP (reversed)
N9K-2(config-vpc-domain)# role priority 200                 ! higher = secondary role
N9K-2(config-vpc-domain)# peer-gateway
N9K-2(config-vpc-domain)# ip arp synchronize
N9K-2(config-vpc-domain)# exit

N9K-2(config)# interface ethernet 1/1 - 2
N9K-2(config-if-range)#  switchport
N9K-2(config-if-range)#  switchport mode trunk
N9K-2(config-if-range)#  channel-group 1 mode active
N9K-2(config-if-range)#  exit
N9K-2(config)# interface port-channel 1
N9K-2(config-if)#  switchport
N9K-2(config-if)#  switchport mode trunk
N9K-2(config-if)#  vpc peer-link
N9K-2(config-if)#  exit

N9K-2(config)# interface ethernet 1/10
N9K-2(config-if)#  switchport
N9K-2(config-if)#  switchport mode trunk
N9K-2(config-if)#  switchport trunk allowed vlan 10,20,30
N9K-2(config-if)#  channel-group 10 mode active
N9K-2(config-if)#  exit
N9K-2(config)# interface port-channel 10
N9K-2(config-if)#  switchport
N9K-2(config-if)#  switchport mode trunk
N9K-2(config-if)#  switchport trunk allowed vlan 10,20,30
N9K-2(config-if)#  vpc 10
N9K-2(config-if)#  exit
```

## Section 5D — vPC Consistency Check

NX-OS automatically validates that configuration matches between vPC peers. Mismatches fall
into two categories:

| Type | Effect | Examples |
|---|---|---|
| **Type 1 (operational)** | The vPC member port is suspended on the secondary switch — traffic only flows through primary | Native VLAN mismatch, STP mode mismatch, allowed VLAN mismatch |
| **Type 2 (warning)** | vPC remains operational but a warning is logged | MTU mismatch, LACP mode mismatch |

```
N9K-1# show vpc consistency-parameters global    ! check domain-level consistency
N9K-1# show vpc consistency-parameters interface port-channel 10  ! per-vPC checks
```

## Section 5E — vPC Verification Commands

```
N9K-1# show vpc                               ! full vPC status: domain, peer, all vPC members
N9K-1# show vpc brief                         ! condensed: role, keepalive status, peer-link status
N9K-1# show vpc peer-keepalive                ! keepalive path status (last response time)
N9K-1# show port-channel summary              ! all port-channels and their member state
N9K-1# show interface trunk                   ! trunk VLANs forwarding on each port-channel
N9K-1# show spanning-tree summary             ! STP state across VLANs (primary is STP root)
```

**Expected `show vpc` output — healthy state:**

```
Legend:
                (*) - local vPC is down, forwarding via vPC peer-link

vPC domain id                     : 10
Peer status                       : peer adjacency formed ok
vPC keep-alive status             : peer is alive
Configuration consistency status  : success
Per-vlan consistency status       : success
Type-2 consistency status         : success
vPC role                          : primary
Number of vPCs configured         : 1
Peer Gateway                      : Enabled
Dual-active excluded VLANs        : -
Graceful Consistency Check        : Enabled
vPC Peer-link status
---------------------------------------------------------------------
id    Port   Status Active vlans
--    ----   ------ --------------------------------------------------
1     Po1    up     10,20,30

vPC status
----------------------------------------------------------------------
id    Port   Status Consistency Reason                     Active vlans
--    ----   ------ ----------- ------                     ------------
10    Po10   up     success     success                    10,20,30
```

---

# Part 6 — FEX (Fabric Extender)

## Section 6A — What a FEX Is

A Nexus 2000 Fabric Extender is a remote line card for a parent Nexus 5000, 6000, or 7000
switch. It has no local switching intelligence — every frame it receives is forwarded over the
uplink to the parent switch for forwarding decisions. The parent switch manages the FEX as if
it were an additional line card.

```
Parent Switch (N5K/N6K/N7K)
         ║
     FEX uplink (10/40GbE, NIF ports — Network Interface Fabric ports)
         ║
  Nexus 2000 FEX
         ║
  HIF ports (Host Interface Fabric ports) → servers, storage
```

| Port type | Full name | Direction |
|---|---|---|
| **NIF** | Network Interface Fabric | FEX uplink toward parent switch |
| **HIF** | Host Interface Fabric | FEX downlink toward servers/storage |

## Section 6B — Single-Homed vs Dual-Homed FEX

| Topology | Description | Redundancy |
|---|---|---|
| **Single-homed** | FEX connects to one parent switch | No FEX-level redundancy; parent is single point of failure for the FEX |
| **Dual-homed (straight-through)** | FEX uplinks connect to two different parent switches | FEX survives a single parent failure; requires vPC on the parent switches |
| **Dual-homed (active-active)** | FEX uplinks active on both parents simultaneously | Full bandwidth utilization; requires vPC enhanced FEX support |

```
Dual-homed FEX topology:
N5K-1 ═══════════╗
                  ║ FEX uplink (NIF ports)
              N2K FEX
                  ║ HIF ports
N5K-2 ═══════════╝    → servers

N5K-1 and N5K-2 are configured as vPC peers — they coordinate FEX state.
```

**Verification:**

```
N5K-1# show fex                           ! list all connected FEX units and their status
N5K-1# show fex 101 detail               ! detail for FEX 101: port counts, uplink state
N5K-1# show interface ethernet 101/1/1   ! HIF port on FEX 101, slot 1, port 1
```

> **OSI Layer 1 callout:** FEX NIF uplinks typically run at 10GbE or 40GbE. The HIF ports
> run at 1/10GbE. The oversubscription ratio between HIF (all server ports) and NIF
> (uplinks) must be engineered deliberately — 4:1 is a common design target.

---

# Part 7 — Logical Order: NX-OS vPC Deployment (Dependency-Ordered)

This section describes the correct sequence for deploying vPC on a pair of Nexus switches.
Each step lists the reason it must come before the step that follows it.

---

### Step 1 — Enable required features

```
N9K-1(config)# feature vpc
N9K-1(config)# feature lacp
```

**Why first:** NX-OS will not parse any `vpc`, `vpc domain`, or `channel-group` commands until
the features are enabled. `feature vpc` is the dependency that all subsequent vPC commands sit
behind. Enable it before creating any configuration that depends on it.

---

### Step 2 — Configure the vPC domain and peer-keepalive

```
N9K-1(config)# vpc domain 10
N9K-1(config-vpc-domain)# peer-keepalive destination 192.168.100.2 source 192.168.100.1
N9K-1(config-vpc-domain)# role priority 100
N9K-1(config-vpc-domain)# peer-gateway
N9K-1(config-vpc-domain)# ip arp synchronize
N9K-1(config-vpc-domain)# exit
```

**Why peer-keepalive before peer-link:** the peer-keepalive path must be functional before
the peer-link is established. If the peer-link fails and the keepalive is not working, both
switches believe they are the surviving switch and both become primary — a **split-brain**
condition where both sides forward traffic for the same VLANs, causing duplicate MAC entries
and black-holing. The keepalive is the mechanism that breaks split-brain: if the keepalive
responds, the secondary shuts its vPC ports and yields.

---

### Step 3 — Verify keepalive reachability before proceeding

```
N9K-1# show vpc peer-keepalive
```

**Expected output:**

```
vPC keep-alive status             : peer is alive
--Peer is alive--
```

**Why verify before creating the peer-link:** creating the peer-link with a non-functional
keepalive path means you have a vPC domain with no split-brain protection. Confirm reachability
now — before the peer-link exists — using the management or OOB path.

---

### Step 4 — Configure the peer-link

```
N9K-1(config)# interface ethernet 1/1 - 2
N9K-1(config-if-range)#  switchport mode trunk
N9K-1(config-if-range)#  channel-group 1 mode active
N9K-1(config-if-range)#  exit
N9K-1(config)# interface port-channel 1
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  vpc peer-link
N9K-1(config-if)#  exit
```

**Why peer-link before member ports:** the peer-link carries MAC table synchronization,
BPDU forwarding for orphan ports, and ARP synchronization. Without it, member port operation
is degraded and consistency checks cannot propagate. All vPC member port-channels depend on
the peer-link being operational.

---

### Step 5 — Configure vPC member port-channels (downstream)

```
N9K-1(config)# interface ethernet 1/10
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  channel-group 10 mode active
N9K-1(config-if)#  exit
N9K-1(config)# interface port-channel 10
N9K-1(config-if)#  switchport mode trunk
N9K-1(config-if)#  switchport trunk allowed vlan 10,20,30
N9K-1(config-if)#  vpc 10
N9K-1(config-if)#  exit
```

**Why member ports come last:** the vPC member port-channel cannot come up correctly until
the peer-link is active and consistency checks have passed. Configuring member ports before
the peer-link results in them being suspended (the secondary's ports go to suspended state)
until the peer-link is established.

---

### Step 6 — Run consistency checks before admitting production traffic

```
N9K-1# show vpc
N9K-1# show vpc consistency-parameters global
N9K-1# show vpc consistency-parameters interface port-channel 10
```

**Why verify before production traffic:** type-1 consistency mismatches cause the secondary
switch to suspend its vPC member ports, sending all traffic through the primary — this is
single-point-of-failure behavior that defeats the purpose of vPC. Fix any consistency errors
before the downstream device is in production.

---

### Step 7 — Save configuration

```
N9K-1# copy running-config startup-config
```

**Why explicitly:** NX-OS does not auto-save. A power cycle with unsaved config reverts to the
previous startup-config, which may have no vPC configuration — causing the downstream device
to lose redundancy silently.

---

# Part 8 — Hands-on Lab 1: vPC Configuration in CML

> **Lab environment:** Cisco Modeling Labs (CML) with Nexus 9000v images.
> Download CML from [Cisco DevNet](https://developer.cisco.com/modeling-labs/).
> Nexus 9000v requires a CML license and the N9000v node image.
>
> **Alternative:** DevNet Nexus sandbox at [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com)
> provides free on-demand access to Nexus switches without requiring a local CML install.

## Lab Topology

```
        ┌─────────────────────────────────────────────┐
        │                                             │
       Po1 (vPC peer-link, Eth1/1-1/2 trunk)        │
        │                                             │
   N9K-1 ─── keepalive ─── N9K-2                     │
  Eth1/1 ──────────────── Eth1/1  ← peer-link         │
  Eth1/2 ──────────────── Eth1/2  ← peer-link         │
  Eth1/3 (mgmt keepalive) Eth1/3  ← keepalive OOB     │
        │                     │                        │
       Po10 (vPC 10)         Po10 (vPC 10)             │
        │                     │                        │
        └────────── DSW-1 ────┘   (downstream switch)  │
                 Eth0/1   Eth0/2                        │
        └─────────────────────────────────────────────┘
```

## Step 1 — Start CML, create topology

1. Launch CML and create a new lab.
2. Add two Nexus 9000v nodes (N9K-1, N9K-2).
3. Add one IOU L2 switch node (DSW-1) as the downstream device.
4. Connect: N9K-1 Eth1/1 ↔ N9K-2 Eth1/1 (peer-link member 1).
5. Connect: N9K-1 Eth1/2 ↔ N9K-2 Eth1/2 (peer-link member 2).
6. Connect: N9K-1 Eth1/3 ↔ N9K-2 Eth1/3 (keepalive path).
7. Connect: N9K-1 Eth1/10 ↔ DSW-1 Eth0/1 (vPC member 1).
8. Connect: N9K-2 Eth1/10 ↔ DSW-1 Eth0/2 (vPC member 2).

## Step 2 — Configure keepalive IPs on N9K-1 and N9K-2

```
! On N9K-1
N9K-1(config)# interface ethernet 1/3
N9K-1(config-if)#  no switchport
N9K-1(config-if)#  ip address 192.168.100.1/30
N9K-1(config-if)#  no shutdown
N9K-1(config-if)#  exit

! On N9K-2
N9K-2(config)# interface ethernet 1/3
N9K-2(config-if)#  no switchport
N9K-2(config-if)#  ip address 192.168.100.2/30
N9K-2(config-if)#  no shutdown
N9K-2(config-if)#  exit
```

**Verify keepalive path:**

```
N9K-1# ping 192.168.100.2
```

Expected output:

```
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/5 ms
```

## Step 3 — Configure vPC on both Nexus switches

Apply the full vPC configuration from Section 5C. Use `role priority 100` on N9K-1 (primary)
and `role priority 200` on N9K-2 (secondary).

## Step 4 — Configure downstream switch (DSW-1)

```
! On DSW-1 — standard LACP port-channel toward the vPC pair
DSW-1(config)# interface range ethernet 0/1 - 2
DSW-1(config-if-range)#  switchport trunk encapsulation dot1q
DSW-1(config-if-range)#  switchport mode trunk
DSW-1(config-if-range)#  channel-group 1 mode active
DSW-1(config-if-range)#  exit
DSW-1(config)# interface port-channel 1
DSW-1(config-if)#  switchport trunk encapsulation dot1q
DSW-1(config-if)#  switchport mode trunk
DSW-1(config-if)#  exit
```

## Step 5 — Verify vPC

**On N9K-1:**

```
N9K-1# show vpc
```

Expected output (healthy):

```
vPC domain id                     : 10
Peer status                       : peer adjacency formed ok
vPC keep-alive status             : peer is alive
Configuration consistency status  : success
vPC role                          : primary
Number of vPCs configured         : 1
...
vPC status
id    Port   Status Consistency Reason          Active vlans
10    Po10   up     success     success         10,20,30
```

```
N9K-1# show port-channel summary
```

Expected output:

```
Flags:  D - Down        P - Up in port-channel (members)
        I - Individual  H - Hot-standby (LACP only)
        s - Suspended   r - Module-removed
        b - BFD Session Wait
        S - Switched    R - Routed
        U - Up (port-channel)
        p - Up, partial members active (Downed/Removed)
        M - Not in use. Min-links not met
        f - configuration failed
...
1    Po1          SU      LACP      Eth1/1(P)  Eth1/2(P)
10   Po10         SU      LACP      Eth1/10(P)
```

```
N9K-1# show interface trunk
```

Confirm VLANs 10, 20, 30 are in the forwarding state on Po1 and Po10.

## Step 6 — Simulate a failure

1. In CML, disconnect N9K-1 Eth1/10 (one vPC member link).
2. On DSW-1, verify the port-channel remains up (Po1 falls back to only Eth0/2 — the N9K-2 path).
3. Reconnect and confirm both links rejoin the port-channel.

This validates that traffic continues with one vPC link down — the core value of vPC
redundancy.

---

# Part 9 — Command Quick Reference

## NX-OS Feature and Global Commands

```
show feature                          ! list all features and enabled/disabled state
feature vpc                           ! enable vPC
feature lacp                          ! enable LACP
feature bgp                           ! enable BGP
feature interface-vlan                ! enable SVI creation
copy running-config startup-config    ! save configuration
show running-config                   ! current running config
show startup-config                   ! saved startup config
show version                          ! NX-OS version, uptime, hardware
show module                           ! installed modules/linecards
show inventory                        ! hardware inventory (serial numbers, PID)
```

## vPC Commands

```
show vpc                              ! full vPC status
show vpc brief                        ! condensed status
show vpc peer-keepalive               ! keepalive path status
show vpc consistency-parameters global          ! domain-level consistency
show vpc consistency-parameters interface po10  ! per-vPC consistency
show port-channel summary             ! port-channel member states
show interface trunk                  ! trunk forwarding status
```

## Interface and VLAN Commands

```
show interface status                 ! all interfaces: speed, duplex, VLAN, state
show interface ethernet 1/1          ! detail for one interface
show vlan brief                       ! VLAN list and assigned ports
show spanning-tree summary            ! STP per-VLAN state
```

## FEX Commands

```
show fex                              ! all connected FEX units
show fex 101 detail                  ! detail for FEX 101
show interface ethernet 101/1/1      ! HIF port on FEX 101
```

---

## Golden Rules

> **Enable the feature before configuring it.** `show feature` is your first command on any
> NX-OS switch. Trying to configure vPC, BGP, or VXLAN without the feature enabled produces
> either no error or a confusing `Invalid command` message — check the feature first.

> **Peer-keepalive before peer-link.** The keepalive must be reachable before you create the
> peer-link. Without a working keepalive, a peer-link failure causes split-brain, which
> corrupts the MAC table and black-holes traffic.

> **Verify consistency before passing production traffic.** A type-1 consistency mismatch
> suspends the secondary's vPC ports silently. `show vpc consistency-parameters` is the
> check — run it, read it, fix mismatches before go-live.

> **vPC is L2 only.** It provides L2 redundancy and loop-free forwarding. L3 routing above
> the vPC pair is a separate concern (HSRP, OSPF, or BGP — covered in File 2).

> **CML and DevNet sandboxes are your lab.** Most NX-OS features, including vPC, VXLAN, and
> BGP EVPN, require Nexus hardware or a CML/DevNet virtual lab. Packet Tracer does not
> support NX-OS. Use [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com) for free
> access to Nexus devices without a local CML install.

---

## Series Cross-References

- Next: `advanced-ccnp-data-center.md` — VXLAN BGP EVPN, ACI, UCS, storage networking, Lab 2 and 3
- Final: `top-level-ccnp-data-center.md` — ACI Multi-Site, Intersight, automation, full capstone lab
- Supporting: `resources/osi-layer.md` — OSI foundations for every technology in this series
