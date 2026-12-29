# Top-Level CCNP Data Center — Complete Study Guide (Logical Order)

> **Series:** CCNP Data Center Study Path — File 3 of 3
>
> **Prerequisites — read these first:**
> - `basic-ccnp-data-center.md` — DC architecture, spine-leaf, NX-OS, vPC, FEX (Lab 1)
> - `advanced-ccnp-data-center.md` — VXLAN BGP EVPN, ACI object model, UCS, storage
>   networking (Labs 2–3)
>
> **This file covers everything not in those two docs.** Cross-references point back rather
> than repeating content. This file closes the CCNP Data Center trilogy and links to the
> CCIE Data Center path.

---

## Recommended Rules (NX-OS / APIC / Python Mode Ladder)

- `switch#` = NX-OS Privileged EXEC — verification
- `switch(config)#` = NX-OS Global Configuration
- `apic#` = APIC CLI — object queries and diagnostics
- `>>>` = Python interactive / script context
- `$` = Linux shell — Ansible, Terraform CLI

Before every action, ask yourself:

1. Am I targeting the right context (NX-OS switch, APIC, Python script, Terraform plan)?
2. What is the dependency — what must exist before this step?
3. Is this a read (safe) or write (verify scope first)?

---

## How This File Fits in the Study Path

```
basic-ccnp-data-center.md              → spine-leaf, NX-OS, vPC
advanced-ccnp-data-center.md           → VXLAN EVPN, ACI, UCS, storage
top-level-ccnp-data-center.md          ← YOU ARE HERE
  ↓
CCIE Data Center (Expert)              → full lab depth, complex multi-vendor DC,
                                         advanced ACI troubleshooting, automation at scale
```

```
Topic in this file                        OSI Layer    Prerequisites
──────────────────────────────────────────────────────────────────────────────────
ACI Multi-Site and Multi-Pod              L2–L3        ACI object model (File 2)
Cisco Intersight + IMM                    N/A (mgmt)   UCS concepts (File 2)
DC automation (NX-API, ACI REST)          L7 (mgmt)    VXLAN, ACI (File 2)
Hyperflex HCI                             L2–L3        ACI, Intersight (this file)
DC security (CoPP, Tetration, ACLs)       L2–L7        vPC, ACI contracts (Files 1–2)
Cloud integration (ACI Anywhere)          L3–L7        ACI object model (File 2)
OSI master table (all 7 layers)           L1–L7        All prior files
Logical Order: end-to-end DC build        L1–L7        All prior files
Hands-on Lab 4: NX-API Python             L7 (mgmt)    NX-OS basics (File 1)
Hands-on Lab 5: ACI REST API Python       L7 (mgmt)    ACI REST (File 2 Lab 3)
Hands-on Lab 6: Full Capstone             L1–L7        All prior labs
```

---

# Part 1 — ACI Multi-Site and Multi-Pod

## Section 1A — ACI Multi-Pod

Multi-Pod extends a single ACI fabric across multiple physical locations connected via an IP
network (the inter-pod network, IPN). All pods share one APIC cluster and one policy domain.

```
Pod 1 (DC Site A)                 Pod 2 (DC Site B)
┌───────────────────────┐         ┌───────────────────────┐
│  Spine-1  Spine-2     │         │  Spine-3  Spine-4     │
│    │          │        │         │    │          │        │
│  Leaf-1  Leaf-2       │         │  Leaf-3  Leaf-4       │
└───────────┬───────────┘         └───────────┬───────────┘
            │   Inter-Pod Network (IPN)        │
            └──────────── L3 ─────────────────┘
            Single APIC cluster (3 APICs in Pod 1 or distributed)
```

| Property | Multi-Pod |
|---|---|
| APIC cluster | **Single** cluster manages all pods |
| Policy domain | **Single** — same tenant/VRF/BD policy across pods |
| Latency requirement | Low latency recommended (< 50ms RTT between pods) |
| Use case | DC expansion in same metro; active/active workloads across pods |
| Failure domain | An IPN failure splits the fabric — pods operate independently but cannot communicate |

## Section 1B — ACI Multi-Site

Multi-Site connects multiple ACI fabrics (each with its own APIC cluster) through a Multi-Site
Orchestrator (MSO, now called Nexus Dashboard Orchestrator — NDO).

```
Site 1 (DC A)           MSO / NDO           Site 2 (DC B)
┌──────────────┐    (SaaS or on-prem)    ┌──────────────┐
│ APIC cluster │ ←──── policy sync ────→ │ APIC cluster │
│  ACI Fabric  │                         │  ACI Fabric  │
└──────┬───────┘                         └──────┬───────┘
       │        Inter-Site Network (ISN)         │
       └──────────────── L3 ────────────────────┘
```

| Property | Multi-Site |
|---|---|
| APIC clusters | **Separate** per site — independent failure domains |
| Policy orchestration | MSO/NDO stretches selected schemas across sites |
| Latency tolerance | Higher tolerance than Multi-Pod (fabric failures are isolated) |
| Disaster recovery | Site-B can take over if Site-A fails; RPO/RTO depends on replication |
| Use case | Geographically distributed DCs (different cities/countries), active/standby or active/active DR |

## Section 1C — Multi-Site Orchestrator (MSO / NDO)

The NDO (Nexus Dashboard Orchestrator) is the centralized management plane for Multi-Site
ACI. It introduces a schema-based policy model on top of per-site APIC configuration.

| NDO Object | Maps to ACI | Purpose |
|---|---|---|
| **Schema** | Collection of templates | Top-level container for Multi-Site policy |
| **Template** | Tenant / Application Profile | Policy deployed to one or more sites |
| **Stretched template** | Same policy applied to all sites | Workloads that span sites (e.g., active/active) |
| **Site-local template** | Policy unique to one site | Site-specific access policies |

**Inter-site contracts:** NDO allows a contract to be defined once and applied between EPGs
at different sites — the equivalent of an ACL between two data centers managed centrally.

> **OSI Layer callout:** ACI Multi-Site operates at L3 (inter-site BGP EVPN over ISN) for
> VXLAN overlay extension, L2 (BD stretching for workload mobility), and L7 (NDO contract
> policy distributed from a single pane of glass).

---

# Part 2 — Cisco Intersight

## Section 2A — What Intersight Is

Cisco Intersight is a SaaS-based infrastructure management platform that replaces on-premises
UCSM for new deployments. It manages UCS servers, HyperFlex clusters, and Kubernetes clusters
through a cloud-based control plane, while the data plane remains on-premises.

```
                    Cisco Intersight (SaaS)
                    ┌────────────────────────┐
                    │  Policy management     │
                    │  Firmware management   │
                    │  Kubernetes clusters   │
                    │  Telemetry / analytics │
                    └──────────┬─────────────┘
                               │ HTTPS (device connector)
              ┌────────────────┴────────────────┐
         UCS Domain                       HyperFlex Cluster
    (Fabric Interconnects)                (HX Data Platform)
```

## Section 2B — Intersight Managed Mode (IMM) vs UCSM

| Property | UCSM (classic) | IMM (Intersight Managed Mode) |
|---|---|---|
| Management plane | On-premises in Fabric Interconnects | Cisco Intersight cloud (SaaS) |
| Configuration model | XML policy on UCSM | Intersight API + on-prem device connector |
| Service profiles | UCSM service profile templates | IMM server profiles and policies |
| Offline operation | Full function without internet | Limited — changes require Intersight connectivity |
| New hardware support | Legacy UCS B-series, some C-series | Required for UCS X-series and new C-series |

**Recommendation:** new UCS deployments use IMM + Intersight. Existing UCSM deployments
migrate to IMM over time. CCNP Data Center (DCCOR) covers both — know the differences.

## Section 2C — IMM Server Profiles and Policies

IMM uses a policy-based approach similar to ACI. Policies are defined once and applied to
many server profiles.

```
IMM Policy Hierarchy:
├── Server Profile              → assigned to a physical server (like a UCS service profile)
│   ├── BIOS Policy             → BIOS settings (C-state, hyperthreading, etc.)
│   ├── Boot Order Policy       → boot from SAN, local disk, PXE
│   ├── vNIC/Ethernet Policy    → MAC pools, QoS, failover
│   ├── vHBA/FC Policy          → WWN pools, FC settings
│   ├── Firmware Policy         → target firmware versions
│   └── Storage Policy          → local disk RAID configuration
└── Server Profile Template     → stamp-out configuration for N identical servers
```

## Section 2D — Intersight Kubernetes Cluster Management

Intersight can deploy and manage Kubernetes clusters on UCS infrastructure via the
**Intersight Kubernetes Service (IKS)**:

1. Define a Kubernetes cluster profile in Intersight (node counts, VM sizes, network settings).
2. Intersight provisions VMs on UCS infrastructure automatically.
3. Kubernetes cluster is bootstrapped and registered to Intersight.
4. Ongoing management (upgrades, scaling) through Intersight.

## Section 2E — Terraform Provider for Intersight

Intersight has an official Terraform provider (`CiscoDevNet/intersight`), enabling
infrastructure-as-code for UCS:

```hcl
# providers.tf
terraform {
  required_providers {
    intersight = {
      source  = "CiscoDevNet/intersight"
      version = "~> 1.0"
    }
  }
}

provider "intersight" {
  apikey    = var.intersight_api_key      # from Intersight API key settings
  secretkey = var.intersight_secret_key
  endpoint  = "https://intersight.com"
}

# Create a server profile
resource "intersight_server_profile" "web_server" {
  name        = "web-server-01"           # server profile name
  description = "Web tier server"
  target_platform = "FIAttached"          # FI-attached UCS server

  organization {
    moid        = var.org_moid            # Intersight organization ID
    object_type = "organization.Organization"
  }
}
```

---

# Part 3 — Data Center Automation and Programmability

## Section 3A — NX-OS NX-API

NX-API is the REST API built into NX-OS that exposes the full CLI as a JSON/XML API.
Two modes are available:

| NX-API Mode | Description | Endpoint |
|---|---|---|
| **NX-API CLI** | Send NX-OS CLI commands as strings; response in JSON or XML | `http(s)://<switch>/ins` |
| **NX-API REST** | Object-based model (similar to ACI REST); structured JSON objects | `http(s)://<switch>/api/mo/` |

**Enable NX-API on Nexus:**

```
N9K(config)# feature nxapi                     ! enable NX-API
N9K(config)# nxapi http port 80                ! HTTP (disable in production — use HTTPS)
N9K(config)# nxapi https port 443              ! HTTPS recommended
```

**Verify:**

```
N9K# show nxapi                                ! NX-API status and port
```

## Section 3B — Cisco ACI REST API

The APIC REST API is the native programmatic interface to ACI. It uses HTTPS + JSON/XML and
the same object model as the APIC GUI. The URL structure mirrors the ACI object hierarchy:

```
https://<apic>/api/mo/<Distinguished Name>.json

Examples:
https://apic/api/mo/uni.json                        → root (all tenants)
https://apic/api/mo/uni/tn-Production.json          → Production tenant
https://apic/api/mo/uni/tn-Production/BD-Prod-BD.json → specific Bridge Domain
```

**Standard REST methods:**

| HTTP Method | ACI Action |
|---|---|
| `GET` | Read objects |
| `POST` | Create or modify objects |
| `DELETE` | Remove objects |

## Section 3C — Ansible Cisco.ACI Collection

The `cisco.aci` Ansible collection provides modules for every ACI object type:

```yaml
# playbook: create_tenant.yml
---
- name: Create ACI Tenant
  hosts: apic                              # inventory group pointing to the APIC
  gather_facts: false

  vars:
    tenant_name: "Ansible-Tenant"
    vrf_name: "Ansible-VRF"

  tasks:
    - name: Create Tenant
      cisco.aci.aci_tenant:
        host: "{{ inventory_hostname }}"   # APIC IP from inventory
        username: admin
        password: "{{ apic_password }}"
        validate_certs: false
        tenant: "{{ tenant_name }}"
        description: "Managed by Ansible"
        state: present                     # 'absent' removes it

    - name: Create VRF
      cisco.aci.aci_vrf:
        host: "{{ inventory_hostname }}"
        username: admin
        password: "{{ apic_password }}"
        validate_certs: false
        tenant: "{{ tenant_name }}"
        vrf: "{{ vrf_name }}"
        state: present

    - name: Verify Tenant exists
      cisco.aci.aci_tenant:
        host: "{{ inventory_hostname }}"
        username: admin
        password: "{{ apic_password }}"
        validate_certs: false
        tenant: "{{ tenant_name }}"
        state: query                       # read-only — verify without changing
      register: tenant_query

    - name: Print tenant details
      debug:
        var: tenant_query.current
```

**Run the playbook:**

```bash
$ ansible-playbook create_tenant.yml -i inventory.ini --ask-vault-pass
```

## Section 3D — Terraform ACI Provider

The `CiscoDevNet/aci` Terraform provider enables infrastructure-as-code for ACI policy:

```hcl
# main.tf
terraform {
  required_providers {
    aci = {
      source  = "CiscoDevNet/aci"
      version = "~> 2.0"
    }
  }
}

provider "aci" {
  username    = "admin"
  password    = var.apic_password          # from environment or vault — never hardcode
  url         = "https://sandboxapicdc.cisco.com"
  insecure    = true                       # DevNet sandbox uses self-signed cert
}

# Create a tenant
resource "aci_tenant" "production" {
  name        = "TF-Production"            # tenant name in ACI
  description = "Managed by Terraform"
}

# Create VRF inside the tenant
resource "aci_vrf" "prod_vrf" {
  tenant_dn  = aci_tenant.production.id   # reference to the tenant created above
  name       = "Prod-VRF"
}

# Create Bridge Domain
resource "aci_bridge_domain" "prod_bd" {
  tenant_dn    = aci_tenant.production.id
  name         = "Prod-BD"
  relation_fv_rs_ctx = aci_vrf.prod_vrf.id  # bind BD to VRF
}
```

**Apply:**

```bash
$ terraform init                           # download ACI provider plugin
$ terraform plan                           # preview changes — always review before apply
$ terraform apply                          # apply — creates tenant, VRF, BD in ACI
$ terraform destroy                        # remove everything — useful for lab cleanup
```

---

# Part 4 — Hyperflex (HCI)

## Section 4A — What HCI Is

Hyperconverged Infrastructure (HCI) merges compute, storage, and networking into a single
appliance. Traditional DC design separates these tiers (UCS for compute, Nexus for networking,
NetApp/Pure for storage) — HCI collapses them into software-defined resources running on
commodity x86 servers.

```
Traditional DC                   HCI (HyperFlex)
─────────────────────────────    ─────────────────────────────────────────
Compute: UCS B-series blades     Compute + Storage: HX-series nodes (x86)
Storage: NetApp, Pure Storage    Storage: HX Data Platform (Cisco-modified Springpath)
Network: Nexus switches          Network: ACI or standard Nexus (HyperFlex interconnect)
Separate management per tier     Intersight manages all tiers
```

## Section 4B — HyperFlex Components

| Component | Role |
|---|---|
| **HX-series nodes** | UCS rack or blade servers with local SSDs/HDDs; each node contributes compute and storage |
| **HX Data Platform** | Cisco's distributed file system (derived from Springpath); provides dedup, compression, erasure coding |
| **HX Cluster** | Minimum 3 nodes; data distributed across all nodes with N+1 or N+2 redundancy |
| **Intersight** | Management and monitoring for the HX cluster (day-2 operations, firmware, Kubernetes) |
| **Cisco UCS Fabric Interconnects** | FIs provide network connectivity; HX nodes connect to FIs |

## Section 4C — Stretched Cluster

A HyperFlex stretched cluster spans two physical sites with synchronous replication between
them. Each site has a minimum of 2 nodes; a witness server (on a third site or cloud) provides
quorum in a split-brain scenario.

```
Site A (2+ nodes)    ←→ sync replication ←→    Site B (2+ nodes)
                               ↑
                       Witness (cloud or Site C)
```

The witness performs the same function as the vPC peer-keepalive from
`basic-ccnp-data-center.md` — it breaks split-brain by providing an authoritative answer to
"which site is the surviving site?"

## Section 4D — Intersight Integration

HyperFlex clusters managed by Intersight support:
- **Kubernetes on HyperFlex:** deploy IKS clusters on HX nodes directly from Intersight
- **HX Analytics:** storage performance telemetry surfaced in Intersight dashboards
- **Automated firmware upgrades:** Intersight orchestrates rolling HX firmware upgrades
  with zero downtime

---

# Part 5 — Data Center Security

## Section 5A — Microsegmentation with ACI Contracts (Advanced)

The ACI contract model from `advanced-ccnp-data-center.md` Section 2D extends to advanced
security patterns:

| Pattern | Implementation |
|---|---|
| **Default deny** | No contract = no traffic between EPGs. The fabric enforces this at the ASIC level — not a firewall ACL |
| **Intra-EPG isolation** | `intra-EPG isolation enforced` on an EPG prevents servers within the same EPG from talking to each other |
| **vzAny** | A special EPG that represents all EPGs in a VRF — apply a "catch-all" contract without listing every EPG pair |
| **L4-L7 service insertion** | Insert a firewall (ASA, Firepower) or load balancer (F5) into the ACI policy graph between EPGs — service graph |

## Section 5B — Cisco Secure Workload (Tetration)

Cisco Secure Workload (formerly Tetration) is an application dependency mapping and
micro-segmentation policy platform.

| Capability | Description |
|---|---|
| **Flow telemetry** | Collects every flow between servers in the DC (src/dst IP, port, bytes, process) via sensors on servers |
| **Application dependency mapping** | Automatically discovers which servers communicate with which, and on which ports — baseline for policy creation |
| **Policy enforcement** | Pushes generated policies to ACI contracts, host-based firewalls, or network ACLs |
| **Compliance** | Continuous verification that workloads are communicating only as the policy allows |

> **OSI Layer callout:** Secure Workload operates at L3-L4 (flow telemetry = IP + ports) and
> L7 (process-level visibility — which application opened which socket). Policy enforcement
> spans L2 (ACI EPG) through L4 (port-level contracts).

## Section 5C — Data Center ACLs: PACL, VACL, RACL

| ACL Type | Full Name | Applied to | Purpose |
|---|---|---|---|
| **PACL** | Port ACL | Physical interface (access port) | Filter traffic entering/leaving a specific port |
| **VACL** | VLAN ACL | VLAN (all traffic within the VLAN) | Filter intra-VLAN traffic — catches traffic that never hits a routed interface |
| **RACL** | Router ACL (standard IP ACL on SVI) | L3 SVI interface | Filter routed traffic between VLANs |

**VACL configuration (NX-OS):**

```
N9K(config)# vlan access-map VLAN10-VACL 10
N9K(config-access-map)#  match ip address ACL-DENY-LIST     ! match traffic to block
N9K(config-access-map)#  action drop                        ! drop matched traffic
N9K(config)# vlan access-map VLAN10-VACL 20
N9K(config-access-map)#  action forward                     ! forward everything else
N9K(config)# vlan filter VLAN10-VACL vlan-list 10           ! apply to VLAN 10
```

## Section 5D — CoPP on Nexus

Control Plane Policing (CoPP) on Nexus protects the supervisor/CPU from being overwhelmed
by crafted or excessive control-plane traffic (OSPF, BGP, ARP floods, ICMP floods).

```
N9K(config)# class-map type control-plane match-any COPP-CRITICAL
N9K(config-cmap)#  match protocol ospf
N9K(config-cmap)#  match protocol bgp
N9K(config-cmap)#  exit
N9K(config)# policy-map type control-plane COPP-DC
N9K(config-pmap)#  class COPP-CRITICAL
N9K(config-pmap-c)#  police rate 10000 pps                 ! 10K PPS budget for routing protocols
N9K(config-pmap-c)#    conform-action transmit
N9K(config-pmap-c)#    exceed-action drop
N9K(config)# control-plane
N9K(config-cp)#  service-policy input COPP-DC

! Verify
N9K# show policy-map type control-plane                     ! hit counters per class
```

> **OSI Layer callout:** CoPP protects L3 and L4 control-plane traffic (OSPF = L3, BGP = L4
> TCP 179, ARP = L2/L3 boundary). It operates on packets destined for the switch supervisor,
> not forwarded data-plane packets.

---

# Part 6 — Cloud Integration

## Section 6A — ACI Anywhere

Cisco ACI Anywhere extends the ACI policy model beyond the on-premises data center to public
clouds (AWS, Azure, GCP). The same EPG/contract model that governs on-prem workloads is
extended to cloud workloads, with a Cloud APIC managing the cloud-native constructs.

```
On-premises ACI Fabric         Cloud APIC               AWS / Azure / GCP
┌──────────────────────┐      ┌──────────────┐          ┌────────────────────┐
│ APIC (on-prem)       │ ←──→ │ Cloud APIC   │ ←──────→ │ VPC / VNet / VPC   │
│ Tenant Prod          │      │ (deployed in │          │ EPG-mapped to       │
│ EPGs + Contracts     │      │  the cloud)  │          │ Security Groups     │
└──────────────────────┘      └──────────────┘          └────────────────────┘
```

| ACI Object | Cloud equivalent |
|---|---|
| Tenant | Cloud account / subscription / project |
| VRF | VPC / VNet routing domain |
| Bridge Domain | VPC subnet |
| EPG | Security Group (AWS) / NSG (Azure) |
| Contract | Security Group rule / NSG rule |

## Section 6B — Hybrid Cloud Networking

Connecting on-premises DC to cloud requires dedicated connectivity beyond public internet:

| Option | Description | Cisco relevance |
|---|---|---|
| **Equinix / Megaport** | Cloud exchange colocations with direct cloud on-ramps | DC interconnect for ACI Multi-Site across cloud providers |
| **AWS Direct Connect** | Dedicated L3 connection from on-prem to AWS region | Used for hybrid ACI fabric connecting to Cloud APIC |
| **Azure ExpressRoute** | Same concept for Microsoft Azure | ACI Anywhere for Azure workloads |
| **SD-WAN + Cloud onRamp** | Cisco Catalyst SD-WAN connecting branches + cloud | Extends to DC for CCNP Enterprise overlap |

## Section 6C — Cisco CloudCenter (CliQr) Concept

Cisco CloudCenter (originally CliQr, now lifecycle-ended) was a multi-cloud application
management platform. For the CCNP Data Center exam, know the concept: a platform that
abstracts workload deployment across multiple clouds and on-prem infrastructure, using
application profiles and policies similar to ACI. This concept lives on in Intersight's
cloud management and IKS (Intersight Kubernetes Service).

---

# Part 7 — Full OSI Model Integration for DC (Master Consolidated Table)

This table is the definitive OSI reference for the entire CCNP Data Center series. For each
layer it lists: the DC protocol/technology, the common failure mode, the ACI or NX-OS control
that defends it, and the verification command.

| OSI Layer | DC Protocol / Technology | Failure Mode | ACI / NX-OS Defense | Verification Command |
|---|---|---|---|---|
| **L1 — Physical** | 10/25/40/100GbE, FC SFPs, DAC cables, BiDi optics | CRC errors, bad transceiver, fiber break, oversubscription | Physical redundancy (dual-homed), BiDi optic reuse, correct SFP type | `show interface eth1/1` (look for input/output errors) |
| **L2 — Data Link** | vPC, LACP, VXLAN inner frame, FCoE (EtherType 0x8906), DCB/PFC/ETS | vPC split-brain, LACP mismatch, consistency check failure, FCoE frame drop | vPC peer-keepalive, consistency check, PFC for FCoE lossless, BPDU Guard | `show vpc`, `show port-channel summary`, `show interface trunk` |
| **L3 — Network** | BGP (EVPN control plane + underlay), OSPF (underlay), VXLAN outer IP/UDP | BGP session down, OSPF neighbor lost, VTEP unreachable, black-hole routing | ECMP for load balancing, BFD for fast detection, CoPP to protect routing CPU | `show bgp l2vpn evpn summary`, `show ospf neighbors`, `show nve peers` |
| **L4 — Transport** | UDP 4789 (VXLAN), TCP 179 (BGP), ACI contracts (port matching), iSCSI | VXLAN tunnel down, BGP session flap, contract blocking legitimate traffic | CoPP (BGP rate-limit), ACI contract direction (consumer/provider), iSCSI CHAP auth | `show nve vni`, `show bgp summary`, `moquery -c vzFilter` |
| **L5 — Session** | FC sessions (FLOGI/FDISC), iSCSI sessions, NFS mount sessions | FC FLOGI failure, iSCSI session drop, NFS stale mount | FC zoning (hard zoning), CHAP authentication for iSCSI, NFS Kerberos | `show flogi database vsan 10`, `show zone vsan 10` |
| **L6 — Presentation** | SSL/TLS offload on ADC/F5, NVMe-oF encoding, HTTPS to APIC | Certificate expiry breaks APIC GUI/API access, TLS downgrade | Valid TLS certificates on APIC, min TLS 1.2 enforcement, certificate renewal policy | APIC GUI HTTPS access, `show crypto pki certificates` |
| **L7 — Application** | ACI EPG + Contract, Intersight API, NX-API, APIC REST API, Secure Workload policy | Policy drift (config outside automation), unauthorized API access, missing contract blocks app | Infrastructure-as-code (Terraform/Ansible enforces state), RBAC on APIC and Intersight, Secure Workload policy enforcement | `moquery -c fvEp`, `show nxapi`, Intersight audit logs |

---

# Part 8 — Logical Order: End-to-End DC Build Sequence

The complete dependency-ordered build sequence for a production-grade Cisco data center.
Each step lists the reason it precedes the next and the commands that execute it.

---

### Step 1 — Physical cabling and NX-OS base configuration

```
N9K(config)# hostname Spine-1
N9K(config)# feature ospf
N9K(config)# feature bgp
N9K(config)# feature vpc
N9K(config)# feature lacp
N9K(config)# feature nv overlay
N9K(config)# feature vn-segment-vlan-based
N9K(config)# feature interface-vlan
N9K(config)# ntp server 192.168.1.1              ! time sync required for logging and certificates
N9K(config)# logging server 192.168.1.50         ! syslog for audit trail
```

**Why first:** hostname, NTP, and feature enables are global prerequisites. All subsequent
configuration depends on features being enabled. NTP must be synchronized before any
certificate-based features or timestamped log correlation.

---

### Step 2 — vPC deployment (leaf redundancy)

Configure vPC peer-keepalive, peer-link, and member ports on leaf pairs.
Full sequence: `basic-ccnp-data-center.md` Logical Order Steps 1–7.

**Why before VXLAN:** vPC provides leaf-level redundancy (server dual-homing). The VXLAN
underlay is built on the same physical interfaces. Establishing vPC first confirms L2
redundancy is working before the L3 overlay is layered on top.

---

### Step 3 — VXLAN underlay (OSPF routing)

```
N9K-Leaf1(config)# interface loopback 0
N9K-Leaf1(config-if)#  ip address 10.0.0.1/32
N9K-Leaf1(config)# router ospf UNDERLAY
N9K-Leaf1(config-router)#  router-id 10.0.0.1

! Verify before proceeding:
N9K-Leaf1# show ospf neighbors     ! all leaf-spine neighbors FULL
N9K-Leaf1# show ip route ospf      ! all remote VTEP loopbacks visible
```

**Why OSPF before BGP EVPN:** BGP EVPN uses loopback IPs as BGP update-source and
peer addresses. If OSPF has not converged, loopbacks are unreachable, BGP sessions never
form, and the VXLAN overlay cannot come up.

---

### Step 4 — VXLAN BGP EVPN overlay

Configure iBGP with spines as route reflectors. Activate `address-family l2vpn evpn`.
Full sequence: `advanced-ccnp-data-center.md` Logical Order Steps 4–7.

```
! Verify after completing:
N9K-Leaf1# show bgp l2vpn evpn summary   ! all peers Established
N9K-Leaf1# show nve peers                ! remote VTEPs discovered
```

**Why after underlay verification:** BGP EVPN sessions will not establish until OSPF has
converged. Attempting EVPN BGP config before OSPF convergence produces sessions that cycle
through Idle/Active indefinitely.

---

### Step 5 — ACI migration (optional, for ACI deployments)

Install APIC cluster (3 nodes), configure the fabric discovery, and migrate leaf and spine
switches from NX-OS standalone mode to ACI mode.

```
! On APIC after initial setup:
apic# acidiag fnvread           ! fabric node discovery — all leaves/spines should appear
apic# acidiag avread            ! ACI version and health
```

**Why after VXLAN underlay:** ACI uses VXLAN internally as its data plane. The underlying
IP reachability (loopback addresses, OSPF) is still required. APIC programs the VXLAN VNIs
on top of the existing underlay.

---

### Step 6 — UCS service profiles and server provisioning

Create pools (UUID, MAC, WWN), define vNIC/vHBA templates, build service profile templates,
and assign profiles to blades.

```
! In UCSM or Intersight:
! 1. Create UUID pool, MAC pool (for vNICs), WWN pool (for vHBAs)
! 2. Create vNIC templates (referencing MAC pool, QoS policy, failover)
! 3. Create service profile template
! 4. Create N service profiles from template
! 5. Associate each profile with a physical blade
```

**Why after fabric is up:** UCS service profiles configure vNICs that connect to Nexus/ACI
leaf ports. The leaf switch ports must exist and be configured (or ACI leaf interfaces must
be programmed) before vNIC templates reference them.

---

### Step 7 — Storage zoning (SAN)

```
! On MDS:
mds(config)# zone name Zone-WebServer1 vsan 10
mds(config-zone)#  member pwwn <server-HBA-WWPN>
mds(config-zone)#  member pwwn <storage-target-WWPN>
mds(config)# zoneset name ZoneSet-VSAN10 vsan 10
mds(config-zoneset)#  member Zone-WebServer1
mds(config)# zoneset activate name ZoneSet-VSAN10 vsan 10

! Verify:
mds# show flogi database vsan 10              ! servers and storage logged in
mds# show zoneset active vsan 10              ! active zones
```

**Why after UCS provisioning:** storage zoning references server HBA WWPNs. Those WWPNs
come from the UCS vHBA templates (assigned from WWN pools). The WWPNs must be known
(from the service profile) before you can write them into zone membership.

---

### Step 8 — Automation layer (Ansible/Terraform day-2)

Apply Terraform state files and Ansible playbooks to enforce configuration as code. Run
compliance checks with Secure Workload.

```bash
$ terraform init && terraform plan            # preview DC state
$ terraform apply                             # enforce desired state
$ ansible-playbook dc-compliance.yml          # check and remediate drift
```

**Why after initial build:** automation enforces desired state over time. Applying Terraform
before the base configuration exists will fail (dependencies like tenant, VRF, BD must already
exist for many resources, unless the full Terraform plan creates them in order).

---

### Step 9 — Monitoring and telemetry

```
N9K(config)# feature telemetry              ! NX-OS Streaming Telemetry
N9K(config)# telemetry
N9K(config-telemetry)#  destination-group 1
N9K(config-telemetry-dest)#   ip address 192.168.1.60 port 50051 protocol gRPC encoding GPB
N9K(config-telemetry)#  sensor-group 1
N9K(config-telemetry-sensor)#  data-source NX-API
N9K(config-telemetry-sensor)#  path "sys/intf" depth 0  ! interface telemetry
N9K(config-telemetry)#  subscription 1
N9K(config-telemetry-sub)#   dst-grp 1
N9K(config-telemetry-sub)#   snsr-grp 1 sample-interval 30000  ! 30-second interval
```

**Why last:** monitoring is non-functional (depends on all other layers being up to produce
meaningful data). Enabling telemetry on a partially built fabric generates alerts for
conditions that are expected during build.

---

# Part 9 — Hands-on Lab 4: NX-API Automation

> **Lab environment:** Cisco Modeling Labs (CML) Nexus 9000v OR
> DevNet Nexus 9000v sandbox at [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com)
> (free, on-demand, no CML license needed).
>
> **Prerequisite:** NX-API enabled on the target switch (`feature nxapi`).

## Objective

Authenticate to a Nexus 9000v using the NX-API, send a `show version` CLI command,
and parse the JSON response.

## Full Annotated Python Script

```python
#!/usr/bin/env python3
"""
Lab 4: NX-API automation — authenticate, send CLI command, parse JSON response.
Target: Nexus 9000v in CML or DevNet sandbox.
"""

import requests
import json
import urllib3

# Suppress SSL warnings for lab self-signed cert — remove in production
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

# ── Configuration ───────────────────────────────────────────────────────────
SWITCH_IP = "10.10.20.58"          # CML or DevNet sandbox Nexus IP
USERNAME  = "admin"                # NX-OS admin username
PASSWORD  = "Admin_1234!"          # rotate per DevNet sandbox page
PORT      = 443                    # NX-API HTTPS port
BASE_URL  = f"https://{SWITCH_IP}:{PORT}"

# ── NX-API request function ─────────────────────────────────────────────────
def nxapi_request(command: str) -> dict:
    """
    Send a single NX-OS CLI command via NX-API and return the JSON response.
    NX-API CLI mode: POST to /ins with JSON payload.
    """
    headers = {
        "Content-Type": "application/json",
    }
    payload = {
        "ins_api": {
            "version":     "1.0",          # NX-API version
            "type":        "cli_show",     # cli_show = show commands; cli_conf = config
            "chunk":       "0",            # 0 = single response (no chunking)
            "sid":         "1",            # session ID
            "input":       command,        # the actual NX-OS CLI command
            "output_format": "json"        # json or xml
        }
    }

    response = requests.post(
        f"{BASE_URL}/ins",
        auth=(USERNAME, PASSWORD),         # HTTP Basic Auth for NX-API
        headers=headers,
        data=json.dumps(payload),
        verify=False,                      # skip cert verify for lab
        timeout=10                         # seconds
    )

    response.raise_for_status()            # raise exception if HTTP error (4xx/5xx)
    return response.json()

# ── Main ────────────────────────────────────────────────────────────────────
def main():
    print(f"[*] Connecting to {SWITCH_IP} via NX-API...")

    # Send 'show version' command
    result = nxapi_request("show version")

    # Navigate the NX-API JSON response structure
    # Structure: result["ins_api"]["outputs"]["output"]["body"]
    output = result["ins_api"]["outputs"]["output"]

    if output["code"] != "200":
        print(f"[!] NX-API returned error: {output['msg']}")
        return

    body = output["body"]                  # the parsed show version data

    # Extract and print key fields
    print(f"\n[+] NX-OS Version Information:")
    print(f"    Hostname:        {body.get('host_name',       'N/A')}")
    print(f"    NX-OS version:   {body.get('nxos_ver_str',    'N/A')}")
    print(f"    Chassis ID:      {body.get('chassis_id',      'N/A')}")
    print(f"    Uptime:          {body.get('kern_uptm_days',  '0')}d "
                               f"{body.get('kern_uptm_hrs',   '0')}h "
                               f"{body.get('kern_uptm_mins',  '0')}m")

    print(f"\n[*] Raw JSON (first 500 chars): {json.dumps(body)[:500]}")

if __name__ == "__main__":
    main()
```

## Setup Instructions

```bash
# 1. Install requests library (Python 3.8+)
pip3 install requests

# 2. Enable NX-API on the Nexus switch
#    N9K(config)# feature nxapi
#    N9K(config)# nxapi https port 443

# 3. Run the script
python3 lab4_nxapi.py
```

**Expected output:**

```
[*] Connecting to 10.10.20.58 via NX-API...

[+] NX-OS Version Information:
    Hostname:        N9K-Lab
    NX-OS version:   9.3(10)
    Chassis ID:      Nexus9000 C9300v Chassis
    Uptime:          0d 2h 14m
```

## Extension exercises

1. Modify the script to send `show interface summary` and print only interfaces that are `up`.
2. Use `cli_conf` type to push a VLAN configuration (`vlan 100`, `name Lab-VLAN`) via NX-API.
3. Collect `show bgp l2vpn evpn summary` and print the state of each BGP peer.

---

# Part 10 — Hands-on Lab 5: ACI REST API

> **Lab environment:** DevNet ACI Simulator sandbox (always-on, free).
> URL: [https://devnetsandbox.cisco.com](https://devnetsandbox.cisco.com) → ACI Simulator.
> Current APIC address and credentials are listed on the sandbox page.

## Objective

Authenticate to the APIC, create a tenant via POST, and verify it via GET.

## Full Annotated Python Script

```python
#!/usr/bin/env python3
"""
Lab 5: ACI REST API — authenticate to APIC, create a tenant, verify with GET.
Uses the DevNet ACI Simulator sandbox.
"""

import requests
import json
import urllib3

urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

# ── Configuration ───────────────────────────────────────────────────────────
APIC_IP   = "sandboxapicdc.cisco.com"      # DevNet always-on ACI sandbox
USERNAME  = "admin"
PASSWORD  = "!v3G@!4@Y"                    # rotate per sandbox page
BASE_URL  = f"https://{APIC_IP}"

# ── Authentication ──────────────────────────────────────────────────────────
def apic_login(session: requests.Session) -> str:
    """
    POST credentials to APIC aaaLogin endpoint.
    Returns the APIC auth token (set as cookie for subsequent requests).
    """
    login_url = f"{BASE_URL}/api/aaaLogin.json"
    credentials = {
        "aaaUser": {
            "attributes": {
                "name": USERNAME,
                "pwd":  PASSWORD
            }
        }
    }
    resp = session.post(login_url, data=json.dumps(credentials), verify=False)
    resp.raise_for_status()

    token = resp.json()["imdata"][0]["aaaLogin"]["attributes"]["token"]
    session.cookies.set("APIC-cookie", token)   # set auth cookie for all future requests
    print(f"[+] Authenticated to APIC. Token (first 20 chars): {token[:20]}...")
    return token


# ── Create Tenant ───────────────────────────────────────────────────────────
def create_tenant(session: requests.Session, tenant_name: str) -> None:
    """
    POST a new tenant to the APIC using the ACI object model.
    URL: /api/mo/uni.json  (uni = root of the ACI object tree)
    """
    tenant_payload = {
        "fvTenant": {                           # fvTenant = ACI class name for Tenant
            "attributes": {
                "name":  tenant_name,
                "descr": "Created via Python REST API lab"
            }
        }
    }
    url = f"{BASE_URL}/api/mo/uni.json"
    resp = session.post(url, data=json.dumps(tenant_payload), verify=False)
    resp.raise_for_status()
    print(f"[+] Tenant '{tenant_name}' created. HTTP status: {resp.status_code}")


# ── Verify Tenant ───────────────────────────────────────────────────────────
def get_tenant(session: requests.Session, tenant_name: str) -> dict:
    """
    GET the specific tenant object by its Distinguished Name (DN).
    DN format: uni/tn-<tenant_name>
    """
    url = f"{BASE_URL}/api/mo/uni/tn-{tenant_name}.json"
    resp = session.get(url, verify=False)
    resp.raise_for_status()
    data = resp.json()
    return data["imdata"]                       # list of matching objects


# ── Main ────────────────────────────────────────────────────────────────────
def main():
    session = requests.Session()
    tenant_name = "Lab5-Python-Tenant"

    # Step 1: Authenticate
    apic_login(session)

    # Step 2: Create the tenant
    create_tenant(session, tenant_name)

    # Step 3: Verify the tenant exists via GET
    result = get_tenant(session, tenant_name)

    if result:
        attrs = result[0]["fvTenant"]["attributes"]
        print(f"\n[+] Tenant verified:")
        print(f"    Name:  {attrs['name']}")
        print(f"    DN:    {attrs['dn']}")
        print(f"    Descr: {attrs['descr']}")
    else:
        print("[!] Tenant not found — verify the POST succeeded")


if __name__ == "__main__":
    main()
```

## Setup Instructions

```bash
pip3 install requests
python3 lab5_aci_rest.py
```

**Expected output:**

```
[+] Authenticated to APIC. Token (first 20 chars): vK9mXqR4p1nLz3...
[+] Tenant 'Lab5-Python-Tenant' created. HTTP status: 200

[+] Tenant verified:
    Name:  Lab5-Python-Tenant
    DN:    uni/tn-Lab5-Python-Tenant
    Descr: Created via Python REST API lab
```

## Extension exercises

1. Extend the script to create a VRF inside the new tenant using `fvCtx` class.
2. Create a Bridge Domain (`fvBD`) with a subnet and link it to the VRF.
3. Use a `GET` with query filter to list all tenants: `GET /api/node/class/fvTenant.json`.

---

# Part 11 — Hands-on Lab 6: Full CCNP Data Center Capstone

> **Lab environment:** Cisco CML (Nexus 9000v × 4 or more) + DevNet ACI sandbox.
> This lab integrates all three files in this series. Build it sequentially — each phase
> depends on the previous one being verified and stable.

## Capstone Objective

Build a spine-leaf DC fabric with:
- **vPC** between leaf pairs (File 1 Lab 1)
- **VXLAN BGP EVPN** overlay (File 2 Lab 2)
- **ACI tenant policy** with two EPGs and a contract (File 2 Lab 3)
- **UCS service profile concept** applied to a simulated server (conceptual verification)
- **Storage zoning concept** mapped to the UCS/MDS design
- **NX-API and ACI REST automation** applied from Labs 4 and 5
- **End-to-end verification checklist** for all controls

## Capstone Topology

```
         Spine-1 (10.0.0.100)       Spine-2 (10.0.0.101)
              /         \                /         \
             /           \              /           \
      Leaf-1 (10.0.0.1)              Leaf-2 (10.0.0.2)
     ════ vPC peer-link ════
      |                              |
  Server-A (192.168.10.10)      Server-B (192.168.10.20)
  Web-EPG                        App-EPG
```

## Capstone Build Phases

### Phase 1 — Base NX-OS + vPC (File 1)

1. Enable all features on all 4 Nexus nodes.
2. Configure vPC domain 10 between Leaf-1 and Leaf-2 (keepalive → peer-link → member ports).
3. Verify: `show vpc` shows `peer adjacency formed ok` and `vPC keep-alive status: peer is alive`.

### Phase 2 — VXLAN BGP EVPN underlay + overlay (File 2)

4. Configure OSPF underlay on all spine-leaf links and loopbacks.
5. Verify OSPF: `show ospf neighbors` — all neighbors FULL.
6. Configure iBGP EVPN with spines as route reflectors.
7. Configure VLAN 10 → VNI 10010, SVI 192.168.10.1/24, NVE interface on both leaves.
8. Verify: `show bgp l2vpn evpn summary` (Estab), `show nve peers` (remote VTEP shown).

### Phase 3 — ACI tenant policy (DevNet sandbox, File 2)

9. Create tenant `Capstone-Tenant`, VRF `Capstone-VRF`, BD `Capstone-BD`.
10. Create Application Profile `WebApp`, EPGs `Web-EPG` and `App-EPG`.
11. Create Contract `Web-to-App` with filter `TCP port 8080`.
12. Apply: Web-EPG consumes, App-EPG provides.
13. Verify: `moquery -c fvEp` — both servers' MACs/IPs appear in the endpoint table.

### Phase 4 — UCS service profile concept

14. Document the service profile for Server-A: UUID from pool, vNIC MAC from pool,
    boot policy (local disk), firmware policy (target version).
15. Verify the concept: in a UCSM simulator or Intersight sandbox, create one service
    profile from a template and verify the pool-assigned MAC and UUID appear.

### Phase 5 — Storage zoning concept

16. Document the zoning plan: Zone `Web-Server-to-Storage`, VSAN 10,
    members = Server-A WWPN + Storage-Array WWPN.
17. In a DevNet MDS sandbox (if available) or as a configuration exercise, apply the zone
    and activate the zoneset. Verify with `show flogi database vsan 10`.

### Phase 6 — Automation (Labs 4 and 5)

18. Run Lab 4 script (`lab4_nxapi.py`) against Leaf-1 — confirm `show version` returns
    the expected NX-OS version and hostname.
19. Run Lab 5 script (`lab5_aci_rest.py`) against DevNet APIC — confirm
    `Capstone-Python-Tenant` is created and verified.

## End-to-End Verification Checklist

```
Phase 1 — vPC
[ ] show vpc → "peer adjacency formed ok"
[ ] show vpc → "vPC keep-alive status: peer is alive"
[ ] show vpc → "Configuration consistency status: success"
[ ] show port-channel summary → Po1 (peer-link) UP, Po10 (member) UP

Phase 2 — VXLAN BGP EVPN
[ ] show ospf neighbors → all leaf-spine adjacencies FULL
[ ] show ip route ospf → all 4 loopbacks (10.0.0.1-101) in routing table
[ ] show bgp l2vpn evpn summary → all BGP peers Established with prefix count > 0
[ ] show nve peers → remote leaf VTEP visible (10.0.0.2 on Leaf-1)
[ ] show nve vni → VNI 10010 In-Use
[ ] ping 192.168.10.20 source 192.168.10.10 → 5/5 success (Server-A to Server-B)

Phase 3 — ACI
[ ] moquery -c fvTenant → Capstone-Tenant present
[ ] moquery -c fvBD → Capstone-BD present
[ ] moquery -c fvEp → Server-A and Server-B endpoints listed
[ ] curl http://192.168.20.10:8080 from Server-A → success (contract allows)
[ ] curl http://192.168.20.10:9090 from Server-A → timeout/refused (contract blocks)

Phase 4 — UCS
[ ] Service profile template shows pool-assigned UUID, MAC, WWN
[ ] Profile associated to blade → blade discovered in UCSM/Intersight

Phase 5 — Storage
[ ] show flogi database vsan 10 → server HBA and storage target logged in
[ ] show zoneset active vsan 10 → Zone-Web-Server-to-Storage active

Phase 6 — Automation
[ ] lab4_nxapi.py → "NX-OS Version Information" printed with correct hostname
[ ] lab5_aci_rest.py → "Tenant verified: Capstone-Python-Tenant"
```

---

# Part 12 — CCNP Data Center Exam Quick Reference

## DCCOR 350-601 Key Topic Coverage

| Exam Domain | Key Technologies | File(s) |
|---|---|---|
| **1.0 Network** (25%) | Spine-leaf, Nexus families, NX-OS, vPC, VXLAN, BGP EVPN | File 1, File 2 |
| **2.0 Compute** (25%) | UCS Manager, Intersight, service profiles, fabric interconnects | File 2 (Part 4), File 3 (Part 2) |
| **3.0 Storage Network** (20%) | FC, FCoE, iSCSI, MDS zoning, DCB | File 2 (Part 5) |
| **4.0 Automation** (20%) | NX-API, ACI REST, Ansible, Terraform, Python | File 3 (Part 3, Labs 4–5) |
| **5.0 Security** (10%) | CoPP, ACI contracts, microsegmentation, ACL types | File 3 (Part 5) |

## Most-Tested Verification Commands

```
-- vPC
show vpc
show vpc consistency-parameters global
show port-channel summary

-- VXLAN BGP EVPN
show bgp l2vpn evpn summary
show nve peers
show nve vni
show vxlan interface

-- ACI (APIC CLI)
moquery -c fvTenant
moquery -c fvEp
moquery -c vzBrCP

-- FC / MDS
show flogi database vsan 10
show zoneset active vsan 10
show zone vsan 10

-- NX-API
show nxapi
show nxapi sessions

-- General NX-OS
show feature
show version
show module
show interface status
show ip route
```

---

# Part 13 — Series Summary and Study Path to CCIE Data Center

## What This Series Covers

```
basic-ccnp-data-center.md
  ├── CCNP DC exam structure (DCCOR + concentrations)
  ├── Spine-leaf vs 3-tier architecture
  ├── OSI model in the DC (all 7 layers)
  ├── NX-OS fundamentals (features, VDC, NX-OS vs IOS differences)
  ├── vPC complete configuration and logical order
  ├── FEX (Fabric Extender)
  └── Lab 1: vPC in CML

advanced-ccnp-data-center.md
  ├── VXLAN BGP EVPN (encapsulation, control plane, NX-OS config)
  ├── Cisco ACI object model (Tenant/VRF/BD/EPG/Contract)
  ├── ACI configuration walkthrough (GUI + REST API)
  ├── Cisco UCS (service profiles, fabric interconnects, Intersight)
  ├── Storage networking (FC, FCoE, iSCSI, MDS zoning, DCB)
  ├── OSI advanced consolidated table
  └── Labs 2–3: VXLAN EVPN in CML, ACI tenant/EPG in DevNet sandbox

top-level-ccnp-data-center.md (this file)
  ├── ACI Multi-Site and Multi-Pod
  ├── Cisco Intersight + IMM + Terraform
  ├── DC automation (NX-API, ACI REST, Ansible, Terraform)
  ├── HyperFlex HCI
  ├── DC security (Secure Workload, CoPP, PACL/VACL/RACL)
  ├── Cloud integration (ACI Anywhere, hybrid cloud)
  ├── OSI master table (all 7 layers, failure modes, defenses, verification)
  ├── Logical Order: end-to-end DC build
  └── Labs 4–6: NX-API Python, ACI REST Python, full capstone
```

## Path to CCIE Data Center (Expert)

```
CCNP Data Center (this series)
  ↓
CCIE Data Center — Written: 400-007
  Focus areas beyond CCNP:
  ├── Advanced ACI troubleshooting (contract misconfigurations, EP mobility issues)
  ├── Complex VXLAN BGP EVPN topologies (multi-AS, external connectivity Type-5 routes)
  ├── ACI Multi-Site advanced (stretched BDs, inter-site contracts at scale)
  ├── Intersight automation at scale (IaC workflows, GitOps)
  ├── NVMe-oF and Gen-6 FC (32G/64G FC, NVMe namespace management)
  ├── HyperFlex advanced (stretched cluster, Kubernetes integration)
  └── Full lab: 8-hour hands-on lab with multi-vendor, complex topology

Recommended labs for CCIE DC prep:
  ├── Cisco CML: full spine-leaf topology with ACI mode (requires ACI CML image)
  ├── DevNet ACI Multi-Site sandbox: MSO/NDO policy stretching
  ├── Cisco dCloud: pre-built UCS + ACI integrated labs
  └── Practice Terraform state management: drift detection, import existing ACI objects
```

---

## Golden Rules

> **In ACI, nothing talks unless a contract says it can.** The default-deny model means every
> inter-EPG connection requires an explicit contract. Missing a contract is the most common
> ACI troubleshooting finding — always check contracts before blaming the network.

> **Intersight IMM is the future; UCSM is the present.** New hardware requires Intersight.
> Existing UCS B-series estates run UCSM. Know both — the CCNP exam tests both models.

> **Automation enforces state, not just runs once.** A Terraform apply or Ansible playbook
> run once does nothing for drift. Schedule regular `terraform plan` comparisons and Ansible
> compliance playbooks to continuously enforce your desired state.

> **Multi-Site latency tolerance is higher than Multi-Pod.** Multi-Pod needs low latency
> (single fabric illusion); Multi-Site tolerates higher latency because each site has an
> independent APIC cluster. This distinction is an exam trap.

> **CML and DevNet sandboxes are your lab bench.** Packet Tracer does not support NX-OS,
> VXLAN, ACI, or UCS. Use [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com) for
> free access to Nexus, ACI, and UCS environments without a local CML install.

> **OSI is the diagnostic framework, not just a theory topic.** When something breaks in
> the DC, work the OSI layers: L1 (physical errors?), L2 (vPC up? FCoE lossless?),
> L3 (OSPF converged? VTEP routes present?), L4 (UDP 4789 not filtered?), L7 (ACI
> contract allowing the traffic?). Every command in this series maps to a layer for a reason.

---

## Series Cross-References

- File 1: `basic-ccnp-data-center.md` — DC architecture, spine-leaf, NX-OS, vPC, Lab 1
- File 2: `advanced-ccnp-data-center.md` — VXLAN EVPN, ACI, UCS, storage, Labs 2–3
- Supporting: `resources/osi-layer.md`, `resources/loftsallLayers.md` — OSI foundations
- Advanced path: CCIE Data Center written (400-007) → CCIE DC lab (8-hour hands-on)
