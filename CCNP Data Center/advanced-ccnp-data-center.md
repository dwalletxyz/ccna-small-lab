# Advanced CCNP Data Center — Complete Study Guide (Logical Order)

> **Series:** CCNP Data Center Study Path — File 2 of 3
>
> **Prerequisites:** `basic-ccnp-data-center.md` — DC architecture, spine-leaf, NX-OS
> fundamentals, vPC configuration and verification. Every topic in this file assumes
> that baseline is solid.
>
> **Continuation:** `top-level-ccnp-data-center.md` — ACI Multi-Site, Intersight,
> DC automation, Hyperflex, cloud integration, full capstone lab.

---

## Recommended Rules (NX-OS Mode Ladder)

- `switch>` = User EXEC
- `switch#` = Privileged EXEC — verification, file operations
- `switch(config)#` = Global Configuration
- `switch(config-if)#` = Interface Configuration
- `switch(config-router)#` = Routing protocol sub-mode
- `apic#` = APIC CLI (Cisco ACI controller)

Before typing any command, ask yourself:

1. What mode am I in?
2. Is the required **feature** enabled? (NX-OS) or am I on the correct **APIC object** (ACI)?
3. Does this command depend on a prior configuration step (underlay before overlay, BD before EPG)?

---

## How This File Fits in the Study Path

```
basic-ccnp-data-center.md              → spine-leaf, NX-OS, vPC (required baseline)
  ↓
advanced-ccnp-data-center.md           ← YOU ARE HERE
  ↓
top-level-ccnp-data-center.md          → ACI Multi-Site, Intersight, automation, capstone
```

```
Topic in this file                        OSI Layer    Prerequisites
──────────────────────────────────────────────────────────────────────────────────
VXLAN BGP EVPN                            L2 over L3   vPC, NX-OS features (File 1)
Cisco ACI object model                    L2–L7        VXLAN concepts (this file)
ACI configuration walkthrough            L2–L7        ACI object model (this file)
Cisco UCS (compute)                       N/A (server) VLAN/fabric topology awareness
Storage networking (FC, iSCSI, FCoE)      L1–L7        Ethernet fundamentals
OSI advanced table (VXLAN/EVPN/ACI)       L1–L7        All prior sections
Logical Order: VXLAN BGP EVPN deploy      L2–L3        All prior sections
Hands-on Lab 2: VXLAN BGP EVPN in CML   L2–L3        Lab 1 (File 1)
Hands-on Lab 3: ACI tenant + EPG lab     L2–L7        ACI object model (this file)
```

---

# Part 1 — VXLAN BGP EVPN

## Section 1A — Why VXLAN Exists

The classic data center problem: VLANs are L2 constructs that do not cross L3 boundaries.
In a spine-leaf fabric where all inter-switch links are L3 routed, VLANs cannot span across
the fabric — servers on different racks cannot be in the same broadcast domain unless you
reintroduce L2 (and STP) everywhere, which defeats the spine-leaf design.

**VXLAN (Virtual Extensible LAN)** solves this by encapsulating an entire L2 Ethernet frame
inside a UDP/IP packet, carrying it across the L3 routed fabric, and decapsulating it at the
destination. The result: a logical L2 segment that spans any number of physical L3 hops.

| Property | Traditional VLAN | VXLAN |
|---|---|---|
| Identifier | 12-bit VLAN ID → 4,094 usable | 24-bit VNI → **16,777,215 segments** |
| Transport | L2 (requires STP for loop prevention) | L3 UDP/IP (no STP needed) |
| Scope | Single L2 domain, one switch or trunk | Stretches across a routed L3 fabric |
| Tenant scale | 4K VLANs limits multi-tenant DC | 16M VNIs supports true multi-tenancy |
| DC use case | Legacy access layer | Modern spine-leaf overlay, ACI underlay |

> **OSI Layer 2 and 3 callout:** VXLAN encapsulates an L2 frame (inner payload) inside an
> L3 IP/UDP header (outer transport). The inner frame carries the original source/destination
> MAC addresses, VLAN tag, and payload. The outer header carries VTEP source/destination IPs
> and UDP destination port 4789.

## Section 1B — VXLAN Encapsulation Format

Understanding the frame structure is essential for troubleshooting and for exam questions.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Outer Ethernet Header   (VTEP src MAC → next-hop MAC)              │
├─────────────────────────────────────────────────────────────────────┤
│  Outer IP Header         (src VTEP IP → dst VTEP IP)                │
│  Protocol: UDP                                                       │
├─────────────────────────────────────────────────────────────────────┤
│  Outer UDP Header        (src port: ephemeral, dst port: 4789)      │
│  Note: src port is hashed from inner frame — enables ECMP           │
├─────────────────────────────────────────────────────────────────────┤
│  VXLAN Header            (8 bytes)                                  │
│  Flags (I bit = 1 → VNI valid) + Reserved                           │
│  VNI (24 bits) = the VXLAN Network Identifier                       │
│  Reserved (8 bits)                                                   │
├─────────────────────────────────────────────────────────────────────┤
│  Inner Ethernet Frame    (original L2 frame — src/dst MAC + payload)│
│  This is what the endpoint sees — VXLAN is transparent to the host  │
└─────────────────────────────────────────────────────────────────────┘
```

**VTEP (VXLAN Tunnel Endpoint):** the device that performs VXLAN encapsulation and
decapsulation. In a Nexus spine-leaf fabric, every leaf switch is a VTEP. The leaf's loopback
IP address is its VTEP IP. Spine switches are typically not VTEPs — they route the outer IP
packets without looking inside the VXLAN header.

## Section 1C — BGP EVPN as the VXLAN Control Plane

VXLAN needs a control plane to answer: "which VTEP is responsible for a given MAC or IP
address?" Without a control plane, every VTEP floods unknown unicast, multicast, and broadcast
(BUM) traffic to all other VTEPs — the same problem as a traditional L2 domain, now
replicated across the entire fabric.

**BGP EVPN (Ethernet VPN, RFC 7432)** solves this by distributing MAC and IP reachability
information through BGP, eliminating the need to flood BUM traffic. Every VTEP advertises its
local MAC/IP bindings into BGP and learns remote bindings from BGP — not from data-plane
flooding.

| BGP EVPN Route Type | Carries | Purpose |
|---|---|---|
| **Type 2 (MAC/IP)** | MAC address + optionally IP address | MAC and ARP learning — the most common type |
| **Type 3 (Inclusive Multicast)** | VTEP IP for BUM traffic handling | Tells other VTEPs where to send BUM traffic (flood list) |
| **Type 5 (IP Prefix)** | IP prefix route | L3 routing between VXLAN segments (IRB/distributed gateway) |

**MP-BGP (Multiprotocol BGP)** carries EVPN routes using the L2VPN EVPN address family:

```
address-family l2vpn evpn
```

This address family is what distinguishes EVPN BGP sessions from standard BGP sessions.

## Section 1D — Symmetric vs Asymmetric IRB

IRB (Integrated Routing and Bridging) is how a VTEP performs both L2 bridging within a VNI
and L3 routing between VNIs (inter-VLAN routing at the leaf level, without traffic going to
a centralized router).

| Model | Description | Requirement | Use case |
|---|---|---|---|
| **Asymmetric IRB** | Routing happens at the ingress leaf (source) only; egress leaf bridges; every leaf must have all VNIs | Simpler; every leaf has SVIs for all VLANs | Small fabrics with few tenants |
| **Symmetric IRB** | Routing happens at both ingress and egress leaf; uses a dedicated L3 VNI per VRF | Scales better; each leaf only needs local VNI SVIs | Large multi-tenant fabrics, ACI |

Symmetric IRB requires an **L3 VNI** per VRF (a dedicated VNI used only for routed traffic)
in addition to the L2 VNIs per VLAN. Cisco ACI exclusively uses symmetric IRB.

## Section 1E — NX-OS VXLAN BGP EVPN Configuration

This configuration deploys a 2-spine, 2-leaf VXLAN BGP EVPN fabric.

**On all switches — enable features first:**

```
N9K(config)# feature nv overlay              ! VXLAN overlay (NVE interface)
N9K(config)# feature vn-segment-vlan-based   ! associate VNIs with VLANs
N9K(config)# feature bgp                     ! BGP for EVPN control plane
N9K(config)# feature ospf                    ! OSPF for underlay routing
N9K(config)# feature interface-vlan          ! SVIs for IRB
```

**Underlay — OSPF on loopbacks and spine-leaf links (on each switch):**

```
! Configure loopback for VTEP IP
N9K-Leaf1(config)# interface loopback 0
N9K-Leaf1(config-if)#  ip address 10.0.0.1/32          ! VTEP IP — advertised into BGP EVPN
N9K-Leaf1(config-if)#  ip ospf network point-to-point
N9K-Leaf1(config-if)#  exit

! Configure spine-facing links
N9K-Leaf1(config)# interface ethernet 1/1               ! link to Spine-1
N9K-Leaf1(config-if)#  no switchport
N9K-Leaf1(config-if)#  ip address 10.1.1.1/30
N9K-Leaf1(config-if)#  ip ospf network point-to-point
N9K-Leaf1(config-if)#  no shutdown
N9K-Leaf1(config-if)#  exit

! Enable OSPF (underlay routing — makes VTEP loopbacks reachable)
N9K-Leaf1(config)# router ospf UNDERLAY
N9K-Leaf1(config-router)#  router-id 10.0.0.1
N9K-Leaf1(config-router)#  exit
N9K-Leaf1(config)# interface loopback 0
N9K-Leaf1(config-if)#  ip router ospf UNDERLAY area 0
N9K-Leaf1(config-if)#  exit
N9K-Leaf1(config)# interface ethernet 1/1
N9K-Leaf1(config-if)#  ip router ospf UNDERLAY area 0
N9K-Leaf1(config-if)#  exit
```

**BGP EVPN overlay — iBGP between leaves and spines:**

```
! On Spine-1 (Route Reflector for EVPN)
N9K-Spine1(config)# router bgp 65000
N9K-Spine1(config-router)#  router-id 10.0.0.100
N9K-Spine1(config-router)#  neighbor 10.0.0.1 remote-as 65000  ! Leaf1
N9K-Spine1(config-router)#    update-source loopback 0
N9K-Spine1(config-router)#    address-family l2vpn evpn
N9K-Spine1(config-router-af)#   send-community extended
N9K-Spine1(config-router-af)#   route-reflector-client           ! spine is RR for leaves
N9K-Spine1(config-router-af)#   exit
N9K-Spine1(config-router)#  neighbor 10.0.0.2 remote-as 65000  ! Leaf2
N9K-Spine1(config-router)#    update-source loopback 0
N9K-Spine1(config-router)#    address-family l2vpn evpn
N9K-Spine1(config-router-af)#   send-community extended
N9K-Spine1(config-router-af)#   route-reflector-client
N9K-Spine1(config-router-af)#   exit

! On Leaf1 — iBGP toward both spines
N9K-Leaf1(config)# router bgp 65000
N9K-Leaf1(config-router)#  router-id 10.0.0.1
N9K-Leaf1(config-router)#  neighbor 10.0.0.100 remote-as 65000  ! Spine1
N9K-Leaf1(config-router)#    update-source loopback 0
N9K-Leaf1(config-router)#    address-family l2vpn evpn
N9K-Leaf1(config-router-af)#   send-community extended
N9K-Leaf1(config-router-af)#   exit
```

**VLAN-to-VNI mapping and NVE interface (on each leaf):**

```
! Map VLAN 10 to L2VNI 10010
N9K-Leaf1(config)# vlan 10
N9K-Leaf1(config-vlan)#  vn-segment 10010               ! bind VLAN 10 to VNI 10010
N9K-Leaf1(config-vlan)#  exit

! Create SVI for IRB (L3 gateway for VLAN 10)
N9K-Leaf1(config)# interface vlan 10
N9K-Leaf1(config-if)#  ip address 192.168.10.1/24       ! distributed anycast gateway IP
N9K-Leaf1(config-if)#  fabric forwarding mode anycast-gateway
!                                                         ! same IP/MAC on every leaf — hosts use this gateway
N9K-Leaf1(config-if)#  no shutdown
N9K-Leaf1(config-if)#  exit

! NVE interface — the VTEP
N9K-Leaf1(config)# interface nve 1
N9K-Leaf1(config-if-nve)#  no shutdown
N9K-Leaf1(config-if-nve)#  host-reachability protocol bgp     ! use BGP EVPN for MAC/IP learning
N9K-Leaf1(config-if-nve)#  source-interface loopback 0        ! VTEP IP = loopback0
N9K-Leaf1(config-if-nve)#  member vni 10010                   ! L2VNI for VLAN 10
N9K-Leaf1(config-if-nve)#    ingress-replication protocol bgp ! BUM via BGP — no multicast needed
N9K-Leaf1(config-if-nve)#    exit
N9K-Leaf1(config-if-nve)#  exit

! Advertise L2VNI into BGP EVPN
N9K-Leaf1(config)# router bgp 65000
N9K-Leaf1(config-router)#  address-family l2vpn evpn
N9K-Leaf1(config-router-af)#  advertise-pip                   ! advertise per-leaf IP (for type-2 routes)
```

---

# Part 2 — Cisco ACI Fundamentals

## Section 2A — What ACI Is

Cisco ACI (Application Centric Infrastructure) is a software-defined networking platform for
the data center. Unlike traditional NX-OS where you configure individual switches, ACI uses a
centralized controller (the APIC) that programs the entire fabric from a single policy model.

```
Traditional NX-OS DC                 Cisco ACI DC
─────────────────────────────────    ────────────────────────────────────────
Configure each switch CLI            Configure policies in APIC; fabric auto-programmed
VLANs = network segments             EPGs (Endpoint Groups) = security policy boundaries
ACLs on interfaces                   Contracts between EPGs
Admin per switch                     Centralized APIC cluster (3 APICs = HA)
```

## Section 2B — ACI Hardware

| Component | Role |
|---|---|
| **APIC** (Application Policy Infrastructure Controller) | Centralized policy controller; deployed as a cluster of 3; programs the fabric via OpFlex |
| **ACI Leaf** (Nexus 9000 series) | Access switches; connect servers, storage, L4-L7 services; VTEPs in ACI |
| **ACI Spine** (Nexus 9000 series) | Spine switches; route VXLAN traffic; do not connect to servers directly |

> **OSI Layer callout:** The APIC operates at L7 (application policy) and programs down to
> L2 (VXLAN VNIs, BDs) and L1 (physical port configuration). ACI contracts enforce L4
> (TCP/UDP port) and L3 (IP) filtering between EPGs.

## Section 2C — The ACI Object Model (Tenant Hierarchy)

Every ACI policy lives inside a **Tenant**. The object model is a strict hierarchy:

```
Tenant                            → top-level administrative and policy boundary
└── VRF (Context)                 → L3 routing domain (one routing table per VRF)
    └── Bridge Domain (BD)        → L2 forwarding domain (replaces the VLAN concept)
        └── Subnet                → L3 gateway IP associated with the BD
└── Application Profile           → logical grouping of related EPGs
    └── EPG (Endpoint Group)      → group of endpoints with the same policy requirement
        └── Contract              → defines allowed communication between EPGs
            ├── Filter            → specific L4/L3 match criteria (port 80, 443, etc.)
            └── Subject           → binds filters to a contract direction
```

**Key object definitions:**

| Object | Purpose | Maps to (traditional) |
|---|---|---|
| **Tenant** | Administrative boundary; isolation between customers or business units | VRF + VLAN namespace |
| **VRF (Context)** | L3 routing domain; unique routing table | VRF-lite in NX-OS |
| **Bridge Domain (BD)** | L2 forwarding domain; a BD can span multiple leafs | VLAN |
| **Subnet** | IP gateway associated with a BD (distributed anycast gateway) | SVI IP address |
| **Application Profile** | Logical container grouping EPGs that form an application | Conceptual grouping only |
| **EPG (Endpoint Group)** | Group of endpoints (VMs, servers, BDs) with the same security policy | VLAN + security zone |
| **Contract** | Defines allowed communication between a provider EPG and a consumer EPG | ACL |
| **Filter** | Match criteria inside a contract (protocol, port, direction) | ACE (access control entry) |

## Section 2D — Microsegmentation and Policy-Driven Forwarding

In ACI, **traffic between EPGs is denied by default.** A contract must exist between two EPGs
for traffic to flow. This is the inverse of traditional networking where traffic is forwarded
by default and ACLs are added to restrict.

```
                  Web EPG ←→ Contract ←→ App EPG
                                ↑
                           Filter: TCP port 8080

Without the contract:  Web EPG cannot reach App EPG at all.
With the contract:     Web EPG can reach App EPG only on TCP 8080.
```

This model — policy required for communication rather than policy required to block — is
**microsegmentation**. Every workload is isolated by default; access is explicitly granted.

## Section 2E — APIC Access: GUI vs REST API vs CLI

| Method | Use case | Protocol |
|---|---|---|
| **APIC GUI** | Day-to-day operations, visual topology, policy design | HTTPS |
| **REST API** | Automation, programmatic config, integration with Ansible/Terraform | HTTPS + JSON/XML |
| **NX-OS CLI on leaf** | Verification of ACI-programmed state from the switch | SSH to leaf |
| **APIC CLI** | Low-level diagnostics, ACI object inspection | SSH to APIC |

---

# Part 3 — ACI Configuration Walkthrough

This walkthrough creates a complete tenant with two EPGs (web and app) and a contract that
allows HTTP between them. Use the APIC GUI or the APIC REST API equivalent shown after each step.

## Step 1 — Create the Tenant

**APIC GUI:** Tenants → Add Tenant → Name: `Production`

**REST API equivalent (POST to APIC):**

```python
# POST https://<apic>/api/mo/uni.json
{
  "fvTenant": {
    "attributes": {
      "name": "Production",
      "descr": "Production tenant"
    }
  }
}
```

## Step 2 — Create the VRF

**GUI:** Tenants → Production → Networking → VRFs → Create VRF → Name: `Prod-VRF`

## Step 3 — Create the Bridge Domain

**GUI:** Tenants → Production → Networking → Bridge Domains → Create Bridge Domain
- Name: `Prod-BD`
- VRF: `Prod-VRF`
- Subnet: `192.168.10.1/24` (gateway for servers in this BD)
- L3 Out: none for this lab

## Step 4 — Create the Application Profile

**GUI:** Tenants → Production → Application Profiles → Create Application Profile
- Name: `WebApp`

## Step 5 — Create EPGs

**GUI:** WebApp → Create Application EPG
- EPG 1: `Web-EPG` → Bridge Domain: `Prod-BD`
- EPG 2: `App-EPG` → Bridge Domain: `Prod-BD`

Associate each EPG with a physical or VMM domain and a leaf interface (or port group for VMware).

## Step 6 — Create a Contract

**GUI:** Tenants → Production → Contracts → Create Contract → Name: `Web-to-App`

Add a Subject inside the contract:
- Subject name: `HTTP-Subject`
- Filter: Create Filter `HTTP-Filter`
  - Entry: protocol `tcp`, destination port `8080`

## Step 7 — Apply the Contract to EPGs

**GUI:** Web-EPG → Contracts → Add Contract → `Web-to-App` as **Consumer**

**GUI:** App-EPG → Contracts → Add Contract → `Web-to-App` as **Provider**

> **Contract direction rule:** the Consumer initiates traffic; the Provider receives it.
> `Web-EPG` (consumer) sends HTTP to `App-EPG` (provider). ACI enforces this direction —
> return traffic is automatically permitted (stateful inspection within the contract).

## Step 8 — Verify

**On the APIC CLI:**

```
apic# moquery -c fvEp                       ! list all learned endpoints (MAC + IP + EPG)
apic# moquery -c fvCEp -f 'fvCEp.ip=="192.168.10.10"'   ! find a specific endpoint
```

**On an ACI leaf (NX-OS CLI via SSH):**

```
leaf1# show endpoint                        ! endpoints learned on this leaf
leaf1# show endpoint ip 192.168.10.10       ! specific endpoint
leaf1# show vxlan                           ! VXLAN VNI to VLAN/EPG mapping
leaf1# show bgp l2vpn evpn                  ! EVPN BGP table (ACI uses BGP EVPN internally)
```

**Connectivity test:** from a server in Web-EPG, `curl http://192.168.20.10:8080` should
succeed. A `curl` to any other port on App-EPG should be refused (contract blocks it).

---

# Part 4 — Cisco UCS (Unified Computing System)

## Section 4A — What UCS Is

Cisco UCS is a converged server platform that combines compute (blade and rack servers),
networking (fabric interconnects), and storage connectivity (FC/FCoE/iSCSI) under a single
management platform. The key design principle: **stateless computing** — a server's identity
(MAC addresses, WWNs, UUID, firmware policy) is defined in software (a service profile) and
can be applied to any physical blade. Replacing a failed blade takes minutes rather than
hours of re-cabling and reconfiguration.

## Section 4B — UCS Components

| Component | Role |
|---|---|
| **Fabric Interconnect (FI-A / FI-B)** | The two UCS network switches; every blade/rack server connects to both FIs for redundancy; also the management plane |
| **UCS Manager (UCSM)** | On-premises management software embedded in the FIs; full CLI and GUI |
| **Intersight** | Cisco SaaS-based management platform (covered in `top-level-ccnp-data-center.md`); replaces UCSM for new deployments |
| **Blade chassis (UCS 5108)** | Houses up to 8 half-width or 4 full-width blade servers; connects to FIs via IOM |
| **IOM (I/O Module)** | The backplane of the chassis; extends FI switching into the chassis fabric |
| **UCS rack servers (C-series)** | Standard 1U/2U rack servers; connect directly to FIs via VIC cards |

## Section 4C — Service Profiles and Stateless Computing

A **service profile** is the software-defined identity of a server. It contains:

```
Service Profile
├── UUID (server identity)
├── vNIC templates        → virtual NICs with MAC addresses from UCS pools
├── vHBA templates        → virtual FC HBAs with WWNs from UCS pools
├── Boot policy           → boot from SAN LUN or local disk
├── Firmware policy       → BIOS + adapter firmware versions
├── QoS policy            → traffic classes for different flows
└── Assigned to: physical blade or rack server
```

**Service profile templates** allow you to define a configuration once and stamp it onto
many servers. When a server fails, you unassign the profile from the failed blade and assign
it to a new one — the new blade inherits the same MACs, WWNs, and firmware, so the
SAN storage and network continue to see the same identity with no reconfiguration.

> **OSI Layer callout:** vNICs operate at L2 (MAC addresses managed by UCS pools). vHBAs
> operate at L1/L2 for Fibre Channel (WWNs). Boot-from-SAN requires L2 FCoE or FC connectivity
> between the FI and the MDS/storage array.

## Section 4D — Fabric Interconnect Design

```
UCS Blade Chassis
  IOM-A ───────────────────── FI-A (Fabric Interconnect A)
  IOM-B ───────────────────── FI-B (Fabric Interconnect B)
                                  │          │
                             Uplink-A    Uplink-B
                                  │          │
                           Nexus 5K or 9K (data center fabric)
```

Both FIs are active simultaneously (Cisco calls this End-Host Mode). The FIs present
themselves to the upstream network as a standard port-channel. Each blade connects to
both FIs for full redundancy with no STP involvement.

---

# Part 5 — Storage Networking

## Section 5A — Storage Protocol Comparison

| Protocol | Transport | Layer | Use case | Cisco product |
|---|---|---|---|---|
| **FC (Fibre Channel)** | Dedicated FC fabric | L1–L2 (FC frames) | High-performance SAN, block storage | Cisco MDS 9000 |
| **FCoE (Fibre Channel over Ethernet)** | 10/25GbE Ethernet | L2 (FC frames over 802.3) | Converged network + storage on one wire | Cisco Nexus 5K, MDS, UCS FIs |
| **iSCSI** | IP/TCP | L3–L4 (SCSI over TCP) | Lower-cost block storage, commodity hardware | Cisco MDS 9000, Nexus switches |
| **NFS** | IP/TCP/UDP | L3–L7 (file protocol) | File storage for VMware, NAS | Any IP network |
| **NVMe-oF** | IP/TCP or RDMA | L3–L4 | Ultra-low-latency NVMe over fabric | Next-gen Nexus, MDS |

## Section 5B — Cisco MDS 9000 (Fibre Channel Switching)

The MDS 9000 series is Cisco's dedicated FC SAN switch family. It runs NX-OS and provides
FC switching, zoning, and advanced features like IVR (Inter-VSAN Routing) and FC analytics.

**Key FC concepts:**

| Term | Definition |
|---|---|
| **FLOGI** | Fabric Login — a device (HBA) registers its WWN with the FC switch to join the fabric |
| **FDISC** | Fabric Discover — used by FCoE devices (CNAs) to join the FC fabric via FIP |
| **WWN** | World Wide Name — 64-bit identifier for an FC node (like a MAC address for FC) |
| **WWPN** | World Wide Port Name — identifies a specific FC port on a device |
| **VSAN** | Virtual SAN — FC equivalent of a VLAN; isolates traffic on the same physical FC fabric |
| **Zoning** | Access control in an FC fabric — controls which initiators (servers) can see which targets (storage) |

> **OSI Layer callout:** FC operates at L1 (physical FC cabling, SFPs) and L2 (FC frames,
> WWN addressing, zoning). iSCSI extends SCSI commands over L3/L4 TCP/IP. FCoE wraps FC
> frames in an Ethernet L2 header using a dedicated EtherType (0x8906).

## Section 5C — FC Zoning (Hard vs Soft)

Zoning restricts which FC initiators (server HBAs) can communicate with which FC targets
(storage ports). Without zoning, every server in the fabric can see every storage LUN — a
security and stability risk.

| Zoning type | Basis | Recommendation |
|---|---|---|
| **Hard zoning** | Hardware-enforced at the ASIC level; uses WWPN or domain/port ID | Preferred — cannot be bypassed in software |
| **Soft zoning** | Software-enforced; a misconfigured HBA driver can bypass it | Legacy; not recommended |

**MDS zoning configuration:**

```
! Create a zone
mds(config)# zone name Zone-Server1-Storage vsan 10
mds(config-zone)#  member pwwn 50:00:00:00:00:00:00:01    ! server HBA WWPN
mds(config-zone)#  member pwwn 50:00:00:00:00:00:00:10    ! storage target WWPN
mds(config-zone)#  exit

! Add zone to a zoneset
mds(config)# zoneset name ZoneSet-VSAN10 vsan 10
mds(config-zoneset)#  member Zone-Server1-Storage
mds(config-zoneset)#  exit

! Activate the zoneset (this takes effect immediately)
mds(config)# zoneset activate name ZoneSet-VSAN10 vsan 10

! Verification
mds# show zone vsan 10                      ! zone membership
mds# show zoneset active vsan 10            ! active zoneset
mds# show flogi database vsan 10            ! logged-in devices
```

## Section 5D — FCoE (Fibre Channel over Ethernet)

FCoE allows FC frames to be carried over a 10GbE (or higher) Ethernet network, eliminating
the need for a separate FC HBA and FC cabling. A single Converged Network Adapter (CNA) in
the server provides both Ethernet (vNIC) and FC (vHBA) connectivity over the same cable.

**FCoE requires lossless Ethernet (DCB — Data Center Bridging):**

| DCB Feature | Purpose |
|---|---|
| **PFC (Priority Flow Control, 802.1Qbb)** | Per-class pause frames — prevents FC frames from being dropped due to congestion |
| **ETS (Enhanced Transmission Selection, 802.1Qaz)** | Bandwidth allocation between traffic classes (FC, Ethernet, iSCSI) |
| **FIP (FCoE Initialization Protocol)** | Discovers FCoE-capable FCFs (FC Forwarders) and handles FLOGI/FDISC for FCoE devices |

> **OSI Layer callout:** DCB (PFC + ETS) operates at L2. FCoE frames use Ethernet L2 (EtherType
> 0x8906) to carry FC L2 frames. FIP operates at L2 for discovery. The combined result is FC
> storage access with no dedicated FC cabling.

---

# Part 6 — OSI Model: Advanced DC Consolidated Table

This table extends the basic OSI DC table from `basic-ccnp-data-center.md` with the advanced
topics covered in this file. Use it as a quick-reference map between technology and layer.

| OSI Layer | Protocol / Technology | DC context | Advanced notes |
|---|---|---|---|
| **L1 — Physical** | 10/25/40/100GbE, FC SFPs, DAC cables | Physical spine-leaf cabling | FC uses different SFPs (SFP+ 8G/16G/32G FC); FCoE reuses 10/25GbE SFPs |
| **L2 — Data Link** | VXLAN inner frame, vPC, FabricPath, FCoE (EtherType 0x8906), DCB/PFC/ETS | L2 segment in VXLAN overlay; lossless fabric for FCoE | VXLAN header = L2 payload over L3 transport; FCoE = L2 FC over Ethernet |
| **L3 — Network** | BGP (EVPN control plane + underlay), OSPF (underlay), VXLAN outer IP/UDP header | VTEP reachability; MAC/IP distribution via EVPN | BGP EVPN is L3 control plane advertising L2 reachability (Type 2/3/5 routes) |
| **L4 — Transport** | UDP port 4789 (VXLAN), TCP (iSCSI), ACI contracts (port matching) | VXLAN encapsulation; iSCSI SAN; contract filtering | ACI contracts = L4-L7 policy enforcement between EPGs |
| **L5 — Session** | FC sessions (FLOGI/FDISC), iSCSI sessions, NFS sessions | SAN login and session state | FLOGI = FC session establishment; equivalent to TCP SYN for FC |
| **L6 — Presentation** | SSL/TLS offload on ADC, NVMe-oF encoding | Application delivery controllers | Mostly transparent in DC networking context |
| **L7 — Application** | ACI EPG + Contract policy, Cisco APIC REST API, UCSM/Intersight | Policy enforcement; management plane | ACI contracts = L7 application-aware policy (profile-based, not IP/port only) |

---

# Part 7 — Logical Order: VXLAN BGP EVPN Spine-Leaf Deployment

The correct dependency-ordered sequence for deploying a VXLAN BGP EVPN fabric from scratch.
Each step states why it must precede the step that follows.

---

### Step 1 — Enable required features on all switches

```
N9K(config)# feature ospf
N9K(config)# feature bgp
N9K(config)# feature nv overlay
N9K(config)# feature vn-segment-vlan-based
N9K(config)# feature interface-vlan
```

**Why first:** NX-OS silently ignores or rejects commands for disabled features. Enabling all
features before any configuration prevents partial failures mid-deployment.

---

### Step 2 — Configure loopback interfaces (VTEP IPs)

```
N9K-Leaf1(config)# interface loopback 0
N9K-Leaf1(config-if)#  ip address 10.0.0.1/32
```

**Why before OSPF and BGP:** both OSPF (router-ID) and BGP (router-ID, update-source) depend
on the loopback IP. The loopback must exist before the routing processes are configured to
reference it. The loopback IP also becomes the VTEP source IP for the NVE interface — it must
be advertised into the underlay before the NVE interface comes up.

---

### Step 3 — Configure and verify the OSPF underlay

```
N9K-Leaf1(config)# router ospf UNDERLAY
N9K-Leaf1(config-router)#  router-id 10.0.0.1
! Add physical links and loopback to OSPF area 0
N9K-Leaf1(config)# interface loopback 0
N9K-Leaf1(config-if)#  ip router ospf UNDERLAY area 0
N9K-Leaf1(config)# interface ethernet 1/1
N9K-Leaf1(config-if)#  ip router ospf UNDERLAY area 0

! Verify underlay before proceeding
N9K-Leaf1# show ospf neighbors                  ! all spine-to-leaf sessions FULL
N9K-Leaf1# show ip route ospf                   ! remote loopbacks visible in routing table
```

**Why verify underlay before BGP EVPN:** BGP EVPN sessions use the loopback IPs as source and
destination. If the underlay OSPF is not fully converged, the loopback IPs are not reachable
and iBGP sessions never come up. Confirm all OSPF neighbors are FULL and all VTEP loopbacks
appear in the routing table before moving to BGP.

---

### Step 4 — Configure BGP EVPN overlay

```
! On spines (route reflectors):
N9K-Spine1(config)# router bgp 65000
N9K-Spine1(config-router)#  neighbor 10.0.0.1 remote-as 65000
N9K-Spine1(config-router)#    update-source loopback 0
N9K-Spine1(config-router)#    address-family l2vpn evpn
N9K-Spine1(config-router-af)#   send-community extended
N9K-Spine1(config-router-af)#   route-reflector-client

! On leaves:
N9K-Leaf1(config)# router bgp 65000
N9K-Leaf1(config-router)#  neighbor 10.0.0.100 remote-as 65000
N9K-Leaf1(config-router)#    update-source loopback 0
N9K-Leaf1(config-router)#    address-family l2vpn evpn
N9K-Leaf1(config-router-af)#   send-community extended
```

**Why BGP EVPN address-family before advertising VNIs:** the `address-family l2vpn evpn`
activation on each neighbor must exist before EVPN routes are accepted. Without it, the BGP
session comes up but all EVPN routes are discarded (no AFI/SAFI negotiated).

---

### Step 5 — Configure VLAN-to-VNI mapping and SVI (Bridge Domain / L3 gateway)

```
N9K-Leaf1(config)# vlan 10
N9K-Leaf1(config-vlan)#  vn-segment 10010               ! bind VLAN to VNI

N9K-Leaf1(config)# interface vlan 10
N9K-Leaf1(config-if)#  ip address 192.168.10.1/24
N9K-Leaf1(config-if)#  fabric forwarding mode anycast-gateway
N9K-Leaf1(config-if)#  no shutdown
```

**Why SVI before NVE interface:** the NVE interface references VNIs, and those VNIs reference
VLANs. The VLAN-to-VNI binding (`vn-segment`) must exist before the NVE interface member
statement references that VNI.

---

### Step 6 — Configure the NVE interface (VTEP)

```
N9K-Leaf1(config)# interface nve 1
N9K-Leaf1(config-if-nve)#  no shutdown
N9K-Leaf1(config-if-nve)#  host-reachability protocol bgp
N9K-Leaf1(config-if-nve)#  source-interface loopback 0
N9K-Leaf1(config-if-nve)#  member vni 10010
N9K-Leaf1(config-if-nve)#    ingress-replication protocol bgp
```

**Why NVE last:** the NVE interface encapsulates/decapsulates VXLAN traffic. It requires the
underlay (loopback reachable via OSPF) and the overlay (BGP EVPN up) to be working before
it can resolve VTEP peers. Bringing up the NVE before BGP EVPN is active means VTEP discovery
fails and the NVE stays down.

---

### Step 7 — Verify VXLAN BGP EVPN end-to-end

```
N9K-Leaf1# show bgp l2vpn evpn summary          ! BGP EVPN peers: should show Up + prefixes
N9K-Leaf1# show bgp l2vpn evpn                  ! full EVPN table (type 2/3/5 routes)
N9K-Leaf1# show nve peers                       ! VTEP peer table — remote leaf VTEPs
N9K-Leaf1# show nve vni                         ! VNI status: Configured + In-Use
N9K-Leaf1# show vxlan interface                 ! NVE interface mapping
N9K-Leaf1# show mac address-table dynamic       ! MAC learned via VXLAN BGP EVPN
```

---

# Part 8 — Hands-on Lab 2: VXLAN BGP EVPN in CML

> **Lab environment:** Cisco Modeling Labs (CML) with Nexus 9000v images.
> Requires: 2 Spine nodes (N9K) + 2 Leaf nodes (N9K).
> **Alternative:** [DevNet Multi-Site Orchestrator sandbox](https://devnetsandbox.cisco.com)
> provides a pre-built ACI fabric with VXLAN already deployed — use it to explore
> `show bgp l2vpn evpn` and `show nve peers` output without building from scratch.

## Lab Topology

```
         Spine-1 (10.0.0.100)  ──  Spine-2 (10.0.0.101)
           /         \               /         \
          /           \             /           \
    Leaf-1 (10.0.0.1)              Leaf-2 (10.0.0.2)
     [Server-A]                     [Server-B]
     192.168.10.10                  192.168.10.20
```

All spine-leaf links: L3 routed (no switchport). All loopbacks: /32. OSPF area 0 for underlay.
iBGP AS 65000 with spines as route reflectors.

## Step 1 — Build topology in CML

Create 4 Nexus 9000v nodes: Spine-1, Spine-2, Leaf-1, Leaf-2.

Connect:
- Spine-1 Eth1/1 ↔ Leaf-1 Eth1/1
- Spine-1 Eth1/2 ↔ Leaf-2 Eth1/1
- Spine-2 Eth1/1 ↔ Leaf-1 Eth1/2
- Spine-2 Eth1/2 ↔ Leaf-2 Eth1/2

Add two host nodes: Server-A connected to Leaf-1 Eth1/10, Server-B connected to Leaf-2 Eth1/10.

## Step 2 — Enable features (all 4 nodes)

```
N9K(config)# feature ospf
N9K(config)# feature bgp
N9K(config)# feature nv overlay
N9K(config)# feature vn-segment-vlan-based
N9K(config)# feature interface-vlan
```

## Step 3 — Configure underlay (OSPF)

Apply loopback IPs and OSPF as described in Section 1E and Logical Order Step 2–3.
Verify with `show ospf neighbors` — all leaf-spine sessions must reach FULL state.

## Step 4 — Configure BGP EVPN overlay

Apply BGP configuration as described in Section 1E. Spines are route reflectors.
Verify with `show bgp l2vpn evpn summary` — all BGP peers should show `Estab`.

## Step 5 — Configure L2VNI on leaves

```
! On Leaf-1 and Leaf-2 identically:
N9K-Leaf(config)# vlan 10
N9K-Leaf(config-vlan)#  vn-segment 10010
N9K-Leaf(config)# interface vlan 10
N9K-Leaf(config-if)#  ip address 192.168.10.1/24
N9K-Leaf(config-if)#  fabric forwarding mode anycast-gateway
N9K-Leaf(config-if)#  no shutdown
N9K-Leaf(config)# interface nve 1
N9K-Leaf(config-if-nve)#  no shutdown
N9K-Leaf(config-if-nve)#  host-reachability protocol bgp
N9K-Leaf(config-if-nve)#  source-interface loopback 0
N9K-Leaf(config-if-nve)#  member vni 10010
N9K-Leaf(config-if-nve)#    ingress-replication protocol bgp
```

## Step 6 — Connect server ports to access VLANs

```
N9K-Leaf1(config)# interface ethernet 1/10
N9K-Leaf1(config-if)#  switchport
N9K-Leaf1(config-if)#  switchport access vlan 10
N9K-Leaf1(config-if)#  no shutdown
```

Configure Server-A: `ip addr 192.168.10.10/24`, gateway `192.168.10.1`.
Configure Server-B: `ip addr 192.168.10.20/24`, gateway `192.168.10.1`.

## Step 7 — Verify

```
N9K-Leaf1# show bgp l2vpn evpn summary
```

Expected — Established BGP peers:

```
Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.0.0.100      4 65000      45      40        8    0    0 00:08:12 4
10.0.0.101      4 65000      45      40        8    0    0 00:08:11 4
```

```
N9K-Leaf1# show nve peers
```

Expected:

```
Interface  Peer-IP          State LearnType Uptime   Router-Mac
nve1       10.0.0.2         Up    CP        00:05:30 5000.0004.0007
```

Ping from Server-A to Server-B:

```
Server-A# ping 192.168.10.20
!!!!!
Success rate is 100 percent (5/5)
```

---

# Part 9 — Hands-on Lab 3: ACI Tenant and EPG Contract Lab

> **Lab environment:** Cisco DevNet ACI Sandbox (free, always-on).
> Access at [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com) → ACI Simulator.
> No CML license required. The sandbox provides a pre-built ACI fabric with APIC GUI and
> REST API access. Credentials rotate — check the sandbox page for current access details.

## Objective

Create a tenant with two EPGs (Web and App), a contract allowing HTTP (port 8080) between
them, and verify endpoint learning.

## Step 1 — Log into the APIC GUI

Navigate to `https://<apic-ip>` → Log in with sandbox credentials.

## Step 2 — Create Tenant

Tenants → Add Tenant → Name: `Lab-Tenant` → Submit.

## Step 3 — Create VRF

Tenants → Lab-Tenant → Networking → VRFs → Create VRF → Name: `Lab-VRF` → Submit.

## Step 4 — Create Bridge Domain

Tenants → Lab-Tenant → Networking → Bridge Domains → Create Bridge Domain:
- Name: `Lab-BD`
- VRF: `Lab-VRF`
- Subnets → Add: `192.168.50.1/24` (Scope: Public) → Submit.

## Step 5 — Create Application Profile and EPGs

Tenants → Lab-Tenant → Application Profiles → Create:
- Profile name: `Lab-App`

Inside Lab-App → Create Application EPG:
- EPG 1: `Web-EPG` → Bridge Domain: `Lab-BD` → Associate Domain: `phys` or VMM domain
- EPG 2: `App-EPG` → Bridge Domain: `Lab-BD` → Associate Domain: same

## Step 6 — Create Filter and Contract

Tenants → Lab-Tenant → Contracts → Filters → Create Filter:
- Name: `Allow-HTTP-8080`
- Entry: EtherType `IP`, Protocol `TCP`, Destination Port `8080`

Tenants → Lab-Tenant → Contracts → Create Contract:
- Name: `Web-to-App`
- Subject: `HTTP-Subject` → Filter: `Allow-HTTP-8080`

## Step 7 — Apply Contract to EPGs

Web-EPG → Contracts → Consumed Contracts → Add → `Web-to-App`
App-EPG → Contracts → Provided Contracts → Add → `Web-to-App`

## Step 8 — REST API equivalent (Python)

```python
import requests
import json

# Authenticate to APIC
apic = "https://sandboxapicdc.cisco.com"   # DevNet sandbox APIC URL
credentials = {
    "aaaUser": {
        "attributes": {
            "name": "admin",               # sandbox username
            "pwd": "!v3G@!4@Y"            # rotate per sandbox page
        }
    }
}

session = requests.Session()
session.verify = False                     # sandbox uses self-signed cert

# Step 1: Login and get token
login_resp = session.post(
    f"{apic}/api/aaaLogin.json",
    data=json.dumps(credentials)
)
token = login_resp.json()["imdata"][0]["aaaLogin"]["attributes"]["token"]
session.cookies.set("APIC-cookie", token)

# Step 2: Create a tenant via REST API
tenant_payload = {
    "fvTenant": {
        "attributes": {
            "name": "API-Tenant",
            "descr": "Created via REST API lab"
        }
    }
}
create_resp = session.post(
    f"{apic}/api/mo/uni.json",
    data=json.dumps(tenant_payload)
)
print(f"Create tenant status: {create_resp.status_code}")  # expect 200

# Step 3: Verify tenant exists via GET
get_resp = session.get(f"{apic}/api/mo/uni/tn-API-Tenant.json")
print(json.dumps(get_resp.json(), indent=2))
```

## Step 9 — Verify via APIC CLI

```
apic# moquery -c fvTenant                    ! list all tenants including Lab-Tenant
apic# moquery -c fvEp                        ! list all learned endpoints
apic# moquery -c vzFilter                    ! list all filters
```

---

# Part 10 — Command Quick Reference

## VXLAN BGP EVPN Verification

```
show bgp l2vpn evpn summary          ! BGP EVPN peer states
show bgp l2vpn evpn                  ! full EVPN route table
show bgp l2vpn evpn vni-id 10010     ! EVPN routes for a specific VNI
show nve peers                       ! VTEP peer table
show nve vni                         ! VNI status (configured vs in-use)
show vxlan interface                 ! NVE interface details
show mac address-table dynamic       ! MACs learned via EVPN
show ip route ospf                   ! underlay VTEP loopbacks in routing table
show ospf neighbors                  ! underlay OSPF adjacency
show bgp l2vpn evpn type-2           ! MAC/IP advertisement routes
show bgp l2vpn evpn type-3           ! multicast/BUM routes per VTEP
```

## ACI Verification (APIC CLI + Leaf NX-OS)

```
moquery -c fvTenant                  ! all tenants
moquery -c fvBD                      ! all bridge domains
moquery -c fvEp                      ! all endpoints (MAC + IP + EPG)
moquery -c vzFilter                  ! all filters
moquery -c vzBrCP                    ! all contracts
show endpoint                        ! endpoints on this leaf
show vxlan                           ! VXLAN VNI to EPG/BD mapping on leaf
show bgp l2vpn evpn                  ! EVPN BGP table on leaf
```

## MDS / FC Verification

```
show flogi database vsan 10          ! logged-in FC devices
show zone vsan 10                    ! zone membership
show zoneset active vsan 10          ! active zoneset
show interface fc 1/1                ! FC port state
show topology                        ! fabric topology
```

---

## Golden Rules

> **Underlay before overlay.** OSPF (or BGP underlay) must be fully converged before the
> VXLAN BGP EVPN overlay is configured. VTEP loopbacks must be reachable in the routing
> table before the NVE interface can resolve remote VTEPs.

> **BGP EVPN address-family before advertising VNIs.** The `address-family l2vpn evpn`
> must be activated on all BGP neighbors before any EVPN routes are processed. A BGP
> session without this address family drops all EVPN updates silently.

> **In ACI, traffic is denied by default.** Unlike traditional networking, ACI EPGs block all
> inter-EPG traffic unless a contract exists. Creating EPGs without contracts = isolated
> workloads. Contract direction matters: consumer initiates, provider receives.

> **Zone before activating — in FC.** Create all zone members and add them to a zoneset
> before activating. Activating a partial zoneset in production disrupts storage paths.

> **UCS service profiles decouple identity from hardware.** The power of UCS is that server
> identity (MAC, WWN, UUID) lives in software. Never hardcode MACs or WWNs in a datacenter
> design — use pool-based service profiles so hardware can be swapped transparently.

---

## Series Cross-References

- Previous: `basic-ccnp-data-center.md` — DC architecture, spine-leaf, NX-OS, vPC, Lab 1
- Next: `top-level-ccnp-data-center.md` — ACI Multi-Site, Intersight, DC automation,
  Hyperflex, cloud integration, full capstone lab (Labs 4–6)
- Supporting: `resources/osi-layer.md` — OSI model foundation for all DC technologies
