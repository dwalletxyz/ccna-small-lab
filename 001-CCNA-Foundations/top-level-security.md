# Top-Level Security — Complete Study Guide (Logical Order)

> **Series position:** This is the **third and final document** in the CCNA device-security trilogy.
>
> **Prerequisites — read these first:**
> - `basic-device-security-day4.md` — hostname, passwords, banners, SSH basics, service password-encryption, saving config
> - `advanced_basic_device_security.md` — privilege levels, AAA, parser views, SSH hardening, sticky-MAC port security, DHCP snooping, DAI, BPDU/Root Guard, PortFast, storm control, 802.1X concept
>
> **This file covers everything not already in those two docs.** Cross-references point back to them rather than repeating content.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNA lesson:

Before typing a command, always ask yourself:
1. What mode am I currently in?
2. Is this command valid in that mode?
3. Does the command require additional arguments?

---

## How This File Fits in the Study Path

```
basic-device-security-day4.md          → 5-move baseline: identity, passwords, SSH keys, save
advanced_basic_device_security.md      → AAA, port security, L2 guards, NTP/syslog, hardening checklist
top-level-security.md                  ← YOU ARE HERE
  ↓
resources/network_security_engineer.md → defense-in-depth model this doc implements at scale
kali-logical-order/*.md                → the attacker's view of every control in this doc
```

```
Topic in this file                   Layer         Prerequisites
─────────────────────────────────────────────────────────────────────
Access Control Lists (ACL)           L3/L4         IP addressing, interface up/up
NAT and PAT                          L3            ACLs (NAT pool permit list)
VPN / GRE tunnels / IPsec            L3/L4         Routing reachable before tunnel
Control Plane and Mgmt protection    L7 (control)  SSH working, AAA in place
IP Source Guard                      L2            DHCP snooping verified first
IPv6 security                        L3 (IPv6)     IPv6 addressing on interfaces
Wireless security                    L1/L2         VLAN/trunk design first
```

---

# Part 1 — Access Control Lists as a Security Tool

## Section 1A — What ACLs Do and Why They Exist

An ACL is an ordered list of permit/deny rules that IOS evaluates top-to-bottom against traffic on an interface. The two security uses that the exam focuses on:

1. **Traffic filtering** — block unwanted flows between segments (firewall-like behavior at the router)
2. **Management plane restriction** — limit who may reach SSH/vty lines (covered in `advanced_basic_device_security.md` Part 4C, referenced here because the syntax extends to extended ACLs)

**The implicit deny:** every ACL ends with an invisible `deny any` (or `deny any any` for extended). If no rule matched, traffic is dropped. This is not a misconfiguration — it is the designed safe default. A blank ACL applied to an interface blocks everything.

```
Traffic arrives at interface
       ↓
Rule 1: match? → permit or deny → done
Rule 2: match? → permit or deny → done
  ...
Rule N: match? → permit or deny → done
  (implicit deny any)           → dropped, silently
```

## Section 1B — Standard ACLs (numbered 1–99, 1300–1999)

Standard ACLs match on **source IP address only**. Because they cannot distinguish destination or protocol, they must be placed **close to the destination** — otherwise you deny traffic to one destination and accidentally block it reaching all others.

**Numbered standard ACL syntax:**

```
R1# conf t
R1(config)# access-list 10 permit 192.168.1.0 0.0.0.255   ! permit the Sales subnet (wildcard mask)
R1(config)# access-list 10 deny   192.168.2.0 0.0.0.255   ! deny the HR subnet
R1(config)# access-list 10 permit any                     ! permit everything else
```

**Wildcard mask logic:** the inverse of a subnet mask. `0.0.0.255` = match any host in the /24. `0.0.0.0` = match one exact host. `255.255.255.255` = match any address (shorthand: `any`).

**Applying to an interface:**

```
R1(config)# interface gigabitEthernet 0/1
R1(config-if)#  ip access-group 10 out   ! filter outbound traffic on this interface
```

`in` filters traffic arriving on the interface (from that segment toward the router); `out` filters traffic leaving the interface (from the router toward that segment). Getting this direction wrong is the most common ACL mistake.

## Section 1C — Extended ACLs (numbered 100–199, 2000–2699)

Extended ACLs match on **source IP + destination IP + protocol + port**. Because they are specific enough to allow or deny one exact flow, they should be placed **close to the source** — block traffic before it wastes bandwidth crossing the network.

```
R1# conf t
R1(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.5 eq 80
!           ACL    rule#   proto  source-subnet    wildcard   destination  port
R1(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.5 eq 443
R1(config)# access-list 100 deny   ip  192.168.2.0 0.0.0.255 any
!           deny all traffic from HR to anywhere
R1(config)# access-list 100 permit ip  any any
!           implicit is deny any any — this explicit permit lets other traffic pass
```

**Port keyword options:**

| Keyword | Meaning | Example |
|---|---|---|
| `eq` | Equals (exact port match) | `eq 80` = HTTP |
| `gt` | Greater than | `gt 1023` = ephemeral ports |
| `lt` | Less than | `lt 1024` = well-known ports |
| `neq` | Not equal | `neq 23` = anything except Telnet |
| `range` | Port range inclusive | `range 20 21` = FTP data + control |

**Common port numbers to know:**

| Port | Protocol |
|---|---|
| 20/21 | FTP data / FTP control |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3389 | RDP |

## Section 1D — Named ACLs

Named ACLs (standard or extended) replace the number with a human-readable name and add one critical capability: you can delete individual lines using `no <sequence-number>` without destroying the whole list.

**Named standard ACL:**

```
R1# conf t
R1(config)# ip access-list standard MGMT-ONLY
! Mode: named-ACL sub-mode (R1(config-std-nacl)#), entered from R1(config)#
R1(config-std-nacl)#  permit host 172.16.0.252   ! the management workstation
R1(config-std-nacl)#  deny any
R1(config-std-nacl)#  exit
```

**Named extended ACL:**

```
R1# conf t
R1(config)# ip access-list extended SALES-TO-WEB
! Mode: named-ACL sub-mode (R1(config-ext-nacl)#), entered from R1(config)#
R1(config-ext-nacl)#  permit tcp 192.168.1.0 0.0.0.255 any eq 80
R1(config-ext-nacl)#  permit tcp 192.168.1.0 0.0.0.255 any eq 443
R1(config-ext-nacl)#  permit tcp any any established  ! return traffic for established sessions
R1(config-ext-nacl)#  deny ip any any log             ! log and drop everything else
R1(config-ext-nacl)#  exit
```

The `established` keyword matches TCP packets with ACK or RST set — it allows return traffic for sessions that originated from the inside without opening arbitrary inbound flows.

The `log` keyword at the end of a deny rule writes a syslog message for every dropped packet — invaluable for troubleshooting but generates noise at high traffic volumes.

## Section 1E — Applying ACLs to vty Lines

Restrict which source addresses may SSH into the device (beyond what `access-class` from `advanced_basic_device_security.md` Part 4C covers, this extends the concept to named extended ACLs):

```
R1# conf t
R1(config)# ip access-list standard MGMT-HOSTS
R1(config-std-nacl)#  permit 10.10.10.0 0.0.0.255   ! management subnet only
R1(config-std-nacl)#  exit
R1(config)# line vty 0 4
R1(config-line)#  access-class MGMT-HOSTS in         ! filter inbound SSH/Telnet by source
```

`access-class` applies a **standard** ACL to vty lines (the source IP is what matters here). `ip access-group` applies ACLs to routed interfaces.

## Section 1F — Verification

```
R1# show ip access-lists                 ! all ACLs with match counters (hit counts)
R1# show ip access-lists SALES-TO-WEB   ! one specific ACL
R1# show ip interface gigabitEthernet 0/1 ! shows which ACL is applied in/out on that interface
R1# show running-config | section access-list  ! ACL definitions in running config
R1# show running-config | section ip access-group ! interface applications
```

**Reading hit counts in `show ip access-lists`:**

```
Extended IP access list SALES-TO-WEB
    10 permit tcp 192.168.1.0 0.0.0.255 any eq 80 (452 matches)
    20 permit tcp 192.168.1.0 0.0.0.255 any eq 443 (891 matches)
    30 permit tcp any any established (1343 matches)
    40 deny ip any any log (12 matches)   ← 12 packets dropped — investigate
```

Hit counts reset when you reload or when you run `clear ip access-list counters`.

## Section 1G — Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Wrong direction (`in` vs `out`) | Traffic you wanted to block still passes; traffic you wanted to allow drops | Think: `in` = traffic *arriving from* that segment; `out` = traffic *leaving toward* that segment |
| Standard ACL placed close to source | Blocks traffic to *all* destinations, not just the intended one | Move standard ACLs to the interface closest to the destination |
| Forgetting `permit ip any any` at the end | Implicit deny drops all unmatched traffic | Add an explicit permit if you only want to block specific flows |
| Applying an empty ACL | Drops everything (implicit deny fires immediately) | Verify with `show ip access-lists` before applying |
| ACL applied to wrong interface | Traffic unaffected | Check `show ip interface` to see where ACL is actually applied |
| Order problem: deny placed after permit it should supersede | The permit matches first; the deny never fires | ACL rules process top-to-bottom; order is permanent unless you use named ACLs with sequence numbers |

> **NOTE (Packet Tracer):** Standard and extended numbered/named ACLs work correctly in Packet Tracer. `established` matching is supported on routers but may not behave identically to real IOS in all versions. The `log` keyword is accepted but does not generate syslog output in PT — test logging on real IOS or GNS3.

---

# Part 2 — NAT and PAT as a Security Boundary

## Section 2A — Why NAT Matters for Security

Network Address Translation rewrites IP addresses as packets cross a router. The security value is a side effect of its original purpose (conserving IPv4 address space): internal hosts use RFC 1918 private addresses (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) that are not routable on the internet. An attacker scanning the internet cannot directly address those hosts — the NAT boundary hides the internal addressing scheme.

NAT does **not** replace a firewall. It provides obscurity by default; a stateful firewall provides enforcement. Use both.

## Section 2B — The Three NAT Types

| Type | What it does | Use case |
|---|---|---|
| Static NAT | One-to-one mapping: a fixed private IP always maps to the same public IP | Hosting a server that must be reachable from outside |
| Dynamic NAT | A pool of public IPs assigned from a pool as needed; first-come first-served | Multiple hosts that need occasional outbound access; not common today |
| PAT (Port Address Translation / NAT overload) | Many private IPs share one public IP, distinguished by port numbers | The standard home/small-business internet connection; overwhelmingly the most common form |

## Section 2C — PAT Configuration (the exam-critical form)

The dependency order: designate inside/outside interfaces → define the inside addresses with an ACL → configure the translation.

```
R1# conf t
! Step 1 — designate interfaces
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#  ip nat inside                    ! traffic from this side gets translated
R1(config-if)#  exit
R1(config)# interface gigabitEthernet 0/1
R1(config-if)#  ip nat outside                   ! the public-facing side
R1(config-if)#  exit

! Step 2 — define which inside addresses are eligible for translation
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255   ! Sales subnet
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255   ! HR subnet

! Step 3 — configure PAT using the outside interface's IP
R1(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload
!                                 ^^^^ the ACL defining inside hosts
!                                              ^^^^^^^^^^^^^^^^^^^^^^^^^ use the outside interface IP
!                                                                        ^^^^^^^^^^ PAT = overload
```

The `overload` keyword is what enables PAT — without it, this would be dynamic NAT limited to one public IP per inside host (which breaks when the single public IP is in use).

## Section 2D — Static NAT (for inbound access to an internal server)

```
R1# conf t
R1(config)# ip nat inside source static 192.168.1.10 203.0.113.100
!                                        ^^^^^^^^^^^^^ private (inside) IP
!                                                     ^^^^^^^^^^^^^ public (outside) IP
```

Traffic arriving on the outside interface destined for `203.0.113.100` is translated to `192.168.1.10` before forwarding. Static NAT is bidirectional — the internal host can also initiate outbound and appear as `203.0.113.100`.

## Section 2E — Verification

```
R1# show ip nat translations               ! active translation table entries
R1# show ip nat statistics                 ! total translations, misses, interface roles
R1# clear ip nat translation *             ! flush the translation table (troubleshooting)
```

**Expected `show ip nat translations` output for PAT:**

```
Pro  Inside global       Inside local        Outside local       Outside global
tcp  203.0.113.1:1025    192.168.0.10:49152  8.8.8.8:53          8.8.8.8:53
tcp  203.0.113.1:1026    192.168.1.5:49153   8.8.8.8:53          8.8.8.8:53
```

Both inside hosts (`192.168.0.10` and `192.168.1.5`) appear as the same public IP (`203.0.113.1`) with different port numbers — that is PAT in action.

## Section 2F — Common NAT/PAT Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `ip nat inside` on wrong interface | No translations created | Confirm which interface faces the private LAN |
| ACL doesn't match inside hosts | Translations not created; hosts can't reach internet | Expand the ACL permit statement |
| Missing `overload` keyword | Only one host can have an active NAT at a time | Add `overload` to the `ip nat inside source list` command |
| Static NAT conflict: private IP also in dynamic ACL | Unpredictable behavior | Exclude static NAT IPs from the dynamic ACL |

> **NOTE (Packet Tracer):** PAT with `overload` and static NAT both work correctly in PT. `show ip nat translations` populates as expected. Use the PT simulation mode to watch translated packets cross the topology.

---

# Part 3 — VPN Fundamentals

## Section 3A — What Problem VPNs Solve

A VPN creates a logical secure channel over an untrusted network (the internet). The three security properties it provides:

| Property | What it means | Protocol that provides it |
|---|---|---|
| **Confidentiality** | Data cannot be read in transit | Encryption (AES, 3DES) |
| **Integrity** | Data cannot be altered without detection | HMAC (SHA, MD5) |
| **Authentication** | The remote endpoint is who it claims to be | Pre-shared key or digital certificates |

Without a VPN, traffic between two branch offices crosses the internet in clear text. With a VPN, the traffic is encrypted before it leaves the first router and decrypted only by the authenticated remote router.

## Section 3B — GRE Tunnels: Concept and Configuration

GRE (Generic Routing Encapsulation) wraps one protocol inside another. A GRE tunnel is a virtual point-to-point link between two routers. By itself, GRE provides **no encryption** — it only encapsulates. It is useful for:
- Routing protocols that cannot cross NAT (OSPF, EIGRP need multicast; GRE carries them)
- Carrying IPv6 over an IPv4 backbone
- As the outer transport for IPsec in some designs

**GRE tunnel configuration:**

```
! On R1 (tunnel source side)
R1# conf t
R1(config)# interface tunnel 0
! Mode: R1(config-if)# — virtual tunnel interface
R1(config-if)#  ip address 172.16.100.1 255.255.255.252   ! /30 — point-to-point
R1(config-if)#  tunnel source gigabitEthernet 0/0         ! local physical interface toward internet
R1(config-if)#  tunnel destination 203.0.113.2            ! the R2 public IP address
R1(config-if)#  tunnel mode gre ip                        ! default mode — explicit is clearer
R1(config-if)#  no shutdown
R1(config-if)#  exit

! On R2 (mirror configuration)
R2# conf t
R2(config)# interface tunnel 0
R2(config-if)#  ip address 172.16.100.2 255.255.255.252
R2(config-if)#  tunnel source gigabitEthernet 0/0         ! R2's physical interface toward internet
R2(config-if)#  tunnel destination 203.0.113.1            ! R1's public IP
R2(config-if)#  tunnel mode gre ip
R2(config-if)#  no shutdown
R2(config-if)#  exit
```

**Add a static route (or run a routing protocol) over the tunnel:**

```
R1(config)# ip route 10.2.0.0 255.255.255.0 172.16.100.2  ! reach R2's LAN via the tunnel
R2(config)# ip route 10.1.0.0 255.255.255.0 172.16.100.1  ! reach R1's LAN via the tunnel
```

**Verification:**

```
R1# show interface tunnel 0                ! line protocol up = tunnel endpoints reachable
R1# show ip interface brief                ! Tunnel0 should show up/up
R1# ping 172.16.100.2                      ! ping the far end of the tunnel IP
R1# ping 10.2.0.1 source 10.1.0.1         ! end-to-end test through the tunnel
```

**Expected `show interface tunnel 0` output:**

```
Tunnel0 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 172.16.100.1/30
  Tunnel source 203.0.113.1 (GigabitEthernet0/0), destination 203.0.113.2
  Tunnel protocol/transport GRE/IP
```

## Section 3C — IPsec Site-to-Site VPN Overview

IPsec adds what GRE lacks: encryption and authentication. The IOS configuration has two phases:

| Phase | Protocol | Purpose | Key commands |
|---|---|---|---|
| IKE Phase 1 (ISAKMP) | ISAKMP/IKE | Authenticate the peers; establish a secure management channel | `crypto isakmp policy`, `crypto isakmp key` |
| IKE Phase 2 | IPsec | Negotiate the data-encryption tunnel parameters | `crypto ipsec transform-set`, `crypto map` |

**Phase 1 — ISAKMP policy:**

```
R1# conf t
R1(config)# crypto isakmp policy 10
! Mode: ISAKMP policy sub-mode
R1(config-isakmp)#  encryption aes 256               ! encryption algorithm for the management tunnel
R1(config-isakmp)#  hash sha                          ! HMAC algorithm
R1(config-isakmp)#  authentication pre-share          ! use a pre-shared key (PSK)
R1(config-isakmp)#  group 14                          ! DH group 14 (2048-bit) for key exchange
R1(config-isakmp)#  lifetime 86400                    ! 24-hour renegotiation
R1(config-isakmp)#  exit
R1(config)# crypto isakmp key Str0ngVPNkey address 203.0.113.2  ! PSK + R2's IP
```

**Phase 2 — transform set and crypto map:**

```
R1(config)# crypto ipsec transform-set VPN-TS esp-aes 256 esp-sha-hmac
! Mode: transform-set sub-mode — defines how data traffic is protected
R1(config)# crypto map SITE2SITE 10 ipsec-isakmp
! Mode: crypto-map sub-mode
R1(config-crypto-map)#  set peer 203.0.113.2                      ! the R2 public IP
R1(config-crypto-map)#  set transform-set VPN-TS                  ! the Phase 2 policy
R1(config-crypto-map)#  match address INTERESTING-TRAFFIC         ! ACL defining what to encrypt
R1(config-crypto-map)#  exit
R1(config)# access-list 110 permit ip 10.1.0.0 0.0.0.255 10.2.0.0 0.0.0.255
!           ^^^^^^^^^^^^^^^^ defines "interesting traffic" — what gets encrypted

! Apply the crypto map to the outbound interface
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#  crypto map SITE2SITE
```

**Verification:**

```
R1# show crypto isakmp sa          ! Phase 1 status (should show QM_IDLE when up)
R1# show crypto ipsec sa           ! Phase 2 counters — packets encrypted/decrypted
R1# show crypto session            ! summary of all active VPN sessions
```

## Section 3D — Remote-Access VPN (Conceptual — CCNA Exam Scope)

Remote-access VPNs allow individual users to connect securely from anywhere:

| Type | Protocol | Cisco product | Client software |
|---|---|---|---|
| SSL/TLS VPN | TLS over TCP 443 | Cisco AnyConnect | AnyConnect client |
| Legacy IPsec remote access | IKEv1/v2 | Cisco VPN Client | Legacy client |
| Clientless SSL | TLS in a browser | Cisco ASA | No client needed |

**How it works (conceptual):**
1. The user opens the AnyConnect client and authenticates (username/password, plus MFA if configured).
2. TLS tunnel is established to the VPN headend (ASA or IOS router with SSLVPN).
3. The user receives an IP address from an internal pool — the user's device appears to be on the inside network.
4. Split tunneling (optional): only corporate traffic goes through the VPN; personal browsing goes direct.

For the CCNA exam, know the concept and the vocabulary: **split tunneling**, **full tunneling**, **AnyConnect**, **clientless**, and that remote-access VPNs use TLS (not raw IPsec in modern Cisco deployments).

> **NOTE (Packet Tracer):** GRE tunnels are fully supported in PT and work as described above. IPsec site-to-site VPN configuration is partially supported in some PT versions — `crypto isakmp` and `crypto map` commands are accepted but tunnel establishment behavior varies. Use GNS3 or CML for production IPsec practice. Remote-access VPN is not simulated in PT.

---

# Part 4 — Control Plane and Management Plane Protection

## Section 4A — The Three Planes (Why This Separation Matters)

IOS processes traffic on three distinct planes:

| Plane | What travels here | Attack examples | Protection goal |
|---|---|---|---|
| **Data plane** | User data: packets being forwarded from one interface to another | Flooding, spoofing, DDoS directed at hosts | ACLs, NAT, port security, DAI (covered in earlier docs) |
| **Control plane** | Routing protocol traffic (OSPF Hello, BGP, EIGRP), STP BPDUs, ARP — frames the router generates or receives to maintain its own operation | Routing table poisoning, CPU exhaustion via crafted protocol packets | CoPP (Section 4B) |
| **Management plane** | SSH, SNMP, NTP, Telnet, HTTPS device management | Brute-force login, MiTM management sessions | MPP (Section 4C), login block-for (Section 4D) |

Separating these conceptually is important: an ACL on a data-plane interface does not protect the router's CPU from a flood of OSPF packets crafted by an attacker. Control-plane protection is a separate mechanism.

## Section 4B — Control Plane Policing (CoPP)

CoPP uses the Modular QoS CLI (MQC) to rate-limit traffic destined **for the router's CPU itself**. Without CoPP, an attacker on the network can send millions of ICMP packets, crafted BGP packets, or SNMP requests directly to the router's IP, consuming the control-plane CPU and making routing unstable.

**CoPP configuration sketch:**

```
R1# conf t
! Step 1 — classify traffic types with class maps
R1(config)# class-map match-any COPP-ICMP
R1(config-cmap)#  match protocol icmp
R1(config-cmap)#  exit
R1(config)# class-map match-any COPP-ROUTING
R1(config-cmap)#  match protocol ospf
R1(config-cmap)#  match protocol eigrp
R1(config-cmap)#  exit

! Step 2 — define rate-limit actions with policy maps
R1(config)# policy-map COPP-POLICY
R1(config-pmap)#  class COPP-ICMP
R1(config-pmap-c)#  police rate 1000 pps             ! allow 1000 ICMP packets per second max
R1(config-pmap-c)#    conform-action transmit        ! packets within rate: forward to CPU
R1(config-pmap-c)#    exceed-action drop             ! packets over rate: drop
R1(config-pmap-c)#  exit
R1(config-pmap)#  class COPP-ROUTING
R1(config-pmap-c)#  police rate 10000 pps            ! routing protocol traffic gets more headroom
R1(config-pmap-c)#    conform-action transmit
R1(config-pmap-c)#    exceed-action drop
R1(config-pmap-c)#  exit

! Step 3 — apply to the control plane
R1(config)# control-plane
! Mode: control-plane sub-mode
R1(config-cp)#  service-policy input COPP-POLICY
```

**Verification:**

```
R1# show policy-map control-plane                    ! hit counters per class and police result
```

> **NOTE (Packet Tracer):** CoPP (`control-plane` sub-mode and MQC `policy-map`) is not supported in Packet Tracer. Learn the syntax here and test on real IOS, GNS3, or CML. The concept is exam-relevant; the full config is more CCNP-level.

## Section 4C — Management Plane Protection (MPP)

MPP restricts which physical interfaces the router will accept management traffic on. Without MPP, SSH, SNMP, and NTP will respond on any interface — including those facing untrusted networks. With MPP, only the designated management interface accepts those protocols.

```
R1# conf t
! Step 1 — define which interface is the management interface
R1(config)# interface gigabitEthernet 0/2
R1(config-if)#  description MGMT-INTERFACE
R1(config-if)#  exit

! Step 2 — apply MPP
R1(config)# control-plane host
! Mode: control-plane host sub-mode
R1(config-cp-host)#  management-interface gigabitEthernet 0/2 allow ssh
R1(config-cp-host)#  management-interface gigabitEthernet 0/2 allow snmp
R1(config-cp-host)#  management-interface gigabitEthernet 0/2 allow ntp
```

After this, an SSH connection arriving on `GigabitEthernet 0/0` or `0/1` is refused, even if the router has an IP address on those interfaces and routing is reachable. MPP operates before the vty access-class — it is an additional enforcement layer.

## Section 4D — Login Block-For: Brute-Force Protection on vty Lines

`login block-for` is the IOS equivalent of an account-lockout policy for vty access. After a defined number of failed login attempts within a time window, the router blocks all login attempts for a period.

**Dependency:** SSH must already be working (`advanced_basic_device_security.md` Part 4) before you configure this — an incorrectly configured `login block-for` with no working SSH can lock you out of your own device.

```
R1# conf t
R1(config)# login block-for 120 attempts 3 within 30
!                           ^^^ block for 120 seconds
!                                        ^ after 3 failed attempts
!                                                  ^^ within a 30-second window
R1(config)# login delay 5                               ! add a 5-second delay between login attempts
!                                                       ! slows brute-force even before lockout
R1(config)# login on-failure log                        ! log every failed attempt
R1(config)# login on-success log                        ! log every successful login too
```

**Verification:**

```
R1# show login                             ! lockout status, failed attempt counters
R1# show login failures                    ! detailed per-source-IP failure log
```

**Expected output when the lockout is active:**

```
A default login delay of 1 second is applied.
No Quiet-Mode access list has been configured.

Router enabled to watch for login Attacks.
If more than 3 login failures occur in 30 seconds or less,
logins will be disabled for 120 seconds.

Router presently in Normal-Mode.
Current Watch Window
  Time remaining: 23 seconds
  Login failures for current window: 1
```

After three failures: `Router presently in Quiet-Mode` — all SSH login attempts are refused for 120 seconds regardless of credentials.

A `permit` ACL can exempt the administrator's workstation from quiet-mode:

```
R1(config)# ip access-list standard QUIET-MODE-EXCEPT
R1(config-std-nacl)#  permit host 172.16.0.252         ! the management workstation is never locked out
R1(config-std-nacl)#  exit
R1(config)# login quiet-mode access-class QUIET-MODE-EXCEPT
```

## Section 4E — IP Source Guard

IP Source Guard validates that packets arriving on an access port come from the IP address the DHCP snooping binding table associates with that port. It stops IP spoofing at Layer 2.

**Hard dependency:** DHCP snooping must be configured and the binding table must be populated before IP Source Guard is enabled. See `advanced_basic_device_security.md` Part 8A.

```
Switch# conf t
Switch(config)# interface fa0/5
Switch(config-if)#  ip verify source            ! enable IP Source Guard on this access port
!                                               ! validates source IP against DHCP snooping table
```

For hosts with static IPs (no DHCP lease, so no binding table entry), add a static binding:

```
Switch(config)# ip source binding 0012.3456.7890 vlan 10 10.0.10.50 interface fa0/5
!                                 ^MAC address^   vlan  ^static IP^  ^interface^
```

**Verification:**

```
Switch# show ip verify source                   ! shows interface bindings and status
Switch# show ip source binding                  ! all static and dynamic bindings
```

> **NOTE (Packet Tracer):** IP Source Guard is not reliably supported in PT. Test on real hardware or GNS3. The concept is exam-relevant; the command syntax is correct for real IOS.

---

# Part 5 — IPv6 Security Basics

## Section 5A — Why IPv6 Needs Its Own Security Controls

IPv6 eliminates NAT and brings back true end-to-end addressing — every host gets a globally routable address. This changes the security model: the NAT boundary that hid IPv4 hosts from the internet does not exist in IPv6. Each host is directly reachable unless firewalled. The Layer 2 controls from IPv4 (DHCP snooping, DAI) also have IPv6-specific equivalents because:

- IPv6 uses NDP (Neighbor Discovery Protocol) instead of ARP — RA Guard protects against rogue NDP Router Advertisements
- DHCPv6 requires its own snooping concept
- IPv6 ACLs use a different command syntax

## Section 5B — RA Guard

A rogue host sending unsolicited Router Advertisement (RA) messages can redirect IPv6 traffic to itself (a default-gateway hijack equivalent to a gratuitous ARP in IPv4). RA Guard blocks RA messages on ports where only hosts (not routers) should be.

```
Switch# conf t
! Step 1 — define the RA Guard policy
Switch(config)# ipv6 nd raguard policy HOST-PORTS
! Mode: RA Guard policy sub-mode
Switch(config-nd-raguard)#  device-role host              ! ports with this policy are host ports
Switch(config-nd-raguard)#  exit

! Step 2 — apply to access ports
Switch(config)# interface range fa0/5 - 24
Switch(config-if-range)#  ipv6 nd raguard attach-policy HOST-PORTS
```

On trusted router-facing uplinks, apply a router-role policy or no policy (RA messages pass freely).

## Section 5C — DHCPv6 Snooping Concept

DHCPv6 snooping mirrors IPv4 DHCP snooping: trusted ports (facing the legitimate DHCPv6 server) pass DHCPv6 replies; untrusted ports (host-facing) pass only DHCPv6 requests. Rogue DHCPv6 responses on untrusted ports are dropped.

The concept is the same as `advanced_basic_device_security.md` Part 8A. The IOS command is:

```
Switch(config)# ipv6 dhcp snooping
Switch(config)# ipv6 dhcp snooping vlan 10
Switch(config)# interface fa0/1
Switch(config-if)#  ipv6 dhcp snooping trust             ! trusted uplink toward DHCPv6 server
```

> **NOTE (Packet Tracer):** RA Guard and DHCPv6 snooping have limited support in PT. The IPv6 functionality varies significantly by PT version. Practice these on real IOS or GNS3.

## Section 5D — IPv6 ACLs

IPv6 ACLs are always named (there are no numbered IPv6 ACLs) and use `ipv6 access-list` instead of `ip access-list`. The logic is identical to IPv4 extended ACLs — implicit deny at the end, top-down processing.

**IPv6 ACL syntax:**

```
R1# conf t
R1(config)# ipv6 access-list IPV6-FILTER
! Mode: IPv6 ACL sub-mode (R1(config-ipv6-acl)#)
R1(config-ipv6-acl)#  permit tcp 2001:db8:1::/64 any eq 80   ! allow HTTP from the LAN
R1(config-ipv6-acl)#  permit tcp 2001:db8:1::/64 any eq 443  ! allow HTTPS
R1(config-ipv6-acl)#  permit icmp any any                    ! allow ICMPv6 (NDP needs it)
R1(config-ipv6-acl)#  deny ipv6 any any log                  ! log and drop the rest
R1(config-ipv6-acl)#  exit
```

**Apply to interface:**

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#  ipv6 traffic-filter IPV6-FILTER out          ! 'ipv6 traffic-filter' vs 'ip access-group'
```

**Key difference from IPv4:** the command is `ipv6 traffic-filter` (not `ip access-group`) and ACLs are always named. Also, `permit icmp any any` in IPv6 ACLs is critical — ICMPv6 carries NDP (address resolution, router discovery), and blocking all ICMPv6 breaks IPv6 addressing entirely.

**Verification:**

```
R1# show ipv6 access-list                ! all IPv6 ACLs with match counters
R1# show ipv6 interface gigabitEthernet 0/0 ! shows applied inbound/outbound IPv6 ACL
```

---

# Part 6 — Wireless Security (CCNA Exam Scope)

## Section 6A — WPA2 Personal vs WPA2 Enterprise vs WPA3

| Feature | WPA2 Personal | WPA2 Enterprise | WPA3 Personal | WPA3 Enterprise |
|---|---|---|---|---|
| Authentication | Pre-shared key (PSK) | 802.1X + EAP (RADIUS) | SAE (Simultaneous Authentication of Equals) | 802.1X + EAP |
| Key exchange | 4-way handshake vulnerable to offline dictionary attack | Per-user session keys | Resistant to offline dictionary attack | 192-bit security mode |
| Use case | Home, small office | Corporate / large campus | Modern home/SMB | High-security enterprise |
| Credential type | Single shared passphrase | Individual username/password | Individual passphrase | Individual credentials |
| CCNA exam relevance | ★★★ | ★★★ | ★★ | ★ |
| Offline attack risk | High if weak passphrase | Low — no shared secret to crack offline | Very low — SAE prevents precomputation | Very low |

**Memory hook:** Personal = one password for everyone; Enterprise = every user has their own identity, authenticated against a RADIUS/ISE server; WPA3 Personal adds SAE to remove offline attack risk; WPA3 Enterprise adds a 192-bit cipher suite.

## Section 6B — 802.11 Authentication Modes

| Mode | How it works | Security level |
|---|---|---|
| Open Authentication | The AP accepts any association — no credential check | None (used only with captive portal on top) |
| Shared Key (WEP) | Both sides prove they share the WEP key via a challenge/response | Broken — never use |
| WPA2 Personal (PSK) | 4-way EAPOL handshake verifies both sides know the PSK | Moderate — passphrase strength matters |
| WPA2 Enterprise (802.1X) | EAP exchange carries user credentials to a RADIUS server | Strong — per-user identity |
| WPA3 (SAE / OWE) | SAE replaces PSK exchange; OWE provides encryption even on open networks | Strong |

## Section 6C — SSID and VLAN Separation

Guest and corporate traffic must never share the same VLAN. The standard design:

```
Corp SSID  → mapped to VLAN 10 (corporate) → routed through firewall → internal resources
Guest SSID → mapped to VLAN 99 (guest)     → routed directly to internet, no corporate access
```

On a Cisco WLC:
1. Create two SSIDs (WLANs) in the WLC interface.
2. Map each SSID to a different VLAN/interface on the WLC.
3. The distribution switch trunks all VLANs to the WLC uplink.
4. The firewall/router enforces that VLAN 99 cannot route to VLAN 10.

This is a VLAN + trunk design problem before it is a wireless security problem — the wireless part is just the access mechanism. See `advanced_basic_device_security.md` and the VLAN/trunk content in `ios-cli-modes-and-osi-logical-order.md`.

## Section 6D — Rogue AP and Evil-Twin Threats

| Threat | What it is | Attack goal | Defense |
|---|---|---|---|
| Rogue AP | An unauthorized AP plugged into the corporate network by an employee or attacker | Bypass wired security controls; create unauthorized wireless entry | WLC rogue AP detection, 802.1X on the wired port the AP connects to |
| Evil Twin | A fake AP broadcasting the same SSID as the legitimate network | Lure users into connecting to the attacker's AP (MiTM) | WPA3 SAE (mutual authentication), 802.1X Enterprise (server certificate validation), Protected Management Frames (PMF) |
| Deauthentication attack | Flood of 802.11 deauth management frames to disconnect clients | Force clients to reconnect (to a fake AP, or for DoS) | PMF (Management Frame Protection) — 802.11w — makes deauth frames cryptographically protected |

The aircrack-ng guide covers the attacker side of these threats. PMF and WPA3 are the defensive answers.

## Section 6E — Cisco WLC and Lightweight APs

In an enterprise wireless deployment, Cisco uses a split architecture:

```
Thin/Lightweight APs  ──CAPWAP tunnel──  WLC (Wireless LAN Controller)
    (LAP)                               (centralized management, auth, policy)
```

| Component | Role |
|---|---|
| Lightweight AP (LAP) | Radio hardware only — sends all 802.11 frames to the WLC over CAPWAP |
| WLC | Authenticates clients, enforces policy, manages RF channels/power, terminates CAPWAP |
| CAPWAP | Control And Provisioning of Wireless Access Points — the UDP tunnel protocol between LAP and WLC (UDP 5246 control, UDP 5247 data) |
| Autonomous AP | Standalone AP with full configuration — no WLC needed; older/simpler deployments |

**When to use which:**

| Scenario | Use | Reason |
|---|---|---|
| Small office, 1–3 APs | Autonomous | No WLC overhead |
| Large campus, 50+ APs | Lightweight + WLC | Centralized config, roaming, rogue detection |
| Guest SSID isolation | Lightweight + WLC | WLC enforces VLAN policy consistently |

**CCNA exam points:**
- Know CAPWAP runs on UDP (not TCP)
- Know the split: radio/frame handling at the AP; authentication and policy at the WLC
- Lightweight APs cannot function without WLC connectivity (they boot into a discovery loop until they find the WLC)

> **NOTE (Packet Tracer):** Packet Tracer includes a simplified WLC simulation. You can configure SSIDs, map them to VLANs, and add lightweight APs that discover the WLC. The simulation does not support 802.1X/RADIUS authentication or full CAPWAP behavior — use it for SSID/VLAN mapping practice.

---

# Part 7 — Hands-On Lab Scenarios

---

## Lab 1 — ACL Security Lab

### Topology

```
[Sales PC]  10.1.0.10 ─────┐
                           ├── R1 (Fa0/0, Fa0/1) ── Fa0/1 ── [Web Server] 203.0.113.5
[HR PC]     10.2.0.10 ─────┘
            (Fa0/0.1 = Sales VLAN10, .2 = HR VLAN20 or two separate interfaces)
```

For simplicity in Packet Tracer: R1 has three interfaces — `Fa0/0` toward Sales (10.1.0.0/24), `Fa0/1` toward HR (10.2.0.0/24), `Fa0/2` toward the WAN/Server (203.0.113.0/24).

**Goal:** Sales may reach the web server on ports 80 and 443 only; HR is blocked from all outbound access; return traffic (established connections) is permitted.

### Step 1 — Verify IP reachability before applying ACLs

```
R1# show ip interface brief                ! confirm all three interfaces are up/up
R1# ping 10.1.0.10                         ! verify Sales PC is reachable
R1# ping 10.2.0.10                         ! verify HR PC is reachable
R1# ping 203.0.113.5                       ! verify web server is reachable
```

No ACL = everything works. Confirm this baseline first so you know any breakage is from the ACL, not from routing.

### Step 2 — Build the extended named ACL

```
R1# conf t
R1(config)# ip access-list extended BRANCH-SECURITY
R1(config-ext-nacl)#  remark -- Permit Sales to web server HTTP
R1(config-ext-nacl)#  permit tcp 10.1.0.0 0.0.0.255 host 203.0.113.5 eq 80
R1(config-ext-nacl)#  remark -- Permit Sales to web server HTTPS
R1(config-ext-nacl)#  permit tcp 10.1.0.0 0.0.0.255 host 203.0.113.5 eq 443
R1(config-ext-nacl)#  remark -- Allow established return traffic
R1(config-ext-nacl)#  permit tcp any any established
R1(config-ext-nacl)#  remark -- Block HR entirely (hits implicit deny, but explicit is clearer)
R1(config-ext-nacl)#  deny ip 10.2.0.0 0.0.0.255 any log
R1(config-ext-nacl)#  remark -- Permit other traffic (ICMP for troubleshooting, etc.)
R1(config-ext-nacl)#  permit ip any any
R1(config-ext-nacl)#  exit
```

### Step 3 — Apply the ACL (close to source: Fa0/0 inbound from Sales, and Fa0/1 inbound from HR)

```
R1(config)# interface fa0/0
R1(config-if)#  ip access-group BRANCH-SECURITY in   ! filter traffic from Sales as it enters R1
R1(config-if)#  exit
R1(config)# interface fa0/1
R1(config-if)#  ip access-group BRANCH-SECURITY in   ! filter traffic from HR as it enters R1
R1(config-if)#  exit
```

### Step 4 — Verification

```
R1# show ip access-lists BRANCH-SECURITY   ! check hit counts after testing

! From Sales PC in PT:
PC> ping 203.0.113.5                        ! should work (ICMP matches permit ip any any)
PC> telnet 203.0.113.5                      ! should fail (port 23 not permitted)

! From HR PC:
PC> ping 203.0.113.5                        ! should fail — HR is denied by the deny rule
```

**Confirm with hit counts:**

```
R1# show ip access-lists BRANCH-SECURITY
Extended IP access list BRANCH-SECURITY
    10 permit tcp 10.1.0.0 0.0.0.255 host 203.0.113.5 eq 80 (N matches)
    20 permit tcp 10.1.0.0 0.0.0.255 host 203.0.113.5 eq 443 (N matches)
    30 permit tcp any any established (N matches)
    40 deny ip 10.2.0.0 0.0.0.255 any log (N matches)  ← HR traffic hits this
    50 permit ip any any (N matches)
```

---

## Lab 2 — NAT/PAT Lab

### Topology

Same three-interface topology as Lab 1. R1 `Fa0/2` connects to the ISP with a single public IP `203.0.113.1/30`. Sales (10.1.0.0/24) and HR (10.2.0.0/24) both need internet access via PAT.

### Step 1 — Configure interface roles

```
R1# conf t
R1(config)# interface fa0/0
R1(config-if)#  ip nat inside                    ! Fa0/0 faces Sales — inside
R1(config-if)#  exit
R1(config)# interface fa0/1
R1(config-if)#  ip nat inside                    ! Fa0/1 faces HR — also inside
R1(config-if)#  exit
R1(config)# interface fa0/2
R1(config-if)#  ip nat outside                   ! Fa0/2 faces ISP — outside
R1(config-if)#  exit
```

### Step 2 — Define inside addresses and configure PAT

```
R1(config)# access-list 1 permit 10.1.0.0 0.0.0.255   ! Sales
R1(config)# access-list 1 permit 10.2.0.0 0.0.0.255   ! HR
R1(config)# ip nat inside source list 1 interface fa0/2 overload
!                                     ^^ ACL 1 defines which hosts get translated
!                                               ^^^^^ translate to Fa0/2's IP (203.0.113.1)
!                                                                   ^^^^^^^^^ PAT = overload
```

### Step 3 — Verification

```
R1# show ip nat translations               ! empty until a host generates traffic

! From any inside PC: open a web browser to any external site, then:
R1# show ip nat translations
Pro  Inside global       Inside local        Outside local       Outside global
tcp  203.0.113.1:1025    10.1.0.10:12345     203.0.113.5:80      203.0.113.5:80
tcp  203.0.113.1:1026    10.2.0.10:12346     203.0.113.5:80      203.0.113.5:80

R1# show ip nat statistics
Total active translations: 2 (0 static, 2 dynamic; 2 extended)
Outside interfaces: FastEthernet0/2
Inside interfaces: FastEthernet0/0, FastEthernet0/1
Hits: 1234   Misses: 0
```

**What confirms success:** both inside hosts (`10.1.0.10` and `10.2.0.10`) appear as the same outside IP (`203.0.113.1`) with different port numbers.

---

## Lab 3 — GRE Tunnel Lab

### Topology

```
[PC-A] 10.1.0.10/24 ── R1 (Fa0/0: 10.1.0.1, Fa0/1: 203.0.113.1) ──internet── R2 (Fa0/0: 203.0.113.2, Fa0/1: 10.2.0.1) ── [PC-B] 10.2.0.10/24
```

The 203.0.113.0/30 segment is the simulated internet. Both private LANs (10.1.0.0/24 and 10.2.0.0/24) should communicate through the GRE tunnel using private addressing.

### Step 1 — Verify physical reachability (R1 and R2 must ping each other on the 203.x.x.x addresses)

```
R1# ping 203.0.113.2                       ! must succeed before the tunnel makes sense
```

### Step 2 — Build the GRE tunnel on R1

```
R1# conf t
R1(config)# interface tunnel 0
R1(config-if)#  ip address 172.16.100.1 255.255.255.252   ! /30 tunnel subnet
R1(config-if)#  tunnel source fa0/1                       ! local physical interface (public side)
R1(config-if)#  tunnel destination 203.0.113.2            ! R2's public IP
R1(config-if)#  tunnel mode gre ip                        ! GRE over IPv4
R1(config-if)#  no shutdown
R1(config-if)#  exit
```

### Step 3 — Build the GRE tunnel on R2 (mirror)

```
R2# conf t
R2(config)# interface tunnel 0
R2(config-if)#  ip address 172.16.100.2 255.255.255.252
R2(config-if)#  tunnel source fa0/0                       ! R2's physical interface (public side)
R2(config-if)#  tunnel destination 203.0.113.1            ! R1's public IP
R2(config-if)#  tunnel mode gre ip
R2(config-if)#  no shutdown
R2(config-if)#  exit
```

### Step 4 — Add routes over the tunnel

```
R1(config)# ip route 10.2.0.0 255.255.255.0 172.16.100.2  ! reach PC-B's LAN via tunnel
R2(config)# ip route 10.1.0.0 255.255.255.0 172.16.100.1  ! reach PC-A's LAN via tunnel
```

### Step 5 — Verification

```
R1# show interface tunnel 0
! Look for: "Tunnel0 is up, line protocol is up"
! Tunnel source 203.0.113.1 (FastEthernet0/1), destination 203.0.113.2
! Tunnel protocol/transport GRE/IP

R1# ping 172.16.100.2                      ! ping far end of tunnel
R1# ping 10.2.0.10 source 10.1.0.1         ! end-to-end through tunnel
! On PC-A: ping 10.2.0.10                  ! should reach PC-B
```

**What to look for:** `line protocol is up` on the tunnel interface means GRE encapsulation is working. If the tunnel shows `up/down`, the physical reachability to the destination IP has failed — troubleshoot L3 on the 203.0.113.0/30 segment first.

---

## Lab 4 — Login Security Lab

### Topology

Single router R1 with a vty interface. A Management PC at `172.16.0.252` is the only authorized SSH source. Goal: harden vty with login block-for, exec-timeout, and ACL restriction to management subnet; test lockout.

### Prerequisite

SSH must already be configured. See `advanced_basic_device_security.md` Part 4 for the full SSH setup. Confirm SSH is working before this lab:

```
R1# show ip ssh                            ! SSH Enabled - version 2.0
```

### Step 1 — Restrict vty access to the management subnet

```
R1# conf t
R1(config)# ip access-list standard MGMT-ACCESS
R1(config-std-nacl)#  permit host 172.16.0.252   ! only the management workstation
R1(config-std-nacl)#  deny any                   ! explicit, to avoid any confusion
R1(config-std-nacl)#  exit
R1(config)# line vty 0 4
R1(config-line)#  access-class MGMT-ACCESS in    ! filter inbound SSH sessions by source
R1(config-line)#  exec-timeout 5 0               ! kill idle sessions after 5 minutes
R1(config-line)#  transport input ssh            ! no Telnet
R1(config-line)#  login local                    ! local user database
R1(config-line)#  exit
```

### Step 2 — Enable login block-for

```
R1(config)# login block-for 90 attempts 3 within 60
!                           ^^ block 90 seconds after...
!                                      ^ ...3 failures...
!                                                 ^^ ...within 60 seconds
R1(config)# login delay 2                        ! 2-second delay between all login attempts
R1(config)# login on-failure log                 ! syslog every failure
R1(config)# login on-success log
```

### Step 3 — Exempt the management workstation from quiet-mode lockout

```
R1(config)# ip access-list standard QUIET-EXCEPT
R1(config-std-nacl)#  permit host 172.16.0.252
R1(config-std-nacl)#  exit
R1(config)# login quiet-mode access-class QUIET-EXCEPT
```

### Step 4 — Test the lockout

From a PC **not** at `172.16.0.252`, attempt three rapid SSH logins with a wrong password, then:

```
R1# show login
! Expected: "Router presently in Quiet-Mode" after 3 failures within 60 seconds
R1# show login failures
! Shows source IP, number of failures, timestamp
```

From the management workstation at `172.16.0.252`, SSH should still succeed during quiet-mode (exempted by `QUIET-EXCEPT`).

### Step 5 — Verify the full vty configuration

```
R1# show running-config | section line vty
line vty 0 4
 access-class MGMT-ACCESS in
 exec-timeout 5 0
 login local
 transport input ssh
```

---

## Lab 5 — Full Hardening Capstone

### Topology

```
[PC1] 10.0.0.10/24 ── SW1 (Fa0/1) ── (Fa0/0) R1 (Fa0/1) ── [Server1] 203.0.113.5/30
                       Management VLAN 10: 10.0.0.0/24
                       Management workstation: PC1 at 10.0.0.252
```

**Goal:** Starting from factory defaults, apply all three documents' security controls in dependency order, ending with a complete verification checklist.

---

### Phase 1 — From `basic-device-security-day4.md` (do these first; they are the foundation)

```
! On R1
R1> enable
R1# configure terminal
R1(config)# hostname R1                              ! Step 0: identity
R1(config)# ip domain-name lab.local                 ! Step 0: SSH prerequisite
R1(config)# banner motd #
Authorized access only. Disconnect if not authorized.
#
R1(config)# enable secret Cl@ss-St0p!2              ! Step 3: protect privileged EXEC
R1(config)# line console 0                          ! Step 1: secure physical access
R1(config-line)#  password Cons0le!Pass
R1(config-line)#  login
R1(config-line)#  exec-timeout 5 0
R1(config-line)#  logging synchronous
R1(config-line)#  exit
R1(config)# username admin15 privilege 15 secret Str0ngAdm!n  ! Step 4: local user
R1(config)# crypto key generate rsa modulus 2048             ! SSH key generation
R1(config)# ip ssh version 2
R1(config)# line vty 0 4                            ! Step 5: SSH-only remote access
R1(config-line)#  transport input ssh
R1(config-line)#  login local
R1(config-line)#  exec-timeout 5 0
R1(config-line)#  exit
R1(config)# service password-encryption
```

---

### Phase 2 — From `advanced_basic_device_security.md` (build on the Phase 1 baseline)

```
! AAA (local — must come after username database is built)
R1(config)# aaa new-model

! SSH hardening: vty ACL
R1(config)# ip access-list standard MGMT-HOSTS
R1(config-std-nacl)#  permit host 10.0.0.252
R1(config-std-nacl)#  exit
R1(config)# line vty 0 4
R1(config-line)#  access-class MGMT-HOSTS in
R1(config-line)#  exit

! NTP and syslog
R1(config)# ntp server 10.0.0.1
R1(config)# logging host 10.0.0.60
R1(config)# logging trap informational
R1(config)# service timestamps log datetime msec

! On SW1: port security, DHCP snooping, STP guards
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
SW1(config)# ip arp inspection vlan 10
SW1(config)# interface fa0/1
SW1(config-if)#  switchport mode access
SW1(config-if)#  switchport access vlan 10
SW1(config-if)#  switchport port-security
SW1(config-if)#  switchport port-security maximum 1
SW1(config-if)#  switchport port-security mac-address sticky
SW1(config-if)#  switchport port-security violation shutdown
SW1(config-if)#  spanning-tree portfast
SW1(config-if)#  spanning-tree bpduguard enable
SW1(config-if)#  exit
SW1(config)# interface fa0/0
SW1(config-if)#  ip dhcp snooping trust                      ! uplink toward R1
SW1(config-if)#  ip arp inspection trust
SW1(config-if)#  exit
```

---

### Phase 3 — From this document (top-level controls; apply after L2 and SSH are verified)

```
! ACL — block traffic from PC1 to Server1 except HTTP/HTTPS (example policy)
R1(config)# ip access-list extended CAPSTONE-FILTER
R1(config-ext-nacl)#  permit tcp 10.0.0.0 0.0.0.255 host 203.0.113.5 eq 80
R1(config-ext-nacl)#  permit tcp 10.0.0.0 0.0.0.255 host 203.0.113.5 eq 443
R1(config-ext-nacl)#  permit tcp any any established
R1(config-ext-nacl)#  deny ip any any log
R1(config-ext-nacl)#  exit
R1(config)# interface fa0/0
R1(config-if)#  ip access-group CAPSTONE-FILTER in           ! filter from LAN toward WAN

! NAT/PAT — LAN hosts access internet via R1's public IP
R1(config)# interface fa0/0
R1(config-if)#  ip nat inside
R1(config-if)#  exit
R1(config)# interface fa0/1
R1(config-if)#  ip nat outside
R1(config-if)#  exit
R1(config)# access-list 2 permit 10.0.0.0 0.0.0.255
R1(config)# ip nat inside source list 2 interface fa0/1 overload

! Login brute-force protection
R1(config)# login block-for 90 attempts 3 within 60
R1(config)# login delay 2
R1(config)# login on-failure log
R1(config)# ip access-list standard QUIET-EXCEPT
R1(config-std-nacl)#  permit host 10.0.0.252
R1(config-std-nacl)#  exit
R1(config)# login quiet-mode access-class QUIET-EXCEPT
```

---

### Phase 4 — Save and verify the final configuration

```
R1# copy running-config startup-config     ! persist everything

! Verification checklist — run each of these; expected state is in brackets

R1# show running-config | include hostname         ! [hostname R1]
R1# show running-config | include enable           ! [enable secret 5 $1$...]
R1# show running-config | include service          ! [service password-encryption]
R1# show ip ssh                                    ! [SSH Enabled - version 2.0]
R1# show users                                     ! [active sessions on vty lines]
R1# show ip access-lists                           ! [CAPSTONE-FILTER with rules]
R1# show ip access-lists MGMT-HOSTS                ! [management source ACL]
R1# show ip nat translations                       ! [entries appear after traffic]
R1# show ip nat statistics                         ! [inside: Fa0/0; outside: Fa0/1]
R1# show login                                     ! [Normal-Mode, login block-for active]
R1# show ip interface brief                        ! [all used interfaces up/up]

SW1# show port-security interface fa0/1            ! [port-security: enabled, sticky MAC learned]
SW1# show ip dhcp snooping binding                 ! [binding entry for PC1]
SW1# show ip arp inspection interfaces             ! [Fa0/0 trusted, Fa0/1 untrusted]
SW1# show spanning-tree interface fa0/1 detail     ! [PortFast: enabled, BPDU Guard: enabled]
```

**The topology is fully hardened when every command above returns the expected state.**

---

# Part 8 — Logical Order: Implementing Top-Level Security Controls

This is the dependency-sequenced order for implementing the controls in this document from scratch, on a network that has already completed `basic-device-security-day4.md` and `advanced_basic_device_security.md`.

---

### Step 1 — Verify that prerequisite controls are in place (do not skip)

```
R1# show ip ssh                            ! SSH must be working
R1# show running-config | include aaa      ! AAA must be active if applicable
SW1# show ip dhcp snooping binding         ! binding table must have entries before IP Source Guard
```

**Why first:** ACLs on vty lines depend on SSH being up. IP Source Guard depends on DHCP snooping bindings existing. NAT depends on correct interface IP addressing. Starting top-level controls without the prerequisite layer working creates compounding failures that are hard to isolate.

---

### Step 2 — Design the ACL policy on paper before typing it (the number-one missed step)

Write out what you want to permit and deny, in priority order, before touching the CLI. The order of rules is permanent in numbered ACLs (you cannot insert a rule between rules 10 and 20 — you must delete and rebuild). With named ACLs you can use sequence numbers to insert, but the design discipline still matters.

```
! Document your intent first (this is a remark-only config block — no actual change):
! permit Sales (10.1.0.0/24) → web server (203.0.113.5) HTTP/HTTPS only
! permit established return traffic
! deny HR (10.2.0.0/24) → all destinations
! permit everything else
```

**Why before applying:** a single wrong rule in an ACL can black-hole all traffic. A router with `deny ip any any` applied inbound on its LAN-facing interface instantly loses all connectivity. Verify with `show ip access-lists` after creating but **before** applying to an interface.

---

### Step 3 — Create and test the ACL before applying it to an interface

```
R1(config)# ip access-list extended MY-POLICY
R1(config-ext-nacl)#  permit ...
R1(config-ext-nacl)#  deny ...
R1(config-ext-nacl)#  exit
R1# show ip access-lists MY-POLICY         ! verify the rules look correct
```

**Why before `ip access-group`:** once an ACL is applied to an interface, it immediately affects live traffic. Reviewing it in isolation first catches syntax errors and rule-order mistakes without impact.

---

### Step 4 — Apply the ACL to the correct interface and direction

```
R1(config)# interface fa0/0
R1(config-if)#  ip access-group MY-POLICY in   ! source-close: apply inbound at the source interface
```

**Why source-close for extended ACLs:** extended ACLs that specify both source and destination should sit as close to the source as possible — this drops unwanted traffic before it consumes bandwidth crossing the network. Standard ACLs (source-only) go close to the destination to avoid unintentionally blocking traffic to other destinations.

---

### Step 5 — Designate NAT inside/outside interfaces before defining translation rules

```
R1(config)# interface fa0/0
R1(config-if)#  ip nat inside
R1(config)# interface fa0/1
R1(config-if)#  ip nat outside
```

**Why interface designation before the translation command:** `ip nat inside source list ... interface fa0/1 overload` references `fa0/1` as the outside interface. If `ip nat outside` has not been applied to that interface yet, the translation rule is accepted by IOS but translations are never created — a silent failure that is hard to debug.

---

### Step 6 — Define the inside ACL, then configure the translation

```
R1(config)# access-list 1 permit 10.0.0.0 0.0.0.255
R1(config)# ip nat inside source list 1 interface fa0/1 overload
```

**Why ACL before translation rule:** the `ip nat inside source list` command references the ACL by number or name. The ACL must exist at the moment the command is entered; otherwise IOS may accept the command but generate a warning, and the behavior is undefined until the ACL exists.

---

### Step 7 — Verify NAT/PAT before moving to VPN or tunnel configuration

```
R1# show ip nat statistics                 ! confirms inside/outside interface roles
R1# show ip nat translations               ! test with a ping — entries should appear
```

**Why before tunnel:** a GRE tunnel's traffic may itself be subject to NAT depending on the design. Verifying NAT separately first isolates it from tunnel troubleshooting.

---

### Step 8 — Configure GRE tunnel IP addressing, then verify tunnel-layer reachability

```
R1(config)# interface tunnel 0
R1(config-if)#  ip address 172.16.100.1 255.255.255.252
R1(config-if)#  tunnel source fa0/1
R1(config-if)#  tunnel destination 203.0.113.2
```

```
R1# show interface tunnel 0                ! must show "line protocol is up" before next step
R1# ping 172.16.100.2                      ! ping the far end of the tunnel
```

**Why tunnel IP before routing over it:** adding a static route over the tunnel (`ip route 10.2.0.0 ... 172.16.100.2`) before the tunnel is up creates a black-hole route — traffic is forwarded into the tunnel but never arrives. Confirm `line protocol is up` and that the far tunnel IP responds to ping before adding overlay routes.

---

### Step 9 — Add routes over the tunnel only after the tunnel is up

```
R1(config)# ip route 10.2.0.0 255.255.255.0 172.16.100.2
```

**Why here:** a reachable next-hop (172.16.100.2 — confirmed in Step 8) guarantees the route is immediately usable.

---

### Step 10 — Configure login block-for only after SSH is confirmed working

```
R1(config)# login block-for 90 attempts 3 within 60
```

**Why SSH must be verified first:** `login block-for` creates a quiet-mode that blocks all login attempts (including the administrator's) on failure threshold. If SSH is not working yet when you configure this, your first failed SSH attempt may start the failure counter — and three consecutive "not working yet" attempts will lock you out for the quiet-mode period. Configure it only once SSH is proven reliable.

---

### Step 11 — Enable IP Source Guard only after DHCP snooping binding table is populated

```
! Verify binding table first:
SW1# show ip dhcp snooping binding
! Expected: at least one entry per port where Source Guard will be enabled
!
! Then enable:
SW1(config)# interface fa0/5
SW1(config-if)#  ip verify source
```

**Why last in the L2 sequence:** IP Source Guard validates against the DHCP snooping binding table. If you enable it before DHCP snooping has built entries, every packet on that port is dropped (no binding = no match = drop) — a complete host blackout that is easy to mistake for a different problem.

---

### Step 12 — Wireless security after VLAN/trunk design is in place

```
! VLAN and trunk must be configured first:
SW1(config)# vlan 10
SW1(config-vlan)#  name CORPORATE
SW1(config)# vlan 99
SW1(config-vlan)#  name GUEST
SW1(config)# interface fa0/24
SW1(config-if)#  switchport mode trunk
SW1(config-if)#  switchport trunk allowed vlan 10,99

! Then configure WLC SSIDs, map to VLANs, enforce WPA2/WPA3
```

**Why VLAN before wireless:** the WLC maps SSIDs to VLANs. If VLAN 10 and VLAN 99 do not exist on the access switch with the WLC uplink configured as a trunk, the WLC cannot tag client traffic into the correct segments. The wireless policy only works if the switching foundation supports it.

---

# Part 9 — CCNA Exam Quick Reference

## Security Command Table — All Three Documents

### Domain: Device Access (from `basic-device-security-day4.md`)

| Task | Command | Mode |
|---|---|---|
| Set hostname | `hostname R1` | `R1(config)#` |
| Set privileged exec password | `enable secret <pass>` | `R1(config)#` |
| Set console password | `password <pass>` + `login` | `R1(config-line)#` |
| Set vty password | `password <pass>` + `login` | `R1(config-line)#` |
| Enable local users | `username <user> privilege 15 secret <pass>` | `R1(config)#` |
| Generate SSH keys | `crypto key generate rsa modulus 2048` | `R1(config)#` |
| Enforce SSHv2 | `ip ssh version 2` | `R1(config)#` |
| Remove Telnet | `transport input ssh` | `R1(config-line)#` |
| Mask clear-text passwords | `service password-encryption` | `R1(config)#` |
| Shutdown unused interface | `shutdown` | `R1(config-if)#` |
| Save configuration | `copy running-config startup-config` | `R1#` |

### Domain: Layer 2 Security (from `advanced_basic_device_security.md`)

| Task | Command | Mode |
|---|---|---|
| Enable AAA | `aaa new-model` | `R1(config)#` |
| Enable DHCP snooping | `ip dhcp snooping` + `ip dhcp snooping vlan 10` | `SW1(config)#` |
| Trust uplink for snooping | `ip dhcp snooping trust` | `SW1(config-if)#` |
| Enable DAI | `ip arp inspection vlan 10` | `SW1(config)#` |
| Enable port security | `switchport port-security` | `SW1(config-if)#` |
| Sticky MAC learning | `switchport port-security mac-address sticky` | `SW1(config-if)#` |
| PortFast + BPDU Guard | `spanning-tree portfast` + `spanning-tree bpduguard enable` | `SW1(config-if)#` |

### Domain: Layer 3 Security (this document)

| Task | Command | Mode |
|---|---|---|
| Create named extended ACL | `ip access-list extended <NAME>` | `R1(config)#` |
| Apply ACL to interface | `ip access-group <NAME> in\|out` | `R1(config-if)#` |
| Apply ACL to vty lines | `access-class <NAME> in` | `R1(config-line)#` |
| Verify ACL hit counts | `show ip access-lists` | `R1#` |
| Designate NAT inside | `ip nat inside` | `R1(config-if)#` |
| Designate NAT outside | `ip nat outside` | `R1(config-if)#` |
| Configure PAT | `ip nat inside source list <ACL> interface <int> overload` | `R1(config)#` |
| Verify NAT | `show ip nat translations` | `R1#` |
| Login brute-force protection | `login block-for <sec> attempts <n> within <sec>` | `R1(config)#` |
| IP Source Guard | `ip verify source` | `SW1(config-if)#` |

### Domain: VPN

| Task | Command | Mode |
|---|---|---|
| Create GRE tunnel | `interface tunnel 0` + `tunnel source` + `tunnel destination` | `R1(config-if)#` |
| Verify GRE tunnel state | `show interface tunnel 0` | `R1#` |
| IKE Phase 1 policy | `crypto isakmp policy <n>` | `R1(config)#` |
| IPsec transform set | `crypto ipsec transform-set <name> esp-aes esp-sha-hmac` | `R1(config)#` |
| Apply crypto map | `crypto map <name>` | `R1(config-if)#` |
| Verify IPsec sessions | `show crypto session` | `R1#` |

### Domain: Wireless

| Task | Exam answer |
|---|---|
| WPA2 Personal authentication | Pre-shared key (PSK) with 4-way EAPOL handshake |
| WPA2 Enterprise authentication | 802.1X with EAP toward RADIUS server |
| WPA3 improvement over WPA2 | SAE replaces PSK — eliminates offline dictionary attack |
| WLC-to-AP protocol | CAPWAP (UDP 5246/5247) |
| Rogue AP defense | WLC rogue detection + 802.1X on the wired port |
| Evil-twin defense | PMF (802.11w) + WPA3 SAE + 802.1X certificate validation |

---

# Part 10 — Series Summary and Study Path

## The Three-Document Arc

```
Document                            Scope
─────────────────────────────────────────────────────────────────────
basic-device-security-day4.md       Baseline: hostname, passwords, SSH keys, banners,
                                    service password-encryption, save config.
                                    "Close every obvious open door."

advanced_basic_device_security.md   Infrastructure: AAA, privilege levels, SSH hardening,
                                    port security, DHCP snooping, DAI, STP guards,
                                    NTP, syslog.
                                    "Harden the management and switching layers."

top-level-security.md               Network policy: ACLs, NAT/PAT, VPN, control-plane
(this file)                         protection, IPv6 security, wireless security.
                                    "Define who can reach what, and protect the
                                    router itself from attack."
```

## How to Study for the Exam

**Week 1 — Foundation**
- Read `basic-device-security-day4.md` cover to cover.
- Build Lab 5 (Capstone) Phase 1 from memory in Packet Tracer. No looking at notes.
- Memorize: `enable secret`, `line console 0`, `crypto key generate rsa` dependency chain.

**Week 2 — Infrastructure hardening**
- Read `advanced_basic_device_security.md` Part 1–8.
- Build Lab 5 Phase 2 in PT. Add port security and DHCP snooping on SW1.
- Memorize: TACACS+ vs RADIUS table. Violation mode table (protect / restrict / shutdown).
- Study the Part 9 (Logical Order) of that document — the exam tests ordering.

**Week 3 — Network policy and exam topics**
- Read this document Parts 1–6.
- Build Labs 1, 2, and 3 in Packet Tracer.
- Memorize: ACL implicit deny, standard vs extended placement rules, PAT `overload` keyword, WPA2 Personal vs Enterprise vs WPA3 table, CAPWAP UDP ports.
- Run Lab 4 and trigger the lockout — `show login quiet-mode` output is an exam question type.

**Week 4 — Capstone and review**
- Build Lab 5 (Capstone) all three phases from scratch, no notes.
- Run the full verification checklist from Lab 5 Phase 4.
- Review the Quick Reference table (Part 9) until every command and mode is automatic.
- Review the Logical Order section (Part 8) — the exam presents disordered steps and asks which must come first.

## Golden Rules for the Exam

1. **Standard ACLs close to destination; extended ACLs close to source.**
2. **Implicit deny is always there** — an empty ACL blocks everything.
3. **ACL rules process top-to-bottom; order is permanent in numbered ACLs.**
4. **NAT inside/outside designation on interfaces must come before the translation rule.**
5. **GRE tunnel `line protocol is up` requires physical reachability to the destination IP.**
6. **IPsec Phase 1 (ISAKMP) negotiates before Phase 2 (IPsec)** — if Phase 1 fails, Phase 2 never runs.
7. **login block-for goes on after SSH is working** — misconfiguring it before SSH is proven will lock you out.43
8. **IP Source Guard requires DHCP snooping binding table entries to already exist.**
9. **WPA2 Enterprise requires a RADIUS server** — it cannot operate with just the AP.
10. **CAPWAP uses UDP, not TCP** — this is a favorite exam distractor.

---

*Content was reviewed for accuracy against standard Cisco IOS documentation and CCNA 200-301 exam objectives.*
