# Advanced CCNP Security — Network Lab Guide (Logical Order)

> **Series position:** This is **Lab File 2 of 3** in the CCNP Security Network Lab series.
>
> **Prerequisites — complete Lab File 1 first:**
> - `basic-ccnp-security-lab.md` — ASA baseline, 3-zone DMZ, Active/Standby failover
>
> **Companion theory docs:**
> - `/home/hakara/Documents/ccna/CCNP Security/advanced-ccnp-security.md` — IKEv2 theory, DMVPN, ISE, FlexVPN
> - `/home/hakara/Documents/ccna/CCNP Security/basic-ccnp-security.md` — ASA NAT/ACL prerequisites
>
> **Continuation:**
> - `top-level-ccnp-security-lab.md` (Lab File 3) — multi-context, ZBF, CoPP, Umbrella, automation, capstone

---

## Recommend these rules

- `ASA(config)#` = ASA Global Configuration
- `ASA(config-ikev2-proposal)#` = IKEv2 proposal sub-mode
- `Router(config)#` = IOS-XE Global Configuration (DMVPN labs)
- `Router(config-if)#` = IOS-XE Interface Configuration (tunnel interface)
- `ISE Admin UI` = ISE is managed via web GUI at `https://<ISE-IP>/admin`

Before typing any VPN or ISE command, ask yourself:

1. Are the peer IP addresses routing-reachable before I configure the VPN?
2. Do both VPN peers match on Phase 1 and Phase 2 parameters exactly?
3. Is ISE reachable from the switch before I configure 802.1X on the port?

---

## How This File Fits in the Study Path

```
basic-ccnp-security-lab.md   → ASA baseline, DMZ, HA (Lab File 1)
  ↓
advanced-ccnp-security-lab.md   ← YOU ARE HERE
  ↓                               Labs 4–8: IKEv2, AnyConnect, DMVPN, ISE, FTD
top-level-ccnp-security-lab.md  → multi-context, ZBF, CoPP, automation, capstone (Lab File 3)
```

```
Topic in this file                 OSI Layer    Lab environment
────────────────────────────────────────────────────────────────
Lab 4: IKEv2 IPsec site-to-site    L3/L4        CML (two ASAv)
Lab 5: AnyConnect SSL VPN          L4–L7        CML (ASAv) or DevNet sandbox
Lab 6: DMVPN Phase 2               L2/L3        CML (IOS-XE CSR1000v x3)
Lab 7: ISE 802.1X                  L2/L3        CML (ISEv + IOSv switch)
Lab 8: FTD basic policy in FMC     L3–L7        CML (FTDv + FMCv)
Logical order: IPsec+DMVPN+ISE     L1–L7        All
```

---

# Part 1 — OSI Model Validation Table (Advanced Labs)

| OSI Layer | Technology | Lab That Validates It | Commands | Failure Symptom |
|---|---|---|---|---|
| **L1 — Physical** | Interface link state | All labs — `show interface` before config | `show interface Gi0/0` | Link down — cable/CML link not connected |
| **L2 — Data Link** | 802.1X port authentication, DMVPN mGRE | Lab 7: 802.1X switch port; Lab 6: DMVPN NHRP frames | `show authentication sessions`, `show dmvpn` | Port stuck in unauthorized; NHRP registration failed |
| **L3 — Network** | IKEv2 SA negotiation, IPsec SAs, NHRP routing | Lab 4: `show crypto ikev2 sa`; Lab 6: `show ip nhrp` | `show crypto ikev2 sa`, `show ip nhrp` | Phase 1 not up — peer IPs not reachable; NHRP not registered |
| **L4 — Transport** | IKEv2 (UDP 500/4500), AnyConnect (TCP 443), IPsec ESP | Lab 4: ESP traffic; Lab 5: TLS on 443 | `show crypto ipsec sa`, `show vpn-sessiondb anyconnect` | ESP traffic not flowing; AnyConnect TLS handshake fails |
| **L5 — Session** | IPsec SAs maintain session state | Lab 4: IPsec SA counters verify data encryption | `show crypto ipsec sa detail` | SA established but no encrypted packets |
| **L6 — Presentation** | AnyConnect SSL/TLS certificate | Lab 5: self-signed cert presented to client | `show ssl`, `show crypto ca certificates` | Certificate untrusted; TLS negotiation failure |
| **L7 — Application** | FTD access control, IPS inspection, file policy | Lab 8: FMC connection events | FMC → Analysis → Connection Events | Policy not matching; intrusion events not generated |

---

# Part 2 — Lab 4: Site-to-Site IKEv2 IPsec Between Two ASAs

## Topology Description

```
[HQ LAN 192.168.10.0/24]──[ASA-HQ Gi0/1]──[ASA-HQ Gi0/0 203.0.113.1/30]
                                                                ↕ IKEv2 IPsec tunnel
[Branch LAN 192.168.20.0/24]──[ASA-Branch Gi0/1]──[ASA-Branch Gi0/0 203.0.113.5/30]

Interesting traffic (what gets encrypted):
  HQ LAN     ↔  Branch LAN
  192.168.10.0/24  ↔  192.168.20.0/24
```

> **CML:** two `asav` nodes. Connect Gi0/0 interfaces to a shared external segment (simulates internet). Connect Gi0/1 of each to separate inside segments. No ISP router needed — CML switch between the two Gi0/0 interfaces suffices.
>
> **DevNet sandbox:** configure on the always-on ASA sandbox for HQ side; simulate the branch manually with IOS or a second sandbox.

## ASA-HQ Configuration

```asa
! ─────────────── IKEv2 PHASE 1: ISAKMP SA ───────────────

! Step 1 — IKEv2 Proposal (encryption/integrity/DH for the management SA)
ASA-HQ(config)# crypto ikev2 proposal IKEV2-PROP
ASA-HQ(config-ikev2-proposal)# encryption aes-cbc-256     ! AES-256 for management channel encryption
ASA-HQ(config-ikev2-proposal)# integrity sha256           ! SHA-256 HMAC for integrity
ASA-HQ(config-ikev2-proposal)# group 14                   ! DH group 14 (2048-bit) for key exchange
ASA-HQ(config-ikev2-proposal)# exit

! Step 2 — IKEv2 Policy (links the proposal to a priority)
ASA-HQ(config)# crypto ikev2 policy 10
ASA-HQ(config-ikev2-policy)# proposal IKEV2-PROP          ! attach the proposal
ASA-HQ(config-ikev2-policy)# exit

! Step 3 — IKEv2 Keyring (pre-shared key for peer authentication)
ASA-HQ(config)# crypto ikev2 keyring KR-BRANCH
ASA-HQ(config-ikev2-keyring)# peer BRANCH-PEER
ASA-HQ(config-ikev2-keyring-peer)# address 203.0.113.5    ! Branch ASA outside IP
ASA-HQ(config-ikev2-keyring-peer)# pre-shared-key Str0ngIPsecKey!
ASA-HQ(config-ikev2-keyring-peer)# exit
ASA-HQ(config-ikev2-keyring)# exit

! Step 4 — IKEv2 Profile (links keyring to identity and local auth)
ASA-HQ(config)# crypto ikev2 profile IKEV2-PROFILE
ASA-HQ(config-ikev2-profile)# match identity remote address 203.0.113.5 255.255.255.255
!                              ^^^ which peer this profile applies to
ASA-HQ(config-ikev2-profile)# authentication remote pre-share   ! peer uses PSK
ASA-HQ(config-ikev2-profile)# authentication local pre-share    ! we use PSK
ASA-HQ(config-ikev2-profile)# keyring local KR-BRANCH           ! the keyring with the PSK
ASA-HQ(config-ikev2-profile)# exit

! ─────────────── IKEv2 PHASE 2: IPsec SA ───────────────

! Step 5 — IPsec Transform Set (encryption/integrity for the data plane)
ASA-HQ(config)# crypto ipsec ikev2 ipsec-proposal TS-DATA
ASA-HQ(config-ipsec-proposal)# protocol esp encryption aes-256   ! AES-256 for payload encryption
ASA-HQ(config-ipsec-proposal)# protocol esp integrity sha-256    ! SHA-256 HMAC for payload integrity
ASA-HQ(config-ipsec-proposal)# exit

! Step 6 — ACL defining interesting traffic (what gets encrypted)
ASA-HQ(config)# access-list IPSEC-INTERESTING extended permit ip 192.168.10.0 255.255.255.0 192.168.20.0 255.255.255.0
!                                                                 ^HQ LAN                   ^Branch LAN

! Step 7 — Crypto Map (ties Phase 2 policy to peer and interesting traffic)
ASA-HQ(config)# crypto map CMAP-VPN 10 set peer 203.0.113.5
ASA-HQ(config)# crypto map CMAP-VPN 10 set ikev2 ipsec-proposal TS-DATA
ASA-HQ(config)# crypto map CMAP-VPN 10 set ikev2 transform-set TS-DATA
ASA-HQ(config)# crypto map CMAP-VPN 10 match address IPSEC-INTERESTING
ASA-HQ(config)# crypto map CMAP-VPN 10 set security-association lifetime seconds 3600

! Step 8 — Apply crypto map to outside interface
ASA-HQ(config)# interface GigabitEthernet 0/0
ASA-HQ(config-if)# crypto map CMAP-VPN                           ! attach the crypto map
ASA-HQ(config-if)# exit

! Step 9 — Enable IKEv2 on the outside interface
ASA-HQ(config)# crypto ikev2 enable outside

! Step 10 — NAT Exemption (critical: prevent PAT from translating VPN traffic)
ASA-HQ(config)# access-list NAT-EXEMPT extended permit ip 192.168.10.0 255.255.255.0 192.168.20.0 255.255.255.0
ASA-HQ(config)# nat (inside,outside) source static INSIDE-HOSTS INSIDE-HOSTS destination static BRANCH-LAN BRANCH-LAN
!              ^^^^^ OR use identity NAT for the VPN interesting traffic
!              Simpler: add a no-nat rule for the interesting traffic ACL
```

## ASA-Branch Configuration (Mirror of HQ — IPs reversed)

```asa
ASA-Branch(config)# crypto ikev2 proposal IKEV2-PROP
ASA-Branch(config-ikev2-proposal)# encryption aes-cbc-256   ! must match HQ exactly
ASA-Branch(config-ikev2-proposal)# integrity sha256
ASA-Branch(config-ikev2-proposal)# group 14
ASA-Branch(config-ikev2-proposal)# exit

ASA-Branch(config)# crypto ikev2 policy 10
ASA-Branch(config-ikev2-policy)# proposal IKEV2-PROP
ASA-Branch(config-ikev2-policy)# exit

ASA-Branch(config)# crypto ikev2 keyring KR-HQ
ASA-Branch(config-ikev2-keyring)# peer HQ-PEER
ASA-Branch(config-ikev2-keyring-peer)# address 203.0.113.1  ! HQ ASA outside IP
ASA-Branch(config-ikev2-keyring-peer)# pre-shared-key Str0ngIPsecKey!   ! same key as HQ
ASA-Branch(config-ikev2-keyring-peer)# exit
ASA-Branch(config-ikev2-keyring)# exit

ASA-Branch(config)# crypto ikev2 profile IKEV2-PROFILE
ASA-Branch(config-ikev2-profile)# match identity remote address 203.0.113.1 255.255.255.255
ASA-Branch(config-ikev2-profile)# authentication remote pre-share
ASA-Branch(config-ikev2-profile)# authentication local pre-share
ASA-Branch(config-ikev2-profile)# keyring local KR-HQ
ASA-Branch(config-ikev2-profile)# exit

ASA-Branch(config)# crypto ipsec ikev2 ipsec-proposal TS-DATA
ASA-Branch(config-ipsec-proposal)# protocol esp encryption aes-256
ASA-Branch(config-ipsec-proposal)# protocol esp integrity sha-256
ASA-Branch(config-ipsec-proposal)# exit

ASA-Branch(config)# access-list IPSEC-INTERESTING extended permit ip 192.168.20.0 255.255.255.0 192.168.10.0 255.255.255.0
ASA-Branch(config)# crypto map CMAP-VPN 10 set peer 203.0.113.1
ASA-Branch(config)# crypto map CMAP-VPN 10 set ikev2 ipsec-proposal TS-DATA
ASA-Branch(config)# crypto map CMAP-VPN 10 match address IPSEC-INTERESTING
ASA-Branch(config)# interface GigabitEthernet 0/0
ASA-Branch(config-if)# crypto map CMAP-VPN
ASA-Branch(config-if)# exit
ASA-Branch(config)# crypto ikev2 enable outside
```

## Verification

```asa
! Check IKEv2 Phase 1 SA (management channel)
ASA-HQ# show crypto ikev2 sa
IKEv2 SAs:
Session-id:1, Status:UP-ACTIVE, IKE count:1, CHILD count:1

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         203.0.113.1/500       203.0.113.5/500        none/none            READY
      Encr: AES-CBC, keysize: 256, Hash: SHA256, Auth: PSK, Lifetime: 86400/86400
      Active SAs: 2

! Check IPsec Phase 2 SA (data channel)
ASA-HQ# show crypto ipsec sa
interface: GigabitEthernet0/0
    Crypto map tag: CMAP-VPN, seq num: 10, local addr: 203.0.113.1
   access-list IPSEC-INTERESTING extended permit ip 192.168.10.0/24 192.168.20.0/24
   local  ident (addr/mask/prot/port): (192.168.10.0/255.255.255.0/0/0)
   remote ident (addr/mask/prot/port): (192.168.20.0/255.255.255.0/0/0)
   current_peer: 203.0.113.5
        #pkts encaps: 4821, #pkts encrypt: 4821, #pkts digest: 4821   ← packets flowing
        #pkts decaps: 4817, #pkts decrypt: 4817, #pkts verify: 4817

! Debug IKEv2 (use in lab only — verbose output)
ASA-HQ# debug crypto ikev2 protocol 10
ASA-HQ# debug crypto ikev2 platform 10
! Clear the SA to force re-negotiation during testing
ASA-HQ# clear crypto ikev2 sa
```

---

# Part 3 — Lab 5: AnyConnect SSL VPN on ASA

## Topology Description

```
[Remote User / Internet]──────[ASA Gi0/0 203.0.113.1/30 outside]
                                     ↕ TLS tunnel (port 443)
[Inside LAN 192.168.1.0/24]──────[ASA Gi0/1 192.168.1.1/24 inside]
  VPN pool: 10.100.0.0/24 (assigned to AnyConnect clients)
```

## AnyConnect SSL VPN Configuration

```asa
! Step 1 — Generate a self-signed certificate for TLS
ASA(config)# crypto ca trustpoint SELF-SIGNED
ASA(config-ca-trustpoint)# enrollment self                ! self-signed (use CA in production)
ASA(config-ca-trustpoint)# subject-name CN=ASA-LAB.lab.local
ASA(config-ca-trustpoint)# keypair ASA-LAB.lab.local      ! use the RSA keypair generated for SSH
ASA(config-ca-trustpoint)# exit

ASA(config)# crypto ca enroll SELF-SIGNED noconfirm       ! generate and enroll the self-signed cert

! Step 2 — Enable WebVPN on the outside interface
ASA(config)# webvpn
ASA(config-webvpn)# enable outside                        ! enable AnyConnect listener on outside
ASA(config-webvpn)# anyconnect image disk0:/anyconnect-linux64-4.10.pkg 1
!                   Path to AnyConnect package (uploaded via ASDM or scp)
!                   In CML/DevNet: download from Cisco software portal, upload via:
!                   ASA# copy scp://user@server/anyconnect.pkg disk0:/anyconnect.pkg
ASA(config-webvpn)# anyconnect enable                     ! enable AnyConnect client deployment
ASA(config-webvpn)# exit

! Step 3 — IP pool for VPN clients
ASA(config)# ip local pool VPN-POOL 10.100.0.10-10.100.0.254 mask 255.255.255.0
!                           ^name    ^start IP             ^end IP

! Step 4 — Group Policy (what access VPN clients get)
ASA(config)# group-policy GP-ANYCONNECT internal
ASA(config-group-policy)# webvpn
ASA(config-group-webvpn)# anyconnect default-idle-timeout 1800   ! disconnect after 30 min idle
ASA(config-group-webvpn)# exit

! Split tunneling (only corporate traffic goes through VPN; personal browsing is direct)
ASA(config)# access-list SPLIT-TUNNEL standard permit 192.168.1.0 255.255.255.0
!                                                     ^only the corporate LAN through VPN
ASA(config-group-policy)# split-tunnel-policy tunnelspecified    ! enable split tunneling
ASA(config-group-policy)# split-tunnel-network-list value SPLIT-TUNNEL  ! which networks use VPN
ASA(config-group-policy)# dns-server value 192.168.1.53          ! push DNS server to client
ASA(config-group-policy)# default-domain value lab.local         ! push DNS suffix to client
ASA(config-group-policy)# exit

! Step 5 — Tunnel Group (connection profile — links pool, group-policy, auth)
ASA(config)# tunnel-group ANYCONNECT-TG type remote-access
ASA(config-tunnel-general)# address-pool VPN-POOL                ! assign the IP pool
ASA(config-tunnel-general)# default-group-policy GP-ANYCONNECT   ! apply the group policy
ASA(config-tunnel-general)# exit
ASA(config)# tunnel-group ANYCONNECT-TG webvpn-attributes
ASA(config-tunnel-webvpn)# group-alias AnyConnect-VPN enable     ! the name users see on the portal

! Step 6 — Username for VPN authentication (or integrate with AAA/ISE)
ASA(config)# username vpnuser password Vpn@12345 privilege 1

! Step 7 — NAT exemption for VPN traffic (do not PAT VPN client traffic)
ASA(config)# access-list VPN-NAT-EXEMPT extended permit ip 10.100.0.0 255.255.255.0 192.168.1.0 255.255.255.0
ASA(config)# nat (outside,inside) source static VPN-POOL VPN-POOL destination static INSIDE-LAN INSIDE-LAN
!            or use: nat (outside,inside) 1 source dynamic VPN-POOL interface (simpler but PATs VPN traffic)
```

## AnyConnect Client Profile (XML — pushed to client automatically)

```xml
<!-- This profile is uploaded to ASA disk and referenced in webvpn config -->
<!-- ASA stores it and pushes it to the AnyConnect client on first connection -->
<AnyConnectProfile>
  <ServerList>
    <HostEntry>
      <HostName>ASA-LAB VPN</HostName>
      <HostAddress>203.0.113.1</HostAddress>  <!-- ASA outside IP -->
      <PrimaryProtocol>SSL</PrimaryProtocol>
    </HostEntry>
  </ServerList>
</AnyConnectProfile>
```

## Verification

```asa
! Check active AnyConnect sessions
ASA# show vpn-sessiondb anyconnect
Session Type: AnyConnect
Username     : vpnuser           Index        : 1
Assigned IP  : 10.100.0.10       Public IP    : <client-public-IP>
Protocol     : AnyConnect-Parent SSL-Tunnel DTLS-Tunnel
License      : AnyConnect Premium
Encryption   : AnyConnect-Parent: (1)none  SSL-Tunnel: (1)AES-GCM-256  DTLS-Tunnel: (1)AES256
Bytes Tx     : 102400            Bytes Rx     : 51200
Group Policy : GP-ANYCONNECT     Tunnel Group : ANYCONNECT-TG
Login Time   : 10:25:00 UTC
Duration     : 0h:05m:00s

! Check SSL state
ASA# show ssl
SSL global:
    Sessions created: 3, closed: 2, in process: 1
    Cipher suite: TLSv1.2 AES256-SHA256

! Detailed session info
ASA# show vpn-sessiondb detail anyconnect filter name vpnuser
```

---

# Part 4 — Lab 6: DMVPN Phase 2 on IOS-XE Routers

## Topology Description

```
[Spoke1 LAN 10.1.0.0/24]──[Spoke1-R2 Gi0/0 203.0.113.10/30]──┐
                                                                 ├──[Internet/MPLS]
[Spoke2 LAN 10.2.0.0/24]──[Spoke2-R3 Gi0/0 203.0.113.14/30]──┤
                                                                 │
[HQ LAN 10.0.0.0/24]──────[Hub-R1 Gi0/0 203.0.113.1/30]───────┘

DMVPN Tunnel interface:
  Hub:    Tunnel0  10.100.0.1/24  (mGRE)
  Spoke1: Tunnel0  10.100.0.2/24  (GRE point-to-point, registered via NHRP to hub)
  Spoke2: Tunnel0  10.100.0.3/24
```

> **CML:** three `csr1000v` nodes. Connect all three Gi0/0 interfaces to a shared external segment. Add separate inside LAN segments to each router's Gi0/1.

## Hub Router (R1) Configuration

```ios
! Mode: Router(config)#

! Step 1 — Tunnel interface (mGRE on the hub — accepts connections from multiple spokes)
R1(config)# interface Tunnel 0
R1(config-if)# ip address 10.100.0.1 255.255.255.0        ! DMVPN tunnel IP
R1(config-if)# ip mtu 1400                                 ! prevent fragmentation (GRE overhead)
R1(config-if)# ip tcp adjust-mss 1360                      ! MSS clamping for TCP sessions
R1(config-if)# tunnel source GigabitEthernet 0/0           ! physical outside interface
R1(config-if)# tunnel mode gre multipoint                  ! mGRE — accepts any spoke
R1(config-if)# tunnel key 1234                             ! optional tunnel key (all peers must match)
R1(config-if)# ip nhrp authentication NHRP-AUTH            ! NHRP authentication string
R1(config-if)# ip nhrp map multicast dynamic               ! hub auto-learns spoke multicast mappings
R1(config-if)# ip nhrp network-id 100                      ! NHRP domain ID — same on all peers
R1(config-if)# ip nhrp holdtime 300                        ! how long NHRP registrations last
R1(config-if)# no shutdown
R1(config-if)# exit

! Step 2 — IPsec profile for tunnel encryption (without crypto map — cleaner for DMVPN)
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes 256
R1(config-isakmp)# hash sha256
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 14
R1(config-isakmp)# exit

R1(config)# crypto isakmp key DMVPNkey123 address 0.0.0.0 0.0.0.0   ! wildcard PSK for any spoke

R1(config)# crypto ipsec transform-set TS-DMVPN esp-aes 256 esp-sha256-hmac
R1(config-crypto-trans)# mode transport                    ! transport mode for DMVPN (not tunnel)
R1(config-crypto-trans)# exit

R1(config)# crypto ipsec profile DMVPN-PROFILE
R1(ipsec-profile)# set transform-set TS-DMVPN
R1(ipsec-profile)# exit

! Step 3 — Apply IPsec profile to tunnel interface
R1(config)# interface Tunnel 0
R1(config-if)# tunnel protection ipsec profile DMVPN-PROFILE
R1(config-if)# exit

! Step 4 — EIGRP over DMVPN (hub advertises all spokes)
R1(config)# router eigrp 100
R1(config-router)# network 10.0.0.0 0.0.0.255              ! HQ LAN
R1(config-router)# network 10.100.0.0 0.0.0.255            ! DMVPN tunnel subnet
R1(config-router)# no auto-summary
R1(config-router)# exit
```

## Spoke1 Router (R2) Configuration

```ios
! Mode: Router(config)#

R2(config)# interface Tunnel 0
R2(config-if)# ip address 10.100.0.2 255.255.255.0
R2(config-if)# ip mtu 1400
R2(config-if)# ip tcp adjust-mss 1360
R2(config-if)# tunnel source GigabitEthernet 0/0
R2(config-if)# tunnel mode gre point-to-point               ! spokes use point-to-point to register to hub
R2(config-if)# tunnel destination 203.0.113.1               ! hub's physical outside IP
R2(config-if)# tunnel key 1234                              ! must match hub
R2(config-if)# ip nhrp authentication NHRP-AUTH             ! must match hub
R2(config-if)# ip nhrp map 10.100.0.1 203.0.113.1          ! static NHRP map: hub tunnel IP → hub physical IP
R2(config-if)# ip nhrp map multicast 203.0.113.1            ! multicast (routing protocol hellos) go to hub
R2(config-if)# ip nhrp network-id 100                       ! same network-id as hub
R2(config-if)# ip nhrp nhs 10.100.0.1                      ! NHS = Next Hop Server = the hub
R2(config-if)# ip nhrp holdtime 300
R2(config-if)# tunnel protection ipsec profile DMVPN-PROFILE
R2(config-if)# no shutdown
R2(config-if)# exit

! EIGRP over DMVPN
R2(config)# router eigrp 100
R2(config-router)# network 10.1.0.0 0.0.0.255               ! Spoke1 LAN
R2(config-router)# network 10.100.0.0 0.0.0.255             ! DMVPN tunnel subnet
R2(config-router)# no auto-summary
R2(config-router)# exit
```

## Spoke2 Router (R3) — Mirror of Spoke1 (IP addresses changed)

```ios
R3(config)# interface Tunnel 0
R3(config-if)# ip address 10.100.0.3 255.255.255.0
R3(config-if)# tunnel source GigabitEthernet 0/0
R3(config-if)# tunnel mode gre point-to-point
R3(config-if)# tunnel destination 203.0.113.1
R3(config-if)# tunnel key 1234
R3(config-if)# ip nhrp authentication NHRP-AUTH
R3(config-if)# ip nhrp map 10.100.0.1 203.0.113.1
R3(config-if)# ip nhrp map multicast 203.0.113.1
R3(config-if)# ip nhrp network-id 100
R3(config-if)# ip nhrp nhs 10.100.0.1
R3(config-if)# ip nhrp holdtime 300
R3(config-if)# tunnel protection ipsec profile DMVPN-PROFILE
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# router eigrp 100
R3(config-router)# network 10.2.0.0 0.0.0.255
R3(config-router)# network 10.100.0.0 0.0.0.255
R3(config-router)# no auto-summary
```

## Verification and Spoke-to-Spoke Ping Test

```ios
! Hub — verify all spokes registered
R1# show dmvpn
Legend: Attrb --> S - Static, D - Dynamic, I - Incomplete
        N - NATed, L - Local, X - No Socket
==========  ======  ======  ===  ====  =====  === ========= =================
Interface  Tunnel  Src (NBS)   Attrb  Target NBMA  Target Protocol  State  UpDn Tm
---------  ------  -----  ---- ----  -----  ---- --------- -----------------
Tu0        0       203.0.113.10  D     10.100.0.2   nhrp UP   00:05:30
Tu0        0       203.0.113.14  D     10.100.0.3   nhrp UP   00:05:28

! All spokes — verify NHRP registration to hub
R2# show ip nhrp
10.100.0.1/32 via 10.100.0.1
   Tunnel0 created 00:10:00, never expire
   Type: static, Flags: used
   NBMA address: 203.0.113.1

! Spoke-to-spoke ping test (Phase 2 — spokes talk directly after NHRP resolution)
R2# ping 10.2.0.1 source 10.1.0.1 repeat 100
! First few pings may fail while NHRP resolves Spoke2's physical IP
! After NHRP redirect from hub, subsequent pings should succeed directly spoke-to-spoke

! Verify spoke-to-spoke NHRP entry (dynamic — built by Phase 2)
R2# show ip nhrp
10.100.0.3/32 via 10.100.0.3
   Tunnel0 created 00:00:05, expire 00:04:55
   Type: dynamic, Flags: router nhop rib
   NBMA address: 203.0.113.14               ← Spoke2's physical IP resolved dynamically

! Verify EIGRP neighbors over DMVPN
R1# show ip eigrp neighbors
EIGRP-IPv4 Neighbors for AS(100)
H   Address         Interface       Hold Uptime   SRTT   RTO    Q   Seq
0   10.100.0.2      Tu0              12 00:08:45   50     300    0   15
1   10.100.0.3      Tu0              14 00:08:30   52     312    0   12
```

---

# Part 5 — Lab 7: Cisco ISE 802.1X

## Topology Description

```
[Supplicant PC]──[Access Switch Fa0/1]──[ISE 802.1X Policy Node 192.168.100.10]
                                        RADIUS (UDP 1645/1646 or 1812/1813)

Network:
  ISE management: 192.168.100.10/24
  Switch: 192.168.100.1/24 (management VLAN)
  Test client NIC: will be assigned VLAN 10 (data) after 802.1X passes
  Guest VLAN: VLAN 99 (unauthenticated clients land here)
```

> **CML:** one `ise` node and one `iosv` node (layer-2 switch). Connect a Linux `ubuntu` node as the supplicant.
> **DevNet sandbox:** use the always-on ISE sandbox (see Part 0B). Point a Catalyst switch at the sandbox ISE RADIUS server.

## ISE Policy Node Setup (GUI steps)

```
1. Open browser → https://192.168.100.10/admin
   Username: admin | Password: C1sco12345 (sandbox) or your configured password

2. Go to: Administration → Network Resources → Network Devices
   Click Add:
     Name:        Lab-Switch
     IP Address:  192.168.100.1
     Shared Secret: RadiusKey123     ← this must match the switch config

3. Go to: Administration → Identity Management → Identities → Users
   Click Add:
     Username:   testuser
     Password:   Test@12345
     Status:     Active

4. Go to: Policy → Policy Sets
   - Default Policy Set → Authentication Policy:
     Rule: 802.1X → Internal Users (use Internal User Identity Store)
   - Default Policy Set → Authorization Policy:
     Rule: If Authentication Succeeded AND NetworkAccess:WasMachineAuthenticated = False
           THEN PermitAccess (or return VLAN 10 via RADIUS attribute)

5. To return VLAN via RADIUS (dynamic VLAN assignment):
   Go to: Policy → Results → Authorization → Authorization Profiles
   Add profile "DATA-VLAN":
     Name: DATA-VLAN
     VLAN: 10 (ID)
     Access Type: ACCESS_ACCEPT
   Then reference DATA-VLAN in the authorization rule.
```

## Cisco Switch Configuration (802.1X)

```ios
! Mode: Switch(config)#

! Step 1 — Enable AAA (required for 802.1X)
Switch(config)# aaa new-model                               ! enable AAA framework

! Step 2 — RADIUS server pointing to ISE
Switch(config)# radius server ISE-SERVER
Switch(config-radius-server)# address ipv4 192.168.100.10 auth-port 1812 acct-port 1813
Switch(config-radius-server)# key RadiusKey123              ! must match ISE Network Device shared secret
Switch(config-radius-server)# exit

! Step 3 — AAA authentication/authorization using the RADIUS server
Switch(config)# aaa authentication dot1x default group radius
Switch(config)# aaa authorization network default group radius
Switch(config)# aaa accounting dot1x default start-stop group radius

! Step 4 — Enable 802.1X globally
Switch(config)# dot1x system-auth-control

! Step 5 — Configure the access port for 802.1X
Switch(config)# interface FastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10               ! data VLAN (overridden by RADIUS if dynamic)
Switch(config-if)# dot1x pae authenticator                 ! this port acts as 802.1X authenticator
Switch(config-if)# authentication port-control auto        ! port in authorized state only after 802.1X pass
Switch(config-if)# authentication periodic                 ! periodic re-authentication
Switch(config-if)# authentication timer reauthenticate 3600  ! re-auth every hour
Switch(config-if)# spanning-tree portfast                  ! avoid STP delay for end devices

! Step 6 — Guest VLAN (unauthenticated devices land here)
Switch(config-if)# authentication event fail action authorize vlan 99
Switch(config-if)# authentication event no-response action authorize vlan 99
Switch(config-if)# exit

! Step 7 — VLAN definitions
Switch(config)# vlan 10
Switch(config-vlan)# name DATA
Switch(config-vlan)# exit
Switch(config)# vlan 99
Switch(config-vlan)# name GUEST
Switch(config-vlan)# exit
```

## Verification

```ios
! Check 802.1X session state on the port
Switch# show authentication sessions
Interface    MAC Address      Method   Domain   Status         Fg  Session ID
Fa0/1        0050.0f00.0001   dot1x    DATA     Authz Success      0A010001000001F4

! Detailed session info
Switch# show authentication sessions interface fastEthernet 0/1 details
            Interface:  FastEthernet0/1
          MAC Address:  0050.0f00.0001
         IPv6 Address:  Unknown
         IPv4 Address:  Unknown
           User-Name:  testuser
              Status:  Authorized
         Domain:  DATA
    Oper host mode:  single-host
  Oper control dir:  both
   Session timeout:  3600s (server), Remaining: 2941s
      Restart timeout:  N/A
    Common Session ID:  0A010001000001F4
      Acct Session ID:  0x0000001A
               Handle:  0xB6000001
        Current Policy:  POLICY_Fa0/1

! Full 802.1X status
Switch# show dot1x all
Sysauthcontrol                 Enabled
Dot1x Protocol Version         3
...
Fa0/1
----
                ReAuth Period = 3600
            Quiet Period = 60
         TX Period = 30
           ...
         PortStatus = AUTHORIZED
```

---

# Part 6 — Lab 8: Firepower FTD Basic Policy in FMC

## Topology Description

```
[Internet]──[ASA outside]──[FTD inline Gi1/1→Gi1/2]──[Inside LAN 192.168.1.0/24]
                                      ↕ management (out-of-band)
                              [FMC 192.168.100.20/24]
```

> **CML:** one `ftdv` node (minimum 4 vCPU / 8 GB RAM) and one `fmcv` node (minimum 4 vCPU / 16 GB RAM). Connect FTD Gi1/1 to external, Gi1/2 to internal. Connect FTD management interface and FMC management interface to the same OOB management network.

## FTD Initial Setup (console/CLI)

```bash
# Initial FTD setup via console — first boot wizard
> configure manager add 192.168.100.20 cisco123
# 192.168.100.20 = FMC IP address
# cisco123 = registration key (must match what you enter in FMC when adding the device)

> configure network ipv4 manual 192.168.100.30 255.255.255.0 192.168.100.1
# Set FTD management interface IP

> configure network hostname FTD-LAB
> configure network dns servers 8.8.8.8

# Verify FMC registration is pending
> show managers
Manager         : 192.168.100.20
Registration    : Pending
```

## FMC — Add FTD Device (GUI)

```
1. Open browser → https://192.168.100.20
   Username: admin | Password: Admin123 (default or configured during FMCv setup)

2. Go to: Devices → Device Management → Add → Device
   Host:                192.168.100.30     (FTD management IP)
   Registration Key:    cisco123           (must match what you entered on FTD CLI)
   Access Control Policy: Create New → "Lab-Policy"
   Smart License:       Select or use Evaluation

3. Wait for device to appear as Connected (can take 2–5 minutes in CML)

4. Go to: Devices → Device Management → FTD-LAB → Interfaces
   Assign interfaces:
     Gi1/1 → name: outside, security zone: OUTSIDE-ZONE
     Gi1/2 → name: inside,  security zone: INSIDE-ZONE

5. Click Save → Deploy (always required after any change in FMC)
```

## Access Control Policy Configuration (GUI + equivalent REST API)

```
GUI Steps:
1. Policies → Access Control → Lab-Policy → Edit
2. Default Action: Block All Traffic   (block anything not explicitly permitted)
3. Add Rule:
   Name: Allow-Inside-Out
   Action: Allow
   Source Zone: INSIDE-ZONE
   Destination Zone: OUTSIDE-ZONE
   Applications: ANY
   Logging: Log at End of Connection
4. Add Intrusion Policy:
   On the Allow-Inside-Out rule → Inspection tab
   Intrusion Policy: Balanced Security and Connectivity  (default tuned policy)
5. Add File Policy:
   On the Allow-Inside-Out rule → File Policy tab
   File Policy: Block Malware All  (or create custom)
6. Click Save → Deploy → Deploy Now
```

```python
# Equivalent FMC REST API calls (Python + requests)
# This matches Lab 13 (automation) — shown here for completeness

import requests
import json

FMC_HOST = "https://192.168.100.20"
USERNAME  = "admin"
PASSWORD  = "Admin123"

# Step 1 — Authenticate and get token
resp = requests.post(
    f"{FMC_HOST}/api/fmc_platform/v1/auth/generatetoken",
    auth=(USERNAME, PASSWORD),
    verify=False
)
token = resp.headers["X-auth-access-token"]   # save this token for all subsequent calls
domain_uuid = resp.headers["DOMAIN_UUID"]
headers = {"X-auth-access-token": token, "Content-Type": "application/json"}

# Step 2 — Get the Access Control Policy ID
resp = requests.get(
    f"{FMC_HOST}/api/fmc_config/v1/domain/{domain_uuid}/policy/accesspolicies",
    headers=headers, verify=False
)
policy_id = resp.json()["items"][0]["id"]    # first (and only) policy in the lab

# Step 3 — Add an Allow rule via REST API
rule = {
    "name": "Allow-Inside-Out-API",
    "action": "ALLOW",
    "enabled": True,
    "sendEventsToFMC": True,
    "logEnd": True,
    "sourceZones": {"objects": [{"name": "INSIDE-ZONE", "type": "SecurityZone"}]},
    "destinationZones": {"objects": [{"name": "OUTSIDE-ZONE", "type": "SecurityZone"}]}
}
resp = requests.post(
    f"{FMC_HOST}/api/fmc_config/v1/domain/{domain_uuid}/policy/accesspolicies/{policy_id}/accessrules",
    headers=headers, data=json.dumps(rule), verify=False
)
print(resp.status_code, resp.json()["id"])    # 201 Created + rule UUID
```

## Verification: Connection Events in FMC

```
FMC GUI:
  Analysis → Connection Events
  Filter: Time range = last 1 hour, Action = Allow
  You should see entries showing traffic from INSIDE-ZONE to OUTSIDE-ZONE
  Columns: Time, Initiator IP, Destination IP, App, Bytes, Action

  Analysis → Intrusion Events
  Filter: Time range = last 1 hour
  Any IPS hits from the Balanced Security and Connectivity policy appear here

CLI on FTD (SSH to management IP):
  > show interface summary          ! verify inline interfaces are up
  > show cluster info               ! single-node cluster status
  > system support firewall-engine-debug   ! real-time rule-matching debug (verbose)
```

---

# Part 7 — Numbered Logical Order: IPsec + DMVPN + ISE Integrated Deployment

This sequence is dependency-ordered for deploying all advanced lab components together. Each step must succeed before the next one starts.

---

## Step 0 — Physical and L1 Verification (OSI: L1)

```asa
ASA# show interface ip brief        ! all interfaces up/up
R1# show interface GigabitEthernet 0/0  ! physical link up
Switch# show interfaces status      ! all connected ports show connected
```

**Why first:** no security configuration fixes a down link. Confirm Layer 1 before Layer 3.

---

## Step 1 — Underlay Routing Before IPsec (OSI: L3)

```asa
! On ASA-HQ: verify peer is reachable BEFORE configuring crypto
ASA-HQ# ping 203.0.113.5                   ! ping the Branch ASA outside IP
! Must succeed; if not, fix routing/ISP connectivity first

! On R1 (DMVPN hub): verify spoke IPs are reachable
R1# ping 203.0.113.10                       ! Spoke1 physical IP
R1# ping 203.0.113.14                       ! Spoke2 physical IP
```

**Why before IPsec/DMVPN:** IKEv2 uses UDP 500/4500 to the peer's physical IP. If the physical IP is not reachable, Phase 1 never starts. NHRP spokes register to the hub's physical IP — if that is not reachable, DMVPN is permanently down.

---

## Step 2 — IKEv2 SA Before IPsec Data Plane (OSI: L3/L4)

```asa
! Configure IKEv2 proposals and policies on both ASAs (see Lab 4)
! Then verify Phase 1 is up before testing traffic:
ASA-HQ# show crypto ikev2 sa        ! Status must be UP-ACTIVE, not READY or NEGOTIATING
```

**Why Phase 1 before Phase 2:** IPsec SAs (Phase 2) are negotiated inside the IKEv2 SA channel. If Phase 1 fails, Phase 2 never starts. Diagnose Phase 1 first with `debug crypto ikev2 protocol 10`.

---

## Step 3 — NHRP Registration Before EIGRP Peering (OSI: L2/L3)

```ios
! On Hub R1: verify NHRP registrations exist before expecting EIGRP neighbors
R1# show ip nhrp brief              ! should show both spoke tunnel IPs registered
! Only after NHRP shows the spokes, EIGRP can form adjacency over the tunnel
R1# show ip eigrp neighbors         ! expect Spoke1 and Spoke2 as neighbors
```

**Why NHRP before EIGRP:** EIGRP hellos travel over the DMVPN tunnel. EIGRP multicast packets must be delivered to spokes via NHRP multicast mappings. If NHRP is not up, EIGRP hellos are dropped and no neighbor forms.

---

## Step 4 — ISE Reachability from Switch Before 802.1X Policy (OSI: L3)

```ios
! On Switch: verify ISE is reachable via RADIUS before enabling dot1x
Switch# ping 192.168.100.10         ! ISE management IP — must succeed
Switch# test aaa group radius server 192.168.100.10 testuser Test@12345 legacy
!       Should return: Attempting authentication test to server-group radius using radius
!                      User was successfully authenticated.
```

**Why before dot1x:** if 802.1X is enabled on a port and the RADIUS server is unreachable, the port enters the "auth-fail" state and places clients in the Guest VLAN (or denies access entirely). Verify RADIUS reachability before activating 802.1X on live ports.

---

## Step 5 — FTD Registered to FMC Before Policy Deploy (OSI: L3–L7)

```
FMC GUI:
  Devices → Device Management → FTD-LAB → Status must show "Connected"
  Only after Connected status should you:
    1. Assign interfaces to security zones
    2. Configure access control policy rules
    3. Click Deploy
```

**Why before deploy:** deploying a policy to an unregistered or unreachable FTD fails silently. The FTD continues running its last policy. Confirm Connected status before writing production policies.

---

## Step 6 — End-to-End Test (OSI: All layers)

```asa
! Site-to-site VPN: ping HQ LAN from Branch LAN
ASA-Branch# ping 192.168.10.1 source 192.168.20.1

! DMVPN: spoke-to-spoke ping after NHRP resolution
R2# ping 10.2.0.1 source 10.1.0.1 repeat 50

! ISE 802.1X: check port authorization
Switch# show authentication sessions interface fastEthernet 0/1

! FTD: generate test traffic and check FMC events
! From inside PC: curl http://1.1.1.1
! In FMC: Analysis → Connection Events → verify entry appears
```

---

## Golden Rules for Advanced Security Labs

> **1. Peer reachability is the first dependency for every VPN.** Before configuring IKEv2, DMVPN, or any tunnel — ping the peer's physical IP. If it fails, there is nothing to debug in the crypto config.

> **2. Phase 1 before Phase 2.** IKEv2/ISAKMP SA must be UP before IPsec SAs can negotiate. Verify `show crypto ikev2 sa` shows UP-ACTIVE before troubleshooting Phase 2 or traffic.

> **3. NHRP registration before EIGRP adjacency.** On DMVPN, EIGRP runs over tunnels. Tunnels need NHRP. Check `show ip nhrp` before `show ip eigrp neighbors`.

> **4. ISE ping before dot1x enable.** Enabling 802.1X on a switch port with an unreachable RADIUS server locks out legitimate users. Test RADIUS reachability with `test aaa` first.

> **5. FMC Connected before Deploy.** Deploying to an offline FTD fails silently. The FTD keeps its old policy. The Deploy button succeeding does not mean the FTD received the policy.

> **6. NAT exemption is mandatory for VPN traffic.** Without a no-NAT rule, the ASA PATs interesting traffic before it reaches the crypto engine. The encrypted packet uses the wrong source address and the remote peer drops it.

---

## Cross-References

- **Previous lab file:** `basic-ccnp-security-lab.md` — ASA baseline, DMZ, HA (required prerequisite)
- **Next lab file:** `top-level-ccnp-security-lab.md` — multi-context, ZBF, CoPP, automation capstone
- **Theory (IKEv2/DMVPN):** `/home/hakara/Documents/ccna/CCNP Security/advanced-ccnp-security.md`
- **CCNA VPN theory:** `cisco-network-packet-tracer/top-level-security.md` Part 3 (IKEv1/GRE baseline)
