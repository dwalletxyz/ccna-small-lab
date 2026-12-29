# CCNP — Complete Study Guide (Logical Order)

**CCNP = Cisco Certified Network Professional**

CCNP is the professional-level certification above CCNA. Where CCNA teaches you how to build and troubleshoot a basic network, CCNP teaches you how to design, optimize, and secure **enterprise-scale networks** — networks with hundreds of routers, complex routing policies, redundancy at every layer, and advanced security.

**CCNP Enterprise** (the most common track) consists of two exams:
- **350-401 ENCOR** — Core exam covering enterprise infrastructure, security, automation
- **300-410 ENARSI** — Concentration exam on advanced routing and services

This guide follows the same bottom-up OSI approach as CCNA but goes deeper at every layer and adds topics CCNA does not cover.

---

## CCNP vs CCNA — What Changes

| Topic | CCNA level | CCNP level |
|---|---|---|
| Routing | Static, basic OSPF, RIP | OSPF multi-area, EIGRP advanced, BGP, route redistribution, path control |
| Switching | VLANs, STP basics | RSTP, MST, advanced STP tuning, 802.1Q, private VLANs |
| Redundancy | Default gateway only | HSRP, VRRP, GLBP — first-hop redundancy protocols |
| QoS | Concept only | Classification, marking, queuing, shaping, policing |
| Security | Basic ACLs | Zone-based firewall, AAA, 802.1X, DMVPN, IPsec VPN |
| Wireless | Basic concepts | WLAN architecture, WLC, roaming, RF design |
| Automation | Concept only | REST APIs, Python, Ansible, NETCONF/RESTCONF, YANG |
| SD-WAN | Not covered | Cisco SD-WAN (Viptela), fabric, controllers |
| Multicast | Not covered | PIM, IGMP, multicast routing |
| IPv6 | Basic config | IPv6 routing protocols, transition mechanisms |

---

# Part 1 — Advanced Layer 2: Switching Deep Dive

---

## Section 1A — Rapid Spanning Tree (RSTP) and Multiple Spanning Tree (MST)

### RSTP (802.1w) — Full Detail

RSTP converges in **1–2 seconds** vs STP's 50 seconds. It achieves this by:
- Pre-negotiating port roles directly with neighbors (proposal/agreement mechanism)
- Keeping alternate and backup ports ready to forward immediately without waiting

**RSTP port roles:**
| Role | Description |
|---|---|
| Root Port | Best path toward the Root Bridge |
| Designated Port | Best port on a segment, forwarding |
| Alternate Port | Backup to Root Port — takes over immediately if Root Port fails |
| Backup Port | Backup to Designated Port on the same segment |
| Disabled | Administratively down |

**RSTP port states (simplified from STP's 5 to 3):**
| State | Forwards data? | Learns MACs? |
|---|---|---|
| Discarding | No | No |
| Learning | No | Yes |
| Forwarding | Yes | Yes |

**RSTP link types:**
- **Point-to-point** — full-duplex link between two switches. Negotiates immediately.
- **Shared** — half-duplex (hub). Uses classic STP timers.
- **Edge** — PortFast port connected to end device. Transitions directly to Forwarding.

```
Switch(config)# spanning-tree mode rapid-pvst          ← enable RSTP (per-VLAN)
Switch(config-if)# spanning-tree link-type point-to-point
Switch# show spanning-tree                             ← verify mode and port roles
```

---

### MST (Multiple Spanning Tree, 802.1s)

**Problem with PVST+:** One STP instance per VLAN. A switch with 100 VLANs runs 100 STP instances — high CPU overhead.

**MST solution:** Groups multiple VLANs into one STP instance. All VLANs in the same group share one topology calculation.

**MST regions:** Switches in the same MST region share the same:
- MST configuration name
- Revision number
- VLAN-to-instance mapping

```
Switch(config)# spanning-tree mode mst
Switch(config)# spanning-tree mst configuration
Switch(config-mst)# name REGION1
Switch(config-mst)# revision 1
Switch(config-mst)# instance 1 vlan 10,20,30         ← VLANs 10,20,30 in instance 1
Switch(config-mst)# instance 2 vlan 40,50,60         ← VLANs 40,50,60 in instance 2

Switch(config)# spanning-tree mst 1 priority 4096    ← set root for instance 1
Switch# show spanning-tree mst                        ← verify MST config
Switch# show spanning-tree mst configuration          ← show region config
```

---

## Section 1B — Advanced VLANs

### Private VLANs (PVLANs)

Private VLANs add another layer of isolation **within** a VLAN. Used in service provider environments and data centers to isolate customers sharing the same IP subnet.

**PVLAN port types:**
| Type | Communicates with |
|---|---|
| **Promiscuous** | All ports (router/firewall port) |
| **Isolated** | Promiscuous only — cannot talk to other isolated ports |
| **Community** | Ports in same community + Promiscuous |

**PVLAN types:**
- **Primary VLAN** — the outer VLAN, contains the sub-VLANs
- **Isolated VLAN** — secondary; ports here can only reach the promiscuous port
- **Community VLAN** — secondary; ports here can reach each other and the promiscuous port

```
Switch(config)# vlan 100
Switch(config-vlan)# private-vlan primary

Switch(config)# vlan 101
Switch(config-vlan)# private-vlan isolated

Switch(config)# vlan 102
Switch(config-vlan)# private-vlan community

Switch(config)# vlan 100
Switch(config-vlan)# private-vlan association 101,102   ← associate secondary to primary

Switch(config)# interface fa0/1
Switch(config-if)# switchport mode private-vlan promiscuous
Switch(config-if)# switchport private-vlan mapping 100 101,102

Switch(config)# interface fa0/2
Switch(config-if)# switchport mode private-vlan host
Switch(config-if)# switchport private-vlan host-association 100 101
```

---

### 802.1Q Tunneling (Q-in-Q)

Q-in-Q allows a service provider to tunnel a customer's entire VLAN space across the provider's network by wrapping the customer's 802.1Q tag inside another tag.

```
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode dot1q-tunnel
Switch(config-if)# switchport access vlan 100         ← provider VLAN wraps customer traffic
Switch(config)# l2protocol-tunnel cdp lldp stp        ← tunnel Layer 2 protocols through
```

---

## Section 1C — EtherChannel Advanced

### Load Balancing

EtherChannel distributes traffic across member links using a hashing algorithm. The hash input can be configured:

```
Switch(config)# port-channel load-balance src-dst-ip    ← hash on source+destination IP
Switch(config)# port-channel load-balance src-dst-mac   ← hash on source+destination MAC
Switch# show etherchannel load-balance                  ← current method
Switch# test etherchannel load-balance interface po1 ip 10.0.0.1 10.0.0.2  ← test which link
```

**Load balance methods:**
| Method | Best for |
|---|---|
| `src-mac` | Hub-connected devices (same destination) |
| `dst-mac` | Single source to many destinations |
| `src-dst-mac` | Mixed traffic — most common for Layer 2 |
| `src-dst-ip` | Routed traffic — most common for Layer 3 |

---

# Part 2 — First-Hop Redundancy Protocols (FHRP)

---

## Section 2A — Why FHRPs Exist

A PC has one default gateway configured. If that router fails, the PC can't reach other networks — even if a backup router exists. FHRPs solve this by presenting a **virtual IP and MAC address** shared between two or more routers. The PC points to the virtual IP. If the active router fails, the standby takes over the virtual IP transparently.

---

## Section 2B — HSRP (Hot Standby Router Protocol)

HSRP is Cisco-proprietary. Two or more routers share a virtual IP. One is **Active**, one is **Standby**. The Active router answers ARP requests for the virtual IP and forwards traffic. The Standby monitors the Active via Hello messages (every 3 seconds, dead after 10).

```
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.2 255.255.255.0
Router(config-if)# standby 1 ip 192.168.1.1          ← virtual IP (what PCs use as gateway)
Router(config-if)# standby 1 priority 110            ← higher wins Active (default 100)
Router(config-if)# standby 1 preempt                 ← take back Active when it recovers
Router(config-if)# standby 1 timers 1 3              ← hello 1s, dead 3s (faster failover)
Router(config-if)# standby version 2                 ← HSRPv2 (supports IPv6, more groups)
```

**HSRP states:** Disabled → Init → Listen → Speak → Standby → **Active**

**Tracking:** Reduce priority if an upstream interface goes down (triggers failover):
```
Router(config)# track 1 interface gigabitEthernet 0/1 line-protocol
Router(config-if)# standby 1 track 1 decrement 20    ← lower priority by 20 if Gi0/1 goes down
```

**Verify:**
```
Router# show standby                                  ← full HSRP detail
Router# show standby brief                            ← compact table view
```

---

## Section 2C — VRRP (Virtual Router Redundancy Protocol)

VRRP (RFC 5798) is the open-standard equivalent of HSRP. Works the same way — one **Master**, one or more **Backup** routers.

Key differences from HSRP:
- **Master** instead of Active, **Backup** instead of Standby
- The router owning the actual virtual IP is always Master (no election needed if the IP owner is online)
- Hello timer default: 1 second. Dead: 3 seconds (faster than HSRP defaults)

```
Router(config-if)# vrrp 1 ip 192.168.1.1             ← virtual IP
Router(config-if)# vrrp 1 priority 110
Router(config-if)# vrrp 1 preempt
Router(config-if)# vrrp 1 timers advertise 1         ← hello every 1 second

Router# show vrrp                                     ← verify
Router# show vrrp brief
```

---

## Section 2D — GLBP (Gateway Load Balancing Protocol)

GLBP is Cisco-proprietary and goes further than HSRP/VRRP — it **load-balances traffic across multiple routers** while providing redundancy. All routers in a GLBP group are active simultaneously, each forwarding a share of the traffic.

**How it works:**
- One **AVG (Active Virtual Gateway)** manages the group and assigns virtual MACs
- Multiple **AVF (Active Virtual Forwarder)** routers, each with a unique virtual MAC
- The AVG responds to ARP requests with different virtual MACs in round-robin, weighted, or host-dependent order — sending different clients to different routers

```
Router(config-if)# glbp 1 ip 192.168.1.1             ← virtual IP
Router(config-if)# glbp 1 priority 110
Router(config-if)# glbp 1 preempt
Router(config-if)# glbp 1 load-balancing round-robin  ← distribute clients evenly

Router# show glbp                                     ← full GLBP detail
Router# show glbp brief                               ← compact view
```

**FHRP Comparison:**
| Feature | HSRP | VRRP | GLBP |
|---|---|---|---|
| Standard | Cisco proprietary | Open (RFC 5798) | Cisco proprietary |
| Active routers | 1 | 1 | Multiple (all forward) |
| Load balancing | No | No | Yes |
| Virtual MAC | 0000.0C07.ACxx | 0000.5E00.01xx | 0007.B4xx.xxyy |
| Default hello | 3 sec | 1 sec | 3 sec |

---

# Part 3 — Advanced Routing

---

## Section 3A — OSPF Multi-Area

### Why Multiple Areas?

A single OSPF area with hundreds of routers means every router stores the entire network topology in its LSDB (Link State Database) and recalculates routes every time anything changes. Multi-area OSPF solves this:

- **Area 0 (Backbone)** — all areas must connect to it, directly or via a virtual link
- **Non-backbone areas** — summarize their topology; other areas only see summary routes
- **ABR (Area Border Router)** — connects two areas, runs SPF separately for each
- **ASBR (Autonomous System Boundary Router)** — connects OSPF to another routing domain (BGP, EIGRP)

**LSA types (know these for the exam):**
| LSA Type | Name | Generated by | Flooded to |
|---|---|---|---|
| Type 1 | Router LSA | Every router | Within its area |
| Type 2 | Network LSA | DR on multi-access segment | Within its area |
| Type 3 | Summary LSA | ABR | Other areas |
| Type 4 | ASBR Summary LSA | ABR | Other areas |
| Type 5 | External LSA | ASBR | Entire OSPF domain |
| Type 7 | NSSA External LSA | ASBR in NSSA | Within NSSA area only |

---

### OSPF Area Types

| Area type | Accepts | Use case |
|---|---|---|
| Standard | All LSA types | Normal areas |
| Stub | Types 1,2,3 only (no Type 5) | Areas with one exit point — replace external routes with default |
| Totally Stubby | Types 1,2 only | Cisco extension of Stub — even simpler routing table |
| NSSA | Types 1,2,3,7 | Stub area that also has an ASBR |
| Totally NSSA | Types 1,2,7 only | Cisco extension of NSSA |

```
Router(config-router)# area 1 stub                    ← configure area 1 as stub (all routers in area)
Router(config-router)# area 1 stub no-summary         ← totally stubby (ABR only)
Router(config-router)# area 1 nssa                    ← configure area 1 as NSSA
```

---

### OSPF Route Summarization

Summarization reduces the number of routes advertised between areas:

```
ABR(config-router)# area 1 range 192.168.0.0 255.255.0.0      ← summarize on ABR (inter-area)
ASBR(config-router)# summary-address 10.0.0.0 255.0.0.0       ← summarize external routes
```

---

### OSPFv3 (for IPv6)

OSPFv3 is OSPF adapted for IPv6. It runs directly over IPv6 and uses link-local addresses for neighbor relationships.

```
Router(config)# ipv6 router ospf 1
Router(config-rtr)# router-id 1.1.1.1

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ipv6 ospf 1 area 0

Router# show ipv6 ospf neighbor
Router# show ipv6 route ospf
```

---

## Section 3B — EIGRP Advanced

### EIGRP Metric Calculation

EIGRP uses a **composite metric** based on five K-values:
```
Metric = 256 × ((K1 × Bandwidth) + (K3 × Delay))
```
Default K-values: K1=1, K2=0, K3=1, K4=0, K5=0 — so only **bandwidth and delay** matter by default.

- **Bandwidth** — lowest bandwidth on the path (in Kbps). Lower = worse metric.
- **Delay** — sum of delays on all interfaces along the path (in tens of microseconds).

```
Router# show interfaces gigabitEthernet 0/0            ← see bandwidth and delay values
Router(config-if)# bandwidth 100000                    ← manually set bandwidth (Kbps)
Router(config-if)# delay 100                           ← manually set delay (tens of µs)
```

---

### EIGRP Terminology

| Term | Meaning |
|---|---|
| **FD (Feasible Distance)** | Best metric from this router to the destination |
| **AD (Advertised Distance)** | Neighbor's metric to the destination (also called Reported Distance) |
| **Successor** | Current best route — in the routing table |
| **Feasible Successor** | Backup route meeting the FC — in topology table, used immediately on failure |
| **FC (Feasibility Condition)** | AD of backup route must be < FD of current best route |

The **Feasibility Condition** guarantees loop-free backup paths. If a backup path meets FC, EIGRP can switch to it instantly without waiting for reconvergence.

```
Router# show ip eigrp topology                        ← see successors and feasible successors
Router# show ip eigrp topology all-links              ← see ALL paths including non-FC paths
Router# show ip eigrp neighbors                       ← neighbor table
Router# show ip eigrp interfaces                      ← interfaces running EIGRP
```

---

### EIGRP Summarization and Default Route

```
Router(config-if)# ip summary-address eigrp 100 192.168.0.0 255.255.0.0   ← summarize on interface
Router(config-router)# ip default-network 0.0.0.0                          ← advertise default route
```

---

### Named EIGRP (Modern Configuration)

Modern EIGRP uses a named mode that keeps IPv4 and IPv6 config in one place:

```
Router(config)# router eigrp ENTERPRISE
Router(config-router)# address-family ipv4 unicast autonomous-system 100
Router(config-router-af)# network 192.168.1.0 0.0.0.255
Router(config-router-af)# eigrp router-id 1.1.1.1
Router(config-router-af)# af-interface gigabitEthernet 0/0
Router(config-router-af-interface)# summary-address 192.168.0.0 255.255.0.0
```

---

## Section 3C — BGP (Border Gateway Protocol)

### What BGP is

BGP is the routing protocol of the internet. While OSPF and EIGRP route traffic **within** a company's network (Interior Gateway Protocol), BGP routes traffic **between** networks owned by different organizations (Exterior Gateway Protocol).

Every internet service provider, cloud provider, and large enterprise uses BGP. It is the only EGP in use today.

**Key concepts:**
- **AS (Autonomous System)** — a network under one administrative control, identified by an AS number (1–65535 public, 64512–65535 private)
- **iBGP** — BGP between routers in the **same** AS
- **eBGP** — BGP between routers in **different** ASes
- BGP uses **TCP port 179** for all communication
- BGP is **path-vector** — it tracks the full AS path to prevent loops

---

### BGP Path Attributes (how BGP chooses the best path)

BGP selects the best path using attributes in this order (memorize this):

| # | Attribute | Prefer |
|---|---|---|
| 1 | Weight | Highest (Cisco proprietary, local to router) |
| 2 | Local Preference | Highest (within AS — tells iBGP peers which exit to use) |
| 3 | Locally originated | Prefer routes originated on this router |
| 4 | AS Path | Shortest (fewer ASes = better) |
| 5 | Origin | IGP > EGP > Incomplete |
| 6 | MED | Lowest (hints to neighboring AS which entry point to use) |
| 7 | eBGP over iBGP | Prefer eBGP learned routes |
| 8 | IGP metric to next-hop | Lowest |
| 9 | Oldest eBGP route | Prefer older/more stable |
| 10 | Router ID | Lowest |

**Memory trick for top 4:** "**W**e **L**ove **O**ur **A**nimals" — Weight, Local-pref, Originated, AS-path.

---

### BGP Configuration

**eBGP (connecting to another AS):**
```
Router(config)# router bgp 65001                      ← this router's AS number
Router(config-router)# neighbor 203.0.113.2 remote-as 65002   ← eBGP neighbor in AS 65002
Router(config-router)# network 192.168.1.0 mask 255.255.255.0 ← advertise this network
```

**iBGP (connecting routers within the same AS):**
```
Router(config-router)# neighbor 10.0.0.2 remote-as 65001      ← same AS = iBGP
Router(config-router)# neighbor 10.0.0.2 update-source loopback0  ← use loopback for stability
```

**Route Reflector (solves iBGP full-mesh requirement):**
iBGP requires every router to peer with every other router (full mesh). A Route Reflector relaxes this — clients only peer with the RR, which reflects routes to all clients.
```
Router(config-router)# neighbor 10.0.0.2 route-reflector-client
```

**Verify:**
```
Router# show bgp summary                              ← neighbor table, state, prefixes
Router# show bgp ipv4 unicast                         ← full BGP table
Router# show bgp ipv4 unicast 192.168.1.0             ← detail on one prefix
Router# show bgp neighbors 203.0.113.2                ← full detail on one neighbor
```

**BGP neighbor states:** Idle → Connect → Active → OpenSent → OpenConfirm → **Established**
- **Established** = working ✅
- **Active** = trying to connect but failing (check TCP reachability, ACLs, AS number)

---

## Section 3D — Route Redistribution

Route redistribution imports routes from one routing protocol into another. Required when two different protocols run in the same network (e.g., OSPF in the core, EIGRP in a branch).

```
Router(config)# router ospf 1
Router(config-router)# redistribute eigrp 100 subnets metric 20 metric-type E2
                                                      ← import EIGRP routes into OSPF

Router(config)# router eigrp 100
Router(config-router)# redistribute ospf 1 metric 10000 10 255 1 1500
                                        ← bandwidth delay reliability load MTU
```

**Always use route maps with redistribution** to filter and tag routes — uncontrolled redistribution can cause suboptimal routing or loops:
```
Router(config)# route-map OSPF-TO-EIGRP permit 10
Router(config-route-map)# match ip address prefix-list ALLOWED
Router(config-route-map)# set metric 10000 10 255 1 1500

Router(config-router)# redistribute ospf 1 route-map OSPF-TO-EIGRP
```

---

## Section 3E — Path Control and Policy Routing

### Policy-Based Routing (PBR)

PBR lets you route traffic based on more than just the destination IP — you can route by source IP, protocol, port, or packet size, overriding the normal routing table.

```
Router(config)# ip access-list extended BRANCH-TRAFFIC
Router(config-ext-nacl)# permit ip 192.168.10.0 0.0.0.255 any

Router(config)# route-map PBR-MAP permit 10
Router(config-route-map)# match ip address BRANCH-TRAFFIC
Router(config-route-map)# set ip next-hop 10.0.0.2    ← send matching traffic to this next-hop

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip policy route-map PBR-MAP        ← apply to inbound interface
```

**Verify:**
```
Router# show route-map PBR-MAP
Router# debug ip policy                               ← see PBR decisions in real time
```

---

### IP SLA (Service Level Agreement)

IP SLA actively measures network performance (latency, jitter, packet loss) by generating synthetic test traffic.

```
Router(config)# ip sla 1
Router(config-ip-sla)# icmp-echo 8.8.8.8 source-interface gigabitEthernet 0/0
Router(config-ip-sla-echo)# frequency 60             ← test every 60 seconds
Router(config)# ip sla schedule 1 life forever start-time now

Router# show ip sla statistics                        ← results
Router# show ip sla configuration 1                  ← configuration
```

**Combining IP SLA with tracked static routes (reliable failover):**
```
Router(config)# track 1 ip sla 1 reachability
Router(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.1 track 1    ← route only active when SLA passes
Router(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2 2           ← backup with higher AD
```

---

# Part 4 — Quality of Service (QoS)

---

## Section 4A — Why QoS Exists

Networks carry many types of traffic simultaneously — voice calls, video conferences, file transfers, web browsing, backups. Without QoS, all traffic is treated equally. When a link is congested:
- A file download slowing down = acceptable
- A voice call dropping packets = choppy, unusable audio
- A video conference dropping packets = frozen video, garbled audio

QoS lets you **prioritize** important traffic and **limit** or **drop** less important traffic when the network is congested.

---

## Section 4B — QoS Models

| Model | How it works | Use |
|---|---|---|
| **Best Effort** | No QoS — all traffic treated equally | Default, no config |
| **IntServ** | Applications request guaranteed bandwidth (RSVP) | Too complex, doesn't scale |
| **DiffServ** | Mark traffic at the edge, honor markings in the core | ✅ Standard enterprise model |

---

## Section 4C — Traffic Marking

Marking sets a value in the packet header that routers use to make QoS decisions.

**Layer 3 marking — DSCP (Differentiated Services Code Point):**
DSCP uses 6 bits in the IP header's ToS field. Values 0–63.

| DSCP value | DSCP name | PHB | Use |
|---|---|---|---|
| 0 | Default (BE) | Best Effort | Normal traffic |
| 8 | CS1 | Scavenger | Low-priority bulk (backups, P2P) |
| 10,12,14 | AF11,AF12,AF13 | Assured Forwarding | Low-priority data |
| 18,20,22 | AF21,AF22,AF23 | AF | Medium-priority data |
| 26,28,30 | AF31,AF32,AF33 | AF | High-priority data |
| 34,36,38 | AF41,AF42,AF43 | AF | Video |
| 46 | EF | Expedited Forwarding | ✅ Voice (always use 46 for VoIP) |
| 48 | CS6 | Network Control | Routing protocols |
| 56 | CS7 | Network Control | Reserved |

**Layer 2 marking — CoS (Class of Service):**
3 bits in the 802.1Q VLAN tag. Values 0–7. Used on trunk links between switches.

| CoS | Use |
|---|---|
| 0 | Best effort |
| 3 | Call signaling |
| 5 | Voice bearer (VoIP RTP) |
| 6–7 | Network control |

---

## Section 4D — MQC (Modular QoS CLI)

Cisco uses a three-part structure for QoS configuration:

**1. Class Map — define what traffic to match:**
```
Router(config)# class-map match-all VOICE
Router(config-cmap)# match dscp ef                    ← match voice traffic (DSCP 46)

Router(config)# class-map match-all VIDEO
Router(config-cmap)# match dscp af41                  ← match video traffic
```

**2. Policy Map — define what to do with matched traffic:**
```
Router(config)# policy-map WAN-OUT
Router(config-pmap)# class VOICE
Router(config-pmap-c)# priority 512                   ← guarantee 512 Kbps, low latency queue
Router(config-pmap)# class VIDEO
Router(config-pmap-c)# bandwidth 1024                 ← guarantee 1024 Kbps
Router(config-pmap)# class class-default
Router(config-pmap-c)# fair-queue                     ← fair queuing for everything else
```

**3. Service Policy — apply to an interface:**
```
Router(config)# interface serial 0/0/0
Router(config-if)# service-policy output WAN-OUT      ← apply outbound
```

---

## Section 4E — Queuing, Shaping, and Policing

**Queuing:** Decides the order packets leave an interface when it's congested.
- **FIFO** — first in, first out. No priority. Default on high-speed interfaces.
- **WFQ (Weighted Fair Queuing)** — automatically gives more bandwidth to low-volume flows
- **CBWFQ (Class-Based WFQ)** — assign bandwidth guarantees per class (MQC `bandwidth` command)
- **LLQ (Low Latency Queuing)** — CBWFQ + a strict priority queue for voice (MQC `priority` command)

**Shaping vs Policing:**
| Feature | Shaping | Policing |
|---|---|---|
| What it does | Buffers excess traffic, sends it later | Drops or re-marks excess traffic immediately |
| Delay | Adds delay (buffering) | No added delay |
| Use case | Outbound — smooth traffic to match CIR | Inbound — enforce rate limits |
| Effect on bursts | Absorbs bursts with burst buffer | Drops bursts immediately |

```
-- Policing (drop traffic exceeding 1 Mbps) --
Router(config-pmap-c)# police rate 1000000 bps conform-action transmit exceed-action drop

-- Shaping (smooth traffic to 512 Kbps) --
Router(config-pmap-c)# shape average 512000
```

---

# Part 5 — Network Security

---

## Section 5A — AAA (Authentication, Authorization, Accounting)

AAA is the framework for controlling who can access network devices and what they can do.

- **Authentication** — who are you? (username + password, certificate, token)
- **Authorization** — what are you allowed to do? (privilege level, allowed commands)
- **Accounting** — what did you do? (log every command for audit)

**AAA servers:**
- **RADIUS** (Remote Authentication Dial-In User Service) — open standard, port 1812/1813 UDP. Encrypts only the password. Used for network access (802.1X, VPN).
- **TACACS+** (Terminal Access Controller Access-Control System Plus) — Cisco proprietary, port 49 TCP. Encrypts the entire packet. Used for device administration (router/switch login).

```
Router(config)# aaa new-model                                   ← enable AAA
Router(config)# radius server CORP-RADIUS
Router(config-radius-server)# address ipv4 192.168.1.200 auth-port 1812 acct-port 1813
Router(config-radius-server)# key MySecretKey

Router(config)# aaa authentication login default group radius local   ← try RADIUS, fall back to local
Router(config)# aaa authorization exec default group radius local
Router(config)# aaa accounting exec default start-stop group radius
```

---

## Section 5B — 802.1X Port-Based Authentication

802.1X prevents unauthorized devices from connecting to a switch port. A device must authenticate before it can use the network.

**Roles:**
- **Supplicant** — the device trying to connect (PC with 802.1X client)
- **Authenticator** — the switch port enforcing authentication
- **Authentication Server** — the RADIUS server that verifies credentials

**States:** Unauthorized → (EAP exchange) → Authorized

```
Switch(config)# aaa new-model
Switch(config)# radius server CORP-RADIUS
Switch(config-radius-server)# address ipv4 192.168.1.200 auth-port 1812
Switch(config-radius-server)# key MySecretKey

Switch(config)# aaa authentication dot1x default group radius
Switch(config)# dot1x system-auth-control                      ← enable 802.1X globally

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# dot1x port-control auto                     ← enforce 802.1X on this port
```

**Verify:**
```
Switch# show dot1x all                                         ← 802.1X status on all ports
Switch# show dot1x interface fa0/1                             ← detail on one port
```

---

## Section 5C — ACLs Advanced (Named, Extended, Time-Based)

### Named Extended ACLs

```
Router(config)# ip access-list extended BLOCK-WEB
Router(config-ext-nacl)# remark Block HTTP from guest VLAN
Router(config-ext-nacl)# deny tcp 192.168.50.0 0.0.0.255 any eq 80
Router(config-ext-nacl)# deny tcp 192.168.50.0 0.0.0.255 any eq 443
Router(config-ext-nacl)# permit ip any any

Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip access-group BLOCK-WEB in
```

### Time-Based ACLs

```
Router(config)# time-range BUSINESS-HOURS
Router(config-time-range)# periodic weekdays 08:00 to 18:00

Router(config)# ip access-list extended TIME-ACL
Router(config-ext-nacl)# permit tcp any any eq 80 time-range BUSINESS-HOURS
```

### IPv6 ACLs

```
Router(config)# ipv6 access-list BLOCK-IPv6-WEB
Router(config-ipv6-acl)# deny tcp any any eq 80
Router(config-ipv6-acl)# permit ipv6 any any

Router(config-if)# ipv6 traffic-filter BLOCK-IPv6-WEB in
```

---

## Section 5D — Zone-Based Firewall (ZBF)

ZBF is a stateful firewall built into Cisco IOS. Unlike ACLs (which are stateless — you need rules for both directions), ZBF tracks the state of connections and automatically allows return traffic.

**Concepts:**
- **Zone** — a group of interfaces with the same security level
- **Zone pair** — defines traffic flow direction (source zone → destination zone)
- **Policy map** — defines what to do with traffic between zone pairs (inspect, pass, drop)

```
Router(config)# zone security INSIDE
Router(config)# zone security OUTSIDE

Router(config)# class-map type inspect match-any HTTP-TRAFFIC
Router(config-cmap)# match protocol http
Router(config-cmap)# match protocol https

Router(config)# policy-map type inspect INSIDE-TO-OUTSIDE
Router(config-pmap)# class type inspect HTTP-TRAFFIC
Router(config-pmap-c)# inspect                               ← stateful inspection

Router(config)# zone-pair security IN-TO-OUT source INSIDE destination OUTSIDE
Router(config-sec-zone-pair)# service-policy type inspect INSIDE-TO-OUTSIDE

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# zone-member security INSIDE
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# zone-member security OUTSIDE
```

---

## Section 5E — VPN Technologies

### IPsec VPN

IPsec encrypts traffic between two sites over an untrusted network (internet). Two phases:

**IKE Phase 1** — establishes a secure management tunnel (ISAKMP SA):
```
Router(config)# crypto isakmp policy 10
Router(config-isakmp)# encryption aes 256
Router(config-isakmp)# hash sha256
Router(config-isakmp)# authentication pre-share
Router(config-isakmp)# group 14
Router(config-isakmp)# lifetime 86400

Router(config)# crypto isakmp key MyPreSharedKey address 203.0.113.2
```

**IKE Phase 2** — establishes the data tunnel (IPsec SA):
```
Router(config)# crypto ipsec transform-set MYSET esp-aes 256 esp-sha256-hmac
Router(config)# crypto map MYMAP 10 ipsec-isakmp
Router(config-crypto-map)# set peer 203.0.113.2
Router(config-crypto-map)# set transform-set MYSET
Router(config-crypto-map)# match address VPN-TRAFFIC

Router(config)# interface gigabitEthernet 0/1
Router(config-if)# crypto map MYMAP                          ← apply to WAN interface
```

**Verify:**
```
Router# show crypto isakmp sa                                ← Phase 1 status
Router# show crypto ipsec sa                                 ← Phase 2 status, packet counts
```

---

### DMVPN (Dynamic Multipoint VPN)

DMVPN allows spoke sites to communicate **directly** with each other without routing all traffic through the hub. Uses GRE tunnels + mGRE + NHRP (Next Hop Resolution Protocol).

**Hub configuration:**
```
Router(config)# interface tunnel 0
Router(config-if)# ip address 10.0.0.1 255.255.255.0
Router(config-if)# tunnel source gigabitEthernet 0/1
Router(config-if)# tunnel mode gre multipoint                ← mGRE
Router(config-if)# ip nhrp network-id 1
Router(config-if)# ip nhrp authentication NHRPKEY
Router(config-if)# ip ospf 1 area 0
```

**Spoke configuration:**
```
Router(config)# interface tunnel 0
Router(config-if)# ip address 10.0.0.2 255.255.255.0
Router(config-if)# tunnel source gigabitEthernet 0/0
Router(config-if)# tunnel mode gre multipoint
Router(config-if)# ip nhrp network-id 1
Router(config-if)# ip nhrp nhs 10.0.0.1                     ← point to hub
Router(config-if)# ip nhrp map 10.0.0.1 203.0.113.1         ← hub's public IP
```

---

# Part 6 — Wireless LAN (WLAN)

---

## Section 6A — Wireless Architecture

**Autonomous AP:** Each AP is configured independently. No central controller. Used in small networks.

**Lightweight AP + WLC (Wireless LAN Controller):**
- APs (called LAPs — Lightweight APs) handle only the RF (radio) functions
- All management, authentication, and roaming decisions are made centrally by the WLC
- APs and WLC communicate using **CAPWAP (Control and Provisioning of Wireless Access Points)** tunnels — UDP port 5246 (control) and 5247 (data)

**Cloud-based (Cisco Meraki):** WLC function is in the cloud. APs phone home to Meraki dashboard.

---

## Section 6B — WLAN Standards

| Standard | Band | Max speed | Notes |
|---|---|---|---|
| 802.11a | 5 GHz | 54 Mbps | Older, less interference |
| 802.11b | 2.4 GHz | 11 Mbps | Oldest, longest range |
| 802.11g | 2.4 GHz | 54 Mbps | Backward compatible with b |
| 802.11n (Wi-Fi 4) | 2.4 / 5 GHz | 600 Mbps | MIMO — multiple antennas |
| 802.11ac (Wi-Fi 5) | 5 GHz | 6.9 Gbps | MU-MIMO, beamforming |
| 802.11ax (Wi-Fi 6) | 2.4 / 5 / 6 GHz | 9.6 Gbps | OFDMA, better in dense environments |

**Non-overlapping channels:**
- **2.4 GHz:** Channels 1, 6, 11 (only three non-overlapping)
- **5 GHz:** Many non-overlapping channels (36, 40, 44, 48, etc.)

---

## Section 6C — Wireless Security

| Standard | Encryption | Authentication | Status |
|---|---|---|---|
| WEP | RC4 | Shared key | ❌ Broken — never use |
| WPA | TKIP | PSK or 802.1X | ❌ Deprecated |
| WPA2 | AES-CCMP | PSK or 802.1X | ✅ Current standard |
| WPA3 | AES-GCMP | SAE or 802.1X | ✅ Newest — use where supported |

**WPA2 modes:**
- **Personal (PSK)** — shared passphrase. For home/small office.
- **Enterprise (802.1X)** — each user authenticates with their own credentials via RADIUS. Required for enterprise.

---

# Part 7 — Network Automation and Programmability

---

## Section 7A — Why Automation?

Traditional network management: SSH into each device, type commands manually, repeat for 500 devices. One typo = outage.

Automation: define the desired state once in code, push to all devices simultaneously, verify automatically.

**Benefits:**
- Speed — changes that take hours manually take seconds
- Consistency — no typos, no forgotten devices
- Auditability — all changes tracked in version control
- Scalability — manage 5 or 5000 devices the same way

---

## Section 7B — Data Formats

Network automation tools exchange data in structured formats:

**JSON (JavaScript Object Notation):**
```json
{
  "interface": {
    "name": "GigabitEthernet0/0",
    "ip-address": "192.168.1.1",
    "mask": "255.255.255.0",
    "enabled": true
  }
}
```
- Key-value pairs
- Used by REST APIs
- Human readable

**XML (Extensible Markup Language):**
```xml
<interface>
  <name>GigabitEthernet0/0</name>
  <ip-address>192.168.1.1</ip-address>
  <enabled>true</enabled>
</interface>
```
- Tag-based structure
- Used by NETCONF
- More verbose than JSON

**YAML (YAML Ain't Markup Language):**
```yaml
interface:
  name: GigabitEthernet0/0
  ip_address: 192.168.1.1
  enabled: true
```
- Indentation-based
- Used by Ansible playbooks
- Most human-readable

---

## Section 7C — REST APIs

REST (Representational State Transfer) APIs let programs interact with network devices over HTTP/HTTPS using standard HTTP methods.

**HTTP methods in REST:**
| Method | Action | Example |
|---|---|---|
| GET | Read data | Get interface status |
| POST | Create new resource | Add a new VLAN |
| PUT | Replace existing resource | Replace interface config |
| PATCH | Partially update resource | Change just the IP address |
| DELETE | Remove resource | Delete a VLAN |

**REST API request structure:**
```
GET https://192.168.1.1/restconf/data/ietf-interfaces:interfaces
Headers:
  Authorization: Basic <base64 credentials>
  Accept: application/yang-data+json
  Content-Type: application/yang-data+json
```

**Cisco DNA Center API example (Python):**
```python
import requests

url = "https://dnac.example.com/dna/system/api/v1/auth/token"
response = requests.post(url, auth=("admin", "password"), verify=False)
token = response.json()["Token"]

headers = {"x-auth-token": token}
devices = requests.get(
    "https://dnac.example.com/dna/intent/api/v1/network-device",
    headers=headers, verify=False
)
print(devices.json())
```

---

## Section 7D — NETCONF and RESTCONF

**NETCONF:**
- Protocol for managing network devices via XML
- Uses SSH as transport (port 830)
- Operates on YANG data models
- Supports transactions — either all changes apply or none do (atomic)

**RESTCONF:**
- REST-style interface to the same YANG data models
- Uses HTTPS (port 443)
- Returns JSON or XML
- Easier to use than NETCONF for simple operations

**YANG (Yet Another Next Generation):**
YANG is a **data modeling language** that defines the structure of configuration and state data on a network device. NETCONF and RESTCONF use YANG models to know what data exists and how it's structured.

```
-- Enable RESTCONF on IOS XE --
Router(config)# restconf
Router(config)# ip http server
Router(config)# ip http secure-server
Router(config)# ip http authentication local
```

---

## Section 7E — Ansible for Network Automation

Ansible is an agentless automation tool. You write **playbooks** in YAML that describe the desired state of devices. Ansible connects via SSH and pushes the config — no software needs to be installed on network devices.

**Inventory file (hosts.ini):**
```ini
[routers]
192.168.1.1
192.168.1.2

[routers:vars]
ansible_user=admin
ansible_password=cisco
ansible_network_os=ios
ansible_connection=network_cli
```

**Playbook example (configure hostname):**
```yaml
---
- name: Configure hostnames
  hosts: routers
  gather_facts: no
  tasks:
    - name: Set hostname
      ios_config:
        lines:
          - hostname {{ inventory_hostname }}
```

**Run the playbook:**
```bash
ansible-playbook -i hosts.ini configure-hostname.yml
```

---

## Section 7F — SD-WAN (Software-Defined WAN)

Traditional WAN: each branch router manually configured, expensive MPLS circuits, no central visibility.

**Cisco SD-WAN (Viptela)** separates the control plane from the data plane:

**Components:**
| Component | Role |
|---|---|
| **vManage** | Central management GUI — configure all devices from one place |
| **vSmart** | Control plane — distributes routing policy to all WAN edges |
| **vBond** | Orchestrator — helps devices discover each other |
| **vEdge / cEdge** | Physical or virtual router at each site (data plane) |

**Benefits:**
- Route over any transport (MPLS, internet, LTE) simultaneously
- Application-aware routing — send voice over low-latency path, backups over cheap internet
- Zero-touch provisioning — new branch routers provision themselves
- Centralized policy — push security and QoS policies to all sites at once

---

# Part 8 — Advanced IPv6

---

## Section 8A — IPv6 Routing Protocols

**OSPFv3** — already covered in Section 3A.

**EIGRPv6:**
```
Router(config)# ipv6 router eigrp 100
Router(config-rtr)# eigrp router-id 1.1.1.1
Router(config-rtr)# no shutdown

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ipv6 eigrp 100
```

**BGP for IPv6:**
```
Router(config)# router bgp 65001
Router(config-router)# neighbor 2001:db8::2 remote-as 65002
Router(config-router)# address-family ipv6
Router(config-router-af)# neighbor 2001:db8::2 activate
Router(config-router-af)# network 2001:db8:1::/48
```

---

## Section 8B — IPv6 Transition Mechanisms

Migrating a network from IPv4 to IPv6 takes years. Transition mechanisms let both run simultaneously.

**Dual Stack:** Devices run both IPv4 and IPv6 simultaneously. Preferred for end devices. No translation needed — just configure both.

**Tunneling (6to4, GRE):** Wrap IPv6 packets inside IPv4 to cross IPv4-only networks.
```
Router(config)# interface tunnel 0
Router(config-if)# ipv6 address 2001:db8:1::1/64
Router(config-if)# tunnel source gigabitEthernet 0/0
Router(config-if)# tunnel destination 203.0.113.2
Router(config-if)# tunnel mode ipv6ip                        ← IPv6 over IPv4
```

**NAT64:** Translates between IPv6 clients and IPv4 servers. Used when IPv6-only clients need to reach IPv4-only servers (common during migration). The router translates the IPv6 address to an IPv4 address and back.

---

# Part 9 — Multicast

---

## Section 9A — Why Multicast?

**Unicast:** One sender, one receiver. Sending the same stream to 1000 receivers = 1000 separate streams from the source.

**Broadcast:** One sender, all receivers on a segment. Doesn't cross routers.

**Multicast:** One sender, multiple interested receivers. The source sends **one stream**. Routers replicate it only where needed. 1000 receivers = still one stream from the source until the last router.

Use cases: video streaming, financial market data feeds, software distribution, IPTV.

---

## Section 9B — Multicast Addresses

IPv4 multicast range: **224.0.0.0 to 239.255.255.255** (Class D)

| Range | Use |
|---|---|
| 224.0.0.0 – 224.0.0.255 | Link-local (not routed) — routing protocols |
| 224.0.1.0 – 238.255.255.255 | Globally scoped — routed multicast |
| 239.0.0.0 – 239.255.255.255 | Administratively scoped — private multicast |

**Well-known multicast addresses:**
| Address | Used by |
|---|---|
| 224.0.0.1 | All hosts on segment |
| 224.0.0.2 | All routers on segment |
| 224.0.0.5 | All OSPF routers |
| 224.0.0.6 | OSPF DR/BDR |
| 224.0.0.9 | RIPv2 |
| 224.0.0.10 | EIGRP |

---

## Section 9C — IGMP and PIM

**IGMP (Internet Group Management Protocol):** Used between hosts and their local router to join/leave multicast groups.
- IGMPv1 — basic join (no leave message)
- IGMPv2 — adds leave message (faster convergence)
- IGMPv3 — source-specific multicast (SSM) — host can specify which source to receive from

**PIM (Protocol Independent Multicast):** Used between routers to build the multicast distribution tree.

**PIM modes:**
- **PIM Dense Mode (PIM-DM):** Flood multicast everywhere, then prune branches with no receivers. Simple but wasteful. For small, dense networks.
- **PIM Sparse Mode (PIM-SM):** Only send to routers that have receivers. Uses a **Rendezvous Point (RP)** as a meeting point for senders and receivers. Standard for enterprise.
- **PIM Sparse-Dense Mode:** Uses sparse for groups with a known RP, dense for others.

```
Router(config)# ip multicast-routing                         ← enable multicast routing
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip pim sparse-mode                        ← enable PIM on interface
Router(config)# ip pim rp-address 192.168.1.100              ← set Rendezvous Point

Router# show ip pim neighbor                                 ← PIM neighbors
Router# show ip pim rp mapping                               ← RP for each group
Router# show ip mroute                                       ← multicast routing table
Router# show ip igmp groups                                  ← groups on this router's segments
```

---

# Full CCNP Commands Quick Reference

```
-- STP / RSTP / MST --
spanning-tree mode rapid-pvst
spanning-tree mode mst
spanning-tree mst configuration
  name / revision / instance <id> vlan <list>
spanning-tree mst <id> priority <value>
show spanning-tree mst

-- FHRP --
standby <group> ip <virtual-ip>              HSRP
standby <group> priority / preempt / timers
standby <group> track <obj> decrement <val>
show standby / show standby brief

vrrp <group> ip / priority / preempt         VRRP
show vrrp / show vrrp brief

glbp <group> ip / priority / preempt         GLBP
glbp <group> load-balancing round-robin
show glbp / show glbp brief

-- OSPF Multi-area --
area <id> stub / stub no-summary / nssa
area <id> range <network> <mask>
summary-address <network> <mask>
show ip ospf / show ip ospf neighbor / show ip ospf database

-- EIGRP --
show ip eigrp topology / topology all-links
show ip eigrp neighbors / interfaces
ip summary-address eigrp <AS> <network> <mask>

-- BGP --
router bgp <AS>
neighbor <IP> remote-as <AS>
neighbor <IP> update-source loopback0
neighbor <IP> route-reflector-client
network <prefix> mask <mask>
show bgp summary / show bgp ipv4 unicast
show bgp neighbors <IP>

-- Route Redistribution --
redistribute <protocol> subnets / metric / route-map

-- PBR --
route-map <name> permit <seq>
  match ip address / set ip next-hop
ip policy route-map <name>

-- IP SLA --
ip sla <id> / icmp-echo / frequency
ip sla schedule <id> life forever start-time now
track <id> ip sla <id> reachability
show ip sla statistics

-- QoS --
class-map match-all <name> / match dscp / match protocol
policy-map <name> / class <name> / priority / bandwidth / police / shape
service-policy output <name>
show policy-map interface

-- AAA --
aaa new-model
aaa authentication login default group radius local
aaa authorization exec default group radius local
radius server <name> / address / key

-- 802.1X --
dot1x system-auth-control
dot1x port-control auto
show dot1x all

-- VPN --
crypto isakmp policy / crypto ipsec transform-set / crypto map
show crypto isakmp sa / show crypto ipsec sa

-- Multicast --
ip multicast-routing
ip pim sparse-mode (on interface)
ip pim rp-address <IP>
show ip mroute / show ip pim neighbor / show ip igmp groups

-- NETCONF/RESTCONF --
restconf
ip http secure-server

-- NTP (advanced) --
ntp server <IP> prefer
ntp master <stratum>
ntp authenticate / ntp authentication-key / ntp trusted-key
show ntp status / show ntp associations
```
