# CCIE — Complete Expert-Level Study Guide (Logical Order)

**CCIE = Cisco Certified Internetwork Expert**

CCIE is the highest level of Cisco certification and one of the most respected technical certifications in the IT industry. Where CCNA teaches you to operate a network and CCNP teaches you to design and optimize one, CCIE teaches you to **architect, troubleshoot, and optimize complex enterprise infrastructure at scale** — under time pressure, without documentation, with real equipment.

**CCIE Enterprise Infrastructure** consists of two parts:
- **350-401 ENCOR** — Written qualifying exam (same as CCNP core, but you must pass it to sit the lab)
- **CCIE Enterprise Infrastructure Lab** — 8-hour hands-on lab exam. No multiple choice. Real gear. You design, deploy, optimize, and troubleshoot a full enterprise network from scratch.

The lab has two modules:
- **Module 1 (3 hours):** Design — read a scenario, answer design questions, justify your choices
- **Module 2 (5 hours):** Deploy and Operate — build the network, then troubleshoot 10 injected faults

**Pass rate:** Historically around 20–25% on first attempt. Most candidates take 2–3 attempts.

---

## CCIE vs CCNP — What Changes

| Topic | CCNP level | CCIE level |
|---|---|---|
| OSPF | Multi-area, LSA types, stub areas | LSA filtering, virtual links, sham links, OSPF over DMVPN, full SPF tuning |
| BGP | Basic eBGP/iBGP, path attributes | Communities, route maps, regex AS-path filtering, confederations, add-path, BFD |
| MPLS | Not covered | LDP, MPLS forwarding, L3VPN (VRF-Lite, MP-BGP), L2VPN, Pseudowire |
| Segment Routing | Not covered | SR-MPLS, SR-TE, TI-LFA fast reroute |
| QoS | Classification, marking, queuing | Full DiffServ deployment, DSCP trust boundaries, QoS over DMVPN, hierarchical QoS |
| Security | AAA, ZBF, IPsec | CoPP, uRPF, TACACS+ deep config, MACsec, FlexVPN |
| Automation | REST APIs, Ansible basics | Model-driven telemetry, gRPC, pyATS, Genie, full NETCONF/RESTCONF operations |
| Multicast | PIM SM, IGMP | PIM SSM, Bidir-PIM, MSDP, Anycast RP, mVPN |
| SD-WAN | Architecture only | Full SD-WAN deployment, policies, templates, troubleshooting |
| IPv6 | Transition, routing | Full dual-stack enterprise, SRv6, IPv6 security |

---

## How to Use This Guide

This guide follows the same bottom-up logical order as the CCNA and CCNP guides. Each section builds on the previous. For CCIE lab preparation, every section includes the commands you must know cold — in the lab there is no documentation allowed and no time to look things up.

---

# Part 1 — Advanced Switching and Layer 2 Architecture

---

## Section 1A — STP at Expert Level

### MSTP (802.1s) Deep Configuration

At CCIE level you must understand not just how to configure MST but how it interacts with PVST+ and how to tune it for fast convergence in a large campus.

**MST internal behavior:**
- Inside an MST region, MST runs one SPF per instance
- At the boundary between MST and PVST+, the MST switch sends one BPDU per port representing the entire region as a single virtual bridge to the external PVST+ domain
- The external PVST+ switches see the MST region as a single switch

**MST boundary port behavior — the CCIE trap:**
When an MST switch connects to a PVST+ switch, the MST switch must simulate PVST+ BPDUs for each VLAN to prevent the PVST+ switch from detecting a topology inconsistency and disabling the port (PVST simulation check).

```
Switch(config)# spanning-tree mst configuration
Switch(config-mst)# name REGION1
Switch(config-mst)# revision 2
Switch(config-mst)# instance 1 vlan 1-100
Switch(config-mst)# instance 2 vlan 101-200
Switch(config-mst)# show pending                              ← preview before applying
Switch(config-mst)# exit                                      ← applies when you exit

Switch(config)# spanning-tree mst 0 priority 4096            ← instance 0 = IST (internal spanning tree)
Switch(config)# spanning-tree mst 1 priority 4096
Switch(config)# spanning-tree mst hello-time 1
Switch(config)# spanning-tree mst forward-time 10
Switch(config)# spanning-tree mst max-age 20

Switch# show spanning-tree mst detail                        ← full MST detail including timers
Switch# show spanning-tree mst 1                             ← instance 1 topology
Switch# show spanning-tree mst configuration digest          ← config digest (must match in region)
```

**CCIE exam point:** Two switches are only in the same MST region if their name, revision, AND VLAN-to-instance mapping produce the same MD5 digest. Even one VLAN difference = different region.

---

### STP Dispute Mechanism

The dispute mechanism prevents loops when a port receives an inferior BPDU on a Designated port in Forwarding state. The switch marks the port as Disputed and moves it to Discarding — this is a protection against unidirectional link failures.

```
Switch# show spanning-tree detail | include dispute
```

---

### Loop Guard and Root Guard

**Root Guard:** Prevents a port from becoming a Root Port. If a superior BPDU arrives on a Root Guard port, the port is put in root-inconsistent (blocking) state. Used on Designated ports facing access layer switches that should never become root.

```
Switch(config-if)# spanning-tree guard root
Switch# show spanning-tree inconsistentports
```

**Loop Guard:** Prevents Alternate/Root ports from transitioning to Designated if they stop receiving BPDUs (which would normally cause them to assume they're now Designated and start forwarding — creating a loop on a unidirectional link failure).

```
Switch(config)# spanning-tree loopguard default              ← enable globally
Switch(config-if)# spanning-tree guard loop                  ← enable per interface
```

**UDLD (Unidirectional Link Detection):** Detects unidirectional links at Layer 2 by sending protocol messages — if the other side stops echoing them back, the link is shut down.

```
Switch(config)# udld enable                                  ← normal mode
Switch(config)# udld aggressive                              ← aggressive — shuts port on failure
Switch# show udld neighbors
Switch# udld reset                                           ← bring errdisabled ports back
```

---

## Section 1B — MACsec (802.1AE) — Layer 2 Encryption

MACsec encrypts all traffic on a switch-to-switch or switch-to-host link at Layer 2, providing hop-by-hop encryption on the wire. Unlike IPsec (which works at Layer 3), MACsec encrypts the entire Ethernet frame including the MAC addresses from point to point.

**Components:**
- **MKA (MACsec Key Agreement)** — protocol that negotiates and manages encryption keys
- **CAK (Connectivity Association Key)** — pre-shared key used to derive session keys
- **SAK (Secure Association Key)** — session key used for actual frame encryption

```
Switch(config)# key chain MKA-CHAIN macsec
Switch(config-keychain)# key 01
Switch(config-keychain-key)# cryptographic-algorithm aes-128-cmac
Switch(config-keychain-key)# key-string MyPreSharedKey

Switch(config)# interface gigabitEthernet 1/0/1
Switch(config-if)# macsec network-link
Switch(config-if)# mka policy MKA-POLICY
Switch(config-if)# mka pre-shared-key key-chain MKA-CHAIN

Switch# show macsec summary
Switch# show mka sessions
Switch# show mka statistics
```

---

## Section 1C — VXLAN (Virtual Extensible LAN)

VXLAN extends Layer 2 segments over a Layer 3 network — allowing VMs or containers in different physical locations to appear on the same Layer 2 network. Essential for data center and SD-Access designs.

**Key concepts:**
- **VNI (VXLAN Network Identifier)** — 24-bit ID (16 million segments vs 4094 VLANs)
- **VTEP (VXLAN Tunnel Endpoint)** — the device that encapsulates/decapsulates VXLAN frames
- **Underlay** — the IP network connecting VTEPs (usually OSPF or IS-IS)
- **Overlay** — the VXLAN tunnels carrying Layer 2 traffic over the underlay
- VXLAN uses **UDP port 4789** for encapsulation

**VXLAN encapsulation adds 50 bytes of overhead** (8-byte VXLAN header + 8-byte UDP + 20-byte IP + 14-byte Ethernet outer). MTU on underlay must be at least 1550 bytes.

**BGP EVPN (Ethernet VPN)** is the control plane used with VXLAN in modern deployments — it distributes MAC and IP information between VTEPs instead of relying on flooding.

---

# Part 2 — Advanced Routing at CCIE Level

---

## Section 2A — OSPF Expert Topics

### OSPF Virtual Links

A virtual link creates a logical connection between an ABR and Area 0 through a transit area — used when an area cannot directly connect to Area 0 (topology constraint).

```
ABR1(config-router)# area 2 virtual-link 2.2.2.2    ← router-ID of ABR2 on the other end
ABR2(config-router)# area 2 virtual-link 1.1.1.1    ← must be configured on both ends
```

Virtual links run through transit Area 2. They cannot cross stub areas.

---

### OSPF Sham Links (for MPLS VPN)

When two OSPF sites connect via MPLS VPN, the VPN backdoor path appears as an intra-area route while the MPLS path appears as a Type 3 LSA (inter-area). OSPF always prefers intra-area — so traffic bypasses MPLS.

A sham link creates a fake intra-area link over the MPLS backbone so OSPF costs can be compared properly.

```
PE1(config-router)# area 1 sham-link 10.255.0.1 10.255.0.2 cost 10
```

---

### OSPF LSA Filtering

Filter LSAs between areas without filtering the actual routing table:

```
-- Type 3 LSA filtering on ABR --
ABR(config)# ip prefix-list FILTER-OUT seq 5 deny 192.168.100.0/24
ABR(config)# ip prefix-list FILTER-OUT seq 10 permit 0.0.0.0/0 le 32

ABR(config-router)# area 1 filter-list prefix FILTER-OUT out   ← filter LSAs going OUT to area 1
ABR(config-router)# area 1 filter-list prefix FILTER-IN in     ← filter LSAs coming IN from area 1
```

**Route filtering with distribute-list (filters the routing table, not LSAs):**
```
Router(config-router)# distribute-list prefix FILTER-OUT out
Router(config-router)# distribute-list prefix FILTER-IN in
```

---

### OSPF over Point-to-Multipoint (DMVPN integration)

On DMVPN hub-spoke topologies, the NBMA nature of the network causes OSPF to elect a DR/BDR — but spokes can't communicate directly, so the DR election is problematic. Solutions:

```
-- Option 1: Point-to-multipoint (no DR election, each spoke is a /32) --
Hub(config-if)# ip ospf network point-to-multipoint

-- Option 2: Broadcast (elect DR on hub, spokes are neighbors) --
Hub(config-if)# ip ospf network broadcast
Hub(config-if)# ip ospf priority 255                           ← ensure hub is DR

-- Option 3: Point-to-point (for single spoke only) --
Hub(config-if)# ip ospf network point-to-point
```

---

## Section 2B — BGP at Expert Level

### BGP Communities

Communities are tags attached to BGP routes. They allow you to group routes and apply policies to the entire group rather than individual prefixes.

**Well-known communities:**
| Community | Meaning |
|---|---|
| `no-export` | Do not advertise to eBGP peers |
| `no-advertise` | Do not advertise to any BGP peer |
| `local-as` | Do not advertise outside the local confederation |
| `internet` | Advertise to all BGP peers (default) |

**Set a community on outbound routes:**
```
Router(config)# ip bgp-community new-format                    ← display as AA:NN instead of number

Router(config)# route-map SET-COMMUNITY permit 10
Router(config-route-map)# set community 65001:100 additive     ← tag routes with 65001:100

Router(config-router)# neighbor 203.0.113.2 route-map SET-COMMUNITY out
Router(config-router)# neighbor 203.0.113.2 send-community     ← must enable community sending
```

**Match on community in an inbound route map:**
```
Router(config)# ip community-list standard MATCH-COMMUNITY permit 65001:100

Router(config)# route-map HONOR-COMMUNITY permit 10
Router(config-route-map)# match community MATCH-COMMUNITY
Router(config-route-map)# set local-preference 200
```

---

### BGP AS-Path Filtering with Regex

Regular expressions filter BGP routes based on the AS-path attribute.

| Regex | Matches |
|---|---|
| `^$` | Routes originated locally (empty AS path) |
| `^65001$` | Routes from AS 65001 only (direct neighbor) |
| `_65001_` | Routes that **pass through** AS 65001 |
| `^65001` | Routes whose path **starts** with AS 65001 |
| `65001$` | Routes whose path **ends** with AS 65001 (originated there) |
| `.*` | Any AS path (all routes) |

```
Router(config)# ip as-path access-list 1 permit ^$            ← locally originated routes only
Router(config)# ip as-path access-list 2 permit _65002_       ← routes through AS 65002

Router(config)# route-map FILTER-ASPATH permit 10
Router(config-route-map)# match as-path 1

Router(config-router)# neighbor 203.0.113.2 filter-list 2 in
```

---

### BGP Confederations

Confederations split a large AS into multiple sub-ASes (using private AS numbers internally) to reduce iBGP full-mesh requirements — an alternative to Route Reflectors.

Each sub-AS runs iBGP internally and eBGP-like connections between sub-ASes, but the entire confederation appears as a single AS to external peers.

```
Router(config)# router bgp 65100                              ← sub-AS number (private)
Router(config-router)# bgp confederation identifier 65001     ← the real AS shown to external peers
Router(config-router)# bgp confederation peers 65101 65102    ← other sub-ASes in the confederation
Router(config-router)# neighbor 10.0.0.2 remote-as 65101      ← confederate eBGP peer
```

---

### BGP Add-Path

By default, BGP only advertises the best path to a neighbor. Add-Path allows advertising **multiple paths** to the same prefix — giving downstream routers more choices and enabling faster failover.

```
Router(config-router)# bgp additional-paths send receive
Router(config-router)# neighbor 10.0.0.2 additional-paths send best 2  ← send top 2 paths
```

---

### BFD (Bidirectional Forwarding Detection) with BGP

BFD detects link failures in milliseconds (vs BGP keepalive timers of 60/180 seconds). When BFD detects a failure, it notifies BGP immediately.

```
Router(config-router)# neighbor 203.0.113.2 fall-over bfd    ← BGP uses BFD for fast failover
Router(config)# bfd interval 300 min_rx 300 multiplier 3     ← 300ms timers, 3 misses = down
Router# show bfd neighbors                                    ← BFD session status
```

---

## Section 2C — MPLS (Multiprotocol Label Switching)

### What MPLS Does

Traditional IP routing: every router looks up the destination IP in its routing table at every hop — slow for large routing tables.

MPLS: the first router (ingress PE) assigns a **label** to the packet. Every router in the MPLS core just swaps labels — no IP lookup needed. Faster forwarding, traffic engineering capability, and VPN support.

**MPLS terminology:**
| Term | Meaning |
|---|---|
| **Label** | 20-bit value prepended to the packet (between Layer 2 and Layer 3 headers) |
| **LIB (Label Information Base)** | Table of all labels learned from neighbors |
| **LFIB (Label Forwarding Information Base)** | Actual forwarding table using labels |
| **FIB (Forwarding Information Base)** | IP forwarding table |
| **P router (Provider)** | Core MPLS router — only does label switching, no customer routes |
| **PE router (Provider Edge)** | Edge MPLS router — connects to customer, holds VPN routes |
| **CE router (Customer Edge)** | Customer router — connects to PE, unaware of MPLS |
| **LSP (Label Switched Path)** | The end-to-end path through the MPLS network |
| **PHP (Penultimate Hop Popping)** | Last P router removes the label before the final PE — saves a lookup |

---

### LDP (Label Distribution Protocol)

LDP is the protocol MPLS routers use to distribute labels to each other. Each router assigns labels to its local routes and advertises them to LDP neighbors.

```
Router(config)# mpls ip                                       ← enable MPLS globally
Router(config-if)# mpls ip                                    ← enable on each interface
Router(config)# mpls ldp router-id loopback0 force           ← set stable LDP router ID

Router# show mpls ldp neighbor                               ← LDP sessions
Router# show mpls ldp bindings                               ← label bindings (LIB)
Router# show mpls forwarding-table                           ← LFIB — actual forwarding labels
Router# show mpls ip binding                                 ← IP-to-label mappings
```

---

### MPLS L3VPN (Layer 3 VPN)

MPLS L3VPN allows multiple customers to share the same MPLS backbone while keeping their routing tables completely separate. Each customer has a **VRF (Virtual Routing and Forwarding)** instance on the PE router.

**Key components:**
- **VRF** — a separate routing table per customer per PE
- **RD (Route Distinguisher)** — makes customer routes unique in MP-BGP (format: AS:NN or IP:NN)
- **RT (Route Target)** — controls which VRF imports/exports which routes (import = receive, export = send)
- **MP-BGP (Multiprotocol BGP)** — carries VPN routes between PEs using address family vpnv4

**PE configuration:**
```
PE1(config)# vrf definition CUSTOMER-A
PE1(config-vrf)# rd 65001:100                                ← unique RD for this VRF
PE1(config-vrf)# address-family ipv4
PE1(config-vrf-af)# route-target export 65001:100            ← tag routes leaving this VRF
PE1(config-vrf-af)# route-target import 65001:100            ← accept routes tagged 65001:100

PE1(config)# interface gigabitEthernet 0/1
PE1(config-if)# vrf forwarding CUSTOMER-A                   ← put interface in VRF
PE1(config-if)# ip address 192.168.1.1 255.255.255.0

PE1(config)# router ospf 2 vrf CUSTOMER-A                   ← run OSPF for this customer
PE1(config-router)# network 192.168.1.0 0.0.0.255 area 0
PE1(config-router)# redistribute bgp 65001 subnets

PE1(config)# router bgp 65001
PE1(config-router)# address-family vpnv4
PE1(config-router-af)# neighbor 10.0.0.2 activate            ← enable vpnv4 with other PE
PE1(config-router-af)# neighbor 10.0.0.2 send-community extended
```

**Verify:**
```
PE# show vrf                                                 ← list VRFs and their interfaces
PE# show ip route vrf CUSTOMER-A                             ← routing table for this VRF
PE# show bgp vpnv4 unicast all                               ← all VPN routes in MP-BGP
PE# show mpls forwarding-table vrf CUSTOMER-A               ← label forwarding for VRF
PE# ping vrf CUSTOMER-A 192.168.2.10                        ← ping within a VRF
```

---

### VRF-Lite (without MPLS)

VRF-Lite uses multiple VRFs on a single router without MPLS — useful for path separation in enterprise networks (management traffic, production traffic, out-of-band).

```
Router(config)# vrf definition MGMT
Router(config-vrf)# address-family ipv4
Router(config-if)# vrf forwarding MGMT
Router(config-if)# ip address 10.255.0.1 255.255.255.0
Router# show ip route vrf MGMT
```

---

## Section 2D — Segment Routing (SR-MPLS)

### What Segment Routing Is

Segment Routing replaces LDP and RSVP-TE with a simpler, more scalable architecture. Instead of distributing labels hop-by-hop (LDP), SR assigns each node and link a **segment identifier (SID)** distributed via IGP (OSPF or IS-IS extensions).

**Types of segments:**
- **Node SID** — identifies a router. Traffic forwarded along the shortest IGP path to that node.
- **Adjacency SID** — identifies a specific link. Forces traffic onto that specific link regardless of IGP cost.
- **Prefix SID** — identifies a prefix. Used for end-to-end path programming.

**Advantages over LDP:**
- No LDP protocol needed — labels distributed through existing IGP
- Supports **Traffic Engineering** without RSVP
- Enables **TI-LFA (Topology-Independent Loop-Free Alternate)** for sub-50ms fast reroute

---

### SR-MPLS with OSPF

```
Router(config)# segment-routing mpls
Router(config)# router ospf 1
Router(config-router)# segment-routing mpls
Router(config-router)# segment-routing forwarding mpls

Router(config)# interface loopback 0
Router(config-if)# ip ospf 1 area 0
Router(config)# router ospf 1
Router(config-router)# prefix-sid absolute 16001           ← assign Node SID 16001 to this router

Router# show segment-routing mpls connected-prefix-sid-map
Router# show segment-routing mpls lb
Router# show mpls forwarding-table                         ← SR labels appear here
```

---

### TI-LFA (Topology-Independent Loop-Free Alternate)

TI-LFA pre-computes backup paths for every prefix. When a link fails, the router switches to the pre-computed backup in under 50ms — without waiting for the IGP to reconverge.

```
Router(config-router)# fast-reroute per-prefix enable area 0 prefix-priority critical
Router(config-router)# fast-reroute ti-lfa enable area 0

Router# show ip ospf fast-reroute                          ← TI-LFA backup paths
Router# show ip ospf rib                                   ← primary + backup routes
```

---

# Part 3 — Advanced QoS at CCIE Level

---

## Section 3A — Hierarchical QoS (HQoS)

HQoS applies a parent policy (shaping the total link rate) with a child policy (prioritizing traffic within that shaped rate). Used when connecting to a service provider with a committed rate lower than the physical interface speed.

```
-- Child policy (traffic types) --
Router(config)# policy-map CHILD-POLICY
Router(config-pmap)# class VOICE
Router(config-pmap-c)# priority percent 30               ← 30% of shaped rate for voice
Router(config-pmap)# class VIDEO
Router(config-pmap-c)# bandwidth percent 40
Router(config-pmap)# class class-default
Router(config-pmap-c)# fair-queue

-- Parent policy (shape total to 10 Mbps) --
Router(config)# policy-map PARENT-POLICY
Router(config-pmap)# class class-default
Router(config-pmap-c)# shape average 10000000           ← shape to 10 Mbps
Router(config-pmap-c)# service-policy CHILD-POLICY      ← nest child inside parent

Router(config-if)# service-policy output PARENT-POLICY  ← apply parent only
```

---

## Section 3B — QoS Trust Boundaries and DSCP Re-marking

In an enterprise network, the trust boundary is where you stop trusting QoS markings from end devices and start trusting your own markings.

**Problem:** End users can mark their own traffic with EF (voice priority) even if it isn't voice — getting high priority for all their traffic.

**Solution:** Configure trust boundary at the access layer switch. Only trust DSCP/CoS from IP phones (not PCs). Re-mark everything else to DSCP 0.

```
Switch(config-if)# mls qos trust dscp                   ← trust DSCP from this port
Switch(config-if)# mls qos trust cos                    ← trust CoS (for IP phones)

-- Auto-trust only the IP phone, not the PC behind it --
Switch(config-if)# mls qos trust device cisco-phone

-- Re-mark traffic from untrusted devices --
Switch(config)# policy-map UNTRUSTED-PC
Switch(config-pmap)# class class-default
Switch(config-pmap-c)# set dscp 0                       ← re-mark everything to BE

Switch(config-if)# service-policy input UNTRUSTED-PC
```

---

## Section 3C — WRED (Weighted Random Early Detection)

WRED is a congestion avoidance mechanism. Instead of waiting until a queue is completely full and dropping everything (tail-drop), WRED starts randomly dropping lower-priority packets early — before the queue fills — allowing TCP flows to slow down gracefully.

**Without WRED:** Queue fills → tail-drop → all TCP flows notice at once → all slow down at once → bandwidth underutilization (global synchronization).

**With WRED:** Random early drops → individual flows slow down at different times → smooth throughput.

```
Router(config)# policy-map WRED-POLICY
Router(config-pmap)# class DATA
Router(config-pmap-c)# bandwidth 5000
Router(config-pmap-c)# random-detect dscp-based        ← DSCP-based WRED
Router(config-pmap-c)# random-detect dscp 0 30 50 10   ← DSCP 0: min-thresh 30, max 50, 1/10 drop
Router(config-pmap-c)# random-detect dscp 46 50 60 1   ← EF (voice) almost never dropped
```

---

# Part 4 — Advanced Security

---

## Section 4A — CoPP (Control Plane Policing)

The router's control plane (CPU) processes routing protocol traffic, management traffic, and ICMP. Without CoPP, a DDoS attack flooding the router with packets can overwhelm the CPU and bring down all routing — taking down the entire network.

CoPP uses MQC to police traffic **destined for the router's CPU**, protecting it from being overwhelmed.

```
Router(config)# ip access-list extended ROUTING-PROTOCOLS
Router(config-ext-nacl)# permit ospf any any
Router(config-ext-nacl)# permit eigrp any any
Router(config-ext-nacl)# permit tcp any any eq 179       ← BGP

Router(config)# class-map match-any ROUTING-CLASS
Router(config-cmap)# match access-group name ROUTING-PROTOCOLS

Router(config)# policy-map COPP-POLICY
Router(config-pmap)# class ROUTING-CLASS
Router(config-pmap-c)# police rate 128000 bps conform-action transmit exceed-action drop

Router(config-pmap)# class class-default
Router(config-pmap-c)# police rate 32000 bps conform-action transmit exceed-action drop

Router(config)# control-plane
Router(config-cp)# service-policy input COPP-POLICY      ← apply to control plane

Router# show policy-map control-plane                     ← CoPP statistics
```

---

## Section 4B — uRPF (Unicast Reverse Path Forwarding)

uRPF drops packets whose source IP address does not appear in the routing table via the interface the packet arrived on. This prevents IP address spoofing.

**Strict mode:** Source IP must be reachable via the **same interface** the packet arrived on. Use on single-homed connections.

**Loose mode:** Source IP must exist **somewhere** in the routing table (any interface). Use on multi-homed connections where asymmetric routing is normal.

```
Router(config-if)# ip verify unicast source reachable-via rx         ← strict mode
Router(config-if)# ip verify unicast source reachable-via any        ← loose mode
Router(config-if)# ip verify unicast source reachable-via rx allow-default  ← allow default route match

Router# show ip interface gigabitEthernet 0/0 | include verify       ← verify uRPF is active
Router# show cef interface gigabitEthernet 0/0                        ← CEF uRPF stats
```

---

## Section 4C — FlexVPN (IKEv2-based VPN)

FlexVPN is Cisco's unified VPN framework based on IKEv2. It replaces the older DMVPN/crypto map approach with a more flexible, standards-based design. It supports spoke-to-spoke, hub-and-spoke, and remote access VPN in a single framework.

**Hub configuration:**
```
Router(config)# crypto ikev2 proposal IKEV2-PROP
Router(config-ikev2-proposal)# encryption aes-cbc-256
Router(config-ikev2-proposal)# integrity sha512
Router(config-ikev2-proposal)# group 20

Router(config)# crypto ikev2 policy IKEV2-POL
Router(config-ikev2-policy)# proposal IKEV2-PROP

Router(config)# crypto ikev2 keyring FLEXVPN-KEYS
Router(config-ikev2-keyring)# peer SPOKES
Router(config-ikev2-keyring-peer)# address 0.0.0.0 0.0.0.0           ← match any spoke IP
Router(config-ikev2-keyring-peer)# pre-shared-key MySharedKey

Router(config)# crypto ikev2 profile FLEXVPN-PROFILE
Router(config-ikev2-profile)# match identity remote address 0.0.0.0
Router(config-ikev2-profile)# authentication remote pre-share
Router(config-ikev2-profile)# authentication local pre-share
Router(config-ikev2-profile)# keyring local FLEXVPN-KEYS
Router(config-ikev2-profile)# virtual-template 1

Router(config)# interface virtual-template 1 type tunnel
Router(config-if)# ip unnumbered loopback 0
Router(config-if)# tunnel mode ipsec ipv4
Router(config-if)# tunnel protection ipsec profile FLEXVPN-IPSEC

Router# show crypto ikev2 sa                                          ← IKEv2 sessions
Router# show crypto ipsec sa                                          ← IPsec SAs
Router# show interfaces virtual-access 1                              ← per-spoke virtual interface
```

---

## Section 4D — TACACS+ Deep Configuration

```
Router(config)# aaa new-model
Router(config)# tacacs server TACACS-PRIMARY
Router(config-server-tacacs)# address ipv4 192.168.1.200
Router(config-server-tacacs)# key SecretKey
Router(config-server-tacacs)# timeout 5
Router(config-server-tacacs)# single-connection                       ← one persistent TCP conn

Router(config)# aaa authentication login MGMT-AUTH group tacacs+ local
Router(config)# aaa authorization exec MGMT-AUTHOR group tacacs+ local
Router(config)# aaa authorization commands 15 MGMT-CMD group tacacs+ local
Router(config)# aaa accounting commands 15 MGMT-ACCT start-stop group tacacs+

Router(config)# line vty 0 4
Router(config-line)# login authentication MGMT-AUTH
Router(config-line)# authorization exec MGMT-AUTHOR

Router# show tacacs
Router# debug tacacs authentication                                   ← troubleshoot auth failures
```

---

# Part 5 — Advanced Multicast

---

## Section 5A — PIM Source-Specific Multicast (SSM)

SSM eliminates the Rendezvous Point entirely. Receivers subscribe to a specific **(S, G)** pair — a specific source address AND a specific group address. The router builds a path directly from receiver to source without an RP meeting point.

```
Router(config)# ip multicast-routing
Router(config)# ip pim ssm default                                    ← SSM for 232.0.0.0/8 (default)
Router(config)# ip pim ssm range SSM-ACL                             ← custom SSM range

Router(config-if)# ip pim sparse-mode
Router# show ip mroute                                                ← (S,G) entries only in SSM
```

---

## Section 5B — Bidirectional PIM (Bidir-PIM)

Standard PIM-SM builds separate trees for each source — in a network with many sources and many receivers, this creates a massive number of (S,G) entries. Bidir-PIM builds a single **bidirectional shared tree** per group — traffic flows both toward and away from the RP on the same tree.

Best for many-to-many multicast applications (financial data feeds with many senders and many receivers).

```
Router(config)# ip pim bidir-enable

Router(config)# ip pim rp-address 192.168.1.100 bidir              ← designate RP for bidir group
Router# show ip pim rp mapping                                      ← verify bidir flag
Router# show ip mroute                                              ← (*,G) entries only (no S,G)
```

---

## Section 5C — Anycast RP with MSDP

**Anycast RP:** Multiple routers share the same RP IP address. The router closest (by IGP metric) to the receiver or source is used. Provides RP redundancy and load balancing.

**MSDP (Multicast Source Discovery Protocol):** When using multiple RPs (Anycast RP), MSDP allows them to exchange source information — so a source registering with one RP becomes known to all RPs.

```
-- Configure Anycast RP address on all RP routers --
RP1(config)# interface loopback 1
RP1(config-if)# ip address 192.168.100.1 255.255.255.255             ← anycast RP address
RP1(config-if)# ip pim sparse-mode

RP1(config)# ip msdp peer 10.0.0.2 connect-source loopback 0        ← peer with RP2
RP1(config)# ip msdp originator-id loopback 0

RP1# show ip msdp peer                                               ← MSDP peerings
RP1# show ip msdp sa-cache                                           ← source/group pairs known
```

---

## Section 5D — Multicast VPN (mVPN)

mVPN extends multicast across MPLS L3VPN. Customer multicast traffic is tunneled across the MPLS backbone using a **default MDT (Multicast Distribution Tree)** — essentially a multicast tunnel within the VPN.

```
PE(config)# vrf definition CUSTOMER-A
PE(config-vrf)# address-family ipv4
PE(config-vrf-af)# mdt default 239.1.1.1                           ← default MDT group address
PE(config-vrf-af)# mdt data 239.2.1.0 0.0.0.255 threshold 1       ← data MDT for high-rate sources

PE(config)# ip multicast-routing vrf CUSTOMER-A
PE(config-if)# ip pim sparse-mode                                   ← enable on VRF interface

PE# show ip pim vrf CUSTOMER-A mdt bgp                              ← MDT BGP state
PE# show ip mroute vrf CUSTOMER-A                                   ← customer multicast table
```

---

# Part 6 — Network Automation at CCIE Level

---

## Section 6A — Model-Driven Telemetry (MDT)

Traditional monitoring polls devices every 5 minutes (SNMP). **Model-driven telemetry** pushes data to a collector as often as every second — enabling real-time network visibility.

**Transport options:**
- **gRPC** — binary, efficient, most common. Port 57344 by default.
- **gNMI** — gRPC-based Network Management Interface
- **NETCONF** — XML over SSH

**Encoding options:**
- **GPB (Google Protocol Buffers)** — compact binary format
- **JSON** — human readable

```
Router(config)# telemetry ietf subscription 1
Router(config-mdt-subs)# encoding encode-kvgpb                     ← key-value GPB encoding
Router(config-mdt-subs)# filter xpath /interfaces/interface/statistics
Router(config-mdt-subs)# receiver ip address 192.168.1.200 57344 protocol grpc-tcp
Router(config-mdt-subs)# stream yang-push
Router(config-mdt-subs)# update-policy periodic 1000               ← push every 1000ms (1 second)

Router# show telemetry ietf subscription all
Router# show telemetry ietf subscription 1 detail
Router# show telemetry internal connection
```

---

## Section 6B — pyATS and Genie

**pyATS (Python Automated Test Systems)** is Cisco's Python-based testing framework for network automation. **Genie** is the library on top of pyATS that provides parsers, models, and APIs for network devices.

**Key capabilities:**
- Connect to devices via SSH, Telnet, or REST
- Run show commands and parse the output into structured Python objects
- Compare snapshots before and after a change to detect differences
- Write test cases that automatically verify network state

```python
from genie.testbed import load
from genie.libs.parser.iosxe.show_interfaces import ShowInterfaces

# Load testbed (device connection info)
testbed = load("testbed.yaml")
device = testbed.devices["R1"]
device.connect()

# Parse show interfaces output into structured dict
interfaces = device.parse("show interfaces")
print(interfaces["GigabitEthernet0/0"]["oper_status"])  # 'up'

# Take snapshot before change
pre_snapshot = device.parse("show ip route")

# ... make a change ...

# Take snapshot after change
post_snapshot = device.parse("show ip route")

# Compare
from genie.utils.diff import Diff
diff = Diff(pre_snapshot, post_snapshot)
diff.findDiff()
print(diff)
```

**Testbed YAML (device inventory):**
```yaml
testbed:
  name: lab

devices:
  R1:
    type: router
    os: iosxe
    connections:
      defaults:
        class: unicon.Unicon
      ssh:
        protocol: ssh
        ip: 192.168.1.1
        port: 22
    credentials:
      default:
        username: admin
        password: cisco
```

---

## Section 6C — NETCONF Operations (Full)

NETCONF uses XML-encoded RPCs (Remote Procedure Calls) over SSH to read and write device configuration and state.

**NETCONF datastores:**
- `<running>` — current active configuration
- `<startup>` — config loaded on boot
- `<candidate>` — staging area — make changes here, then commit to running (not all devices support this)

**Core NETCONF operations:**
| Operation | Purpose |
|---|---|
| `<get>` | Retrieve running config and state data |
| `<get-config>` | Retrieve configuration only |
| `<edit-config>` | Modify configuration |
| `<copy-config>` | Copy one datastore to another |
| `<delete-config>` | Delete a datastore |
| `<commit>` | Apply candidate config to running |
| `<lock>` / `<unlock>` | Prevent other sessions from modifying config |
| `<close-session>` | Gracefully end session |

**Python ncclient example:**
```python
from ncclient import manager

with manager.connect(
    host="192.168.1.1",
    port=830,
    username="admin",
    password="cisco",
    hostkey_verify=False
) as m:

    # Get running config
    config = m.get_config(source="running")
    print(config.xml)

    # Edit config — change hostname
    edit_payload = """
    <config>
      <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
        <hostname>NEW-HOSTNAME</hostname>
      </native>
    </config>
    """
    m.edit_config(target="running", config=edit_payload)
```

---

## Section 6D — RESTCONF Operations (Full)

RESTCONF uses HTTP methods against YANG-modeled data at structured URLs.

**Base URL structure:**
```
https://<device>/restconf/data/<yang-module>:<container>/<leaf>
```

**Get interface status (Python requests):**
```python
import requests
import json

headers = {
    "Accept": "application/yang-data+json",
    "Content-Type": "application/yang-data+json"
}

# Get all interfaces
r = requests.get(
    "https://192.168.1.1/restconf/data/ietf-interfaces:interfaces",
    headers=headers,
    auth=("admin", "cisco"),
    verify=False
)
print(json.dumps(r.json(), indent=2))

# Configure an interface (PUT = replace)
payload = {
    "ietf-interfaces:interface": {
        "name": "GigabitEthernet1",
        "description": "Configured via RESTCONF",
        "type": "iana-if-type:ethernetCsmacd",
        "enabled": True,
        "ietf-ip:ipv4": {
            "address": [{
                "ip": "192.168.1.1",
                "prefix-length": 24
            }]
        }
    }
}
r = requests.put(
    "https://192.168.1.1/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet1",
    headers=headers,
    auth=("admin", "cisco"),
    json=payload,
    verify=False
)
print(r.status_code)  # 204 = success, no content
```

---

## Section 6E — SD-WAN Deep Dive (Cisco Viptela)

### SD-WAN Data Plane — IPsec Tunnels

Every vEdge/cEdge router builds IPsec tunnels to all other routers in the fabric. The overlay is a full mesh of encrypted tunnels. Each tunnel has a **color** (transport identifier — mpls, biz-internet, lte).

**OMP (Overlay Management Protocol):**
OMP runs between vEdges and vSmarts (like BGP in the SD-WAN fabric). It distributes:
- Routes (prefixes from each site)
- Service information (which services are available at each site)
- Policy information (from vManage via vSmart)

```
-- Verify OMP on a vEdge/cEdge --
Router# show sdwan omp routes                                        ← routes in OMP table
Router# show sdwan omp peers                                         ← OMP peers (vSmarts)
Router# show sdwan bfd sessions                                      ← BFD status per tunnel
Router# show sdwan tunnel statistics                                 ← tunnel health metrics
Router# show sdwan policy from-vsmart                                ← policies pushed from vSmart
```

---

### SD-WAN Application-Aware Routing

Application-aware routing measures path quality (latency, jitter, packet loss) using BFD probes on each tunnel and routes application traffic to the best performing path.

```
-- Policy: send voice over MPLS if loss < 1%, else biz-internet --
vManage → Policies → Application-Aware Routing Policy:
  Match: App = Microsoft Teams
  Action:
    SLA Class: loss < 1%, latency < 150ms, jitter < 30ms
    Preferred Color: mpls
    Fallback: biz-internet
```

**Troubleshoot app-aware routing:**
```
Router# show sdwan app-route statistics
Router# show sdwan app-route sla-class
```

---

# Part 7 — Advanced IPv6 and SRv6

---

## Section 7A — SRv6 (Segment Routing over IPv6)

SRv6 uses IPv6 addresses as segment identifiers instead of MPLS labels. The source router inserts a **Segment Routing Header (SRH)** into the IPv6 packet listing the sequence of segment IDs (IPv6 addresses) to visit.

**Advantages over SR-MPLS:**
- No MPLS label stack needed — works with native IPv6 forwarding
- Each SID is a full IPv6 address — globally routable and meaningful
- Simpler integration with IPv6-native networks
- Supports both traffic engineering and VPN services

**SRv6 Locator:** A prefix (e.g., `2001:db8:1::/48`) assigned to a router. SIDs are derived from this locator.

**SRv6 functions (endpoint behaviors):**
| Function | Behavior |
|---|---|
| `End` | Forward to next segment (node SID) |
| `End.X` | Forward to specific neighbor (adjacency SID) |
| `End.DT4` | Decapsulate and do IPv4 VRF table lookup (L3VPN) |
| `End.DT6` | Decapsulate and do IPv6 VRF table lookup |
| `End.DX4` | Decapsulate and forward to specific IPv4 next-hop |

```
Router(config)# segment-routing srv6
Router(config-srv6)# locators
Router(config-srv6-locators)# locator MAIN
Router(config-srv6-locators-locator)# prefix 2001:db8:1::/48

Router(config)# router ospf 1
Router(config-router)# segment-routing srv6
Router(config-router)# segment-routing srv6 locator MAIN

Router# show segment-routing srv6 sid                               ← assigned SIDs
Router# show segment-routing srv6 locator                           ← locator info
```

---

# Part 8 — Advanced Troubleshooting Methodology

---

## Section 8A — Structured Troubleshooting at CCIE Level

In the CCIE lab, troubleshooting is a timed event. 10 faults in a live network. Each fault is worth points. You cannot brute-force — you must be systematic.

### The Six-Step Methodology

```
1. DEFINE THE PROBLEM
   - What exactly is broken? (not "routing doesn't work" — be specific)
   - Which devices are affected?
   - What is the expected behavior vs actual behavior?

2. GATHER INFORMATION
   - show commands relevant to the layer where the fault likely is
   - Collect from both sides of the communication path
   - Check control plane (routing) AND data plane (forwarding) separately

3. ANALYZE THE INFORMATION
   - What do the show outputs tell you?
   - Is the control plane correct? (routing tables, neighbor states)
   - Is the data plane correct? (CEF, label forwarding)
   - Is there a discrepancy between the two?

4. ELIMINATE POSSIBLE CAUSES
   - Eliminate layer by layer, bottom-up
   - Use divide-and-conquer for large topologies (test midpoint first)

5. PROPOSE AND IMPLEMENT A HYPOTHESIS
   - ONE change at a time
   - Document what you changed

6. VERIFY THE SOLUTION
   - Does the original symptom go away?
   - Did your change break anything else?
   - Verify at both the symptom level AND the root cause level
```

---

### Control Plane vs Data Plane Troubleshooting

**Common CCIE lab trap:** The routing table shows the correct route but traffic is still not forwarding.

Reason: **CEF (Cisco Express Forwarding)** builds its own forwarding table (FIB) from the routing table. If CEF and the routing table are out of sync, traffic is dropped even though the route exists.

```
Router# show ip route 192.168.2.0                                   ← routing table (control plane)
Router# show ip cef 192.168.2.0                                     ← CEF/FIB (data plane)
Router# show ip cef 192.168.2.0 detail                              ← adjacency detail
Router# show adjacency detail                                        ← Layer 2 rewrite info
```

**If route is in routing table but NOT in CEF:**
```
Router# clear ip route *                                            ← rebuild routing table
Router# clear ip cef                                                ← rebuild CEF (use carefully)
```

---

### Packet Capture and Debugging

**Embedded Packet Capture (EPC):** Capture packets on a router interface without external tools:
```
Router# monitor capture CAP interface gigabitEthernet 0/0 both     ← capture in and out
Router# monitor capture CAP match any                              ← capture all packets
Router# monitor capture CAP start
Router# monitor capture CAP stop
Router# monitor capture CAP export tftp://192.168.1.100/capture.pcap
Router# show monitor capture CAP buffer brief                      ← quick summary
```

**Conditional debugging (debug only specific traffic — not all traffic):**
```
Router# debug ip packet detail                                     ← WARNING: heavy CPU
Router# debug ip packet 192.168.1.10                              ← only debug this IP
Router# undebug all                                               ← always clean up after debugging
```

**SPAN (Switched Port Analyzer):** Mirror switch port traffic to an analysis port:
```
Switch(config)# monitor session 1 source interface fa0/1 both     ← source port
Switch(config)# monitor session 1 destination interface fa0/24    ← connect Wireshark here
Switch# show monitor session 1
```

**RSPAN (Remote SPAN):** Mirror traffic across multiple switches using a VLAN:
```
Switch1(config)# vlan 999
Switch1(config-vlan)# remote-span
Switch1(config)# monitor session 1 source interface fa0/1 both
Switch1(config)# monitor session 1 destination remote vlan 999

Switch2(config)# monitor session 1 source remote vlan 999
Switch2(config)# monitor session 1 destination interface fa0/24
```

---

## Section 8B — Useful Diagnostic Commands for the Lab

```
-- General routing/forwarding --
show ip route                              ← routing table
show ip cef                                ← CEF FIB
show ip cef <prefix> detail                ← adjacency for specific prefix
show ip protocols                          ← all routing protocols running
show ip interface brief                    ← interface states
show interfaces <int> counters             ← error counters
show interfaces <int>                      ← full interface detail

-- OSPF --
show ip ospf                               ← OSPF process info
show ip ospf neighbor detail               ← neighbor states and details
show ip ospf database                      ← LSDB
show ip ospf database summary              ← LSDB summary by LSA type
show ip ospf interface <int>               ← OSPF on specific interface
show ip ospf virtual-links                 ← virtual link status

-- BGP --
show bgp summary                           ← all neighbors, state, prefix count
show bgp ipv4 unicast <prefix>             ← full path detail for one prefix
show bgp regexp ^$                         ← locally originated routes
show bgp neighbors <IP> advertised-routes  ← what we send to this peer
show bgp neighbors <IP> received-routes    ← what we receive from this peer
show bgp neighbors <IP> routes             ← routes we actually use from this peer

-- MPLS --
show mpls ldp neighbor                     ← LDP sessions
show mpls ldp bindings                     ← label bindings
show mpls forwarding-table                 ← LFIB
show mpls ldp discovery                    ← LDP hello discovery

-- VRF --
show vrf                                   ← list VRFs
show ip route vrf <name>                   ← VRF routing table
show bgp vpnv4 unicast all                 ← all VPN routes
ping vrf <name> <IP>                       ← ping within VRF
traceroute vrf <name> <IP>                 ← traceroute within VRF

-- MPLS L3VPN --
show bgp vpnv4 unicast rd <RD>             ← routes for specific RD
show mpls forwarding-table vrf <name>      ← label forwarding in VRF

-- Multicast --
show ip mroute                             ← multicast routing table
show ip pim neighbor                       ← PIM neighbors
show ip pim rp mapping                     ← RP for each group
show ip igmp groups                        ← IGMP group memberships
show ip mroute count                       ← traffic statistics per group

-- QoS --
show policy-map interface <int>            ← QoS stats per class
show policy-map interface <int> output     ← outbound QoS detail
show class-map                             ← class map definitions
show mls qos interface <int>               ← switch QoS trust/marking

-- Security --
show policy-map control-plane              ← CoPP statistics
show ip verify interface                   ← uRPF status
show crypto isakmp sa                      ← IKE Phase 1
show crypto ipsec sa                       ← IKE Phase 2 and counters
show crypto session                        ← active VPN sessions

-- Automation/Telemetry --
show telemetry ietf subscription all       ← MDT subscriptions
show netconf-yang sessions                 ← NETCONF sessions
show restconf-yang statistics              ← RESTCONF activity

-- Packet capture --
monitor capture <name> start/stop
show monitor capture <name> buffer brief
monitor capture <name> export tftp://<IP>/<file>

-- BFD --
show bfd neighbors                         ← BFD sessions and state
show bfd neighbors details                 ← interval timers, counters

-- SD-WAN --
show sdwan omp routes
show sdwan bfd sessions
show sdwan tunnel statistics
show sdwan policy from-vsmart
show sdwan app-route statistics
```

---

## The CCIE Mindset

> **Verify at every layer.** A working routing table with a broken data plane is a failed network. Always check CEF alongside show ip route.

> **One change at a time.** Changing three things simultaneously makes it impossible to know which one fixed (or broke) something.

> **Control plane first, data plane second.** If routing neighbors aren't up, there's nothing to forward. Fix the neighbor before chasing traffic.

> **Read the whole topology before touching anything.** In the CCIE lab, the most expensive mistake is fixing a symptom in one place and breaking three other things you didn't know were connected.

> **Time management is a skill.** An 8-hour lab with 10 faults means roughly 48 minutes per fault. Know when to skip a fault and come back to it.

> **Understand the technology, not just the commands.** You can't troubleshoot what you don't understand. Every command output tells a story — read it, don't just scan it.
