# Advanced CCNP Enterprise — Complete Study Guide (Logical Order)

> **Series:** CCNP Enterprise Lab Series — File 2 of 3
>
> **Prerequisites:** `basic-ccnp-enterprise.md` — ENCOR exam structure, OSI at CCNP depth,
> multi-area OSPF, EIGRP, RSTP, EtherChannel. Everything there is assumed knowledge here.
>
> **Continuation:** `top-level-ccnp-enterprise.md` — SD-WAN, automation, multicast, IPv6
> advanced, full capstone lab.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNP lesson:

Before typing a command, always ask yourself:

1. What mode am I currently in?
2. Is this command valid in that mode?
3. Which OSI layer does this feature operate at, and what must already be working below it?

---

## Where This File Sits in the Study Path

```
basic-ccnp-enterprise.md        → switching, multi-area OSPF, EIGRP
advanced-ccnp-enterprise.md     ← YOU ARE HERE
  ↓
top-level-ccnp-enterprise.md    → SD-WAN, automation, multicast, full capstone
```

---

## OSI Layer Map — Advanced CCNP Enterprise Features

> Every major feature in this file is mapped to the OSI layer where it operates. When a
> feature breaks, start troubleshooting at that layer's prerequisites.

| OSI Layer | Feature in this file | Attack / Failure at this layer | CCNP Control | Verification |
|---|---|---|---|---|
| L1 | 802.11ax RF (OFDMA, BSS coloring) | RF interference, hidden-node | Channel planning, Tx power tuning | WLC RF heatmap, `show ap dot11 24ghz summary` |
| L2 | CAPWAP (AP-WLC tunnel) | Rogue AP, CAPWAP flood | SSID isolation, WLC AP policies | `show capwap client rcb` |
| L2/L3 | CoS/DSCP marking | Mis-marked traffic bypasses QoS | `class-map` with `match dscp` or `match cos` | `show policy-map interface` |
| L3 | BGP (eBGP/iBGP) | BGP prefix hijack, route leak | Prefix-lists, route-maps, RPKI concept | `show bgp summary`, `show ip bgp` |
| L3 | FHRP (HSRP/VRRP/GLBP) | Default gateway spoofing | HSRP authentication, preempt tracking | `show standby brief`, `show vrrp brief` |
| L3 | VRF-Lite | Route leakage between tenants | Separate VRFs, RT/RD planning | `show ip vrf`, `show ip route vrf NAME` |
| L1/L2 | QoS queuing (CBWFQ/LLQ) | Voice jitter, data congestion | LLQ strict priority queue | `show policy-map interface` |
| L4 | QoS policing / shaping | Burst traffic from one flow | Policing (drop) or shaping (buffer) | `show policy-map interface` |
| L7 | NBAR2 application recognition | Unknown app mis-routed | NBAR2 classification in class-map | `show ip nbar protocol-discovery` |

---

## Part 1 — BGP Fundamentals

### Section 1A — Why BGP

OSPF and EIGRP are Interior Gateway Protocols (IGPs) — they distribute routing information
within a single Autonomous System (AS). BGP (Border Gateway Protocol) is the Exterior Gateway
Protocol that connects different ASes — it is the routing protocol of the internet.

**OSI Layer:** BGP operates at **Layer 3**, but it uses a TCP session (port 179) at **Layer 4**
to establish and maintain peer relationships. If TCP 179 is blocked by an ACL or firewall,
BGP will never form a neighbor relationship — the first troubleshooting step is always L3/L4.

| Attribute | eBGP (External BGP) | iBGP (Internal BGP) |
|---|---|---|
| Peers | Different ASes | Same AS |
| TTL on BGP packets | 1 (adjacent peers by default) | 255 |
| Next-hop behavior | Next-hop = sending router's interface | Next-hop unchanged (must be reachable via IGP) |
| AD (Administrative Distance) | 20 | 200 |
| Loop prevention | AS-path attribute | Split horizon (iBGP routes not re-advertised to other iBGP peers by default) |
| Full mesh required? | No | Yes (unless route reflectors used) |

---

### Section 1B — BGP Path Selection (Decision Process)

When BGP has multiple paths to a destination, it selects one best path using this ordered
attribute list. Memorize the order — exam questions ask which attribute wins.

| Step | Attribute | Prefer | Notes |
|---|---|---|---|
| 1 | Weight | Highest | Cisco proprietary; local to router; not advertised |
| 2 | Local Preference | Highest | Exchanged within iBGP; influences eBGP exit point |
| 3 | Locally originated | Locally originated routes preferred | `network` command > redistributed |
| 4 | AS-path length | Shortest | Fewer ASes in the path = preferred |
| 5 | Origin | IGP (i) > EGP (e) > Incomplete (?) | Rarely the deciding factor |
| 6 | MED (Multi-Exit Discriminator) | Lowest | Suggests preferred entry into an AS; honored by adjacent AS |
| 7 | eBGP vs iBGP | eBGP preferred | External routes beat internal routes |
| 8 | IGP metric to next-hop | Lowest | Shortest IGP path to reach the BGP next-hop |
| 9 | Oldest eBGP route | Older | Stability preference; rarely decisive |
| 10 | BGP Router ID | Lowest | Tiebreaker — lowest RID wins |
| 11 | Cluster list / neighbor ID | Lowest | Used in route-reflector topologies |

> **Memory aid (We Love Oranges As Oranges Make Our Nights Bright):** Weight, Local-pref,
> Originated-locally, AS-path, Origin, MED, iBGP/eBGP, Next-hop IGP metric, Best-route-age
> (oldest), BGP-ID.

---

### Section 1C — BGP Configuration

**Basic eBGP peering:**

```
! R1 in AS 65001 — peering with R2 in AS 65002
R1(config)# router bgp 65001                             ! start BGP process for AS 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 10.0.12.2 remote-as 65002   ! R2's interface IP, different AS = eBGP
R1(config-router)# network 192.168.1.0 mask 255.255.255.0  ! advertise this network
R1(config-router)# no auto-summary                       ! required for classless prefixes
```

**Basic iBGP peering between R2 and R3 (same AS 65002):**

```
R2(config)# router bgp 65002
R2(config-router)# bgp router-id 2.2.2.2
R2(config-router)# neighbor 10.0.12.1 remote-as 65001   ! eBGP peer (R1)
R2(config-router)# neighbor 3.3.3.3 remote-as 65002     ! iBGP peer (R3) — same AS
R2(config-router)# neighbor 3.3.3.3 update-source loopback 0  ! use loopback as source — stable
```

> **iBGP next-hop problem:** by default, iBGP does not change the next-hop attribute for
> routes received from eBGP. If R2 receives a prefix from R1 (eBGP) and advertises it to R3
> (iBGP), R3 sees R1's interface as next-hop. R3 must be able to reach that IP via the IGP.
> Fix with `neighbor X.X.X.X next-hop-self` on R2 — sets R2's own IP as next-hop for iBGP peers.

```
R2(config-router)# neighbor 3.3.3.3 next-hop-self       ! R3 uses R2 as next-hop — simpler
```

---

### Section 1D — Route Reflectors

iBGP requires a full mesh — every iBGP router must peer with every other. With N routers,
that is N×(N-1)/2 sessions. For 50 routers that is 1225 sessions. Route Reflectors (RR) solve
this: clients send routes to the RR, and the RR re-advertises (reflects) them to all other clients.

```
! On the Route Reflector (R2)
R2(config)# router bgp 65002
R2(config-router)# neighbor 3.3.3.3 route-reflector-client   ! make R3 a client
R2(config-router)# neighbor 4.4.4.4 route-reflector-client   ! make R4 a client
```

Non-client iBGP peers still need full mesh between themselves (or another RR tier).

---

### Section 1E — Prefix Filtering and Route-Maps

**Prefix-list (more precise than ACLs for BGP filtering):**

```
! Allow only 192.168.0.0/16 and more specific, deny everything else
R1(config)# ip prefix-list ALLOW-192 seq 10 permit 192.168.0.0/16 le 24
!                                                                  ^^^^
!                                                     le 24 = /16 through /24 all allowed

R1(config)# router bgp 65001
R1(config-router)# neighbor 10.0.12.2 prefix-list ALLOW-192 out   ! apply outbound to R2
```

**Route-map for attribute manipulation:**

```
! Set local-preference high for routes from a preferred upstream
R1(config)# route-map SET-LOCALPREF permit 10
R1(config-route-map)# match ip address prefix-list ALLOW-192
R1(config-route-map)# set local-preference 200                     ! higher than default 100
R1(config-route-map)# exit

R1(config)# router bgp 65001
R1(config-router)# neighbor 10.0.12.2 route-map SET-LOCALPREF in  ! apply inbound
```

---

## Part 2 — Redistribution

### Section 2A — Why Redistribution and Its Risks

Redistribution injects routes from one routing domain into another. Common scenarios:
- Merging two companies with different IGPs (OSPF into EIGRP)
- Connecting a branch OSPF domain to a BGP-speaking WAN
- Advertising connected routes into an IGP from an ASBR

**The risk:** redistribution can create routing loops when two domains are mutually redistributing.
Packet A enters OSPF, is redistributed into EIGRP, and then redistributed back into OSPF as an
external route — a feedback loop. The mitigation is route tags.

---

### Section 2B — OSPF into BGP (and vice versa)

```
! Redistribute OSPF routes into BGP
R2(config)# router bgp 65002
R2(config-router)# redistribute ospf 1 metric 100 route-map FILTER-OSPF-TO-BGP
!                  ^^^^^^^^^^^ source protocol  metric sets the MED

! Redistribute BGP into OSPF
R2(config)# router ospf 1
R2(config-router)# redistribute bgp 65002 subnets route-map FILTER-BGP-TO-OSPF
!                                         ^^^^^^^ OSPF requires 'subnets' to redistribute
!                                                 classless prefixes (without it, only classful)
```

**Route tags to prevent feedback loops:**

```
! Tag routes entering OSPF from BGP with tag 100
R2(config)# route-map FILTER-BGP-TO-OSPF permit 10
R2(config-route-map)# set tag 100
R2(config-route-map)# exit

! On the other ASBR — deny any routes already tagged 100 (they came from BGP)
R3(config)# route-map FILTER-OSPF-TO-BGP deny 10
R3(config-route-map)# match tag 100                   ! block routes that originated from BGP
R3(config-route-map)# exit
R3(config)# route-map FILTER-OSPF-TO-BGP permit 20   ! allow everything else
```

---

## Part 3 — QoS Deep Dive

### Section 3A — Why QoS

A network link carries many traffic types: voice calls, video conferences, file transfers, and
background backups. Without QoS, all traffic competes equally. A 10 MB file transfer can delay
voice packets enough to make a call unintelligible. QoS tools classify, mark, and queue traffic
so that sensitive flows always get resources ahead of bulk data.

**OSI Layers:** QoS marking operates at **L2** (CoS in the 802.1Q header) and **L3** (DSCP in
the IP header). QoS queuing and scheduling operate at **L1/L2** — it determines in what order
bits leave the physical interface.

---

### Section 3B — DSCP and CoS Marking Table

| Traffic Type | DSCP Name | DSCP Value | CoS Value | PHB Class |
|---|---|---|---|---|
| Voice (RTP) | EF (Expedited Forwarding) | 46 (101110) | 5 | Strict Priority |
| Video Conferencing | CS4 / AF41 | 32 / 34 | 4 | Assured Forwarding |
| Call Signaling (SIP/H.323) | CS3 | 24 | 3 | Critical |
| Business Critical Apps | AF31/AF32/AF33 | 26/28/30 | 3 | Assured Forwarding |
| Standard Enterprise Data | AF21 | 18 | 2 | Assured Forwarding |
| Best Effort (default) | BE (Default) | 0 | 0 | Best Effort |
| Scavenger (P2P, backup) | CS1 | 8 | 1 | Less than Best Effort |
| Network Control (routing) | CS6 | 48 | 6 | Network Control |

> **Why mark at the edge?** DSCP and CoS values should be set at the trust boundary — the first
> switch/router port where you can verify the traffic source. Internal traffic inherits these
> marks; devices outside the trust boundary (user PCs) have their marks overwritten by the
> network.

---

### Section 3C — MQC (Modular QoS CLI) Structure

MQC uses three building blocks, always in this order:

```
class-map  → classify traffic (match conditions)
     ↓
policy-map → define actions (mark, police, shape, queue)
     ↓
service-policy → apply the policy to an interface (direction: in or out)
```

**Step 1 — Class maps (what to classify):**

```
! Classify voice by DSCP EF
R1(config)# class-map match-all VOICE
R1(config-cmap)# match dscp ef                           ! match RTP voice traffic marked EF
R1(config-cmap)# exit

! Classify video by DSCP AF41
R1(config)# class-map match-all VIDEO
R1(config-cmap)# match dscp af41
R1(config-cmap)# exit

! Classify call signaling
R1(config)# class-map match-all SIGNALING
R1(config-cmap)# match dscp cs3
R1(config-cmap)# exit
```

**Step 2 — Policy map (what to do with each class):**

```
R1(config)# policy-map WAN-QoS-OUT
R1(config-pmap)# class VOICE
R1(config-pmap-c)#  priority percent 20                  ! LLQ strict-priority, 20% bandwidth
R1(config-pmap-c)#  exit
R1(config-pmap)# class VIDEO
R1(config-pmap-c)#  bandwidth percent 30                 ! CBWFQ — guaranteed 30%
R1(config-pmap-c)#  exit
R1(config-pmap)# class SIGNALING
R1(config-pmap-c)#  bandwidth percent 5
R1(config-pmap-c)#  exit
R1(config-pmap)# class class-default                     ! everything not matched above
R1(config-pmap-c)#  fair-queue                           ! WRED/WFQ for remaining traffic
R1(config-pmap-c)#  exit
```

> **LLQ (Low-Latency Queuing):** `priority` creates a strict-priority queue. Voice packets
> in that queue are always served first, before any other class. This eliminates jitter for
> voice. The `percent` form is preferred over absolute `kbps` because it adapts to link speed.

**Step 3 — Apply to interface:**

```
R1(config)# interface serial 0/0/0                       ! typically applied to WAN uplinks
R1(config-if)# service-policy output WAN-QoS-OUT         ! outbound — controls what leaves
```

---

### Section 3D — Policing vs Shaping

| Feature | Policing | Shaping |
|---|---|---|
| What it does | Drops or re-marks traffic that exceeds the rate | Buffers excess traffic — smooths the burst |
| Memory used | Very little | Requires a buffer (memory) for delayed packets |
| Latency introduced | None (drop) | Yes — buffered traffic waits |
| Use case | Service provider edge — enforce SLA | Customer edge — smooth traffic to match SLA |
| Burst handling | Exceeds rate? Drop or re-mark (CIR + Bc) | Exceeds rate? Hold in queue until rate allows |

```
! Policing — drop traffic above 2 Mbps on the WAN interface
R1(config)# policy-map POLICE-WAN
R1(config-pmap)# class class-default
R1(config-pmap-c)#  police rate 2000000 bps
R1(config-pmap-c)#    conform-action transmit
R1(config-pmap-c)#    exceed-action drop
R1(config-pmap-c)#  exit

! Shaping — buffer traffic above 1 Mbps
R1(config)# policy-map SHAPE-WAN
R1(config-pmap)# class class-default
R1(config-pmap-c)#  shape average 1000000              ! shape to 1 Mbps average
R1(config-pmap-c)#  exit
```

---

### Section 3E — WRED (Weighted Random Early Detection)

WRED drops packets probabilistically before the queue fills, favoring higher-DSCP traffic.
Lower-priority traffic is dropped first during congestion, giving high-priority traffic a
queue that is never completely full.

```
R1(config)# policy-map WAN-QoS-OUT
R1(config-pmap)# class class-default
R1(config-pmap-c)#  random-detect dscp-based           ! DSCP-based WRED thresholds
```

---

### Section 3F — QoS Verification

```
R1# show policy-map interface serial 0/0/0             ! full counters per class
R1# show policy-map interface serial 0/0/0 output      ! output direction only
R1# show class-map                                     ! all class-map definitions
R1# show policy-map                                    ! all policy-map definitions
```

**Expected `show policy-map interface` output:**

```
Serial0/0/0

  Service-policy output: WAN-QoS-OUT

    Class-map: VOICE (match-all)
      5000 packets, 800000 bytes
      5 minute offered rate 10000 bps, drop rate 0 bps
      Match: dscp ef (46)
      Priority: 20% (200 kbps), burst bytes 5000
        Priority Level 1
        Queueing
          (Total Drops) 0
          (Bytes in queue) 0

    Class-map: VIDEO (match-all)
      3000 packets, 2400000 bytes
      Bandwidth 30% (300 kbps)
      (Drops) 0

    Class-map: class-default (match-any)
      10000 packets, 5000000 bytes
      (Drops) 500
```

Zero drops in VOICE confirms LLQ is protecting voice traffic. Drops in `class-default` are
expected during congestion — that is exactly what QoS is supposed to do.

---

## Part 4 — Advanced Wireless (CCNP ENCOR Scope)

### Section 4A — 802.11ax (Wi-Fi 6) Key Features

| Feature | 802.11ac (Wi-Fi 5) | 802.11ax (Wi-Fi 6) | Why it matters |
|---|---|---|---|
| Channel access | CSMA/CA — one device at a time | OFDMA — multiple clients share one channel simultaneously | High-density efficiency (stadiums, offices) |
| BSS Coloring | Not present | 1-bit spatial reuse | Adjacent APs reuse channels without interference |
| MU-MIMO | Downlink only (4×4) | Both uplink and downlink (8×8) | AP serves more clients simultaneously |
| Target Wake Time (TWT) | Not present | Present | IoT/mobile devices schedule wakeup = battery savings |
| Max throughput | ~3.5 Gbps | ~9.6 Gbps | Denser environments served |

**OSI Layer:** 802.11ax operates at **L1** (physical radio) and **L2** (MAC layer — framing,
association, CSMA/CA scheduling). CAPWAP (the tunnel from AP to WLC) wraps L2 frames inside
a UDP tunnel that travels over L3.

---

### Section 4B — 802.11 Roaming

Fast roaming is critical for voice/video — if a client must re-authenticate every time it
moves between APs, calls drop.

| Standard | Name | What it does | Benefit |
|---|---|---|---|
| 802.11r | Fast BSS Transition | Pre-authenticates to neighboring APs before roaming | Sub-50ms handoff; needed for voice |
| 802.11k | Neighbor reports | AP tells client which neighboring APs are available | Client makes informed roam decision |
| 802.11v | BSS Transition Management | AP steers clients to better APs | Reduces sticky-client problem |

The three work together: 802.11k finds the neighbor, 802.11v steers the client, 802.11r
completes the handoff without full re-authentication.

---

### Section 4C — Cisco WLC Architecture

| Component | Role | OSI relevance |
|---|---|---|
| WLC (Wireless LAN Controller) | Central management, RF management, security policy | L2-L7 management plane |
| CAPWAP | Tunnel carrying AP control traffic (UDP 5246) and data traffic (UDP 5247) | L2 overlay over L3 |
| Lightweight AP (LAP) | Provides radio coverage; forwards all traffic to WLC | L1-L2 |
| FlexConnect | AP mode where client data is locally switched at the branch, not tunneled to WLC | L2 local switching |

**Central switching (default):** all client traffic tunneled to WLC, then forwarded from there.
Good for central security inspection; adds latency for branch offices.

**FlexConnect:** client data switches locally at the AP/branch switch. Control traffic still
goes to the WLC. Appropriate for branch offices with slow WAN links.

```
! FlexConnect group configuration on WLC (CLI reference — typically done in WLC GUI)
! AP must be set to FlexConnect mode
ap-group BRANCH-FLEX
  ap-name BRANCH-AP-01
  flexconnect vlan-name CORP-VLAN 10
```

---

### Section 4D — RF Design Basics

| Concept | 2.4 GHz | 5 GHz | Notes |
|---|---|---|---|
| Non-overlapping channels | 3 (1, 6, 11) | 24+ | 5 GHz has more non-overlapping channels |
| Range | Longer | Shorter | Lower frequency = less attenuation |
| Interference | High (Bluetooth, microwaves) | Lower | 5 GHz is cleaner |
| EIRP | Regulated per region | Regulated per region | Effective isotropic radiated power |
| SNR target | > 25 dB for voice | > 25 dB for voice | SNR = signal strength - noise floor |

**Channel planning rule:** adjacent APs on the same floor should use non-overlapping channels.
In a standard three-channel 2.4 GHz plan: AP1=ch1, AP2=ch6, AP3=ch11, AP4=ch1 again. With
5 GHz, channels 36, 40, 44, 48, 149, 153, 157, 161 are commonly used (DFS channels add more
but require radar detection).

---

## Part 5 — First Hop Redundancy Protocols (FHRP)

### Section 5A — The Problem FHRPs Solve

End hosts point their default gateway to a single IP address. If that router goes down, all
hosts on the segment lose internet access — even if another router is available. FHRPs create
a **virtual IP address** that multiple routers share, with one active and one(+) standby.

**OSI Layer:** FHRPs operate at **Layer 3** — they present a virtual IP (the default gateway)
to hosts. Internally, they also use a **virtual MAC address** at Layer 2 so ARP replies point
to the correct physical router.

---

### Section 5B — FHRP Comparison Table

| Protocol | Standard | Virtual IP | Virtual MAC | Active/Standby | Load Balancing | Notes |
|---|---|---|---|---|---|---|
| HSRP v1 | Cisco proprietary | Configured manually | 0000.0c07.acXX (XX=group) | Active / Standby | Possible (multiple groups) | Most common on Cisco; two routers active/standby per group |
| HSRP v2 | Cisco proprietary | Configured manually | 0000.0c9f.fXXX | Active / Standby | Possible | Supports IPv6; more groups |
| VRRP | IEEE 802.118 | Master owns its own IP as VIP (can equal real IP) | 0000.5e00.01XX | Master / Backup | No native load balancing | Open standard; interoperable |
| GLBP | Cisco proprietary | One VIP, multiple active forwarders | Each forwarder has its own MAC | One AVG, multiple AVFs | Yes — round-robin or weighted | Only FHRP with true load balancing in one group |

---

### Section 5C — HSRP Configuration

```
! R1 — HSRP active router for VLAN 10 gateway
R1(config)# interface gigabitEthernet 0/0.10            ! subinterface for VLAN 10
R1(config-if)# encapsulation dot1q 10
R1(config-if)# ip address 192.168.10.2 255.255.255.0    ! real IP
R1(config-if)# standby version 2
R1(config-if)# standby 10 ip 192.168.10.1               ! virtual IP — this is the default GW
R1(config-if)# standby 10 priority 110                  ! higher than default 100 = active
R1(config-if)# standby 10 preempt                       ! reclaim active if recovered
R1(config-if)# standby 10 track 1 decrement 20          ! if tracked object fails, priority drops 20

! R2 — HSRP standby router for VLAN 10
R2(config)# interface gigabitEthernet 0/0.10
R2(config-if)# encapsulation dot1q 10
R2(config-if)# ip address 192.168.10.3 255.255.255.0
R2(config-if)# standby version 2
R2(config-if)# standby 10 ip 192.168.10.1               ! same virtual IP
R2(config-if)# standby 10 priority 100                  ! lower = standby
R2(config-if)# standby 10 preempt
```

**Object tracking — tie HSRP failover to upstream link health:**

```
R1(config)# track 1 interface gigabitEthernet 0/1 line-protocol  ! track the uplink interface
! If Gi0/1 goes down, priority drops by 20 (from 110 to 90), making R2 (100) the active
```

---

### Section 5D — FHRP Verification

```
R1# show standby brief                                   ! HSRP state summary per interface
R1# show standby                                         ! full HSRP detail — virtual IP, MAC, timers
R1# show vrrp brief                                      ! VRRP equivalent
R1# show glbp brief                                      ! GLBP — AVG and AVF roles
```

**Expected `show standby brief` on the active router:**

```
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gi0/0.10    10   110 P Active   local           192.168.10.3    192.168.10.1
```

`Active local` confirms R1 owns the virtual IP. `Standby 192.168.10.3` shows R2 is monitoring.

---

## Part 6 — VRF-Lite

### Section 6A — What VRF Does

A VRF (Virtual Routing and Forwarding) instance is a separate routing table on the same
physical router. Without VRFs, all interfaces share the global routing table. With VRFs, each
VRF has its own routing table, its own CEF table, and its own set of interfaces — traffic in
one VRF cannot leak into another unless explicitly permitted.

**OSI Layer:** VRF is a **Layer 3** virtualization — separate routing tables per tenant.

**Use cases:**
- Multi-tenant MPLS VPN (the full MPLS/VPN use case — beyond this file's scope)
- VRF-Lite: same feature, without MPLS, for local multi-tenant routing on a single router

---

### Section 6B — VRF-Lite Configuration

```
! Create two VRFs — one per tenant
R1(config)# ip vrf TENANT-A
R1(config-vrf)# rd 65001:10                              ! route distinguisher — unique per VRF
R1(config-vrf)# route-target export 65001:10            ! RT for MPLS VPN import/export (optional in VRF-Lite)
R1(config-vrf)# route-target import 65001:10
R1(config-vrf)# exit

R1(config)# ip vrf TENANT-B
R1(config-vrf)# rd 65001:20
R1(config-vrf)# exit

! Assign interfaces to VRFs — must be done BEFORE assigning IP addresses
! (assigning a VRF to an interface removes its IP address)
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip vrf forwarding TENANT-A              ! assign to VRF before IP
R1(config-if)# ip address 10.10.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface gigabitEthernet 0/2
R1(config-if)# ip vrf forwarding TENANT-B
R1(config-if)# ip address 10.10.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

> **Why VRF before IP?** Assigning `ip vrf forwarding` to an interface that already has an IP
> address removes that address — IOS requires the VRF assignment first.

**Run OSPF per-VRF:**

```
R1(config)# router ospf 10 vrf TENANT-A                 ! OSPF process 10 for Tenant A only
R1(config-router)# network 10.10.10.0 0.0.0.255 area 0
```

---

### Section 6C — VRF Verification

```
R1# show ip vrf                                          ! list all VRFs and their interfaces
R1# show ip route vrf TENANT-A                          ! routing table for Tenant A only
R1# ping vrf TENANT-A 10.10.10.2                        ! ping within a specific VRF
R1# show ip vrf interfaces                               ! which interfaces belong to which VRF
```

---

## Part 7 — Logical Order: BGP Deployment

A BGP deployment has strict dependencies. Violating the order creates hard-to-diagnose problems.

---

### Step 1 — Verify IGP reachability before iBGP (L3 prerequisite)

iBGP peers typically use loopback addresses — OSPF or EIGRP must be running and advertising
those loopbacks before iBGP sessions can form. If the IGP is not advertising the loopback, the
TCP 179 session cannot be established.

```
R2# show ip route 3.3.3.3                               ! R3's loopback must be in the routing table
R2# ping 3.3.3.3 source loopback 0                      ! reachability confirmed before BGP config
```

**Why first:** iBGP uses update-source loopback. If the loopback is not reachable via IGP,
the TCP session never forms — `show bgp summary` will show the neighbor stuck in `Idle` or
`Active` state.

---

### Step 2 — iBGP full mesh (or route reflectors) before eBGP peering

iBGP sessions between all internal routers must be established before advertising routes
received from an eBGP peer. Without the full mesh (or RR), routes received from the eBGP peer
will not propagate inside the AS — iBGP split-horizon prevents iBGP-learned routes from being
re-advertised to other iBGP peers.

```
! Verify all iBGP sessions are established before proceeding
R2# show bgp summary
Neighbor        V    AS MsgRcvd MsgSent  TblVer  InQ OutQ Up/Down  State/PfxRcd
3.3.3.3         4 65002      40      40       5     0    0 00:30:00        5
```

`State/PfxRcd = 5` means 5 prefixes received — iBGP is established. `Idle` or `Active` means
the TCP session is not up — go back to Step 1.

---

### Step 3 — Inbound filtering before advertising to eBGP peer

Before activating an eBGP peer session, configure inbound prefix-lists to filter what you
accept from the eBGP peer. Accepting all routes from an eBGP peer without filtering risks
accepting a route hijack (a peer advertising your own prefix back to you with a longer match).

```
! Accept only the peer's legitimate prefix block
R1(config)# ip prefix-list FROM-AS65002 seq 10 permit 10.0.2.0/24
R1(config)# ip prefix-list FROM-AS65002 seq 20 deny 0.0.0.0/0 le 32  ! deny everything else

R1(config)# router bgp 65001
R1(config-router)# neighbor 10.0.12.2 prefix-list FROM-AS65002 in
```

---

### Step 4 — eBGP peering and outbound filtering

Once inbound filtering is confirmed, activate the eBGP session and apply outbound filtering to
control what you advertise to the peer.

```
R1(config)# router bgp 65001
R1(config-router)# neighbor 10.0.12.2 remote-as 65002
R1(config-router)# network 192.168.1.0 mask 255.255.255.0
R1(config-router)# neighbor 10.0.12.2 prefix-list ADVERTISE-TO-65002 out
```

---

### Step 5 — QoS marking at ingress before queuing at egress

QoS policies are most effective when marking happens at the trust boundary (ingress, close to
the source), and queuing/scheduling happens at the congestion point (egress, the WAN uplink).
Marking at egress after the queuing decision has already been made is too late.

```
! Mark DSCP at ingress (facing internal hosts)
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# service-policy input MARK-DSCP-INGRESS     ! classify and mark inbound

! Apply queuing at egress (the WAN link)
R1(config)# interface serial 0/0/0
R1(config-if)# service-policy output WAN-QoS-OUT           ! queue/schedule outbound
```

---

## Part 8 — Hands-on Lab 3: BGP eBGP Peering in Packet Tracer

### Topology

```
[R1] AS 65001                               [R2] AS 65002
Loopback 1.1.1.1/32                        Loopback 2.2.2.2/32
Fa0/0: 10.0.12.1/30 ----eBGP link---- Fa0/0: 10.0.12.2/30
LAN: 192.168.1.0/24                        LAN: 192.168.2.0/24
```

**Goal:** R1 learns R2's LAN (192.168.2.0/24) via eBGP. R2 learns R1's LAN via eBGP.
Both prefixes appear in `show ip bgp`.

### Step-by-step IOS commands

**R1:**

```
R1> enable
R1# configure terminal
R1(config)# hostname R1
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface fastEthernet 0/1
R1(config-if)# ip address 192.168.1.1 255.255.255.0        ! R1's LAN
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 10.0.12.2 remote-as 65002      ! eBGP — R2 is in AS 65002
R1(config-router)# network 192.168.1.0 mask 255.255.255.0  ! advertise R1's LAN
R1(config-router)# no auto-summary
R1(config-router)# exit
R1(config)# end
R1# copy running-config startup-config
```

**R2:**

```
R2> enable
R2# configure terminal
R2(config)# hostname R2
R2(config)# interface loopback 0
R2(config-if)# ip address 2.2.2.2 255.255.255.255
R2(config-if)# exit
R2(config)# interface fastEthernet 0/0
R2(config-if)# ip address 10.0.12.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface fastEthernet 0/1
R2(config-if)# ip address 192.168.2.1 255.255.255.0        ! R2's LAN
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# router bgp 65002
R2(config-router)# bgp router-id 2.2.2.2
R2(config-router)# neighbor 10.0.12.1 remote-as 65001      ! eBGP — R1 is in AS 65001
R2(config-router)# network 192.168.2.0 mask 255.255.255.0  ! advertise R2's LAN
R2(config-router)# no auto-summary
R2(config-router)# exit
R2(config)# end
R2# copy running-config startup-config
```

### Verification and expected output

**On R1 — BGP summary:**

```
R1# show bgp summary

BGP router identifier 1.1.1.1, local AS number 65001
BGP table version is 3, main routing table version 3

Neighbor        V    AS MsgRcvd MsgSent  TblVer  InQ OutQ Up/Down  State/PfxRcd
10.0.12.2       4 65002       6       6       3     0    0 00:00:45        1
```

`State/PfxRcd = 1` = one prefix received from R2. `Up/Down = 00:00:45` = session has been up 45 seconds.

**On R1 — BGP table:**

```
R1# show ip bgp

BGP table version is 3, local router ID is 1.1.1.1
     Network          Next Hop        Metric LocPrf Weight Path
 *>  192.168.1.0/24   0.0.0.0              0         32768 i     ! locally originated
 *>  192.168.2.0/24   10.0.12.2            0             0 65002 i  ! learned from R2
```

`*>` = best path (selected). `i` = IGP origin (from `network` command). AS-path `65002` shows
R2's AS number — this is how BGP records the path.

**End-to-end ping:**

```
R1# ping 192.168.2.1 source fastEthernet 0/1
!!!!!
Success rate is 100 percent (5/5)
```

> **Packet Tracer caveat:** BGP convergence in PT can take 60–90 seconds after configuration.
> If `show bgp summary` shows `Idle`, wait and retry. If it shows `Active` after 2 minutes,
> check that the neighbor IP matches the actual interface IP on the other router.

---

## Part 9 — Hands-on Lab 4: QoS MQC Lab

### Goal

Classify voice (DSCP EF) and all other traffic with class-maps. Apply an LLQ policy-map to a
WAN interface. Verify with `show policy-map interface`.

### Topology

```
[PC-Voice] ---- [R1] ---- (WAN Serial 0/0/0) ---- [R2]
Voice traffic: src 192.168.1.10, marked DSCP EF
Data traffic: all other source IPs
```

### Step-by-step IOS commands

**On R1 — classify, build policy, apply:**

```
R1> enable
R1# configure terminal

! Step 1 — classify voice by DSCP EF
R1(config)# class-map match-all VOICE-CLASS
R1(config-cmap)# match dscp ef                           ! DSCP 46 = EF = voice RTP
R1(config-cmap)# exit

! Step 2 — classify all other traffic (data)
R1(config)# class-map match-any DATA-CLASS
R1(config-cmap)# match ip dscp 0 10 18 26               ! BE, CS1, AF21, AF31
R1(config-cmap)# exit

! Step 3 — build the LLQ policy
R1(config)# policy-map WAN-LLQ
R1(config-pmap)# class VOICE-CLASS
R1(config-pmap-c)#  priority percent 20                 ! strict priority queue — 20% bandwidth
R1(config-pmap-c)#  exit
R1(config-pmap)# class DATA-CLASS
R1(config-pmap-c)#  bandwidth percent 60                ! guaranteed 60% for data
R1(config-pmap-c)#  exit
R1(config-pmap)# class class-default
R1(config-pmap-c)#  fair-queue                          ! best-effort WFQ for unclassified
R1(config-pmap-c)#  exit
R1(config-pmap)# exit

! Step 4 — apply to WAN interface (outbound direction controls departing traffic)
R1(config)# interface serial 0/0/0
R1(config-if)# service-policy output WAN-LLQ
R1(config-if)# exit
R1(config)# end
```

### Verification

```
R1# show policy-map interface serial 0/0/0

Serial0/0/0

  Service-policy output: WAN-LLQ

    Class-map: VOICE-CLASS (match-all)
      (Packet counts vary by traffic)
      Match: dscp ef (46)
      Priority: 20% bandwidth (200 kbps), burst bytes 5000
        (Total Drops) 0

    Class-map: DATA-CLASS (match-any)
      Match: ip dscp 0 10 18 26
      Bandwidth 60% (600 kbps)
        (Drops) 0

    Class-map: class-default (match-any)
      Match: any
      Fair-queue
```

> **Packet Tracer caveat:** QoS `policy-map` and `class-map` are accepted on routers in PT but
> the actual queuing/priority enforcement is not fully simulated. The commands configure
> correctly and appear in `show running-config` and `show policy-map`. To observe actual traffic
> prioritization behavior, use GNS3 or CML.

---

## Part 10 — Command Quick-Reference

| Feature | Command | Mode | Purpose |
|---|---|---|---|
| BGP process | `router bgp <AS>` | Global | Start BGP for this AS |
| BGP neighbor | `neighbor X.X.X.X remote-as <AS>` | Router config | Define a BGP peer |
| BGP network | `network X.X.X.X mask Y.Y.Y.Y` | Router config | Advertise a prefix |
| BGP summary | `show bgp summary` | Exec | Peer state and prefix counts |
| BGP table | `show ip bgp` | Exec | Full BGP RIB |
| BGP prefix-list filter | `neighbor X prefix-list NAME in/out` | Router config | Filter routes |
| HSRP virtual IP | `standby N ip X.X.X.X` | Interface config | Set HSRP VIP |
| HSRP priority | `standby N priority N` | Interface config | Influence active/standby |
| HSRP preempt | `standby N preempt` | Interface config | Reclaim active on recovery |
| HSRP verify | `show standby brief` | Exec | Active/Standby state |
| VRF create | `ip vrf NAME` | Global | Create a VRF instance |
| VRF on interface | `ip vrf forwarding NAME` | Interface config | Assign interface to VRF |
| VRF routing table | `show ip route vrf NAME` | Exec | VRF-specific routes |
| QoS class-map | `class-map match-all NAME` | Global | Define traffic classification |
| QoS policy-map | `policy-map NAME` | Global | Define QoS actions |
| QoS apply | `service-policy output NAME` | Interface config | Apply QoS outbound |
| QoS verify | `show policy-map interface` | Exec | Live counters per class |

---

## Golden Rules

1. **BGP needs L3 and L4 before it can speak.** No OSPF reachability to the peer = no TCP 179 =
   no BGP. Fix the IGP before debugging BGP.

2. **iBGP split-horizon prevents route re-advertisement.** Routes learned via iBGP are not
   re-advertised to other iBGP peers by default. Use route reflectors or a full mesh.

3. **HSRP preempt is not default.** Without `preempt`, the original active router does not
   reclaim the active role after recovery — the standby stays active forever.

4. **VRF assignment removes the IP address.** Assign `ip vrf forwarding` before `ip address`
   on any interface, or the IP will be removed when the VRF is assigned.

5. **QoS marking at ingress, queuing at egress.** Mark early (trust boundary) so the mark
   is available for all queuing decisions downstream.

6. **LLQ strict priority is for voice only.** Too much traffic in the priority queue starves
   other classes — limit the LLQ to voice (DSCP EF) and keep it at 20–30% of link bandwidth.

---

> **Continue to:** `top-level-ccnp-enterprise.md` for SD-WAN architecture, network automation,
> multicast, IPv6 advanced topics, and the full CCNP Enterprise capstone lab.
