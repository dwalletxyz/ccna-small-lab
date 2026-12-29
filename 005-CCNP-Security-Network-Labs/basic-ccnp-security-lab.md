# Basic CCNP Security — Network Lab Guide (Logical Order)

> **Series position:** This is **Lab File 1 of 3** in the CCNP Security Network Lab series.
>
> **Companion theory docs (read these for concepts — this file is hands-on only):**
> - `/home/hakara/Documents/ccna/CCNP Security/basic-ccnp-security.md` — threat landscape, OSI security controls, ASA architecture, MPF, Firepower overview
> - `/home/hakara/Documents/ccna/CCNP Security/advanced-ccnp-security.md` — IKEv2, DMVPN, ISE, SSL inspection theory
>
> **Continuation lab docs:**
> - `advanced-ccnp-security-lab.md` (Lab File 2) — IKEv2 IPsec, AnyConnect, DMVPN, ISE 802.1X, FTD
> - `top-level-ccnp-security-lab.md` (Lab File 3) — multi-context, ZBF, CoPP, automation, capstone
>
> **CCNA prerequisites:** Complete the CCNA security trilogy before starting these labs:
> - `cisco-network-packet-tracer/basic-device-security-day4.md`
> - `cisco-network-packet-tracer/advanced_basic_device_security.md`
> - `cisco-network-packet-tracer/top-level-security.md`

---

## Recommend these rules

- `ASA(config)#` = ASA Global Configuration mode
- `ASA(config-if)#` = ASA Interface Configuration mode
- `ASA(config-network-object)#` = NAT object sub-mode
- `ASA(config-cmap)#` = Class-map sub-mode (MPF)
- `ASA(config-pmap)#` = Policy-map sub-mode (MPF)

Before typing any lab command, ask yourself:

1. What mode am I currently in?
2. Is this command ASA syntax or IOS syntax? (they differ significantly)
3. Have I completed the dependency step above this one?

---

## How This File Fits in the Study Path

```
CCNA trilogy (cisco-network-packet-tracer/)
  ↓
CCNP Security theory (CCNP Security/)
  basic-ccnp-security.md → advanced-ccnp-security.md → top-level-ccnp-security.md
  ↓
CCNP Security Network Lab (THIS FOLDER — CCNP Security - Network Lab/)
  basic-ccnp-security-lab.md   ← YOU ARE HERE
  advanced-ccnp-security-lab.md
  top-level-ccnp-security-lab.md
  ↓
CCIE Security — full multi-vendor lab depth
```

```
Topic in this file                 OSI Layer    Lab environment
────────────────────────────────────────────────────────────────
Lab environment setup              All          CML / GNS3 / EVE-NG / DevNet
OSI perspective table              L1–L7        Mapped to each lab exercise
Lab 1: ASA baseline config         L2–L7        CML ASAv or GNS3 ASAv
Lab 2: ASA 3-zone DMZ              L2–L7        CML ASAv
Lab 3: ASA Active/Standby HA       L3–L7        CML ASAv pair
Logical order: ASA deployment      L1–L7        All environments
```

---

# Part 0 — Lab Environment Setup

## Section 0A — Simulator Comparison Table

| Feature | CML (Cisco Modeling Labs) | GNS3 | EVE-NG |
|---|---|---|---|
| **Cost** | Licensed (DevNet free tier available) | Free + paid for some images | Community free; Pro paid |
| **ASAv support** | Native — ASAv image included | Yes — requires Cisco-licensed ASAv image | Yes — requires image |
| **FTDv support** | Native in CML 2.x | Possible but resource-heavy | Yes — resource-heavy |
| **ISE support** | Full ISEv VM node | VMware passthrough or separate VM | VMware integration |
| **IOS-XE support** | Native (CSR1000v, IOSv) | Yes — with IOS images | Yes |
| **API / automation** | Full REST API, Python CML library | Limited | Limited |
| **Recommended for** | CCNP/CCIE production-quality labs | Learning ASA/IOS without CML license | Multi-vendor labs |
| **DevNet sandbox** | Always-On ASA and ISE sandboxes | N/A | N/A |

**Decision guide:**
- You have a CML license → use CML for all labs in this series. Node types used: `asav`, `iosv`, `csr1000v`.
- No CML license → use GNS3 with the ASAv `.qcow2` image (requires Cisco CCO account).
- Want zero setup → use **DevNet Always-On sandboxes** for initial exploration (read below).

## Section 0B — DevNet Always-On Sandboxes (Zero-Install Practice)

Cisco DevNet provides always-on lab devices you can SSH or API into immediately:

```
ASA Always-On:
  URL:       https://devnetsandbox.cisco.com/DevNet/catalog/open/ASA
  SSH:       ssh developer@sandbox-asa.cisco.com -p 8022
  Username:  developer
  Password:  C1sco12345
  REST API:  https://sandbox-asa.cisco.com (basic HTTPS API)

ISE Always-On:
  URL:       https://devnetsandbox.cisco.com/DevNet/catalog/open/ISE
  Admin GUI: https://sandbox-ise.cisco.com (admin/C1sco12345)
  RADIUS:    Use for 802.1X lab integration
```

> These are shared environments. Do not store sensitive configurations. Reset to defaults after testing using `write erase` and `reload` (always check with the sandbox terms first).

## Section 0C — Recommended CML Node Images

| Node type | CML image name | vCPU | RAM | Purpose in these labs |
|---|---|---|---|---|
| ASAv | `asav` | 1 | 2 GB | Firewall — Labs 1, 2, 3 |
| IOS-XE (CSR) | `csr1000v` | 1 | 3 GB | DMVPN hub/spoke, CoPP — Labs 6, 11 |
| IOSv | `iosv` | 1 | 512 MB | Branch routers, switch simulation |
| FTDv | `ftdv` | 4 | 8 GB | Firepower labs — Lab 8 |
| ISE | `ise` | 4 | 16 GB | 802.1X — Lab 7 |
| Linux host | `ubuntu` | 1 | 1 GB | Test clients, Python scripts |

**Minimum host system for the capstone lab (Lab 14):**
- CPU: 8 cores (Intel/AMD with VT-x/AMD-V enabled in BIOS)
- RAM: 32 GB
- Disk: 100 GB SSD
- OS: CML runs as a VM on ESXi, KVM, or bare-metal on Ubuntu Server

## Section 0D — System Requirements Check

```bash
# On Linux — verify virtualization is enabled before starting CML
grep -E "vmx|svm" /proc/cpuinfo | head -5
# vmx = Intel VT-x; svm = AMD-V — at least one must appear

# Check available RAM
free -h

# Check available disk
df -h /

# Check KVM acceleration (CML on Linux)
sudo kvm-ok   # from cpu-checker package
```

---

# Part 1 — OSI Model: Lab Exercise Mapping (Full 7 Layers)

This table is your navigation guide. Every lab exercise in this series is anchored to one or more OSI layers. When a lab fails, the layer column tells you where to start troubleshooting.

| OSI Layer | Protocol / Technology | Lab Exercise That Validates It | Verification Command | Failure Symptom |
|---|---|---|---|---|
| **L1 — Physical** | Interfaces, cables, link state | Lab 1 Step 0: `show interface` — confirm up/up before any config | `show interface GigabitEthernet 0/0` | Interface shows `down/down` — cable or CML link not connected |
| **L2 — Data Link** | Ethernet, VLAN, ARP, 802.1X | Lab 2: ASA security-level and VLAN sub-interfaces; Lab 7: 802.1X on switch | `show interface`, `show vlan`, `show authentication sessions` | No ARP replies; MAC not learned; 802.1X port stuck in unauthorized |
| **L3 — Network** | IP, ICMP, routing, NAT | Lab 1: NAT/PAT config and default route; Lab 3: failover link IPs | `show xlate`, `show route`, `show failover` | No translations in `show xlate`; ping fails across zones |
| **L4 — Transport** | TCP, UDP, port filtering | Lab 1: ACL filtering HTTP port 80; MPF connection limits | `show conn count`, `show access-list` | ACL hit count not incrementing; connections blocked unexpectedly |
| **L5 — Session** | NetBIOS, SQL sessions, stateful | Lab 1: MPF stateful inspection — ASA tracks connection state | `show conn detail`, `show asp table classify` | Stateful inspection failing; return traffic dropped |
| **L6 — Presentation** | TLS/SSL, encoding | Lab 2: HTTPS to DMZ server traversal; SSH management | `show ssl`, `show crypto key mypubkey rsa` | SSH refused; TLS negotiation failure |
| **L7 — Application** | HTTP, DNS, SMTP, FTP | Lab 1: MPF `inspect http`; Lab 2: inbound HTTP through ACL | `show service-policy`, `show conn` | Application inspection dropping valid traffic; HTTP 403/reset |

> **OSI troubleshooting discipline:** always start at Layer 1 (`show interface` — is the link up?) and work upward. A Layer 3 routing problem cannot be fixed by editing an ACL at Layer 4. This discipline carries directly from `ios-cli-modes-and-osi-logical-order.md`.

---

# Part 2 — Lab 1: ASA Full Baseline Configuration

## Topology Description

```
[Linux Client]─────[Gi0/1]─ASAv─[Gi0/0]─────[ISP Router]─────Internet
  192.168.1.10/24        inside           outside
                     192.168.1.1/24    203.0.113.1/30 ← 203.0.113.2 = ISP GW

[DMZ Web Server]───[Gi0/2]
  172.16.1.10/24       dmz
                   172.16.1.1/24

Management:
  ASAv Gi0/3 (management, 192.168.100.1/24) ← SSH + ASDM access from management PC
```

> **CML topology:** create one `asav` node, one `iosv` node (ISP router), two `ubuntu` nodes (client and DMZ server), and one more `ubuntu` for the management PC. Connect links as shown above.
>
> **GNS3 topology:** same nodes; use ASAv `.qcow2` image. Add a Cloud node for internet simulation.
>
> **DevNet sandbox:** SSH to `sandbox-asa.cisco.com:8022` — interface names may differ; adapt accordingly.

## Step-by-Step Configuration

### Step 1 — Set Device Identity (OSI: Management plane)

```asa
! Mode: rommon or initial setup dialog — accept defaults and reach ASA(config)#
ASA> enable
ASA# configure terminal

ASA(config)# hostname ASA-LAB          ! device identity — appears in syslog and certificates
ASA(config)# domain-name lab.local     ! required for RSA key generation (SSH)
```

> **Why first:** hostname and domain name seed the RSA key name (`ASA-LAB.lab.local`). SSH is unusable without keys; skip this step and Step 4 fails.

### Step 2 — Configure Interfaces with Security Levels (OSI: L2/L3)

```asa
! Mode: ASA(config)# → ASA(config-if)#

ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# nameif inside                     ! human-readable name used in NAT/ACL rules
ASA(config-if)# security-level 100               ! 100 = most trusted; inside users can reach DMZ/outside
ASA(config-if)# ip address 192.168.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/0
ASA(config-if)# nameif outside                    ! the internet-facing interface
ASA(config-if)# security-level 0                 ! 0 = least trusted
ASA(config-if)# ip address 203.0.113.1 255.255.255.252
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/2
ASA(config-if)# nameif dmz                        ! semi-trusted zone for public-facing servers
ASA(config-if)# security-level 50                ! traffic from inside (100) → dmz (50) is permitted by default
ASA(config-if)# ip address 172.16.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/3
ASA(config-if)# nameif management                 ! out-of-band management interface
ASA(config-if)# security-level 100               ! treat management like inside
ASA(config-if)# ip address 192.168.100.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit
```

### Step 3 — Default Route (OSI: L3)

```asa
! Mode: ASA(config)#

ASA(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2
!             ^interface    ^destination     ^ISP next-hop
! Without this, PAT translates but drops — ASA has no path to the internet
```

### Step 4 — SSH and ASDM Management Access (OSI: L7 management)

```asa
! Mode: ASA(config)#

ASA(config)# username admin privilege 15 password Str0ngP@ss   ! local admin account
ASA(config)# aaa authentication ssh console LOCAL               ! SSH authenticates against LOCAL DB
ASA(config)# aaa authentication http console LOCAL              ! ASDM authenticates against LOCAL DB

ASA(config)# crypto key generate rsa modulus 2048              ! generate SSH keypair
INFO: The name for the keys will be: ASA-LAB.lab.local
Keypair generation process begin. Please wait...

ASA(config)# ssh 192.168.100.0 255.255.255.0 management        ! allow SSH from mgmt subnet on mgmt interface
ASA(config)# ssh version 2                                      ! enforce SSHv2 — SSHv1 has known weaknesses
ASA(config)# ssh timeout 10                                     ! disconnect idle SSH sessions after 10 min

ASA(config)# http server enable                                 ! enable ASDM web management
ASA(config)# http 192.168.100.0 255.255.255.0 management       ! allow ASDM from mgmt subnet
```

### Step 5 — PAT for Inside-to-Outside (OSI: L3 NAT)

```asa
! Mode: ASA(config)# → ASA(config-network-object)#

ASA(config)# object network INSIDE-HOSTS
ASA(config-network-object)# subnet 192.168.1.0 255.255.255.0   ! define the inside network
ASA(config-network-object)# nat (inside,outside) dynamic interface
!                                                 ^^^^^^^ PAT — overloads the outside interface IP
!                            ^^^^^^^^^^^^^ interface pair: source → destination direction
ASA(config-network-object)# exit
```

### Step 6 — Static NAT for DMZ Server (OSI: L3 NAT)

```asa
! Mode: ASA(config)# → ASA(config-network-object)#

ASA(config)# object network DMZ-WEB-SERVER
ASA(config-network-object)# host 172.16.1.10                   ! the actual private server IP
ASA(config-network-object)# nat (dmz,outside) static 203.0.113.10
!                            ^^^ from DMZ to outside; static maps private → public
!                                               ^^^^^^^^^^^^ public IP assigned to this server
ASA(config-network-object)# exit
```

> **Why static NAT for the server:** the server must have a predictable public IP so external clients can reach it. Dynamic PAT assigns a random port and cannot be used for inbound connections.

### Step 7 — ACL Allowing Inbound HTTP to DMZ (OSI: L3/L4)

```asa
! Mode: ASA(config)#

ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 80
!                         ^name       ^type        ^src ^destination            ^port
! This references the PUBLIC IP (203.0.113.10), not the private IP — post-NAT address
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 443
ASA(config)# access-list OUTSIDE-IN extended deny ip any any log
!                                                              ^^^ log every dropped packet (syslog)

ASA(config)# access-group OUTSIDE-IN in interface outside
!                                     ^^ inbound — traffic arriving FROM the internet
```

### Step 8 — MPF for ICMP Inspection (OSI: L3/L4)

```asa
! Mode: ASA(config)# → ASA(config-cmap)# → ASA(config-pmap)#

! Step 8a — classify ICMP traffic
ASA(config)# class-map ICMP-INSPECT
ASA(config-cmap)# match default-inspection-traffic   ! matches ICMP and other defaults
ASA(config-cmap)# exit

! Step 8b — classify HTTP traffic for deep inspection
ASA(config)# access-list HTTP-TRAFFIC extended permit tcp any any eq 80
ASA(config)# class-map HTTP-CLASS
ASA(config-cmap)# match access-list HTTP-TRAFFIC
ASA(config-cmap)# exit

! Step 8c — policy: apply inspection to both classes
ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class ICMP-INSPECT
ASA(config-pmap-c)# inspect icmp                     ! stateful ICMP — allows return ICMP replies
ASA(config-pmap-c)# exit
ASA(config-pmap)# class HTTP-CLASS
ASA(config-pmap-c)# inspect http                     ! HTTP deep inspection — blocks malformed requests
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit

! Step 8d — apply globally (all interfaces)
ASA(config)# service-policy GLOBAL-POLICY global
```

### Step 9 — Save Configuration

```asa
ASA(config)# end
ASA# write memory
! or:
ASA# copy running-config startup-config
Building configuration...
Cryptochecksum: a1b2c3d4 ...
[OK]
```

## Verification

```asa
! Verify interfaces are up and have correct IPs
ASA# show interface ip brief
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0         203.0.113.1     YES manual up                    up
GigabitEthernet0/1         192.168.1.1     YES manual up                    up
GigabitEthernet0/2         172.16.1.1      YES manual up                    up
GigabitEthernet0/3         192.168.100.1   YES manual up                    up

! Verify nameif and security levels
ASA# show nameif
Interface                Name                     Security
GigabitEthernet0/0       outside                    0
GigabitEthernet0/1       inside                   100
GigabitEthernet0/2       dmz                       50
GigabitEthernet0/3       management               100

! Verify active connections (shows traffic flowing)
ASA# show conn
4 in use, 4 most used
TCP outside  203.0.113.10:80 dmz  172.16.1.10:34522, idle 0:00:03, bytes 1024, flags UIO

! Verify NAT translations
ASA# show xlate
3 in use, 5 most used
Flags: D - DNS, e - extended, I - identity, i - dynamic, r - portmap,
       S - static, s - Xlate skipped, T - twice, u - no-translate
TCP PAT from inside:192.168.1.10/49152 to outside:203.0.113.1/1025   flags ri idle 0:00:08
Static from dmz:172.16.1.10 to outside:203.0.113.10                   flags S idle 0:00:00

! Verify ACL hit counts
ASA# show access-list OUTSIDE-IN
access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq www (hitcnt=42) 0xa1b2c3d4
access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq https (hitcnt=18) 0xb2c3d4e5
access-list OUTSIDE-IN extended deny ip any any log (hitcnt=3) 0xc3d4e5f6

! Verify MPF is applied
ASA# show service-policy global
Global policy:
  Service-policy: GLOBAL-POLICY
    Class-map: ICMP-INSPECT
      Inspect: icmp, packet 128, drop 0, reset-drop 0
    Class-map: HTTP-CLASS
      Inspect: http, packet 892, drop 0, reset-drop 0
```

---

# Part 3 — Lab 2: ASA DMZ with 3 Zones

## Topology Description

```
[Inside LAN 192.168.1.0/24]──[ASA inside Gi0/1 .1/24]
[DMZ 172.16.1.0/24]──────────[ASA dmz   Gi0/2 .1/24]
[Internet]───────────────────[ASA outside Gi0/0 203.0.113.1/30]

DMZ Hosts:
  Web Server:   172.16.1.10 (HTTP/HTTPS from internet)
  Mail Server:  172.16.1.20 (SMTP from internet)
  DNS Server:   172.16.1.30 (DNS from internet)
```

## Security Level Design

```
inside (100) → outside (0):  PERMITTED  (PAT — users browse internet)
inside (100) → dmz (50):     PERMITTED  (staff manage DMZ servers)
outside (0) → dmz (50):      ACL NEEDED (internet must be explicitly allowed to DMZ)
outside (0) → inside (100):  DENIED     (internet cannot reach internal hosts — no ACL needed)
dmz (50) → inside (100):     DENIED     (compromised DMZ server cannot pivot to inside)
dmz (50) → outside (0):      PERMITTED  (servers can pull updates — consider restricting)
```

## Same-Security-Traffic Permit

By default, two interfaces at the same security level cannot talk to each other. If you have multiple inside VLANs all at level 100, you must explicitly enable same-security communication:

```asa
ASA(config)# same-security-traffic permit inter-interface
!            Allows traffic between interfaces at the same security level
!            Use when: multiple inside VLANs, management-to-inside traversal

ASA(config)# same-security-traffic permit intra-interface
!            Allows traffic to enter and exit the SAME interface (hairpinning)
!            Use when: AnyConnect VPN clients need to reach internal hosts through the same ASA interface
```

## Inter-Zone Traffic Rules Configuration

```asa
! ACL for internet → DMZ (each server gets specific permit rules)
ASA(config)# access-list OUTSIDE-TO-DMZ extended permit tcp any host 203.0.113.10 eq 80
ASA(config)# access-list OUTSIDE-TO-DMZ extended permit tcp any host 203.0.113.10 eq 443
ASA(config)# access-list OUTSIDE-TO-DMZ extended permit tcp any host 203.0.113.20 eq 25   ! SMTP
ASA(config)# access-list OUTSIDE-TO-DMZ extended permit udp any host 203.0.113.30 eq 53   ! DNS UDP
ASA(config)# access-list OUTSIDE-TO-DMZ extended permit tcp any host 203.0.113.30 eq 53   ! DNS TCP
ASA(config)# access-list OUTSIDE-TO-DMZ extended deny ip any any log
ASA(config)# access-group OUTSIDE-TO-DMZ in interface outside

! ACL to restrict DMZ → outside (servers should only need update repos and DNS)
ASA(config)# access-list DMZ-OUT extended permit tcp 172.16.1.0 255.255.255.0 any eq 80
ASA(config)# access-list DMZ-OUT extended permit tcp 172.16.1.0 255.255.255.0 any eq 443
ASA(config)# access-list DMZ-OUT extended permit udp 172.16.1.0 255.255.255.0 any eq 53
ASA(config)# access-list DMZ-OUT extended deny ip any any log
ASA(config)# access-group DMZ-OUT out interface outside
!                                  ^^^ 'out' = traffic LEAVING the outside interface toward internet
```

## Hairpinning Concept

Hairpinning (also called U-turn) occurs when traffic enters and exits the same interface — for example, an AnyConnect VPN client sending traffic to an inside server, where both paths use the outside interface:

```
VPN client (internet) → ASA outside → decrypted → routed back out outside → inside server
                              ↑_____________________________________________↑
                              same interface — requires 'same-security-traffic permit intra-interface'
```

## Verification

```asa
ASA# show access-list OUTSIDE-TO-DMZ       ! verify hit counts on DMZ-bound permits
ASA# show conn                              ! active connection state per zone pair
ASA# show asp drop                          ! accelerated security path drops — diagnose unexpected blocks
ASA# show capture                           ! if packet capture is configured (see capture command below)

! Packet capture on the outside interface (useful for DMZ troubleshooting)
ASA# capture CAP-OUTSIDE interface outside match tcp any host 203.0.113.10 eq 80
ASA# show capture CAP-OUTSIDE
ASA# no capture CAP-OUTSIDE               ! remove capture when done
```

---

# Part 4 — Lab 3: ASA Active/Standby Failover

## Topology Description

```
[Inside LAN]──[ASA-Primary Gi0/1]──[failover link Gi0/3]──[ASA-Secondary Gi0/1]──[Inside LAN]
              [ASA-Primary Gi0/0]──[state link    Gi0/4]──[ASA-Secondary Gi0/0]
              [ASA-Primary Gi0/2]─────────────────────────[ASA-Secondary Gi0/2]

IP addressing:
  Primary active IP (inside):   192.168.1.1/24
  Secondary standby IP (inside): 192.168.1.2/24
  Failover link: 10.0.0.1/30 (primary) / 10.0.0.2/30 (secondary)
  Stateful link: 10.0.1.1/30 (primary) / 10.0.1.2/30 (secondary)
```

> **CML:** add two `asav` nodes. Connect a link between Gi0/3 of each (failover link) and another between Gi0/4 of each (stateful link). Connect both Gi0/0 interfaces to the same external switch/cloud node. Connect both Gi0/1 interfaces to the same inside switch.

## Primary ASA — Failover Configuration

```asa
! Mode: ASA(config)# on the PRIMARY unit

! Step 1 — name this unit the primary
ASA-Primary(config)# failover lan unit primary
!                   This ASA is the active unit at startup

! Step 2 — designate the failover link interface
ASA-Primary(config)# failover lan interface FAILOVER GigabitEthernet 0/3
!                                            ^name    ^physical interface

! Step 3 — assign failover link IPs (one per unit)
ASA-Primary(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
!                                           ^name    ^primary IP              ^secondary IP

! Step 4 — designate and configure the stateful failover link
ASA-Primary(config)# failover link STATEFUL GigabitEthernet 0/4
ASA-Primary(config)# failover interface ip STATEFUL 10.0.1.1 255.255.255.252 standby 10.0.1.2

! Step 5 — set a pre-shared key for failover authentication
ASA-Primary(config)# failover key cisco123
!                    Both units must use the same key — encrypts failover communication

! Step 6 — set standby IPs for each data interface
ASA-Primary(config)# interface GigabitEthernet 0/0
ASA-Primary(config-if)# ip address 203.0.113.1 255.255.255.252 standby 203.0.113.3
!                                               ^active IP                ^standby IP
ASA-Primary(config-if)# exit
ASA-Primary(config)# interface GigabitEthernet 0/1
ASA-Primary(config-if)# ip address 192.168.1.1 255.255.255.0 standby 192.168.1.2
ASA-Primary(config-if)# exit

! Step 7 — enable failover
ASA-Primary(config)# failover
!                    Failover is now active; the secondary will sync config from primary
```

## Secondary ASA — Minimal Failover Configuration

```asa
! Mode: ASA(config)# on the SECONDARY unit
! The secondary only needs the failover link info — full config syncs from primary automatically

ASA-Secondary(config)# failover lan unit secondary
ASA-Secondary(config)# failover lan interface FAILOVER GigabitEthernet 0/3
ASA-Secondary(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
ASA-Secondary(config)# failover key cisco123
ASA-Secondary(config)# failover
! After 'failover', secondary contacts primary via the failover link and pulls the full config
```

## Testing Failover

```asa
! From the ACTIVE (primary) unit — simulate a failure
ASA-Primary# no failover active
! or:
ASA-Primary# failover active secondary   ! force secondary to become active

! Check which unit is active
ASA-Primary# show failover
Failover On
Failover unit Primary
Failover LAN Interface: FAILOVER GigabitEthernet0/3 (up)
Stateful Failover Logical Update Statistics
   Link : STATEFUL GigabitEthernet0/4 (up)
...
This host: Primary - Active
   Active time: 3600 (sec)
Other host: Secondary - Standby Ready
   Active time: 0 (sec)

! Verify connection state was preserved after failover
ASA# show conn           ! existing TCP connections should still appear after failover
ASA# show failover stats ! packet counts for stateful sync
```

## Verification Commands

```asa
ASA# show failover                    ! full failover status — look for "Standby Ready"
ASA# show failover state              ! brief active/standby state
ASA# show failover interface          ! failover and stateful link status
ASA# show failover statistics         ! how many connections have been synced
ASA# show failover history            ! list of failover events with timestamps
```

---

# Part 5 — Numbered Logical Order: ASA Deployment from Power-On to Production

This is the dependency-ordered sequence for a complete basic ASA deployment. Each step sits where it does because a later command either fails or silently loses its security value if an earlier step was skipped.

---

## Step 0 — Console Access and Initial Identity (OSI: L7 management)

```asa
! Physical console: connect laptop to ASA console port via RJ-45→USB adapter (or CML console)
! In CML: right-click node → Open Console

ASA> enable                           ! no password at factory default; press Enter
ASA# configure terminal

ASA(config)# hostname ASA-LAB
ASA(config)# domain-name lab.local
```

**Why first:** hostname seeds the RSA key name and appears in every syslog event. Without a domain name, `crypto key generate rsa` refuses to run. Set both before any other command so you never need to revisit this step.

---

## Step 1 — Interface Configuration and Security Levels (OSI: L2/L3)

```asa
ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# nameif inside
ASA(config-if)# security-level 100
ASA(config-if)# ip address 192.168.1.1 255.255.255.0
ASA(config-if)# no shutdown
ASA(config-if)# exit
! Repeat for outside (security-level 0) and dmz (security-level 50) — see Lab 1 above
```

**Why before NAT:** NAT rules reference interface names. The `nameif` must exist before writing any NAT or ACL statement — without it, `nat (inside,outside)` produces an error because "inside" does not exist.

---

## Step 2 — Default Route (OSI: L3)

```asa
ASA(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2
```

**Why before testing anything:** PAT translates the source address but then needs to know where to forward the packet. Without a default route, translated packets are silently dropped. This must exist before NAT can be tested end-to-end.

---

## Step 3 — SSH and Management Access (OSI: L7)

```asa
ASA(config)# username admin privilege 15 password Str0ngP@ss
ASA(config)# aaa authentication ssh console LOCAL
ASA(config)# crypto key generate rsa modulus 2048
ASA(config)# ssh version 2
ASA(config)# ssh 192.168.100.0 255.255.255.0 management
ASA(config)# http server enable
ASA(config)# http 192.168.100.0 255.255.255.0 management
```

**Why before remote testing:** once you move off the console (after Step 4), SSH must be working or you lose the ability to modify the configuration remotely. Establish remote management access while still on the console.

---

## Step 4 — NAT Configuration (OSI: L3)

```asa
! PAT for inside hosts:
ASA(config)# object network INSIDE-HOSTS
ASA(config-network-object)# subnet 192.168.1.0 255.255.255.0
ASA(config-network-object)# nat (inside,outside) dynamic interface
ASA(config-network-object)# exit

! Static NAT for DMZ server:
ASA(config)# object network DMZ-WEB
ASA(config-network-object)# host 172.16.1.10
ASA(config-network-object)# nat (dmz,outside) static 203.0.113.10
ASA(config-network-object)# exit
```

**Why NAT before ACLs:** inbound ACLs on the outside interface match the post-NAT public address (`203.0.113.10`), not the private address. If you write ACLs before NAT is defined, you do not yet know which public IP maps to which server — the ACL will reference the wrong address. Define NAT first, then write ACLs that reference the NAT-translated addresses.

---

## Step 5 — ACLs for Inbound Traffic (OSI: L3/L4)

```asa
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 80
ASA(config)# access-list OUTSIDE-IN extended permit tcp any host 203.0.113.10 eq 443
ASA(config)# access-list OUTSIDE-IN extended deny ip any any log
ASA(config)# access-group OUTSIDE-IN in interface outside
```

**Why after NAT:** the ACL references the NAT-translated public address. This dependency is the most common source of misconfiguration on the ASA — ACL written before NAT causes it to reference the wrong IP.

---

## Step 6 — MPF Inspection Policies (OSI: L4–L7)

```asa
ASA(config)# policy-map GLOBAL-POLICY
ASA(config-pmap)# class inspection_default
ASA(config-pmap-c)# inspect icmp
ASA(config-pmap-c)# inspect ftp
ASA(config-pmap-c)# inspect smtp
ASA(config-pmap-c)# inspect dns
ASA(config-pmap-c)# inspect http
ASA(config-pmap-c)# exit
ASA(config-pmap)# exit
ASA(config)# service-policy GLOBAL-POLICY global
```

**Why after basic connectivity proven:** MPF inspection can drop traffic it deems malformed. Apply it after you have verified basic ping/connectivity works (Step 2 test) so you can distinguish whether a later failure is caused by the inspection policy or by a routing/NAT issue.

---

## Step 7 — Save and Verify (OSI: All layers)

```asa
ASA(config)# end
ASA# write memory                              ! persist config to NVRAM

ASA# show version                             ! confirm ASA OS version and license
ASA# show interface ip brief                  ! all interfaces up/up
ASA# show nameif                              ! security levels correct
ASA# show route                               ! default route via outside present
ASA# show xlate                               ! NAT translations after test traffic
ASA# show conn                                ! active connections
ASA# show access-list                         ! ACL hit counts
ASA# show service-policy                      ! MPF stats
ASA# show running-config                      ! full config review before declaring production
```

---

## Golden Rules for Basic ASA Labs

> **1. Interface roles before NAT, NAT before ACLs.** This is the ASA packet-processing order and also the configuration dependency order. Violating it produces silent failures that are hard to diagnose.

> **2. Verify at each step, not just at the end.** After each major step (interfaces, default route, NAT, ACLs), run the corresponding `show` command and confirm the expected output before moving to the next step.

> **3. Use `show asp drop` when traffic is blocked unexpectedly.** The Accelerated Security Path (ASP) drop table shows exactly why packets were discarded — ACL deny, NAT failure, inspection drop, or routing failure.

> **4. Use `show capture` for traffic you cannot see.** Packet capture on an ASA interface is the equivalent of Wireshark — it shows exactly what the ASA receives and sends at each interface.

> **5. Console before SSH.** Configure SSH from the console; test SSH from a separate terminal before closing the console session. Never close the console while SSH is untested.

> **6. OSI layer up.** When a lab does not behave as expected, start at Layer 1 (`show interface` — link up?), then Layer 3 (`show route` — route present?), then NAT (`show xlate` — translation created?), then ACL (`show access-list` — hitcnt incrementing on the right rule?), then MPF (`show service-policy` — inspection drop?). Do not skip layers.

---

## Cross-References

- **Theory:** `/home/hakara/Documents/ccna/CCNP Security/basic-ccnp-security.md` — ASA security levels, NAT order, MPF architecture, OSI security table
- **Next lab file:** `advanced-ccnp-security-lab.md` — IKEv2 IPsec, AnyConnect, DMVPN, ISE 802.1X, FTD
- **Top-level lab file:** `top-level-ccnp-security-lab.md` — multi-context, ZBF, CoPP, automation capstone
- **CCNA prerequisite:** `cisco-network-packet-tracer/top-level-security.md` — IOS VPN/GRE/ACL/NAT baseline this builds above
