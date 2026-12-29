# Advanced CCNP Security — Complete Study Guide (Logical Order)

> **Series position:** This is **File 2 of 3** in the CCNP Security study trilogy.
>
> **Prerequisites — read these first:**
> - `basic-ccnp-security.md` (File 1) — threat landscape, OSI security controls, ASA fundamentals, MPF, Firepower overview
> - CCNA security trilogy: `basic-device-security-day4.md`, `advanced_basic_device_security.md`, `top-level-security.md`
>
> **Continuation:** `top-level-ccnp-security.md` (File 3) — HA, cloud, Zero Trust, automation, compliance

---

## Recommend these rules

- `R1(config)#` = IOS Global Configuration (VPN, routing)
- `R1(config-if)#` = Interface Configuration (VTI, GRE, tunnel)
- `R1(config-ikev2-proposal)#` = IKEv2 proposal sub-mode
- `ISE Admin GUI` = ISE is managed via web; not CLI-only like IOS

Before typing any VPN command, ask yourself:
1. Are the peer IP addresses routing-reachable before I configure the VPN?
2. Do both sides match on all Phase 1 and Phase 2 parameters?
3. Have I verified the tunnel is up before testing end-to-end application traffic?

---

## How This File Fits in Your Study Path

```
basic-ccnp-security.md              → ASA fundamentals, threat landscape, OSI table (File 1)
  ↓
advanced-ccnp-security.md           ← YOU ARE HERE
  ↓                                    VPN deep-dive, ISE, DMVPN, FlexVPN, SSL inspection
top-level-ccnp-security.md          → HA, cloud, Zero Trust, automation, compliance (File 3)
```

```
How this file aligns with your other guides
────────────────────────────────────────────
kali-logical-order/Metasploit-logial-order.md  → pivoting section (Section 5D) = VPN routing applied
cisco-network-packet-tracer/top-level-security.md → Part 3 IPsec/GRE baseline this builds above
basic-ccnp-security.md              → ASA NAT/ACL prerequisites for VPN traffic (File 1)
```

| Topic in this file | OSI layer | Prerequisite |
|---|---|---|
| IKEv2 IPsec site-to-site | L3/L4 | Peer IPs routable, interface up/up |
| VTI (Virtual Tunnel Interface) | L3 | IKEv2 profile configured first |
| DMVPN (mGRE + NHRP + IGP) | L2/L3 | NHRP registration before IGP |
| FlexVPN (IKEv2-based) | L3/L4 | IKEv2 configured first |
| SSL/TLS VPN — AnyConnect | L4/L7 | ASA headend, AAA configured |
| GET VPN | L3 | GDOI key server reachable |
| Cisco ISE — 802.1X | L2/L3 | Switch AAA + RADIUS configured |
| Advanced firewall — SSL inspection | L6 | CA cert, FTD inline mode |
| OSI updated table (VPN/ISE layer map) | L1–L7 | All sections above |

---

# Part 1 — VPN Deep Dive (SVPN Concentration Scope)

## Section 1A — IKEv2 vs IKEv1: Why the Version Matters

| Feature | IKEv1 | IKEv2 |
|---|---|---|
| Number of exchanges | 9 (Main Mode) or 6 (Aggressive Mode) | 4 — single IKE_SA_INIT + IKE_AUTH exchange pair |
| Asymmetric authentication | No — both peers must use the same method | Yes — each peer can use a different auth method |
| Built-in NAT-T | Optional add-on | Mandatory support |
| Dead Peer Detection | Optional add-on | Mandatory support |
| EAP authentication | Not supported in Phase 1 | Supported natively (used for remote-access VPN) |
| Reliability / duplication protection | Absent | Built-in message ID and retransmit |
| Traffic selectors | Simple | Flexible (multiple TS per IKE SA) |
| Exam relevance | SCOR core background + SVPN legacy configs | SVPN primary protocol — most modern deployments |

**Memory hook:** IKEv2 = fewer messages, symmetric or asymmetric auth, mandatory NAT-T and DPD, EAP support. Use IKEv2 for all new deployments.

## Section 1B — IKEv2 IPsec Site-to-Site with VTI

VTI (Virtual Tunnel Interface) replaces the traditional `crypto map` approach. The VTI is a routable interface — you can run routing protocols over it, apply ACLs to it, and use `ip unnumbered` for simplicity. It is the preferred IKEv2 deployment model.

### IKEv2 Configuration Components

| Component | Command | Purpose |
|---|---|---|
| IKEv2 Proposal | `crypto ikev2 proposal` | Encryption, integrity, PRF, DH group for Phase 1 |
| IKEv2 Policy | `crypto ikev2 policy` | Binds proposal to a priority |
| IKEv2 Keyring | `crypto ikev2 keyring` | Pre-shared keys per peer (or wildcard) |
| IKEv2 Profile | `crypto ikev2 profile` | Binds policy + keyring + local/remote identity |
| IPsec Transform-Set | `crypto ipsec transform-set` | Phase 2 encryption and integrity algorithm |
| IPsec Profile | `crypto ipsec profile` | Binds IKEv2 profile + transform-set for use on VTI |
| Tunnel Interface | `interface tunnel N` | The virtual routable interface that carries encrypted traffic |

### Full IKEv2 VTI Configuration — R1 (Hub or Left Peer)

```
! ─── IKEv2 Proposal (Phase 1 algorithms) ───
R1(config)# crypto ikev2 proposal IKEv2-PROPOSAL
R1(config-ikev2-proposal)# encryption aes-cbc-256         ! AES-256 for encryption
R1(config-ikev2-proposal)# integrity sha512               ! SHA-512 for integrity / PRF
R1(config-ikev2-proposal)# group 20                       ! DH group 20 (384-bit ECC — strong)
R1(config-ikev2-proposal)# exit

! ─── IKEv2 Policy (binds proposal to priority) ───
R1(config)# crypto ikev2 policy IKEv2-POLICY
R1(config-ikev2-policy)# proposal IKEv2-PROPOSAL           ! reference the proposal
R1(config-ikev2-policy)# exit

! ─── IKEv2 Keyring (pre-shared key per peer) ───
R1(config)# crypto ikev2 keyring IKEv2-KEYRING
R1(config-ikev2-keyring)# peer R2
R1(config-ikev2-keyring-peer)# address 203.0.113.2        ! R2's public IP
R1(config-ikev2-keyring-peer)# pre-shared-key Str0ngIKEv2Key!   ! both sides must match
R1(config-ikev2-keyring-peer)# exit
R1(config-ikev2-keyring)# exit

! ─── IKEv2 Profile (identity + authentication binding) ───
R1(config)# crypto ikev2 profile IKEv2-PROFILE
R1(config-ikev2-profile)# match identity remote address 203.0.113.2 255.255.255.255   ! who is the remote peer?
R1(config-ikev2-profile)# authentication remote pre-share   ! how the remote authenticates to us
R1(config-ikev2-profile)# authentication local pre-share    ! how we authenticate to the remote
R1(config-ikev2-profile)# keyring local IKEv2-KEYRING       ! where to find the PSK
R1(config-ikev2-profile)# exit

! ─── IPsec Transform-Set (Phase 2 / data encryption) ───
R1(config)# crypto ipsec transform-set TS-AES256 esp-aes 256 esp-sha512-hmac
R1(config-crypto-trans)# mode tunnel                        ! tunnel mode (not transport)
R1(config-crypto-trans)# exit

! ─── IPsec Profile (links everything for use on a tunnel interface) ───
R1(config)# crypto ipsec profile IPSEC-VTI-PROFILE
R1(config-ipsec-profile)# set ikev2-profile IKEv2-PROFILE   ! which IKEv2 profile to use
R1(config-ipsec-profile)# set transform-set TS-AES256       ! which transform-set
R1(config-ipsec-profile)# exit

! ─── Tunnel Interface (the VTI — routable encrypted link) ───
R1(config)# interface tunnel 10
R1(config-if)# ip address 10.10.10.1 255.255.255.252         ! point-to-point /30
R1(config-if)# tunnel source GigabitEthernet 0/0             ! R1's public-facing interface
R1(config-if)# tunnel destination 203.0.113.2                ! R2's public IP
R1(config-if)# tunnel mode ipsec ipv4                        ! IPsec tunnel mode (not GRE)
R1(config-if)# tunnel protection ipsec profile IPSEC-VTI-PROFILE   ! attach the IPsec profile
R1(config-if)# no shutdown
R1(config-if)# exit

! ─── Static route over the tunnel (or use OSPF/EIGRP on the tunnel interface) ───
R1(config)# ip route 10.2.0.0 255.255.255.0 10.10.10.2      ! reach R2's LAN via tunnel
```

### Mirror Configuration for R2

```
! R2 mirrors R1's config with IPs reversed:
R2(config)# crypto ikev2 keyring IKEv2-KEYRING
R2(config-ikev2-keyring)# peer R1
R2(config-ikev2-keyring-peer)# address 203.0.113.1           ! R1's public IP
R2(config-ikev2-keyring-peer)# pre-shared-key Str0ngIKEv2Key!   ! MUST match R1 exactly
R2(config-ikev2-keyring-peer)# exit
R2(config-ikev2-keyring)# exit

R2(config)# crypto ikev2 profile IKEv2-PROFILE
R2(config-ikev2-profile)# match identity remote address 203.0.113.1 255.255.255.255
R2(config-ikev2-profile)# authentication remote pre-share
R2(config-ikev2-profile)# authentication local pre-share
R2(config-ikev2-profile)# keyring local IKEv2-KEYRING
R2(config-ikev2-profile)# exit

R2(config)# interface tunnel 10
R2(config-if)# ip address 10.10.10.2 255.255.255.252
R2(config-if)# tunnel source GigabitEthernet 0/0
R2(config-if)# tunnel destination 203.0.113.1                ! R1's public IP
R2(config-if)# tunnel mode ipsec ipv4
R2(config-if)# tunnel protection ipsec profile IPSEC-VTI-PROFILE
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# ip route 10.1.0.0 255.255.255.0 10.10.10.1      ! reach R1's LAN via tunnel
```

### Verification

```
R1# show crypto ikev2 sa                   ! IKEv2 SA state — look for READY status
R1# show crypto ipsec sa                   ! Phase 2 SA — look for pkts encrypt/decrypt > 0
R1# show interface tunnel 10               ! tunnel interface state: up/up = IKE negotiated
R1# ping 10.10.10.2                        ! ping tunnel peer IP — confirms VTI endpoint
R1# ping 10.2.0.1 source 10.1.0.1         ! end-to-end test through the encrypted tunnel
```

**Reading the output:**

```
show crypto ikev2 sa:
  Tunnel-id Local                 Remote                fvrf/ivrf            Status
  1         203.0.113.1/500       203.0.113.2/500        none/none            READY
                                                         ← READY = IKEv2 Phase 1 up

show crypto ipsec sa:
  #pkts encaps: 100, #pkts encrypt: 100, #pkts digest: 100
  #pkts decaps: 100, #pkts decrypt: 100, #pkts verify: 100
  ← matching encrypt/decrypt counts = bidirectional traffic flowing
```

---

## Section 1C — DMVPN: Hub-and-Spoke at Scale

DMVPN (Dynamic Multipoint VPN) solves a problem that static VTI does not: in a large branch network, every spoke-to-spoke conversation via static VTI must route through the hub — adding delay and consuming hub resources. DMVPN enables spoke-to-spoke tunnels that form dynamically, without the hub being in the data path.

### DMVPN Building Blocks

| Component | Role | Exam relevance |
|---|---|---|
| mGRE (multipoint GRE) | A single tunnel interface that can dynamically communicate with multiple peers | Hub always uses mGRE; spokes may use mGRE (Phase 2/3) or point-to-point GRE (Phase 1) |
| NHRP (Next Hop Resolution Protocol) | Maps tunnel IP (NBMA address) to physical IP — the "address book" for DMVPN | Hub is the NHS (NHRP server); spokes register with the hub on boot |
| IPsec | Encrypts tunnel traffic | Optional but standard — always use with DMVPN in production |
| IGP (OSPF/EIGRP) | Routing over the tunnel — learns LAN prefixes from all spokes | EIGRP or OSPF is configured on the mGRE interface |

### DMVPN Phases

| Phase | Spoke-to-spoke path | How spoke learns the other spoke's NBMA IP |
|---|---|---|
| Phase 1 | Always through hub | Never — spokes do not communicate directly |
| Phase 2 | Direct spoke-to-spoke after hub resolution | Spoke queries NHRP hub for the other spoke's physical IP; hub responds |
| Phase 3 | Direct spoke-to-spoke with traffic optimization | Hub sends NHRP redirect; routing must use next-hop override (`nhrp redirect` + `nhrp shortcut`) |

**When to use each phase:**
- Phase 1: simple hub-and-spoke, no need for spoke-to-spoke — fewest configuration lines
- Phase 2: spoke-to-spoke needed, EIGRP routing (EIGRP split-horizon must be disabled on hub)
- Phase 3: spoke-to-spoke needed, OSPF routing (Phase 3 avoids the OSPF split-horizon issues of Phase 2)

### DMVPN Hub Configuration (Phase 2)

```
! ─── Hub mGRE interface ───
Hub(config)# interface tunnel 100
Hub(config-if)# ip address 10.0.0.1 255.255.255.0           ! DMVPN tunnel subnet
Hub(config-if)# ip nhrp authentication DMVPN-KEY            ! shared NHRP authentication string
Hub(config-if)# ip nhrp map multicast dynamic               ! allow dynamic spoke-to-hub multicast (for EIGRP hellos)
Hub(config-if)# ip nhrp network-id 100                      ! must match on all DMVPN routers
Hub(config-if)# tunnel source GigabitEthernet 0/0           ! hub's public interface
Hub(config-if)# tunnel mode gre multipoint                  ! mGRE — single interface, many peers
Hub(config-if)# tunnel key 100                              ! optional — prevents mixing up multiple DMVPN clouds
Hub(config-if)# ip ospf network broadcast                   ! or: ip eigrp split-horizon disabled
Hub(config-if)# no shutdown
Hub(config-if)# exit

! ─── EIGRP over the DMVPN tunnel ───
Hub(config)# router eigrp 1
Hub(config-router)# network 10.0.0.0 0.0.0.255              ! the DMVPN tunnel subnet
Hub(config-router)# network 10.1.0.0 0.0.0.255              ! the hub's LAN subnet
Hub(config-router)# no auto-summary
Hub(config-router)# exit
```

### DMVPN Spoke Configuration (Phase 2 — Spoke1)

```
Spoke1(config)# interface tunnel 100
Spoke1(config-if)# ip address 10.0.0.2 255.255.255.0        ! unique tunnel IP per spoke
Spoke1(config-if)# ip nhrp authentication DMVPN-KEY         ! must match hub
Spoke1(config-if)# ip nhrp network-id 100                   ! must match hub
Spoke1(config-if)# ip nhrp nhs 10.0.0.1                     ! NHS = Next Hop Server = hub tunnel IP
Spoke1(config-if)# ip nhrp map 10.0.0.1 203.0.113.1         ! static map: hub tunnel IP → hub public IP
Spoke1(config-if)# ip nhrp map multicast 203.0.113.1        ! multicast traffic (EIGRP hellos) → hub
Spoke1(config-if)# tunnel source GigabitEthernet 0/0        ! spoke's public interface
Spoke1(config-if)# tunnel mode gre multipoint               ! mGRE on spoke also (Phase 2 requirement)
Spoke1(config-if)# tunnel key 100
Spoke1(config-if)# no shutdown
Spoke1(config-if)# exit

Spoke1(config)# router eigrp 1
Spoke1(config-router)# network 10.0.0.0 0.0.0.255
Spoke1(config-router)# network 10.2.0.0 0.0.0.255           ! spoke1's LAN subnet
Spoke1(config-router)# no auto-summary
Spoke1(config-router)# exit
```

### DMVPN Verification

```
Hub# show ip nhrp                      ! NHRP cache: spoke tunnel IPs and their physical IPs
Hub# show dmvpn                        ! DMVPN tunnel status and spoke state
Hub# show ip route eigrp               ! EIGRP-learned routes from spokes
Spoke1# show ip nhrp                   ! should show hub entry as static, spoke entries as dynamic
Spoke1# ping 10.0.0.3 source tunnel 100  ! spoke-to-spoke PING (Phase 2 triggers dynamic tunnel)
Spoke1# show ip nhrp detail             ! after the spoke-to-spoke ping — shows dynamic NHRP entry
```

---

## Section 1D — FlexVPN: IKEv2-Based, Smart Defaults

FlexVPN is Cisco's IKEv2-native VPN framework. It provides the same hub-and-spoke and spoke-to-spoke capabilities as DMVPN but uses IKEv2 natively (DMVPN can use IKEv1 or IKEv2 overlay).

**DMVPN vs FlexVPN vs GET VPN — Comparison Table:**

| Feature | DMVPN | FlexVPN | GET VPN |
|---|---|---|---|
| Protocol | NHRP + mGRE + IPsec | IKEv2 + virtual-access interfaces | GDOI (Group Domain of Interpretation) |
| Hub-and-spoke | Yes (Phases 1–3) | Yes | No — any-to-any within the group |
| Spoke-to-spoke | Phase 2 and 3 | Yes | Inherent (no hub in data path) |
| Dynamic spoke registration | Yes (NHRP) | Yes (IKEv2 EAP/certificate-based) | Yes (GDOI group join) |
| IP header preservation | No (outer IP wraps inner) | No | YES — the unique feature |
| Typical use case | Branch-to-DC over internet | Modern replacement for DMVPN | MPLS backbone encryption (private WAN) |
| Routing protocol | EIGRP, OSPF over tunnel | EIGRP, OSPF, BGP over tunnel | Routing is unchanged — GET VPN is transparent |

**GET VPN detail — why it is different:**
GET VPN preserves the original IP header. This means routing (MPLS labels, QoS markings) works unchanged inside the encrypted tunnel. The hub concept does not exist — all group members get the same group key from the Key Server (KS). Group members are Group Members (GM). The key distribution protocol is GDOI (Group Domain of Interpretation), which runs over UDP 848.

---

## Section 1E — SSL/TLS VPN — AnyConnect

Cisco AnyConnect is the SSL/TLS remote-access VPN client. Users install it on a laptop or mobile device, authenticate to an ASA or FTD headend, and receive an IP address from an internal pool — their device appears on the internal network.

### Key Concepts

| Feature | Description | Exam relevance |
|---|---|---|
| Full tunneling | All traffic from the client goes through the VPN | Highest security — prevents split-tunneling bypass |
| Split tunneling | Only traffic to corporate subnets goes through VPN; internet traffic goes direct | Reduces headend bandwidth; accepted risk for most enterprises |
| Posture assessment | AnyConnect checks the endpoint for compliance (AV running, OS patches current) before allowing VPN | Cisco Secure Client + ISE posture |
| DAP (Dynamic Access Policy) | Applies different access rules based on posture or identity | Low-posture device → restricted VLAN; compliant device → full access |
| AnyConnect profiles | XML files pushed from headend to client — configure split tunneling, DNS, proxy | Managed via ASDM or FMC |

### AnyConnect Headend Configuration Overview (ASA)

```
! Pool of IP addresses assigned to VPN clients:
ASA(config)# ip local pool VPN-POOL 10.100.0.1-10.100.0.254 mask 255.255.255.0

! Group policy (applies to all users in the group):
ASA(config)# group-policy ANYCONNECT-GP internal
ASA(config-group-policy)# vpn-tunnel-protocol ssl-client     ! AnyConnect protocol
ASA(config-group-policy)# split-tunnel-policy tunnelspecified ! split tunneling enabled
ASA(config-group-policy)# split-tunnel-network-list value CORP-ROUTES   ! which routes go via VPN
ASA(config-group-policy)# exit

! Tunnel group (connection profile — the entry point clients connect to):
ASA(config)# tunnel-group ANYCONNECT-PROFILE type remote-access
ASA(config)# tunnel-group ANYCONNECT-PROFILE general-attributes
ASA(config-tunnel-general)# address-pool VPN-POOL            ! IP pool to assign
ASA(config-tunnel-general)# default-group-policy ANYCONNECT-GP
ASA(config-tunnel-general)# exit

! AnyConnect image:
ASA(config)# webvpn
ASA(config-webvpn)# enable outside                           ! enable AnyConnect on outside interface
ASA(config-webvpn)# anyconnect image disk0:/anyconnect-win-*.pkg 1
ASA(config-webvpn)# anyconnect enable
ASA(config-webvpn)# exit
```

> **Packet Tracer caveat:** AnyConnect and SSL VPN configuration requires a real ASA (physical or virtual), CML, or the Cisco VIRL/DevNet ASA sandbox. Packet Tracer does not simulate AnyConnect.

---

# Part 2 — Cisco ISE (Identity Services Engine)

## Section 2A — ISE Architecture

ISE is Cisco's AAA and network access control platform. It centralizes authentication, authorization, and policy enforcement for wired, wireless, and VPN access.

| ISE Function | Description | Protocol |
|---|---|---|
| Authentication | Verifies identity: who are you? | RADIUS (802.1X); LDAP/AD lookup |
| Authorization | Defines access: what can you do? | RADIUS Authorization (VSA), SGT assignment |
| Profiling | Identifies device type (iPhone, Windows PC, Cisco IP Phone) | DHCP, HTTP, CDP/LLDP data |
| Posture | Checks endpoint compliance (AV, OS patch level) | AnyConnect posture agent |
| Guest Access | Captive portal for unmanaged devices | HTTP redirect |
| TrustSec | SGT-based micro-segmentation | SGT (Security Group Tag) in Ethernet header |

## Section 2B — 802.1X Authentication

802.1X is the port-based network access control standard. The switch port passes only EAPOL frames until authentication succeeds — no IP traffic, no ARP, nothing.

```
Supplicant (PC with 802.1X client)
    ↕  EAPoL (EAP over LAN) — L2 only, no IP needed
Authenticator (switch port — relay role)
    ↕  RADIUS — the switch sends EAP payloads inside RADIUS to ISE
Authentication Server (ISE)
```

### EAP Type Comparison

| EAP Type | Authentication method | Certificate required | Mutual auth | Exam notes |
|---|---|---|---|---|
| EAP-TLS | Client and server both use certificates | Both sides | Yes | Most secure; requires PKI to issue client certs |
| PEAP (Protected EAP) | Server cert only; client uses MSCHAPv2 or GTC inside the TLS tunnel | Server only | Yes (tunnel) | Most widely deployed; AD credentials inside TLS |
| EAP-FAST | Cisco-developed; PAC (Protected Access Credential) instead of full PKI | Optional | Yes | Fast re-auth; common in Cisco wireless |
| MAB (MAC Auth Bypass) | Not true EAP — the switch sends the device MAC as username/password | None | No | For devices that cannot do 802.1X (printers, IoT) |

### 802.1X Switch Configuration

```
Switch(config)# aaa new-model
Switch(config)# aaa authentication dot1x default group radius      ! 802.1X auth → ISE via RADIUS
Switch(config)# dot1x system-auth-control                          ! enable 802.1X globally

Switch(config)# radius server ISE
Switch(config-radius-server)# address ipv4 10.0.0.100 auth-port 1812 acct-port 1813
Switch(config-radius-server)# key ISE-SharedKey-123                ! must match ISE RADIUS secret
Switch(config-radius-server)# exit

! Configure 802.1X on the access port:
Switch(config)# interface FastEthernet 0/5
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# authentication port-control auto                ! auto = 802.1X required
Switch(config-if)# dot1x pae authenticator                        ! port acts as authenticator
Switch(config-if)# mab                                             ! fallback to MAB if no 802.1X client
Switch(config-if)# authentication order dot1x mab                 ! try dot1x first, then MAB
Switch(config-if)# exit
```

## Section 2C — CoA (Change of Authorization)

CoA allows ISE to push a policy change to a switch **after** a session is already authenticated. Use case: a device passes initial authentication (EAP-TLS) but then fails posture assessment — ISE sends a CoA to the switch to move the device to a quarantine VLAN without requiring it to re-authenticate.

```
! Enable CoA on the switch (ISE initiates the connection):
Switch(config)# aaa server radius dynamic-author
Switch(config-locsvr-da-radius)# client 10.0.0.100 server-key ISE-SharedKey-123   ! ISE IP and key
Switch(config-locsvr-da-radius)# port 3799                                        ! CoA UDP port
Switch(config-locsvr-da-radius)# exit
```

**Verification:**

```
Switch# show authentication sessions                ! all 802.1X sessions with state and VLAN
Switch# show authentication sessions interface fa0/5  ! detail for one port
Switch# debug radius                                ! live RADIUS exchange (high verbosity — use in lab)
```

## Section 2D — TrustSec and Security Group Tags (SGTs)

TrustSec is Cisco's approach to micro-segmentation using **Security Group Tags** (SGTs). A SGT is a 16-bit tag assigned to traffic at the ingress point (switch, ISE, or ASA) based on the user/device identity. Policy decisions downstream use the SGT, not the IP address.

**Why SGT is better than IP-based ACLs for segmentation:**
- IP addresses change (DHCP, mobile users). SGTs stay tied to the identity.
- One SGACL (Security Group ACL) replaces thousands of IP-based ACL entries.
- SGTs are enforced at the egress device — traffic can traverse the network without inspection at every hop.

```
Example:
  Finance user (SGT 10) → Database server (SGT 20)
  Policy: SGT 10 → SGT 20: PERMIT TCP 1433 (SQL)
  
  Developer user (SGT 30) → Database server (SGT 20)
  Policy: SGT 30 → SGT 20: DENY ALL

  The switch enforces the SGACL at the port where the DB server connects.
  No matter what IP the Finance user has (DHCP), the SGT 10 tag travels with the traffic.
```

---

# Part 3 — Advanced Firewall Features

## Section 3A — Application Inspection (Deep Packet Inspection)

Where standard ACLs match port numbers, application inspection (also called DPI — Deep Packet Inspection) looks inside the application payload to identify and control the actual application being used.

**Why port-matching is insufficient:**
- Many applications use dynamic or non-standard ports
- An attacker can run Telnet over port 443 to bypass a firewall that only checks port
- Application inspection validates that traffic claimed to be HTTP actually IS HTTP

**On ASA with MPF:**

```
! HTTP inspection with strict enforcement:
ASA(config)# policy-map type inspect http HTTP-STRICT-INSPECT
ASA(config-pmap)# parameters
ASA(config-pmap-p)# protocol-violation action drop-connection log   ! drop if not valid HTTP
ASA(config-pmap-p)# uri-length max 1024 action drop-connection log  ! limit URI length (stops some SQLi)
ASA(config-pmap-p)# exit
ASA(config-pmap)# exit

ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class HTTP
ASA(config-pmap-c)# inspect http HTTP-STRICT-INSPECT   ! apply the strict HTTP inspection
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit
```

## Section 3B — URL Filtering

URL filtering blocks or allows web access by category, reputation score, or specific URL — independent of IP address (the same IP can serve thousands of domains via SNI).

**On Firepower FTD (via FMC):**
- Access Control Policy → Add Rule → URL tab → Select categories (e.g., block "Gambling", "Adult Content")
- URL reputation: block URLs with reputation score below a threshold (1–5 scale in FTD; 1 = untrusted)
- Custom URL objects: create a list of specific domains to always block or always allow

## Section 3C — SSL/TLS Inspection (Decrypt-Resign)

SSL inspection allows the firewall to decrypt, inspect, and re-encrypt HTTPS traffic. Without SSL inspection, an attacker can deliver malware, C2 beaconing, or data exfiltration over encrypted HTTPS — the firewall sees only an encrypted blob.

**How decrypt-resign works:**

```
Client → [HTTPS request] → FTD
FTD intercepts the TLS handshake
FTD connects to the real server as a client → gets server certificate
FTD creates a NEW certificate for the domain, signed by the FTD's inspection CA
FTD presents this re-signed certificate to the client
Client must trust the FTD inspection CA (deployed via GPO/MDM to all managed endpoints)

Inspection flow:
  Client → (FTD-signed TLS) → FTD (decrypts, inspects, re-encrypts) → (real TLS) → Server
```

**What SSL inspection catches:**
- Malware downloads over HTTPS (file policy inspects the decrypted file)
- C2 beacon traffic (IPS rule matches the decrypted payload)
- Data exfiltration (DLP can inspect the decrypted outbound data)

> **Packet Tracer caveat:** SSL/TLS inspection requires FTD (not classic ASA) and cannot be simulated in Packet Tracer. Use CML with FTDv or the DevNet FTD sandbox.

## Section 3D — IPS Tuning (Snort Rules and Custom Signatures)

Firepower IPS uses Snort as the detection engine. Each rule is a Snort signature with:
- SID (Signature ID)
- Action (alert, drop, reject, pass)
- Protocol, source/dest IP, port
- Options: `content`, `pcre` (regex), `detection_filter`, `threshold`

**Snort rule anatomy:**

```
alert tcp any any -> $HOME_NET 80 (
  msg:"CCNP Lab - SQLi Pattern Detected";
  content:"SELECT * FROM";   nocase;    ! match this string case-insensitively
  sid:9000001;               rev:1;     ! your custom SID (SID > 1,000,000 for custom)
  classtype:web-application-attack;
)
```

**IPS tuning workflow:**
1. Start with a base policy (Connectivity, Balanced, or Security in FTD)
2. Review Intrusion Events in FMC — identify false positives
3. Create overrides for specific SIDs on specific networks to `pass` instead of `drop`
4. Add custom rules for internal applications that Talos does not cover

---

# Part 4 — Security Intelligence

## Section 4A — What Security Intelligence Is

Security Intelligence (SI) blocks traffic based on the **reputation** of an IP, URL, or DNS name before any other policy is applied. It is a pre-filter that runs before the access control policy, reducing load on the IPS engine.

**Three SI feeds on FTD:**

| Feed type | What it blocks | How it works |
|---|---|---|
| IP-based SI | Traffic to/from known malicious IPs | Configured in FMC: Security Intelligence → Network Objects |
| URL-based SI | HTTP/HTTPS to malicious domains | Pre-filter or SSL policy blocks before ACL evaluation |
| DNS-based SI | DNS queries for known malicious domains | DNS Sinkhole — returns a custom IP for blocked domains |

## Section 4B — Cisco Talos

Talos is Cisco's threat intelligence organization. It maintains the SI feeds used by FTD, Umbrella, and Cisco Secure Email. When you configure a "Global Block List" in FMC, you are consuming Talos threat intelligence.

**Talos integration points:**

```
Cisco Umbrella    → DNS-layer blocking (Talos-fed malicious domain list)
FTD/FMC           → SI IP/URL feeds, IPS signature updates (pulled from Talos)
Cisco Secure Email → Reputation filtering on sender IPs and attachments
Secure Endpoint   → AMP file disposition (clean / malicious / unknown → Talos cloud lookup)
```

---

# Part 5 — OSI Model Perspective: CCNP Security Controls by Layer

## Section 5A — Updated OSI Table Including VPN and ISE Controls

| OSI Layer | CCNP Security Technology | Attack vector | Control mechanism | Verification |
|---|---|---|---|---|
| **L1 — Physical** | Physical infrastructure | Hardware keylogger, tap | Physical access control, Cisco ISE profiling (device fingerprint) | `show ip dhcp binding` (ISE profiling via DHCP) |
| **L2 — Data Link** | Ethernet, 802.11, 802.1X, DMVPN overlay | ARP spoofing, rogue AP, VLAN hopping, unauthorized device | DAI, 802.1X (ISE), TrustSec SGT at ingress, DMVPN mGRE isolation | `show authentication sessions`, `show ip arp inspection` |
| **L3 — Network** | IPsec headers, IP routing, uRPF | IP spoofing, route injection, unencrypted WAN traffic | IPsec (IKEv2 VTI/DMVPN), routing auth (MD5/SHA OSPF/EIGRP/BGP), uRPF | `show crypto ipsec sa`, `show crypto ikev2 sa` |
| **L4 — Transport** | TCP/UDP, IKE (UDP 500/4500) | SYN flood, UDP amplification, IKE pre-share brute-force | ASA connection limits (MPF), CoPP, IKEv2 (fewer round-trips vs IKEv1) | `show conn count`, `show policy-map control-plane` |
| **L5 — Session** | IKEv2 SA, TLS session, GRE session | Session hijacking, replay attacks | IKEv2 replay protection (message-id), TLS session renegotiation protection | `show crypto ikev2 sa detail`, `show ssl` |
| **L6 — Presentation** | TLS/SSL, certificate encoding | SSL stripping, downgrade to TLS 1.0, certificate spoofing | SSL/TLS inspection (FTD decrypt-resign), minimum TLS version enforcement | `show tls-proxy sessions`, FMC SSL policy events |
| **L7 — Application** | HTTP, DNS, SMTP, FTP, Snort | XSS, SQLi, DNS poisoning, email phishing, file-based malware | Firepower IPS (Snort), AMP (file hash), Cisco Secure Email, Umbrella DNS, DAP (AnyConnect posture) | FMC Intrusion Events, `show service-policy inspect`, AMP dashboard |

---

# Part 6 — Logical Order: Deploying DMVPN Phase 2 from Scratch

Each step depends on the previous. Skip a step and the next one silently fails or the network routes incorrectly.

---

## Step 0 — Verify IP Addressing and Physical Reachability

```
! On Hub:
Hub# show interface gigabitEthernet 0/0    ! confirm public IP is assigned
Hub# ping 203.0.113.11                     ! ping Spoke1's public IP — must succeed

! On Spoke1:
Spoke1# ping 203.0.113.1                   ! ping Hub public IP — must succeed
```

**Why first:** the DMVPN tunnel relies on UDP packets reaching the physical peer IP. If routing doesn't work at Layer 3 before the tunnel is configured, no amount of NHRP or mGRE configuration will make it work.

---

## Step 1 — Configure mGRE Interface on Hub BEFORE NHRP

```
Hub(config)# interface tunnel 100
Hub(config-if)# ip address 10.0.0.1 255.255.255.0
Hub(config-if)# tunnel source GigabitEthernet 0/0
Hub(config-if)# tunnel mode gre multipoint              ! mGRE must exist before NHRP references it
Hub(config-if)# no shutdown
Hub(config-if)# exit
```

**Why mGRE before NHRP:** NHRP is a protocol that runs *over* the mGRE interface. If the tunnel interface is not in `up/up` state, NHRP registrations from spokes will not arrive.

---

## Step 2 — Configure NHRP on Hub

```
Hub(config)# interface tunnel 100
Hub(config-if)# ip nhrp authentication DMVPN-KEY        ! authentication string — same on all DMVPN routers
Hub(config-if)# ip nhrp map multicast dynamic           ! allow spokes to register dynamic multicast maps
Hub(config-if)# ip nhrp network-id 100                  ! DMVPN cloud identifier — must be same everywhere
Hub(config-if)# exit
```

**Why NHRP after mGRE:** NHRP entries require the tunnel interface to exist. The hub as the NHS (Next Hop Server) must be reachable before spokes can register.

---

## Step 3 — Configure mGRE and NHRP on Spoke1

```
Spoke1(config)# interface tunnel 100
Spoke1(config-if)# ip address 10.0.0.2 255.255.255.0
Spoke1(config-if)# tunnel source GigabitEthernet 0/0
Spoke1(config-if)# tunnel mode gre multipoint
Spoke1(config-if)# ip nhrp authentication DMVPN-KEY     ! must match hub
Spoke1(config-if)# ip nhrp network-id 100               ! must match hub
Spoke1(config-if)# ip nhrp nhs 10.0.0.1                 ! Hub is the Next Hop Server
Spoke1(config-if)# ip nhrp map 10.0.0.1 203.0.113.1    ! static NHRP: hub tunnel IP → hub public IP
Spoke1(config-if)# ip nhrp map multicast 203.0.113.1   ! send EIGRP multicast toward hub
Spoke1(config-if)# no shutdown
Spoke1(config-if)# exit
```

**Why NHRP registration before IGP:** When the spoke comes up, it registers its own tunnel IP → public IP mapping with the hub. The hub needs this mapping in its NHRP cache *before* it can resolve spoke-to-spoke queries. The IGP in Step 4 runs over the tunnel — if NHRP hasn't registered, EIGRP hellos from spokes may not reach the hub.

---

## Step 4 — Configure IGP Over the Tunnel

```
! EIGRP on Hub:
Hub(config)# router eigrp 1
Hub(config-router)# network 10.0.0.0 0.0.0.255          ! DMVPN subnet
Hub(config-router)# network 10.1.0.0 0.0.0.255          ! hub LAN
Hub(config-router)# no auto-summary
Hub(config-router)# exit
Hub(config)# interface tunnel 100
Hub(config-if)# no ip split-horizon eigrp 1              ! REQUIRED on hub — allows hub to advertise spoke routes back to spokes
Hub(config-if)# exit

! EIGRP on Spoke1:
Spoke1(config)# router eigrp 1
Spoke1(config-router)# network 10.0.0.0 0.0.0.255
Spoke1(config-router)# network 10.2.0.0 0.0.0.255       ! spoke1 LAN
Spoke1(config-router)# no auto-summary
Spoke1(config-router)# exit
```

**Why split-horizon disabled on hub:** EIGRP split-horizon prevents a router from advertising a route back out the same interface it learned it from. On the hub's mGRE interface, all spokes appear as "one interface." Without disabling split-horizon, the hub will not advertise Spoke1's LAN prefix to Spoke2 — spokes cannot learn each other's routes. This is a classic DMVPN Phase 2 failure mode.

---

## Step 5 — Add IPsec Profile to the Tunnel (encrypt DMVPN traffic)

```
! Configure IKEv2 (or IKEv1 ISAKMP) first (see Section 1B for IKEv2 detail):
Hub(config)# crypto ipsec profile DMVPN-IPSEC
Hub(config-ipsec-profile)# set ikev2-profile IKEv2-PROFILE
Hub(config-ipsec-profile)# set transform-set TS-AES256
Hub(config-ipsec-profile)# exit

Hub(config)# interface tunnel 100
Hub(config-if)# tunnel protection ipsec profile DMVPN-IPSEC   ! attach IPsec to the mGRE interface
Hub(config-if)# exit
```

**Why IPsec profile attached to tunnel interface (not crypto map):** VTI and DMVPN use `tunnel protection` instead of the legacy `crypto map` approach. The IPsec profile must be configured (and the IKEv2 profile + keyring must be valid) before you attach it. Attaching an incomplete IPsec profile causes the tunnel to stay down.

---

## Step 6 — Verify Routing Before Testing Spoke-to-Spoke

```
Hub# show ip nhrp                          ! should show Spoke1 and Spoke2 NHRP registrations
Hub# show dmvpn                            ! DMVPN state: INTF, NBMA, Tunnel, State, UpTime
Hub# show ip route eigrp                   ! should include spoke LANs (10.2.0.0, 10.3.0.0)
Spoke1# show ip route                      ! should include hub LAN and Spoke2's LAN via hub
Spoke1# ping 10.3.0.1 source 10.2.0.1     ! spoke-to-spoke PING (triggers NHRP resolution in Phase 2)
Spoke1# show ip nhrp                       ! after ping: should show Spoke2's entry as dynamic
Hub# show crypto ikev2 sa                  ! IPsec SA for spoke1-to-hub and spoke1-to-spoke2
```

---

# Part 7 — Hands-on Lab 2: Site-to-Site IKEv2 IPsec VTI in Packet Tracer

> **Packet Tracer caveat:** IKEv2 VTI is partially supported in recent Packet Tracer versions (PT 8.2+). The `crypto ikev2` commands may be accepted but tunnel establishment may not fully complete in all PT releases. For verified IPsec VTI practice, use CML or GNS3 with IOS-XE 16.x+.

## Lab Topology

```
[LAN-A: 10.1.0.0/24]
  PC-A (10.1.0.10/24, gateway 10.1.0.1)
  R1 Gi0/0: 10.1.0.1/24
  R1 Gi0/1: 203.0.113.1/30 ───── (simulated internet) ───── R2 Gi0/1: 203.0.113.2/30
                                                              R2 Gi0/0: 10.2.0.1/24
                                                              PC-B (10.2.0.10/24, gateway 10.2.0.1)
  R1 Tunnel10: 10.10.10.1/30 ═══════ (IPsec encrypted) ═══ R2 Tunnel10: 10.10.10.2/30
                                      [LAN-B: 10.2.0.0/24]
```

## Full Configuration

**R1:**

```
! Physical interfaces
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip address 10.1.0.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2        ! default route toward internet

! IKEv2 Proposal
R1(config)# crypto ikev2 proposal PROP1
R1(config-ikev2-proposal)# encryption aes-cbc-256
R1(config-ikev2-proposal)# integrity sha256
R1(config-ikev2-proposal)# group 14
R1(config-ikev2-proposal)# exit

R1(config)# crypto ikev2 policy POL1
R1(config-ikev2-policy)# proposal PROP1
R1(config-ikev2-policy)# exit

R1(config)# crypto ikev2 keyring KR1
R1(config-ikev2-keyring)# peer R2
R1(config-ikev2-keyring-peer)# address 203.0.113.2
R1(config-ikev2-keyring-peer)# pre-shared-key LabVPNKey123!
R1(config-ikev2-keyring-peer)# exit
R1(config-ikev2-keyring)# exit

R1(config)# crypto ikev2 profile PROF1
R1(config-ikev2-profile)# match identity remote address 203.0.113.2 255.255.255.255
R1(config-ikev2-profile)# authentication remote pre-share
R1(config-ikev2-profile)# authentication local pre-share
R1(config-ikev2-profile)# keyring local KR1
R1(config-ikev2-profile)# exit

R1(config)# crypto ipsec transform-set TS1 esp-aes 256 esp-sha256-hmac
R1(config-crypto-trans)# mode tunnel
R1(config-crypto-trans)# exit

R1(config)# crypto ipsec profile IPSEC1
R1(config-ipsec-profile)# set ikev2-profile PROF1
R1(config-ipsec-profile)# set transform-set TS1
R1(config-ipsec-profile)# exit

! VTI Tunnel interface
R1(config)# interface tunnel 10
R1(config-if)# ip address 10.10.10.1 255.255.255.252
R1(config-if)# tunnel source GigabitEthernet 0/1
R1(config-if)# tunnel destination 203.0.113.2
R1(config-if)# tunnel mode ipsec ipv4
R1(config-if)# tunnel protection ipsec profile IPSEC1
R1(config-if)# no shutdown
R1(config-if)# exit

! Route to LAN-B via tunnel
R1(config)# ip route 10.2.0.0 255.255.255.0 10.10.10.2
```

**R2 (mirror with IPs reversed):**

```
R2(config)# interface GigabitEthernet 0/1
R2(config-if)# ip address 203.0.113.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface GigabitEthernet 0/0
R2(config-if)# ip address 10.2.0.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1

R2(config)# crypto ikev2 proposal PROP1
R2(config-ikev2-proposal)# encryption aes-cbc-256
R2(config-ikev2-proposal)# integrity sha256
R2(config-ikev2-proposal)# group 14
R2(config-ikev2-proposal)# exit
R2(config)# crypto ikev2 policy POL1
R2(config-ikev2-policy)# proposal PROP1
R2(config-ikev2-policy)# exit
R2(config)# crypto ikev2 keyring KR1
R2(config-ikev2-keyring)# peer R1
R2(config-ikev2-keyring-peer)# address 203.0.113.1
R2(config-ikev2-keyring-peer)# pre-shared-key LabVPNKey123!   ! MUST match R1 exactly
R2(config-ikev2-keyring-peer)# exit
R2(config-ikev2-keyring)# exit
R2(config)# crypto ikev2 profile PROF1
R2(config-ikev2-profile)# match identity remote address 203.0.113.1 255.255.255.255
R2(config-ikev2-profile)# authentication remote pre-share
R2(config-ikev2-profile)# authentication local pre-share
R2(config-ikev2-profile)# keyring local KR1
R2(config-ikev2-profile)# exit
R2(config)# crypto ipsec transform-set TS1 esp-aes 256 esp-sha256-hmac
R2(config-crypto-trans)# mode tunnel
R2(config-crypto-trans)# exit
R2(config)# crypto ipsec profile IPSEC1
R2(config-ipsec-profile)# set ikev2-profile PROF1
R2(config-ipsec-profile)# set transform-set TS1
R2(config-ipsec-profile)# exit
R2(config)# interface tunnel 10
R2(config-if)# ip address 10.10.10.2 255.255.255.252
R2(config-if)# tunnel source GigabitEthernet 0/1
R2(config-if)# tunnel destination 203.0.113.1
R2(config-if)# tunnel mode ipsec ipv4
R2(config-if)# tunnel protection ipsec profile IPSEC1
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 10.1.0.0 255.255.255.0 10.10.10.1
```

## Verification

```
! Trigger IKEv2 negotiation with a ping across the tunnel:
R1# ping 10.10.10.2                       ! should succeed once IKEv2 negotiates

! Check IKEv2 SA:
R1# show crypto ikev2 sa
Expected: Local 203.0.113.1/500, Remote 203.0.113.2/500, Status: READY

! Check IPsec SA:
R1# show crypto ipsec sa
Expected: #pkts encaps and #pkts encrypt both > 0 after traffic

! End-to-end test:
R1# ping 10.2.0.10 source 10.1.0.1       ! traffic traverses IPsec tunnel
```

---

# Part 8 — Hands-on Lab 3: DMVPN Phase 2 in Packet Tracer

> **Packet Tracer caveat:** mGRE and NHRP are supported in PT for routers. EIGRP over DMVPN works. IPsec overlay on DMVPN may be limited — focus on the mGRE + NHRP + EIGRP mechanics first, then add IPsec in CML.

## Lab Topology

```
[Spoke1 LAN 10.2.0.0/24]                              [Spoke2 LAN 10.3.0.0/24]
  Spoke1 Gi0/0: 10.2.0.1/24                             Spoke2 Gi0/0: 10.3.0.1/24
  Spoke1 Gi0/1: 203.0.113.11/30                         Spoke2 Gi0/1: 203.0.113.21/30
         |                                                      |
   (internet) ─────────────── Hub ──────────────────── (internet)
                     Hub Gi0/0: 203.0.113.1/30
                     Hub Gi0/1: 203.0.113.9/30
                     Hub Gi0/2: 10.1.0.1/24  [Hub LAN]
  Tunnel100 on all three: 10.0.0.x/24
  Hub = 10.0.0.1, Spoke1 = 10.0.0.2, Spoke2 = 10.0.0.3
```

## Expected Results After Configuration

```
1. Hub# show ip nhrp
   → shows Spoke1: 10.0.0.2 → 203.0.113.11 (dynamic)
   → shows Spoke2: 10.0.0.3 → 203.0.113.21 (dynamic)

2. Spoke1# show ip route eigrp
   → 10.3.0.0/24 via 10.0.0.1 (through hub — Phase 2: direct tunnel not yet formed)

3. Spoke1# ping 10.3.0.1 source 10.2.0.1
   → succeeds; first packets via hub, subsequent packets via direct spoke-to-spoke

4. Spoke1# show ip nhrp
   → shows dynamic entry: 10.0.0.3 → 203.0.113.21 (Spoke2's public IP resolved via hub)
```

---

# Part 9 — Command Quick-Reference Table

| Category | Command | Mode | Purpose |
|---|---|---|---|
| **IKEv2** | `show crypto ikev2 sa` | Privileged | IKEv2 Phase 1 SA state (READY = up) |
| **IKEv2** | `show crypto ikev2 sa detail` | Privileged | SA counters, algorithms, lifetime |
| **IPsec** | `show crypto ipsec sa` | Privileged | Phase 2 SA encrypt/decrypt packet counts |
| **IPsec** | `show crypto session` | Privileged | Summary of all VPN sessions |
| **DMVPN** | `show dmvpn` | Privileged | DMVPN tunnel states and spoke list |
| **DMVPN** | `show ip nhrp` | Privileged | NHRP cache: tunnel IP → NBMA IP mapping |
| **DMVPN** | `show ip nhrp detail` | Privileged | Per-entry NHRP detail with timers |
| **Tunnel** | `show interface tunnel N` | Privileged | Tunnel interface state: up/up = IKEv2 negotiated |
| **802.1X** | `show authentication sessions` | Privileged | All 802.1X/MAB sessions with state |
| **802.1X** | `show authentication sessions interface fa0/5` | Privileged | Per-port 802.1X detail |
| **RADIUS** | `debug radius` | Privileged | Live RADIUS exchange (high verbosity) |
| **Route** | `show ip route` | Privileged | Routing table — confirm routes over tunnel |
| **MPF** | `show service-policy inspect http` | Privileged | HTTP inspection hit counter |

---

# Golden Rules — Advanced CCNP Security

> **Verify physical reachability before configuring any VPN.** IKEv2 negotiates over UDP 500 and 4500 (NAT-T). If the peer's public IP is not routable, no crypto configuration will help.

> **IKEv2 parameters must match exactly on both peers.** A single mismatch in proposal (encryption algorithm, DH group) or keyring (pre-shared key) causes the SA to fail silently. `show crypto ikev2 sa` shows no entry at all — check with `debug crypto ikev2` to find the mismatch.

> **DMVPN EIGRP split-horizon MUST be disabled on the hub's tunnel interface.** Without `no ip split-horizon eigrp 1`, spokes cannot learn each other's LAN prefixes — a failure that looks like a routing problem but is actually a DMVPN configuration issue.

> **NHRP registration must succeed before IGP adjacency forms.** If the NHRP static map (`ip nhrp map`) on the spoke points to the wrong hub public IP, EIGRP hellos will never reach the hub. Verify `show ip nhrp` first.

> **For 802.1X, the user database must exist on ISE before the switch sends RADIUS requests.** A switch that sends a RADIUS request to an ISE server with no matching policy returns an Access-Reject — the port stays unauthorized and the endpoint cannot connect.

> **SSL inspection requires endpoint trust of the inspection CA.** If the FTD's inspection CA certificate is not trusted by browsers, every HTTPS site will show a certificate error. Deploy the CA certificate via GPO before enabling SSL inspection in production.
