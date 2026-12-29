# Top-Level CCNP Enterprise — Complete Study Guide (Logical Order)

> **Series:** CCNP Enterprise Lab Series — File 3 of 3
>
> **Prerequisites — read these first:**
> - `basic-ccnp-enterprise.md` — ENCOR exam structure, OSI at CCNP depth, multi-area OSPF,
>   EIGRP DUAL, RSTP, EtherChannel, VTP.
> - `advanced-ccnp-enterprise.md` — BGP, redistribution, QoS MQC, 802.11ax wireless, FHRP,
>   VRF-Lite. Everything in both files is assumed baseline knowledge here.
>
> **This file covers everything not in those two docs.** Cross-references point back rather than
> repeating content.
>
> **Next level:** CCIE Enterprise Infrastructure — full lab depth, multi-vendor, complex
> multi-protocol topologies, and advanced automation beyond what this series covers.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNP lesson:

Before typing a command, always ask yourself:

1. What mode am I currently in?
2. Is this command valid in that mode?
3. Have the lower-layer dependencies (physical link, IP reachability, IGP) been satisfied first?

---

## Where This File Sits in the Study Path

```
basic-ccnp-enterprise.md        → switching, multi-area OSPF, EIGRP
advanced-ccnp-enterprise.md     → BGP, QoS, wireless, FHRP, VRF
top-level-ccnp-enterprise.md    ← YOU ARE HERE
  ↓
CCIE Enterprise Infrastructure  → full lab depth, complex automation, multi-vendor
```

---

## Full OSI Model Integration — CCNP Enterprise Consolidated Table

This table is the backbone of the entire series. For each of the 7 layers: the CCNP-level
protocol or technology, the attack or failure that targets that layer, the control or feature
that defends or optimizes it, and the verification command. Refer back to this during every lab.

| Layer | Name | CCNP Technology | Attack / Failure | Control / Feature | Verification Command |
|---|---|---|---|---|---|
| **L1** | Physical | Fiber, DWDM, 802.11ax radio, PoE 802.3bt, 10/40/100G | Physical loop, bad SFP, RF interference, PoE budget overrun | STP (loop), PortFast/BPDU Guard (rogue switch), RF channel planning (interference) | `show interfaces status`, `show power inline` |
| **L2** | Data Link | 802.1Q VLAN, 802.3ad LACP, RSTP/MST, CAPWAP tunnel, DHCP snooping, DAI | VLAN hopping, STP root attack, ARP poisoning, rogue AP, rogue DHCP | BPDU/Root Guard, DHCP snooping + DAI, 802.1X, PVLAN isolation | `show spanning-tree`, `show ip dhcp snooping binding` |
| **L3** | Network | OSPF multi-area, EIGRP DUAL, BGP, PIM sparse mode, VRF-Lite, FHRP | Route poisoning, BGP hijack, recursive loop, multicast flood | OSPF/EIGRP MD5 auth, BGP prefix-lists + route-maps, RPKI concept, PIM RP authentication | `show ip route`, `show ip ospf neighbor`, `show bgp summary` |
| **L4** | Transport | TCP 179 (BGP), UDP 5246/5247 (CAPWAP), TCP tuning, QoS DSCP ingress marking | TCP SYN flood toward BGP peer, UDP amplification, mis-marked flows | CoPP (rate-limit to CPU), DSCP trust boundary, ACL on BGP peers | `show policy-map control-plane`, `show policy-map interface` |
| **L5** | Session | IP SLA probes, BFD (sub-second failure detection), HSRP/VRRP timers | Stale HSRP active after real failure, BFD false positive | BFD tied to HSRP/OSPF tracking, `standby track` with decrement | `show ip sla statistics`, `show bfd neighbors` |
| **L6** | Presentation | TLS for RESTCONF/HTTPS, JSON/YANG data format, certificate lifecycle | Expired cert breaks RESTCONF, cleartext API | HTTPS enforcement, certificate pinning, RBAC on DNA Center | `show crypto pki certificates`, `debug ip http transactions` |
| **L7** | Application | SD-WAN OMP, DNA Center intent API, NBAR2 AVC, Python + netmiko/NAPALM, Ansible | App mis-classification, unauthorized API call, automation runaway | App-aware routing policies, RBAC tokens, change control, dry-run testing | `show sdwan omp routes`, `show ip nbar protocol-discovery` |

---

## Part 1 — SD-WAN Architecture

### Section 1A — The Four SD-WAN Planes

Cisco SD-WAN separates network functions into four components. Understanding each role is the
foundation for every other SD-WAN concept.

| Component | Full Name | Role | Plane |
|---|---|---|---|
| vManage | SD-WAN Manager | Centralized GUI and northbound REST API; configures and monitors the overlay | Management plane |
| vSmart | SD-WAN Controller | Distributes OMP routing policies and security policies to all vEdge/cEdge devices | Control plane |
| vBond | SD-WAN Validator (Orchestrator) | First point of contact for new devices joining the SD-WAN fabric; authenticates and redirects | Orchestration plane |
| vEdge / cEdge | SD-WAN Router (edge device) | Forwards data traffic; vEdge = Viptela hardware/software, cEdge = Cisco IOS XE with SD-WAN persona | Data plane |

**OSI perspective:** SD-WAN builds an overlay at **Layer 7** (OMP, policies) over a standard
IP underlay at **Layer 3**. The underlay can be MPLS, internet broadband, LTE, or any
combination — SD-WAN does not care which physical transport is used.

---

### Section 1B — Underlay vs Overlay

| | Underlay | Overlay |
|---|---|---|
| What it is | The physical transport network (internet, MPLS, LTE) | The virtual network created on top — IPsec tunnels between vEdge/cEdge devices |
| Routing protocol | Standard IGP/BGP on the physical links | OMP (Overlay Management Protocol) — SD-WAN's own routing protocol |
| Security | None by default | IPsec encryption on all overlay tunnels |
| Path selection | Based on underlay routing metrics | Based on SD-WAN application-aware policies (latency, jitter, loss, BW) |

---

### Section 1C — OMP (Overlay Management Protocol)

OMP is the SD-WAN control-plane protocol — analogous to BGP in the overlay context. It runs
between vSmart controllers and vEdge/cEdge routers over a TLS/DTLS tunnel.

**OMP route types:**
- **OMP routes:** prefixes learned from attached branch sites
- **TLOC routes:** Transport Location identifiers — the actual physical endpoints (IP + color + encapsulation) used to build tunnels
- **Service routes:** routes with associated services (firewall, IDS) chained in the path

```
! Verification on a cEdge device
Router# show sdwan omp routes                ! OMP routing table
Router# show sdwan omp tlocs                 ! TLOC entries — available transports
Router# show sdwan omp peers                 ! OMP sessions to vSmart controllers
Router# show sdwan bfd sessions              ! BFD between vEdge devices — real-time health
```

---

### Section 1D — SD-WAN Policies

| Policy Type | Where configured | What it controls | Example |
|---|---|---|---|
| Centralized policy | vManage → pushed to vSmart | Traffic engineering, topology (hub-spoke vs full-mesh) | Force all web traffic to use the internet transport |
| Localized policy | vManage → pushed directly to cEdge | QoS, ACLs on the data plane | LLQ for voice on a branch uplink |
| App-aware routing | Centralized | Route applications based on SLA (latency/jitter/loss) | Route VoIP to MPLS if internet jitter > 100ms |
| Data policy | Centralized | Traffic steering, NAT, service insertion | Redirect branch to internet traffic through central firewall |

---

### Section 1E — ZTP (Zero-Touch Provisioning)

ZTP allows a new vEdge/cEdge device to automatically join the SD-WAN fabric with no manual
IP configuration at the branch:

1. Device boots — DHCP assigns a management IP and points to the vBond orchestrator.
2. Device contacts vBond with its serial number and certificate.
3. vBond authenticates the device (certificate validation) and redirects it to vManage/vSmart.
4. vManage pushes the full configuration template.
5. Device is operational without a technician entering a single command.

---

### Section 1F — SD-WAN Security Features

| Feature | What it does | OSI Layer |
|---|---|---|
| Application-aware firewall | Stateful inspection tied to SD-WAN application policies | L4-L7 |
| URL filtering | Allow/block by URL category — integrated with Cisco Umbrella | L7 |
| IPS integration | Snort-based IPS running on cEdge — inline threat detection | L4-L7 |
| Cisco Umbrella integration | DNS-based cloud security — DNS queries from branches forwarded to Umbrella | L7 (DNS = L7) |
| IPsec overlay | All SD-WAN tunnels encrypted with AES-256-GCM | L3/L4 |

---

## Part 2 — Network Automation and Programmability

### Section 2A — Why Automation

Manual CLI configuration of hundreds of devices is slow, error-prone, and not repeatable. At
CCNP level you need to understand the programmability model that underpins DNA Center and the
tools that engineers use to automate repetitive tasks.

**OSI perspective:** Automation operates at **Layer 7** — it uses HTTP/HTTPS APIs (REST) to
interact with network devices, transmitting structured data formats (JSON, XML) over TLS.

---

### Section 2B — REST APIs

REST (Representational State Transfer) APIs are the standard interface for network automation:

| HTTP Method | CRUD Action | Network use |
|---|---|---|
| GET | Read | Retrieve interface status, routing table, device inventory |
| POST | Create | Push a new configuration, create a network object |
| PUT | Update (replace) | Replace an entire configuration object |
| PATCH | Update (partial) | Modify specific fields in a configuration |
| DELETE | Delete | Remove a configuration object |

**A REST API call has:**
- URL: `https://10.10.20.1/restconf/data/ietf-interfaces:interfaces`
- Method: GET / POST / PUT
- Headers: `Content-Type: application/yang-data+json`, `Authorization: Basic <token>`
- Body: JSON or XML payload (for POST/PUT/PATCH)

---

### Section 2C — YANG, NETCONF, RESTCONF

| Technology | Purpose | Transport | Data format |
|---|---|---|---|
| YANG | Modeling language — defines the structure of configuration and operational data | — | — |
| NETCONF | Protocol for reading and writing YANG-modeled device configurations | SSH (port 830) | XML |
| RESTCONF | HTTP-based alternative to NETCONF | HTTPS (port 443) | JSON or XML |

A YANG model is to NETCONF/RESTCONF what a database schema is to SQL — it defines what
fields exist, their types, and their valid values. Cisco publishes YANG models for IOS XE on
GitHub; DNA Center uses them internally.

```
! Enable NETCONF on IOS XE
Router(config)# netconf-yang

! Enable RESTCONF
Router(config)# restconf

! Verify
Router# show netconf-yang status
```

---

### Section 2D — Python + netmiko

netmiko is a Python library that wraps SSH connections to network devices, handling the
platform-specific prompts and login sequences automatically.

The full Python script is in Lab 6 (Part 7). The key concepts:

| Task | netmiko method |
|---|---|
| Connect to a device | `ConnectHandler(device_type, host, username, password)` |
| Send a command and get output | `net_connect.send_command('show ip interface brief')` |
| Send config commands | `net_connect.send_config_set(['interface Gi0/1', 'description LAB'])` |
| Disconnect | `net_connect.disconnect()` |

---

### Section 2E — Ansible for Network Automation

Ansible is an agentless automation framework — it connects to devices over SSH or REST and
applies desired state from YAML playbooks. No agent needs to be installed on the network device.

```yaml
# Example Ansible playbook — push a banner to multiple routers
---
- name: Configure MOTD banner on all routers
  hosts: routers
  gather_facts: no
  tasks:
    - name: Set banner motd
      cisco.ios.ios_banner:
        banner: motd
        text: |
          Authorized access only. Unauthorized use is prohibited.
        state: present
```

The `cisco.ios` collection handles IOS-specific CLI parsing. Ansible's inventory file lists
the target devices; the playbook declares the desired state.

---

### Section 2F — Cisco DNA Center

DNA Center is Cisco's intent-based networking platform. It provides:
- A single GUI for the entire campus network
- Automated device provisioning via templates
- Assurance: real-time and historical network health scores
- REST APIs for programmatic integration with ticketing systems (ServiceNow, Jira)

> At CCNP level, understand the architecture: DNA Center sits north of the network devices and
> communicates southbound via NETCONF/RESTCONF and SSH. It does not replace CLI knowledge — it
> automates what you already know how to configure manually.

---

## Part 3 — Advanced IPv6

### Section 3A — OSPFv3

OSPFv3 is OSPF adapted for IPv6. It maintains the same LSA flood model and DR/BDR election
but runs directly over IPv6 (no TCP/UDP — protocol 89, same as OSPFv2).

```
! Enable OSPFv3 on interfaces
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 1.1.1.1                       ! still a 32-bit dotted-decimal RID
R1(config-rtr)# exit

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ipv6 address 2001:db8:12::1/64
R1(config-if)# ipv6 ospf 1 area 0                        ! enable OSPFv3 on this interface
R1(config-if)# no shutdown
```

**Verification:**

```
R1# show ipv6 ospf neighbor                              ! OSPFv3 adjacencies
R1# show ipv6 route ospf                                 ! OSPFv3-learned prefixes
R1# show ipv6 ospf database                              ! OSPFv3 LSDB
```

---

### Section 3B — BGP for IPv6

IPv6 BGP uses the same BGP process (multi-protocol BGP, MP-BGP) with an `ipv6 unicast`
address family:

```
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 2001:db8:12::2 remote-as 65002
R1(config-router)# address-family ipv6 unicast
R1(config-router-af)#  neighbor 2001:db8:12::2 activate    ! activate IPv6 for this peer
R1(config-router-af)#  network 2001:db8:1::/48             ! advertise IPv6 prefix
R1(config-router-af)#  exit-address-family
```

---

### Section 3C — DHCPv6, RA/RS

| Mechanism | Layer | How it works |
|---|---|---|
| SLAAC (Stateless Address Autoconfiguration) | L3 | Host uses the Router Advertisement (RA) prefix + its own MAC (EUI-64) to self-configure an address |
| DHCPv6 Stateful | L3/L7 | DHCPv6 server assigns full IPv6 address (like DHCPv4) |
| DHCPv6 Stateless | L3/L7 | SLAAC for the address, DHCPv6 for DNS/domain info only |
| RA (Router Advertisement) | L3 | Sent by routers — carries prefix, flags (M/O bits), default gateway |
| RS (Router Solicitation) | L3 | Sent by hosts — requests an RA immediately on boot |

```
! Configure a router to send RAs with DHCPv6 managed flag (M=1 → use DHCPv6 for address)
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ipv6 address 2001:db8:1::1/64
R1(config-if)# ipv6 nd managed-config-flag              ! set M bit — use stateful DHCPv6
R1(config-if)# ipv6 nd other-config-flag                ! set O bit — use DHCPv6 for other info
```

---

### Section 3D — Dual-Stack vs Tunneling vs Translation

| Approach | What it is | Use case | Limitation |
|---|---|---|---|
| Dual-stack | Both IPv4 and IPv6 configured on every interface and device | Long-term coexistence strategy | Runs both stacks — double the complexity |
| 6to4 tunneling | IPv6 packets encapsulated in IPv4 — 2002::/16 prefix | Connecting IPv6 islands over IPv4 backbone | Deprecated — security concerns |
| ISATAP | IPv6 in IPv4 for intra-site use | Enterprise transition | Limited scope |
| NAT64 + DNS64 | Translates IPv6 client requests to IPv4 server responses | IPv6-only clients reaching IPv4-only servers | State translation adds complexity |

> The CCNP exam expects you to describe these mechanisms and their use cases. Full NAT64
> configuration is beyond the ENCOR exam scope but is relevant for CCIE.

---

## Part 4 — Multicast Fundamentals

### Section 4A — Why Multicast

Unicast sends one copy per receiver — 100 clients watching a stream means 100 copies.
Broadcast goes to everyone. Multicast sends one copy, and the network replicates only where
needed — routers duplicate the stream only on links where at least one interested receiver exists.

**OSI Layer:** Multicast group addressing is at **Layer 3** (IP 224.0.0.0/4). Group membership
is managed by IGMP at **Layer 3**. PIM (Protocol Independent Multicast) builds the distribution
tree at **Layer 3**.

---

### Section 4B — PIM Sparse Mode

Sparse mode assumes most routers do NOT want the multicast stream — it must be explicitly
requested. This is the correct model for most enterprise and WAN designs.

**Key concepts:**

| Term | Definition |
|---|---|
| RP (Rendezvous Point) | The root of the shared tree — all sources register to it; receivers join it |
| (*,G) tree | Shared tree — receiver joins the RP; source traffic flows via the RP |
| (S,G) tree | Source-specific tree — after the first packet, routers can join a direct path to the source |
| RPF (Reverse Path Forwarding) | Multicast forwards only on the interface toward the source — prevents loops |

```
! Configure PIM sparse mode
R1(config)# ip multicast-routing                        ! enable multicast forwarding globally
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip pim sparse-mode                      ! enable PIM SM on this interface

! Configure the RP (static — simplest form)
R1(config)# ip pim rp-address 10.0.0.100               ! point to the RP IP address
```

---

### Section 4C — RP Election Methods

| Method | How it works | Use case |
|---|---|---|
| Static RP | `ip pim rp-address` configured on every router | Small topologies; lab use |
| Auto-RP | Cisco-proprietary; RP candidates announce themselves via multicast 224.0.1.39/40 | Cisco-only environments |
| BSR (Bootstrap Router) | Standard (RFC 5059); elected BSR collects RP candidates and distributes the mapping | Multi-vendor or large topologies |

---

### Section 4D — IGMP

IGMP (Internet Group Management Protocol) manages group membership between hosts and the
directly connected multicast router.

| Version | Key feature |
|---|---|
| IGMPv1 | Basic join; no explicit leave — membership times out |
| IGMPv2 | Adds explicit leave — faster group departure |
| IGMPv3 | Source-specific multicast — host specifies both group and source IP |

```
! Verify IGMP membership on the router
R1# show ip igmp groups                                 ! groups with active receivers
R1# show ip igmp interface gigabitEthernet 0/0          ! IGMP version and membership details
```

---

### Section 4E — Multicast Verification

```
R1# show ip mroute                                      ! multicast routing table — (S,G) and (*,G)
R1# show ip mroute summary                              ! compact list of active multicast groups
R1# show ip pim neighbor                                ! PIM adjacencies
R1# show ip pim rp mapping                              ! RP assignments per group
R1# show ip pim interface                               ! PIM-enabled interfaces
```

**Expected `show ip mroute` output:**

```
(*,224.0.1.40), 00:10:05/00:02:55, RP 0.0.0.0, flags: DCL
  Incoming interface: Null, RPF nbr 0.0.0.0
  Outgoing interface list:
    GigabitEthernet0/0, Forward/Sparse, 00:10:05/00:02:55

(10.1.0.1,239.1.1.1), 00:00:30/00:02:30, flags: T
  Incoming interface: GigabitEthernet0/0, RPF nbr 10.0.12.2
  Outgoing interface list:
    GigabitEthernet0/1, Forward/Sparse, 00:00:30/00:02:30
```

The `(*,G)` entry is the shared tree (all sources). The `(S,G)` entry is source-specific.

---

## Part 5 — Logical Order: End-to-End Enterprise Network Build Sequence

This is the master sequence for building a complete enterprise network from scratch. Each step
depends on all the ones before it. Use this as a checklist for the capstone lab (Part 8).

---

### Step 1 — Physical and L1 foundation

```
! Confirm all physical links are up — administrative down = cabling/SFP issue
SW1# show interfaces status
! Confirm EtherChannel bundles before STP
SW1# show etherchannel summary
```

**Why first:** nothing above L1 functions without a physical link. OSPF, BGP, QoS — all
require a working physical interface. Verify L1 before any L2/L3 configuration.

---

### Step 2 — L2 switching foundation (VLANs, STP, EtherChannel)

```
! Create VLANs
SW1(config)# vlan 10
SW1(config-vlan)# name CORPORATE
SW1(config)# vlan 20
SW1(config-vlan)# name VOICE

! Set STP root
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# spanning-tree vlan 10,20 root primary

! Configure EtherChannel between distribution switches
SW1(config)# interface range fa0/23 - 24
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# switchport mode trunk
```

**Why before L3:** inter-VLAN routing depends on the VLAN existing in the CAM and STP not
blocking the uplinks. Build and verify L2 before configuring SVIs or routed interfaces.

---

### Step 3 — L3 addressing (loopbacks + physical interfaces)

```
! Configure loopbacks for stable Router IDs
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
! Configure physical interfaces
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# no shutdown
```

**Why before IGP:** an OSPF `network` statement that references an interface without an IP
address is silently ignored. All interfaces must be addressed and up before OSPF is started.

---

### Step 4 — IGP (OSPF multi-area)

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
```

Verify FULL adjacency before proceeding to BGP. BGP iBGP sessions use OSPF-learned loopback
reachability — if OSPF is not converged, iBGP cannot form.

---

### Step 5 — iBGP (after IGP is confirmed)

```
R2(config)# router bgp 65001
R2(config-router)# neighbor 3.3.3.3 remote-as 65001
R2(config-router)# neighbor 3.3.3.3 update-source loopback 0
R2(config-router)# neighbor 3.3.3.3 next-hop-self
```

---

### Step 6 — eBGP (after iBGP mesh or RR is confirmed)

```
R2(config)# router bgp 65001
R2(config-router)# neighbor 203.0.113.1 remote-as 65002   ! external peer
```

Apply inbound prefix-lists before the session is activated (see `advanced-ccnp-enterprise.md`
Part 7, Step 3).

---

### Step 7 — Redistribution (if required)

```
R2(config)# router bgp 65001
R2(config-router)# redistribute ospf 1 route-map OSPF-TO-BGP

R2(config)# router ospf 1
R2(config-router)# redistribute bgp 65001 subnets route-map BGP-TO-OSPF
```

Add route tags to prevent feedback loops before enabling mutual redistribution.

---

### Step 8 — QoS (marking at L2/L3 edge, queuing at WAN egress)

```
! Mark at ingress (access switch or edge router)
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# service-policy input MARK-DSCP

! Apply LLQ at WAN egress
R1(config)# interface serial 0/0/0
R1(config-if)# service-policy output WAN-LLQ
```

---

### Step 9 — FHRP (after inter-VLAN routing is working)

```
R1(config)# interface gigabitEthernet 0/0.10
R1(config-if)# standby version 2
R1(config-if)# standby 10 ip 192.168.10.1
R1(config-if)# standby 10 priority 110
R1(config-if)# standby 10 preempt
```

HSRP depends on the interface having an IP address (Step 3) and the VLAN being in the routing
table (Step 4). Configuring HSRP before those steps produces an HSRP group with no active router.

---

### Step 10 — SD-WAN overlay (after underlay routing is stable)

The SD-WAN overlay is built on top of a working underlay. All IGP/BGP routes must be stable
before SD-WAN tunnels are layered on. SD-WAN controllers (vManage, vSmart, vBond) must be
reachable from the cEdge devices via the underlay.

```
! On cEdge device — point to the vBond orchestrator
Router(config)# sdwan
Router(config-sdwan)# vbond <vBond-IP> port 12346
```

---

### Step 11 — Automation (after the network is fully built and stable)

Automation scripts should be tested against a known-working network. Running automation against
a network that has unresolved routing issues will create confusion about whether failures are
caused by the script or the underlying network.

```python
# Test netmiko connectivity before deploying any automation
from netmiko import ConnectHandler
device = {'device_type': 'cisco_ios', 'host': '10.0.0.1', 'username': 'admin', 'password': 'pass'}
net_connect = ConnectHandler(**device)
print(net_connect.send_command('show version'))
net_connect.disconnect()
```

---

### Step 12 — Save and document

```
R1# copy running-config startup-config
R1# show running-config                                  ! full config to document
```

---

## Part 6 — Hands-on Lab 5: SD-WAN Concept Lab (GRE + PBR Transport Simulation)

### Why GRE + PBR

Cisco SD-WAN controllers are not available in Packet Tracer. This lab simulates the core
SD-WAN concept — transport independence with application-based path selection — using tools
that work in Packet Tracer: GRE tunnels (simulating MPLS and internet transports) and
PBR (Policy-Based Routing) to steer traffic by application type.

### Topology

```
           [MPLS-SIM GRE Tunnel 0: 172.16.100.0/30]
          /                                          \
[Branch-R1]                                       [HQ-R2]
          \                                          /
           [INET-SIM GRE Tunnel 1: 172.16.200.0/30]

Branch-R1 Fa0/0: 10.1.0.1/24 (branch LAN)
HQ-R2     Fa0/0: 10.2.0.1/24 (HQ LAN)
Underlay (simulated internet): 203.0.113.0/30
```

### Step-by-step IOS commands

**Branch-R1 — underlay and two GRE tunnels:**

```
R1> enable
R1# configure terminal
R1(config)# hostname Branch-R1

! Underlay physical interface
R1(config)# interface fastEthernet 0/1
R1(config-if)# ip address 203.0.113.1 255.255.255.252   ! underlay "internet" link
R1(config-if)# no shutdown
R1(config-if)# exit

! Branch LAN
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip address 10.1.0.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

! Tunnel 0 — simulates MPLS transport (low latency, preferred for voice)
R1(config)# interface tunnel 0
R1(config-if)# ip address 172.16.100.1 255.255.255.252
R1(config-if)# tunnel source fastEthernet 0/1            ! physical underlay interface
R1(config-if)# tunnel destination 203.0.113.2            ! HQ-R2's physical IP
R1(config-if)# tunnel mode gre ip
R1(config-if)# no shutdown
R1(config-if)# exit

! Tunnel 1 — simulates internet transport (higher latency, for bulk data)
R1(config)# interface tunnel 1
R1(config-if)# ip address 172.16.200.1 255.255.255.252
R1(config-if)# tunnel source fastEthernet 0/1
R1(config-if)# tunnel destination 203.0.113.2
R1(config-if)# tunnel mode gre ip
R1(config-if)# no shutdown
R1(config-if)# exit

! Static routes over both tunnels
R1(config)# ip route 10.2.0.0 255.255.255.0 172.16.100.2  ! primary: MPLS tunnel
R1(config)# ip route 10.2.0.0 255.255.255.0 172.16.200.2 10  ! backup: internet tunnel (AD 10)

! PBR — steer voice (simulated as src 10.1.0.10) to Tunnel 0 (MPLS)
!         steer data (simulated as src 10.1.0.20) to Tunnel 1 (internet)
R1(config)# access-list 101 permit ip host 10.1.0.10 any  ! voice source
R1(config)# access-list 102 permit ip host 10.1.0.20 any  ! data source

R1(config)# route-map PBR-SD-WAN permit 10
R1(config-route-map)# match ip address 101              ! match voice
R1(config-route-map)# set ip next-hop 172.16.100.2      ! forward via MPLS tunnel
R1(config-route-map)# exit
R1(config)# route-map PBR-SD-WAN permit 20
R1(config-route-map)# match ip address 102              ! match data
R1(config-route-map)# set ip next-hop 172.16.200.2      ! forward via internet tunnel
R1(config-route-map)# exit

R1(config)# interface fastEthernet 0/0                  ! apply PBR on LAN ingress
R1(config-if)# ip policy route-map PBR-SD-WAN
R1(config-if)# exit
R1(config)# end
```

**HQ-R2 — mirror tunnel configuration:**

```
R2> enable
R2# configure terminal
R2(config)# hostname HQ-R2
R2(config)# interface fastEthernet 0/1
R2(config-if)# ip address 203.0.113.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface fastEthernet 0/0
R2(config-if)# ip address 10.2.0.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface tunnel 0
R2(config-if)# ip address 172.16.100.2 255.255.255.252
R2(config-if)# tunnel source fastEthernet 0/1
R2(config-if)# tunnel destination 203.0.113.1            ! Branch-R1's physical IP
R2(config-if)# tunnel mode gre ip
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface tunnel 1
R2(config-if)# ip address 172.16.200.2 255.255.255.252
R2(config-if)# tunnel source fastEthernet 0/1
R2(config-if)# tunnel destination 203.0.113.1
R2(config-if)# tunnel mode gre ip
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 10.1.0.0 255.255.255.0 172.16.100.1
R2(config)# end
```

### Verification

```
R1# show interface tunnel 0
Tunnel0 is up, line protocol is up
  Tunnel source 203.0.113.1 (FastEthernet0/1), destination 203.0.113.2
  Tunnel protocol/transport GRE/IP

R1# show route-map PBR-SD-WAN
route-map PBR-SD-WAN, permit, sequence 10
  Match clauses:
    ip address (access-lists): 101
  Set clauses:
    ip next-hop 172.16.100.2
  Policy routing matches: 5 packets, 500 bytes    ! increment after sending traffic

R1# debug ip policy                                ! see PBR decisions in real time
```

```
! From a PC at 10.1.0.10 (voice simulation): traffic takes Tunnel 0 (MPLS path)
Branch-PC# ping 10.2.0.1

! From a PC at 10.1.0.20 (data simulation): traffic takes Tunnel 1 (internet path)
Data-PC# ping 10.2.0.1
```

> **Packet Tracer caveat:** GRE tunnels work correctly in PT. `ip policy route-map` on an
> interface works for basic PBR. `debug ip policy` output is visible in PT's simulation mode.
> The `show route-map` policy routing match counter increments as traffic is forwarded.

---

## Part 7 — Hands-on Lab 6: Network Automation — Python + netmiko

### Goal

A Python script SSHs into a router, runs `show ip interface brief`, parses the output, and
prints interface names with their status. This demonstrates the automation workflow you would
use in a real environment to audit dozens of devices.

### IOS SSH prerequisite configuration (run on the router first)

```
! These commands must already be working before the Python script runs
Router(config)# hostname Router1
Router(config)# ip domain-name lab.local
Router(config)# crypto key generate rsa modulus 2048
Router(config)# ip ssh version 2
Router(config)# username netauto privilege 15 secret Aut0Pass!
Router(config)# line vty 0 4
Router(config-line)# transport input ssh
Router(config-line)# login local
Router(config-line)# exec-timeout 10 0
Router(config-line)# exit
Router(config)# end
Router# copy running-config startup-config
```

### Python script with line-by-line annotations

```python
#!/usr/bin/env python3
"""
Lab 6 — CCNP Enterprise Automation: SSH into a router, run 'show ip interface brief',
parse the output, and print interface status.
Requires: pip install netmiko
"""

from netmiko import ConnectHandler   # import the SSH connection class
import re                            # standard library for regex parsing

# --- Device definition dictionary ---
# device_type must match netmiko's platform naming:
#   cisco_ios = IOS/IOS-XE classic SSH
#   cisco_xe  = IOS XE (also works)
#   cisco_nxos = NX-OS
device = {
    'device_type': 'cisco_ios',
    'host': '192.168.1.1',           # IP address of the router
    'username': 'netauto',           # must match the IOS username configured above
    'password': 'Aut0Pass!',         # must match the IOS username secret
    'timeout': 30,                   # seconds before connection attempt times out
}

def get_interface_status(device_params):
    """
    Connect to a device, run 'show ip interface brief',
    and return a list of (interface, ip, status, protocol) tuples.
    """
    print(f"[*] Connecting to {device_params['host']}...")

    # Open the SSH session — ConnectHandler handles the login sequence automatically
    net_connect = ConnectHandler(**device_params)

    # Send the command — send_command() waits for the prompt before returning
    output = net_connect.send_command('show ip interface brief')

    # Always disconnect when done — leaves no dangling vty sessions on the device
    net_connect.disconnect()
    print(f"[+] Disconnected from {device_params['host']}")

    # --- Parse the output ---
    # 'show ip interface brief' output format:
    #   Interface    IP-Address  OK?  Method  Status  Protocol
    #   GigabitEthernet0/0  192.168.1.1  YES  manual  up  up
    #   GigabitEthernet0/1  unassigned   YES  unset   administratively down  down
    results = []
    for line in output.splitlines():
        # Skip the header line and blank lines
        if 'Interface' in line or not line.strip():
            continue
        # Split on whitespace — columns are space-separated in IOS output
        parts = line.split()
        if len(parts) >= 6:
            interface = parts[0]      # e.g. GigabitEthernet0/0
            ip_addr   = parts[1]      # e.g. 192.168.1.1 or unassigned
            status    = parts[4]      # up / down / administratively
            protocol  = parts[5]      # up / down
            results.append((interface, ip_addr, status, protocol))
    return results

def print_status_report(interfaces):
    """Pretty-print the interface status with color-coded indicators."""
    print("\n{'='*60}")
    print(f"{'Interface':<30} {'IP Address':<18} {'Status':<25} {'Protocol'}")
    print(f"{'─'*30} {'─'*18} {'─'*25} {'─'*8}")
    for intf, ip, status, protocol in interfaces:
        # Flag interfaces that are not fully up
        indicator = "✓" if (status == 'up' and protocol == 'up') else "✗"
        print(f"{indicator} {intf:<29} {ip:<18} {status:<25} {protocol}")
    print(f"{'='*60}\n")

if __name__ == '__main__':
    interfaces = get_interface_status(device)
    print_status_report(interfaces)
```

### Expected script output

```
[*] Connecting to 192.168.1.1...
[+] Disconnected from 192.168.1.1

============================================================
Interface                      IP Address         Status                    Protocol
────────────────────────────── ────────────────── ───────────────────────── ────────
✓ GigabitEthernet0/0           192.168.1.1        up                        up
✗ GigabitEthernet0/1           unassigned         administratively down     down
✓ Loopback0                    1.1.1.1            up                        up
============================================================
```

> **To run this script:** install Python 3.8+ and netmiko (`pip install netmiko`). The
> target router must have SSH configured as shown above. In a Packet Tracer lab, the router's
> IP must be reachable from the host running the Python script — use a PT Cloud or loopback
> adapter to bridge the PT network to your host machine.

---

## Part 8 — Hands-on Lab 7: Full CCNP Enterprise Capstone

### Topology

```
                    [Internet / eBGP peer AS 65002]
                              |
                           Fa0/1
                           [R1] AS 65001       Loopback: 1.1.1.1
                        Fa0/0 | Gi0/0
                 10.0.12.0/30 | (HSRP VIP: 192.168.10.1)
                              |
                 +────────────+────────────+
                 |                         |
              [SW1] Fa0/1              [SW2] Fa0/1
           LACP Po1 ←─→ LACP Po1          |
              |                         Fa0/2
           Fa0/2                     192.168.10.3 (HSRP standby)
              |
         [SW3] access
         Fa0/1 — VLAN 10 hosts
         Fa0/2 — VLAN 20 voice

WLC-SIM: simulated by a router with DHCP serving wireless clients
```

### Dependency-ordered build steps

Follow the logical order from Part 5. Each step references the relevant configuration from
this series.

**Step 1 — L2 foundation:**

```
! On SW1 — set STP root and configure EtherChannel to SW2
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# spanning-tree vlan 10,20 root primary
SW1(config)# vlan 10
SW1(config-vlan)# name CORPORATE
SW1(config)# vlan 20
SW1(config-vlan)# name VOICE
SW1(config)# interface range fa0/23 - 24
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# channel-group 1 mode active        ! LACP active toward SW2
SW1(config-if-range)# exit

! On SW3 — access ports for hosts
SW3(config)# interface fa0/1
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 10
SW3(config-if)# spanning-tree portfast                    ! access port — skip listen/learn
SW3(config-if)# spanning-tree bpduguard enable            ! shutdown if a switch is attached
SW3(config-if)# exit
SW3(config)# interface fa0/2
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 20
SW3(config-if)# spanning-tree portfast
SW3(config-if)# exit
```

**Step 2 — L3 addressing and OSPF:**

```
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# interface gigabitEthernet 0/0.10
R1(config-if)# encapsulation dot1q 10
R1(config-if)# ip address 192.168.10.2 255.255.255.0     ! real IP — HSRP VIP is .1
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0      ! WAN-facing link
R1(config-router)# network 192.168.10.0 0.0.0.255 area 0  ! VLAN 10 subnet
```

**Step 3 — FHRP:**

```
R1(config)# interface gigabitEthernet 0/0.10
R1(config-if)# standby version 2
R1(config-if)# standby 10 ip 192.168.10.1               ! virtual GW for all VLAN 10 hosts
R1(config-if)# standby 10 priority 110
R1(config-if)# standby 10 preempt
```

**Step 4 — BGP (after OSPF is FULL):**

```
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 203.0.113.2 remote-as 65002   ! eBGP to ISP
R1(config-router)# network 192.168.10.0 mask 255.255.255.0
```

**Step 5 — QoS:**

```
! Mark voice VLAN traffic at ingress
R1(config)# class-map match-all VOICE-CLASS
R1(config-cmap)# match dscp ef
R1(config-cmap)# exit
R1(config)# policy-map WAN-LLQ
R1(config-pmap)# class VOICE-CLASS
R1(config-pmap-c)#  priority percent 20
R1(config-pmap-c)#  exit
R1(config-pmap)# class class-default
R1(config-pmap-c)#  fair-queue
R1(config-pmap-c)#  exit
R1(config)# interface fastEthernet 0/1                   ! WAN uplink
R1(config-if)# service-policy output WAN-LLQ
```

### End-to-end verification checklist

```
[ ] SW1# show etherchannel summary           → Po1(SU) with Fa0/23(P) Fa0/24(P)
[ ] SW1# show spanning-tree vlan 10          → This bridge is the root
[ ] SW3# show spanning-tree vlan 10          → one port Root FWD, other Altn BLK
[ ] R1# show ip ospf neighbor                → FULL state with upstream router
[ ] R1# show ip route ospf                   → O routes in routing table
[ ] R1# show standby brief                   → Active local for group 10
[ ] R1# show bgp summary                     → State/PfxRcd shows a number (not Idle/Active)
[ ] R1# show ip bgp                          → prefixes with *> (best path)
[ ] R1# show policy-map interface fa0/1      → VOICE-CLASS with 0 drops
[ ] R1# ping 192.168.10.1                    → HSRP virtual IP responds
[ ] PC1 (VLAN 10)# ping 203.0.113.2         → end-to-end through OSPF + BGP
```

---

## Part 9 — CCNP Enterprise Exam Quick-Reference (All Three Files)

### Switching Domain (basic-ccnp-enterprise.md)

| Command | Purpose |
|---|---|
| `spanning-tree mode rapid-pvst` | Enable RSTP |
| `spanning-tree vlan N root primary` | Force root election |
| `spanning-tree portfast` + `bpduguard enable` | Access port protection |
| `channel-group N mode active` | LACP EtherChannel |
| `show spanning-tree vlan N` | STP port roles and states |
| `show etherchannel summary` | Bundle state |

### Routing Domain (basic + advanced)

| Command | Purpose |
|---|---|
| `router ospf 1` / `router-id` | OSPF process |
| `network x.x.x.x wildcard area N` | Interface-to-area assignment |
| `area N range x.x.x.x mask` | ABR summarization |
| `show ip ospf neighbor` | Adjacency states |
| `router bgp <AS>` | Start BGP |
| `neighbor X.X.X.X remote-as <AS>` | Define BGP peer |
| `show bgp summary` | BGP peer states |
| `show ip bgp` | BGP routing table |
| `neighbor X prefix-list NAME in/out` | BGP prefix filtering |

### QoS Domain (advanced)

| Command | Purpose |
|---|---|
| `class-map match-all NAME` | Classify traffic |
| `policy-map NAME` | Define QoS actions |
| `priority percent N` | LLQ strict priority |
| `bandwidth percent N` | CBWFQ guaranteed bandwidth |
| `service-policy output NAME` | Apply policy outbound |
| `show policy-map interface` | Live counters |

### SD-WAN Domain (top-level)

| Command | Purpose |
|---|---|
| `show sdwan omp routes` | SD-WAN overlay routes |
| `show sdwan omp peers` | OMP sessions to vSmart |
| `show sdwan bfd sessions` | BFD health between cEdge devices |
| `show route-map` | PBR hit counters (simulation lab) |
| `debug ip policy` | PBR decisions real-time |

### Automation Domain (top-level)

| Tool / Command | Purpose |
|---|---|
| `netconf-yang` (IOS config) | Enable NETCONF on IOS XE |
| `restconf` (IOS config) | Enable RESTCONF |
| `show netconf-yang status` | NETCONF status |
| `ConnectHandler(**device)` (Python) | Open netmiko SSH session |
| `send_command('show ...')` (Python) | Run a show command |
| `send_config_set([...])` (Python) | Push configuration commands |

---

## Part 10 — Series Summary and Study Path

### What you have covered across all three files

| File | Key topics | Labs |
|---|---|---|
| `basic-ccnp-enterprise.md` | ENCOR exam structure, OSI at CCNP depth, RSTP/MST, EtherChannel, multi-area OSPF, EIGRP DUAL | Lab 1: Multi-area OSPF; Lab 2: RSTP + EtherChannel |
| `advanced-ccnp-enterprise.md` | BGP eBGP/iBGP, redistribution, QoS MQC, 802.11ax wireless, FHRP, VRF-Lite | Lab 3: eBGP peering; Lab 4: QoS LLQ |
| `top-level-ccnp-enterprise.md` | SD-WAN architecture, OMP, automation (Python/netmiko/Ansible), IPv6 advanced, multicast PIM, capstone | Lab 5: SD-WAN GRE+PBR; Lab 6: Python netmiko; Lab 7: Full capstone |

### Recommended study sequence

1. Complete the CCNA trilogy (`cisco-network-packet-tracer/`) first — the mode ladder,
   device security, and basic routing/switching concepts are assumed here.
2. Work through `basic-ccnp-enterprise.md` and complete Labs 1 and 2 in Packet Tracer before
   reading the next file.
3. Work through `advanced-ccnp-enterprise.md` and complete Labs 3 and 4.
4. Work through this file and complete Labs 5, 6, and 7.
5. For ENCOR (350-401), supplement with Cisco's official exam topics and Cisco U. learning paths.

### Next level — CCIE Enterprise Infrastructure

CCIE Enterprise Infrastructure extends everything in this series:

| CCNP topic | CCIE extension |
|---|---|
| Multi-area OSPF | OSPF TE (Traffic Engineering), OSPF database manipulation, complex redistribution scenarios |
| BGP | Full-table BGP, RPKI, BGP FlowSpec, complex multi-path and multipath configurations |
| SD-WAN | Full vManage/vSmart/vBond lab deployment, SD-WAN policy design, controller HA |
| Automation | Full Ansible playbooks, CI/CD pipelines for network config, model-driven telemetry |
| QoS | End-to-end QoS design across multi-vendor environments, HQoS hierarchical policies |
| Wireless | CUWN (Cisco Unified Wireless Network) full design, Catalyst Center wireless assurance |

---

## Golden Rules

1. **Build from L1 up, verify at each layer before moving to the next.** A BGP session that
   will not form is almost always an L3 reachability or L4 ACL problem — not a BGP config
   problem.

2. **Every SD-WAN feature lives on top of a working underlay.** Debug the GRE/IPsec tunnel
   before debugging OMP. Debug OMP before debugging SD-WAN policies.

3. **Automation scripts are configuration, not magic.** A Python script that pushes bad
   configuration pushes it fast. Test on a single device before scaling.

4. **PBR overrides the routing table.** A PBR set next-hop that is unreachable silently drops
   traffic. Always confirm the PBR next-hop is reachable before applying to an interface.

5. **Multicast requires PIM and IGMP together.** PIM builds the tree between routers; IGMP
   tracks which hosts on each segment want the stream. Missing either means no delivery.

6. **OSI perspective on SD-WAN:** the underlay is L1-L3, the overlay is L3-L4 (IPsec tunnels),
   and the SD-WAN policies operate at L7. When traffic does not follow the policy, work from
   L1 up: is the tunnel up (L3)? Is the OMP session up (L7 control)? Is the policy matching
   the right application (L7 data)?

---

> **This completes the CCNP Enterprise three-file series.**
>
> `basic-ccnp-enterprise.md` → `advanced-ccnp-enterprise.md` → `top-level-ccnp-enterprise.md`
>
> For the next level, proceed to CCIE Enterprise Infrastructure: full lab depth, complex
> multi-vendor topologies, advanced BGP, full SD-WAN deployment, and production-grade automation.
