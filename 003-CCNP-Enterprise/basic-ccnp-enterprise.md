# Basic CCNP Enterprise — Complete Study Guide (Logical Order)

> **Series:** CCNP Enterprise Lab Series — File 1 of 3
>
> **Prerequisites:** Complete CCNA R&S fundamentals before this file. You should be comfortable
> with the IOS CLI mode ladder, basic OSPF, VLANs, and STP concepts at the CCNA level.
>
> **Continuation:** `advanced-ccnp-enterprise.md` — BGP, QoS deep-dive, advanced wireless,
> FHRP, VRF-Lite, and redistribution. Everything in this file is the assumed baseline there.
>
> **Top level:** `top-level-ccnp-enterprise.md` — SD-WAN, automation, multicast, IPv6 advanced,
> and the full capstone lab.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNP lesson:

Before typing a command, always ask yourself:

1. What mode am I currently in?
2. Is this command valid in that mode?
3. What layer of the OSI model does this command operate on — and why does that matter here?

---

## Where This File Sits in the Study Path

```
CCNA R&S security trilogy (cisco-network-packet-tracer/)
  ↓
basic-ccnp-enterprise.md        ← YOU ARE HERE
  ↓
advanced-ccnp-enterprise.md     → BGP, QoS MQC, advanced wireless, FHRP, VRF
  ↓
top-level-ccnp-enterprise.md    → SD-WAN, automation, multicast, full capstone
```

---

## Part 0 — CCNP Enterprise Exam Structure

Before configuring a single command, understand what you are studying for. CCNP Enterprise uses
a two-exam structure:

| Exam | Code | Name | Weight |
|---|---|---|---|
| Core | 350-401 | ENCOR — Implementing and Operating Cisco Enterprise Network Core Technologies | Required for all CCNP Enterprise concentrations |
| Concentration (choose one) | 300-410 | ENARSI — Advanced Routing | Optional concentration |
| Concentration (choose one) | 300-415 | ENSDWI — SD-WAN | Optional concentration |
| Concentration (choose one) | 300-420 | ENSLD — Enterprise Network Design | Optional concentration |
| Concentration (choose one) | 300-425 | ENWLSD — Wireless Design | Optional concentration |
| Concentration (choose one) | 300-430 | ENWLSI — Wireless Implementation | Optional concentration |

**ENCOR (350-401) domain breakdown:**

| Domain | Weight | Topics |
|---|---|---|
| Architecture | 15% | SD-WAN concept, campus/WAN design, Cloud |
| Virtualization | 10% | VRF, VXLAN concept, NFV |
| Infrastructure | 30% | Advanced switching, OSPF, EIGRP, BGP, QoS, multicast |
| Network Assurance | 10% | SNMP, IP SLA, Netflow, syslog |
| Security | 20% | CoPP, AAA, 802.1X, ACL, ZBFW concept |
| Automation | 15% | REST API, YANG, Python, DNA Center |

The order of this series mirrors those domains: file 1 covers Infrastructure switching/routing,
file 2 covers BGP/QoS/wireless, file 3 covers SD-WAN/Automation.

---

## Part 1 — OSI Model Revisited at CCNP Depth

At the CCNA level, the OSI model is an introduction. At CCNP level, every protocol you configure
maps to a specific layer, and troubleshooting always starts at L1 and moves up. The table below
shows what CCNP Enterprise adds at each layer.

> **OSI Layer Map — CCNP Enterprise Full View**

| Layer | Name | CCNP Protocol / Technology | Attack or Failure Mode | CCNP Control / Feature | Verification Command |
|---|---|---|---|---|---|
| L1 | Physical | Fiber/DWDM, 10G/40G/100G, PoE 802.3bt, cable standards | Physical loop, bad SFP, duplex mismatch | `show interfaces`, `show controllers` | `show interfaces status` |
| L2 | Data Link | 802.1Q VLAN tagging, 802.3ad LACP, 802.1D/w/s STP, 802.1X | VLAN hopping, STP root attack, BPDU flood, rogue DHCP | BPDU Guard, Root Guard, DHCP snooping, port security | `show spanning-tree`, `show etherchannel summary` |
| L3 | Network | OSPF multi-area, EIGRP DUAL, BGP, PIM multicast, VRF | Route poisoning, BGP hijack, recursive routing loop | Authentication on routing protocols, prefix-lists, route-maps | `show ip route`, `show ip ospf neighbor` |
| L4 | Transport | TCP tuning (MSS, window scaling), UDP, DSCP/CoS marking, QoS DSCP marking | TCP SYN flood, UDP amplification | DSCP marking at ingress, CBWFQ/LLQ queuing, policing | `show policy-map interface` |
| L5 | Session | IP SLA probes, BFD (Bidirectional Forwarding Detection), NetFlow | Session hijack, stale flows | IP SLA tracking, BFD for fast failover | `show ip sla statistics` |
| L6 | Presentation | SSL/TLS inspection concept, API data formats (JSON/XML) | Certificate spoofing, cleartext API | HTTPS enforcement, certificate pinning | `show crypto pki certificates` |
| L7 | Application | SD-WAN application-aware routing, AVC, NBAR2, Cisco DNA Center APIs | Application mis-classification, API abuse | NBAR2 classification, application policies, RBAC | `show ip nbar protocol-discovery` |

> **Why this matters at CCNP:** when a BGP session does not come up, the problem may not be BGP
> at L3 — it may be a firewall blocking TCP 179 at L4, or an MTU mismatch at L2 fragmenting
> the OPEN message. Working the OSI stack bottom-up is the only reliable troubleshooting method.

---

## Part 2 — Advanced Switching

### Section 2A — Spanning Tree Protocol Variants

STP exists because Ethernet switches forward unknown-destination frames out all ports except the
one the frame arrived on (flooding). Without STP, two switches connected by two links would
create a broadcast storm — frames loop indefinitely because there is no TTL at Layer 2.

STP elects a root bridge and blocks redundant paths, leaving exactly one active path between any
two devices. The variants differ in convergence speed and VLAN granularity:

| Variant | Standard | Per-VLAN? | Convergence | Key improvement over previous |
|---|---|---|---|---|
| 802.1D STP | IEEE 802.1D (1998) | No — one tree for all VLANs | 30–50 seconds | Original — slow by modern standards |
| PVST+ | Cisco proprietary | Yes — one tree per VLAN | 30–50 seconds | Per-VLAN root placement for load balancing |
| Rapid PVST+ (RSTP) | IEEE 802.1w + Cisco | Yes | 1–6 seconds | Proposal/Agreement mechanism replaces timers |
| MST (802.1s) | IEEE 802.1s | Multiple instances, each can map many VLANs | 1–6 seconds | Scale: 4094 VLANs mapped to a few MST instances |

**Why convergence speed matters:** a 50-second outage every time a link flaps is unacceptable
in modern networks. RSTP reduced this to sub-second in most topologies by replacing the
listen/learn timer-based process with a handshake between adjacent switches.

#### Root Bridge Election

The switch with the lowest **Bridge ID** becomes root. The Bridge ID is composed of:
- Priority (default 32768, configurable in multiples of 4096)
- MAC address (tiebreaker)

```
! Force SW1 to be root for VLAN 10 — set priority lower than any other switch
SW1(config)# spanning-tree vlan 10 priority 4096         ! lowest wins
! Or use the macro:
SW1(config)# spanning-tree vlan 10 root primary          ! sets priority to 24576
SW1(config)# spanning-tree vlan 20 root secondary        ! sets priority to 28672 — backup root
```

#### Port States and Roles

| Port State (STP / RSTP) | Forwards Frames? | Learns MACs? | Duration |
|---|---|---|---|
| Blocking / Discarding | No | No | Listening to BPDUs |
| Listening (STP only) | No | No | 15 sec (forward delay) |
| Learning | No | Yes | 15 sec (forward delay) |
| Forwarding | Yes | Yes | Active state |
| Disabled | No | No | Administratively shut |

| Port Role | Meaning |
|---|---|
| Root port | The port on a non-root switch with the best path cost to the root |
| Designated port | The port on each segment that forwards toward the root |
| Alternate port (RSTP) | The backup to the root port — transitions instantly to forwarding |
| Backup port (RSTP) | Backup to a designated port on the same switch |

#### RSTP Proposal/Agreement

RSTP's speed comes from a direct handshake between adjacent switches. When a link comes up,
the downstream switch proposes it wants to transition to forwarding. The upstream switch agrees
only after blocking all its other non-edge ports. This prevents loops without waiting for
timers — convergence in one to three hello intervals (2 seconds each) instead of 50 seconds.

#### Verification

```
SW1# show spanning-tree                                  ! all VLANs — root, port states, costs
SW1# show spanning-tree vlan 10                          ! single VLAN detail
SW1# show spanning-tree vlan 10 detail                   ! full per-port hello/forward/max age timers
SW1# show spanning-tree summary                          ! count of ports in each state
```

**Expected `show spanning-tree vlan 10` output on the root switch:**

```
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     aabb.cc00.0100
             This bridge is the root
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    4106   (priority 4096 sys-id-ext 10)
             Address     aabb.cc00.0100
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Fa0/1               Desg FWD 19        128.1    P2p
Fa0/2               Desg FWD 19        128.2    P2p
```

> **Packet Tracer note:** Packet Tracer supports PVST+ and Rapid PVST+. MST is partially
> supported in some PT versions — check your version. BPDU Guard and Root Guard work correctly.

---

### Section 2B — EtherChannel (LACP / PAgP)

EtherChannel bundles multiple physical links into one logical interface. The switch treats the
bundle as a single link — STP sees one link (not multiple parallel links it must block), and
bandwidth is aggregated.

| Protocol | Standard | Negotiation | Use |
|---|---|---|---|
| LACP (802.3ad) | IEEE standard | Active/Passive | Preferred — interoperable with any vendor |
| PAgP | Cisco proprietary | Auto/Desirable | Cisco-only environments |
| Static (on) | None | No negotiation | Use only when both sides are known and controlled |

**LACP modes:**
- `active` — sends LACP negotiation frames, initiates the bundle
- `passive` — responds to LACP frames but does not initiate; at least one side must be `active`

```
! Configure LACP EtherChannel between SW1 Fa0/1-2 and SW2 Fa0/1-2
SW1(config)# interface range fa0/1 - 2
SW1(config-if-range)# channel-group 1 mode active        ! LACP active — initiates
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1                    ! the logical bundle interface
SW1(config-if)# switchport mode trunk                    ! configure the bundle as a trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# exit

! Mirror on SW2
SW2(config)# interface range fa0/1 - 2
SW2(config-if-range)# channel-group 1 mode passive       ! LACP passive — responds
SW2(config-if-range)# exit
SW2(config)# interface port-channel 1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
SW2(config-if)# exit
```

> **Why trunk the bundle?** A single access-mode EtherChannel can carry only one VLAN.
> Trunking the port-channel interface carries all specified VLANs across the aggregated link.

**Verification:**

```
SW1# show etherchannel summary                           ! bundle state, protocol, member ports
SW1# show etherchannel 1 port-channel                    ! detail on bundle 1
SW1# show etherchannel detail                            ! all bundles verbose
```

**Expected `show etherchannel summary` output:**

```
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator

Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Fa0/1(P) Fa0/2(P)
```

`SU` = Layer 2, in use. `P` on each member port = bundled. Any `I` (stand-alone) means
negotiation failed — check for mismatched speed/duplex/VLAN configuration between the two sides.

---

### Section 2C — VTP (VLAN Trunking Protocol) — Modes and Risks

VTP propagates VLAN database changes across trunk links. It simplifies VLAN management on many
switches but carries a well-known risk: a switch introduced to the network with a higher VTP
revision number will overwrite the entire VLAN database on all other switches in the domain.

| VTP Mode | Sends Updates? | Accepts Updates? | Saves to NVRAM? | Use |
|---|---|---|---|---|
| Server | Yes | Yes | Yes | Default — creates/modifies VLANs |
| Client | No | Yes | No | Receives and applies VLAN info from server |
| Transparent | No (passes on) | No | Yes | Local VLANs only; forwards VTP advertisements it did not originate |
| Off (VTP v3) | No | No | Yes | Complete isolation — recommended for most modern designs |

> **The VTP revision number risk:** a new switch with a revision number higher than your
> server's will propagate its (possibly empty) VLAN database across the domain, deleting all
> your VLANs. The mitigation: set all non-essential switches to transparent or off mode, or
> use VTP version 3 with a primary server model.

```
SW1(config)# vtp mode server
SW1(config)# vtp domain CCNP-LAB
SW1(config)# vtp password LabSecret
SW1(config)# vtp version 2

! Safer alternative — transparent mode on distribution/access switches
SW2(config)# vtp mode transparent
```

---

### Section 2D — Private VLANs (Concept)

Private VLANs (PVLANs) add a second layer of segmentation within a VLAN. The use case is a
DMZ or a hotel network where hosts must reach a gateway but must not communicate with each other.

| PVLAN Port Type | Can communicate with... | Cannot communicate with... |
|---|---|---|
| Promiscuous | All ports in the PVLAN | — |
| Isolated | Promiscuous only | Other isolated ports, community ports |
| Community | Promiscuous + same community | Isolated ports, other communities |

The gateway router or firewall sits on the promiscuous port. Each tenant host sits on an isolated
port. All traffic must pass through the gateway even between hosts on the same VLAN.

PVLANs are supported on Layer 3 switches and are covered in greater depth in
`advanced-ccnp-enterprise.md`. They are introduced here because they are a natural extension of
VLAN design, and VTP must be in transparent or off mode on a switch running PVLANs.

---

## Part 3 — OSPF Multi-Area

### Section 3A — Why Multiple Areas?

A single-area OSPF network with hundreds of routers floods a full link-state database (LSDB)
to every router. Every topology change causes every router to re-run the SPF algorithm. Multiple
areas solve this: each area maintains its own LSDB, SPF runs are contained within the area, and
only summarized inter-area information crosses area boundaries.

**OSI Layer:** OSPF operates at **Layer 3** (Network layer) — it builds a routing table of IP
prefixes and next-hops. OSPF Hello packets travel as IP protocol 89 (not TCP/UDP).

#### OSPF Router Types

| Router Type | Definition | Key role |
|---|---|---|
| Internal Router | All interfaces in a single area | Runs SPF only for its area |
| Backbone Router | At least one interface in Area 0 | Participates in backbone flooding |
| ABR (Area Border Router) | Interfaces in two or more areas, one being Area 0 | Summarizes inter-area routes; generates Type 3 LSAs |
| ASBR (Autonomous System Boundary Router) | Redistributes routes from another routing protocol into OSPF | Generates Type 5 (and Type 7) LSAs |

#### LSA Types

| LSA Type | Name | Generated by | Flooded where | Contains |
|---|---|---|---|---|
| Type 1 | Router LSA | Every OSPF router | Within the area | Router's links and their states |
| Type 2 | Network LSA | DR on multi-access segments | Within the area | List of routers on the segment |
| Type 3 | Summary LSA | ABR | Into other areas | Inter-area prefix reachability |
| Type 4 | ASBR Summary LSA | ABR | Into other areas | Location of the ASBR |
| Type 5 | AS External LSA | ASBR | Entire OSPF domain (except stubs) | External prefix + metric |
| Type 7 | NSSA External LSA | ASBR inside an NSSA | Within the NSSA area | External prefix — converted to Type 5 at ABR |

#### Area Types

| Area Type | Accepts Type 5? | Accepts Type 3? | Default route injected? | Use case |
|---|---|---|---|---|
| Backbone (Area 0) | Yes | — | — | Hub of all inter-area traffic |
| Standard | Yes | Yes | No | General-purpose areas |
| Stub | No | Yes | Yes (by ABR) | No external routes; reduces LSDB size |
| Totally Stubby | No | No | Yes (by ABR) | Minimal LSDB; only intra-area + default |
| NSSA | No (Type 7 instead) | Yes | Optional | Has an ASBR but cannot receive Type 5 |
| Totally NSSA | No (Type 7 instead) | No | Yes | Minimal LSDB but has local redistribution |

> **Why area types matter:** a stub area on a remote branch with one ASBR-less router
> eliminates thousands of external LSAs from the LSDB, reducing memory and SPF CPU time.
> The ABR injects a default route so the branch still reaches external destinations.

---

### Section 3B — DR/BDR Election

On multi-access segments (Ethernet), OSPF elects a Designated Router (DR) and Backup
Designated Router (BDR). All other routers (DROther) form adjacencies only with the DR and BDR,
not with each other. This reduces the number of adjacencies from O(n²) to O(n).

**Election rules:**
1. Highest OSPF interface priority wins (default 1; 0 means ineligible).
2. Tie: highest Router ID (RID) wins.
3. The RID is the highest loopback IP, or the highest active interface IP if no loopback.
4. The election is non-preemptive — a new router with a higher priority does not unseat the DR.

```
! Force R1 to become DR by setting the highest priority
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip ospf priority 100              ! default is 1; set higher to win
R1(config-if)# exit

! Set a stable Router ID using a loopback
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1            ! explicit RID — survives interface changes
```

---

### Section 3C — OSPF Cost and Authentication

**Cost** is OSPF's metric. The SPF algorithm chooses the path with the lowest cumulative cost.
Default cost = `10^8 / interface bandwidth (bps)`. A FastEthernet interface (100 Mbps) has cost
1; a Serial interface (1.544 Mbps) has cost 64.

```
! Tune cost for predictable path selection
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip ospf cost 10                   ! override the auto-calculated cost

! Or fix the reference bandwidth globally (recommended for GigE/10GigE)
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 10000  ! in Mbps — set for 10G
```

**OSPF MD5 Authentication** (prevents rogue routers injecting LSAs):

```
! Interface-level MD5 authentication (apply to all interfaces in the area)
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 OSPFsecret!1
```

> Both sides of a link must use the same key number and key string. A mismatch drops the
> adjacency to INIT state — `show ip ospf neighbor` will show the neighbor stuck at INIT.

---

### Section 3D — OSPF Verification Commands

```
R1# show ip ospf neighbor                        ! adjacency table — FULL state = healthy
R1# show ip ospf neighbor detail                 ! full hello/dead timers, DR/BDR, retransmit
R1# show ip ospf database                        ! LSDB — all LSA types present
R1# show ip ospf database summary                ! Type 3 LSAs (inter-area summaries)
R1# show ip ospf database external               ! Type 5 LSAs (redistributed routes)
R1# show ip route ospf                           ! OSPF-learned routes in the routing table
R1# show ip ospf interface gigabitEthernet 0/0   ! OSPF state on a specific interface
R1# show ip ospf                                 ! process parameters, area membership, SPF count
```

**Neighbor state progression — normal vs stuck:**

| State | Meaning |
|---|---|
| DOWN | No hellos received |
| INIT | Hello received, but own RID not in that hello |
| 2-WAY | Bidirectional communication — DR/BDR election happens here |
| EXSTART | First step of database exchange — master/slave election |
| EXCHANGE | DBD (database descriptor) packets being exchanged |
| LOADING | Requesting missing LSAs |
| FULL | Databases are synchronized — only healthy end state |

A neighbor stuck at **EXSTART/EXCHANGE** almost always indicates an MTU mismatch. Fix with
`ip ospf mtu-ignore` or align the MTU on both sides.

---

## Part 4 — EIGRP

### Section 4A — DUAL Algorithm

EIGRP (Enhanced Interior Gateway Routing Protocol) uses the DUAL (Diffusing Update Algorithm)
to guarantee loop-free paths without requiring the full topology recalculation that OSPF's
SPF demands. EIGRP is a Cisco-proprietary protocol (now partially open), making it unsuitable
for multi-vendor environments but very efficient in Cisco-only designs.

**OSI Layer:** EIGRP operates at **Layer 3**, carried as IP protocol 88.

**Key DUAL terms:**

| Term | Definition |
|---|---|
| Feasible Distance (FD) | The lowest calculated metric from this router to the destination |
| Reported Distance (RD) | The metric a neighbor advertises for the destination |
| Successor | The neighbor with the lowest FD — the primary next-hop |
| Feasible Successor (FS) | A backup neighbor whose RD < current FD — guaranteed loop-free |
| Feasibility Condition | RD of the backup path < FD of the primary path — this is what guarantees loop-freedom |

When the successor fails, EIGRP promotes the feasible successor instantly — no recomputation.
If no feasible successor exists, EIGRP enters the ACTIVE state and queries neighbors, which
takes longer.

---

### Section 4B — EIGRP Metric Components

The classic EIGRP composite metric formula uses bandwidth and delay by default:

```
Metric = (K1 × Bandwidth + K3 × Delay) × 256
```

Default K values: K1=1, K2=0, K3=1, K4=0, K5=0. Only bandwidth and delay matter by default.

| Component | Contribution | How to influence |
|---|---|---|
| Bandwidth | Uses the minimum bandwidth link along the path | `bandwidth <kbps>` on the interface |
| Delay | Uses the sum of delays along the path | `delay <tens-of-microseconds>` on the interface |
| Reliability / Load | Available but disabled by default (increase instability) | Enable with K values — not recommended |

---

### Section 4C — Named EIGRP Mode

Named EIGRP mode (introduced in IOS 15.0) consolidates IPv4, IPv6, and address-family
configuration into a single hierarchy. It is the modern, preferred form:

```
R1(config)# router eigrp CCNP-LAB                    ! named mode — the name is the process name
R1(config-router)# address-family ipv4 unicast autonomous-system 100
R1(config-router-af)#  network 10.0.0.0 0.0.255.255   ! enable EIGRP on matching interfaces
R1(config-router-af)#  eigrp router-id 1.1.1.1
R1(config-router-af)#  af-interface gigabitEthernet 0/0
R1(config-router-af-interface)#   authentication mode md5
R1(config-router-af-interface)#   authentication key-chain EIGRP-KEY
R1(config-router-af-interface)#   exit
R1(config-router-af)#  topology base
R1(config-router-af-topology)#   no auto-summary
R1(config-router-af-topology)#   exit
```

---

### Section 4D — EIGRP Stub Routing

Stub routing tells a spoke router to advertise that it has no downstream networks beyond itself.
Hub routers will not send EIGRP QUERY messages to a stub router, reducing query scope and
convergence time.

```
! On the branch (spoke) router
R1(config)# router eigrp CCNP-LAB
R1(config-router)# address-family ipv4 unicast autonomous-system 100
R1(config-router-af)#  eigrp stub connected summary  ! advertise only connected and summary routes
```

---

### Section 4E — EIGRP Verification

```
R1# show ip eigrp neighbors                          ! neighbor table — relationship state
R1# show ip eigrp topology                           ! full topology table: successors and FSs
R1# show ip eigrp topology all-links                 ! includes non-feasible paths
R1# show ip eigrp topology detail-links              ! verbose — shows K values and metrics
R1# show ip route eigrp                              ! EIGRP routes in routing table (marked D)
R1# show ip eigrp interfaces                         ! EIGRP-active interfaces with peer counts
```

---

## Part 5 — Logical Order: Building a Multi-Area OSPF Network

This section orders every dependency. Skip a step and a later one fails silently or misbehaves.

---

### Step 1 — Plan addressing and assign loopbacks (L3 prerequisite)

```
! Assign IP addresses to all physical interfaces
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252   ! /30 — point-to-point link to R2
R1(config-if)# no shutdown
R1(config-if)# exit

! Create a loopback for a stable Router ID
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255     ! /32 loopback — always up
R1(config-if)# exit
```

**Why first:** OSPF cannot form adjacencies on interfaces without IP addresses. Loopbacks
provide a stable RID that does not change when physical interfaces go down.

---

### Step 2 — Configure Area 0 (backbone) before other areas

```
! On R1 (backbone router)
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0   ! the link to R2 is in Area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0     ! loopback in Area 0
```

**Why backbone first:** all inter-area traffic must transit Area 0. An ABR (R2) must have its
backbone-facing interface in Area 0 before its non-backbone-facing interface works for inter-area
routing. Configuring Area 1 before Area 0 is in place leaves inter-area routes unreachable.

---

### Step 3 — Configure the ABR and Area 1

```
! On R2 (ABR — connects Area 0 and Area 1)
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# network 10.0.12.0 0.0.0.3 area 0   ! backbone-facing link
R2(config-router)# network 10.0.23.0 0.0.0.3 area 1   ! non-backbone link to Area 1
R2(config-router)# network 2.2.2.2 0.0.0.0 area 0     ! loopback in backbone

! On R3 (internal to Area 1)
R3(config)# router ospf 1
R3(config-router)# router-id 3.3.3.3
R3(config-router)# network 10.0.23.0 0.0.0.3 area 1
R3(config-router)# network 10.1.0.0 0.0.255.255 area 1  ! R3's LAN networks
```

---

### Step 4 — Wait for DR/BDR election to stabilize before verifying inter-area routes

After configuring OSPF, wait for adjacencies to reach FULL state before checking the routing
table for inter-area routes. On point-to-point links (/30 or /31), there is no DR/BDR election
(no multi-access segment). On Ethernet segments with multiple OSPF routers, the election takes
up to the dead interval (default 40 seconds).

```
R2# show ip ospf neighbor                            ! wait for FULL/DR or FULL/- states
R2# show ip route ospf                               ! inter-area routes appear as 'O IA'
```

---

### Step 5 — Add authentication after adjacency is verified

Attempting to add authentication before adjacency is confirmed makes it impossible to tell
whether a failure is due to authentication or configuration. Verify FULL adjacency first, then
add authentication on both sides simultaneously.

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 OSPFsecret!1

R2(config)# interface gigabitEthernet 0/0
R2(config-if)# ip ospf authentication message-digest
R2(config-if)# ip ospf message-digest-key 1 md5 OSPFsecret!1
```

Adjacency will drop briefly while both sides negotiate and re-establish with authentication.

---

### Step 6 — Optionally configure summarization at the ABR

```
! Summarize Area 1 networks at the ABR to reduce routing table size in Area 0
R2(config)# router ospf 1
R2(config-router)# area 1 range 10.1.0.0 255.255.0.0  ! summarize Area 1 as a /16
```

---

### Step 7 — Save and verify end-to-end

```
R1# copy running-config startup-config
R1# show ip route                                    ! full routing table
R1# ping 10.1.0.1 source loopback 0                 ! ping Area 1 from Area 0 router
```

---

## Part 6 — Hands-on Lab 1: Multi-Area OSPF in Packet Tracer

### Topology

```
[R1 — Area 0]----Fa0/0----10.0.12.0/30----Fa0/0----[R2 ABR — Area 0 + Area 1]
                                                           |
                                                        Fa0/1
                                                           |
                                                     10.0.23.0/30
                                                           |
                                                       [R3 — Area 1]
                                                           |
                                                     Fa0/0 — 192.168.1.0/24 (LAN)
```

**Goal:** R1 must learn 192.168.1.0/24 via OSPF inter-area routing (O IA in its routing table).

### Step-by-step IOS commands

**R1 configuration:**

```
R1> enable
R1# configure terminal
R1(config)# hostname R1
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252     ! /30 — only 2 usable hosts
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0     ! link to R2 in backbone
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0       ! loopback in backbone
R1(config-router)# exit
R1(config)# end
R1# copy running-config startup-config
```

**R2 configuration (ABR):**

```
R2> enable
R2# configure terminal
R2(config)# hostname R2
R2(config)# interface loopback 0
R2(config-if)# ip address 2.2.2.2 255.255.255.255
R2(config-if)# exit
R2(config)# interface fastEthernet 0/0
R2(config-if)# ip address 10.0.12.2 255.255.255.252     ! /30 — connects to R1 (Area 0)
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface fastEthernet 0/1
R2(config-if)# ip address 10.0.23.1 255.255.255.252     ! /30 — connects to R3 (Area 1)
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# network 10.0.12.0 0.0.0.3 area 0     ! backbone link
R2(config-router)# network 10.0.23.0 0.0.0.3 area 1     ! Area 1 link
R2(config-router)# network 2.2.2.2 0.0.0.0 area 0       ! loopback
R2(config-router)# exit
R2(config)# end
R2# copy running-config startup-config
```

**R3 configuration:**

```
R3> enable
R3# configure terminal
R3(config)# hostname R3
R3(config)# interface loopback 0
R3(config-if)# ip address 3.3.3.3 255.255.255.255
R3(config-if)# exit
R3(config)# interface fastEthernet 0/0
R3(config-if)# ip address 10.0.23.2 255.255.255.252     ! /30 — connects to R2
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# interface fastEthernet 0/1
R3(config-if)# ip address 192.168.1.1 255.255.255.0     ! LAN in Area 1
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# router ospf 1
R3(config-router)# router-id 3.3.3.3
R3(config-router)# network 10.0.23.0 0.0.0.3 area 1     ! link to R2
R3(config-router)# network 192.168.1.0 0.0.0.255 area 1  ! LAN advertised into Area 1
R3(config-router)# exit
R3(config)# end
R3# copy running-config startup-config
```

### Verification and expected output

**On R1 — check adjacency with R2:**

```
R1# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:35    10.0.12.2       FastEthernet0/0
```

> `FULL/DR` on a FastEthernet segment means R2 won the DR election. On a /30 point-to-point
> link, Packet Tracer may show `FULL/ -` (no DR on point-to-point). Both are correct.

**On R1 — check routing table for inter-area routes:**

```
R1# show ip route ospf

     10.0.0.0/8 is variably subnetted
O       10.0.23.0/30 [110/2] via 10.0.12.2, 00:01:12, FastEthernet0/0
O IA    192.168.1.0/24 [110/3] via 10.0.12.2, 00:01:05, FastEthernet0/0
```

> `O IA` = OSPF Inter-Area route — this confirms R1 is learning Area 1 networks through the
> ABR (R2). The administrative distance is 110; the metric 3 reflects 3 cost hops.

**End-to-end ping test:**

```
R1# ping 192.168.1.1 source loopback 0
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/4 ms
```

Five `!` marks confirm full end-to-end reachability through the multi-area OSPF topology.

> **Packet Tracer caveat:** If `show ip ospf neighbor` shows no neighbors, check: (1) interfaces
> are `up/up` with `show ip interface brief`, (2) network statements match the actual interface
> subnets (even a 1-bit wildcard mask error silently excludes the interface), (3) OSPF process
> numbers must match on both sides of a link.

---

## Part 7 — Hands-on Lab 2: RSTP + EtherChannel in Packet Tracer

### Topology

```
[SW1]--Fa0/1,Fa0/2 (LACP bundle)--[SW2]
  |                                   |
Fa0/3                               Fa0/3
  |                                   |
[SW3]------Fa0/1-----------------------+
           (single link, possible blocking)
```

### Step-by-step IOS commands

**Configure LACP EtherChannel between SW1 and SW2:**

```
SW1> enable
SW1# configure terminal
SW1(config)# spanning-tree mode rapid-pvst              ! enable Rapid PVST+
SW1(config)# interface range fa0/1 - 2
SW1(config-if-range)# switchport mode trunk             ! must match — LACP won't form over mismatched modes
SW1(config-if-range)# channel-group 1 mode active       ! LACP active on SW1
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# exit
SW1(config)# spanning-tree vlan 1 priority 4096         ! make SW1 root for VLAN 1
SW1(config)# end

SW2(config)# spanning-tree mode rapid-pvst
SW2(config)# interface range fa0/1 - 2
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# channel-group 1 mode passive      ! LACP passive on SW2
SW2(config-if-range)# exit
SW2(config)# interface port-channel 1
SW2(config-if)# switchport mode trunk
SW2(config-if)# exit
SW2(config)# end
```

**Configure SW3 uplinks:**

```
SW3(config)# spanning-tree mode rapid-pvst
SW3(config)# interface fa0/1
SW3(config-if)# switchport mode trunk
SW3(config-if)# exit
SW3(config)# end
```

### Verification and expected output

```
SW1# show etherchannel summary
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Fa0/1(P) Fa0/2(P)
```

```
SW1# show spanning-tree vlan 1
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    Priority    4097
             Address     ...
             This bridge is the root

Interface           Role Sts Cost      Prio.Nbr Type
Po1                 Desg FWD 9        128.65   P2p
Fa0/3               Desg FWD 19       128.3    P2p
```

```
SW3# show spanning-tree vlan 1
Interface           Role Sts Cost      Prio.Nbr Type
Fa0/1               Root FWD 19       128.1    P2p
Fa0/3               Altn BLK 19       128.3    P2p     ! one uplink blocked — no loop
```

> `Altn BLK` (Alternate Blocking) confirms RSTP is preventing a loop on SW3's second uplink.
> The EtherChannel between SW1-SW2 appears as a single logical link with cost 9 (adjusted for
> the aggregated bandwidth).

---

## Part 8 — Command Quick-Reference Table

| Feature | Command | Mode | Purpose |
|---|---|---|---|
| OSPF multi-area | `router ospf 1` | Global | Start OSPF process |
| OSPF network | `network x.x.x.x wildcard area N` | Router config | Assign interfaces to an area |
| OSPF Router ID | `router-id x.x.x.x` | Router config | Set stable RID |
| OSPF cost | `ip ospf cost N` | Interface config | Override auto-calculated cost |
| OSPF authentication | `ip ospf authentication message-digest` | Interface config | Enable MD5 auth |
| OSPF neighbors | `show ip ospf neighbor` | Exec | View adjacency states |
| OSPF routes | `show ip route ospf` | Exec | View OSPF-learned prefixes |
| OSPF database | `show ip ospf database` | Exec | View full LSDB |
| STP mode | `spanning-tree mode rapid-pvst` | Global | Enable RSTP |
| STP root | `spanning-tree vlan N priority 4096` | Global | Lower priority = root |
| STP verification | `show spanning-tree vlan N` | Exec | View port roles and states |
| EtherChannel LACP | `channel-group N mode active` | Interface config | LACP active member |
| EtherChannel verify | `show etherchannel summary` | Exec | Bundle state and members |
| VTP mode | `vtp mode transparent` | Global | Isolate VTP scope |
| EIGRP named mode | `router eigrp NAME` | Global | Start named EIGRP |
| EIGRP neighbors | `show ip eigrp neighbors` | Exec | View EIGRP adjacencies |
| EIGRP topology | `show ip eigrp topology` | Exec | View successors and FSs |

---

## Golden Rules

1. **IP addressing and interface state before any routing protocol.** `show ip interface brief`
   before you type a single OSPF command — an `administratively down` interface is invisible to OSPF.

2. **Area 0 before Area N.** The backbone must exist before inter-area routing can work. The ABR's
   backbone-facing interface must be in Area 0.

3. **Loopbacks for Router IDs.** A loopback is always up and always provides a stable RID. Without
   one, an interface going down can change the RID and cause adjacency resets.

4. **LACP requires matching mode on both sides.** `active-active` or `active-passive` both work.
   `passive-passive` does not form a bundle.

5. **DR election is non-preemptive.** Setting a higher priority after the election has already
   happened does nothing until the election is re-triggered (clear ip ospf process or link reset).

6. **OSI perspective:** OSPF and EIGRP are L3 protocols. EtherChannel and STP are L2. QoS marking
   bridges L2 and L3. Troubleshoot from L1 upward.

---

> **Continue to:** `advanced-ccnp-enterprise.md` for BGP, QoS MQC, advanced wireless, FHRP, and VRF-Lite.
