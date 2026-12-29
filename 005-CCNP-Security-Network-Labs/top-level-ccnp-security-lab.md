# Top-Level CCNP Security — Network Lab Guide (Logical Order)

> **Series position:** This is **Lab File 3 of 3** in the CCNP Security Network Lab series.
>
> **Prerequisites — complete Lab Files 1 and 2 first:**
> - `basic-ccnp-security-lab.md` — ASA baseline, 3-zone DMZ, Active/Standby failover
> - `advanced-ccnp-security-lab.md` — IKEv2 IPsec, AnyConnect, DMVPN, ISE 802.1X, FTD/FMC
>
> **Companion theory docs:**
> - `/home/hakara/Documents/ccna/CCNP Security/top-level-ccnp-security.md` — HA, cloud, Zero Trust, automation, compliance
> - `/home/hakara/Documents/ccna/CCNP Security/advanced-ccnp-security.md` — DMVPN, ISE, FlexVPN theory
> - `/home/hakara/Documents/ccna/CCNP Security/basic-ccnp-security.md` — ASA architecture, threat landscape
>
> **Next level:** CCIE Security — full multi-vendor lab depth, complex topologies, all CCNP topics plus more

---

## Recommend these rules

- `ASA(config)#` = ASA Global Configuration (single-context or admin context)
- `ASA/context1(config)#` = Inside a named security context
- `Router(config)#` = IOS-XE Global Configuration (ZBF, CoPP labs)
- `Router(config-if)#` = IOS-XE Interface Configuration
- `Router(config-pmap)#` = IOS-XE Policy-map sub-mode

Before starting any top-level lab, ask yourself:

1. Have I completed the prerequisite labs and verified them?
2. Do I have enough system resources for this topology (RAM, CPU)?
3. Am I testing in an isolated lab environment?

---

## How This File Fits in the Study Path

```
basic-ccnp-security-lab.md   → ASA baseline, DMZ, HA (Lab File 1)
advanced-ccnp-security-lab.md → IKEv2, AnyConnect, DMVPN, ISE, FTD (Lab File 2)
  ↓
top-level-ccnp-security-lab.md   ← YOU ARE HERE
  ↓                                Labs 9–14: multi-context, ZBF, CoPP, Umbrella, automation, capstone
CCIE Security                   → Full-lab depth, multi-vendor, complex scenarios
```

```
Topic in this file                    OSI Layer    Lab environment
────────────────────────────────────────────────────────────────────
Lab 9:  ASA multi-context             L3–L7        CML (ASAv multi-context)
Lab 10: Zone-Based Firewall (ZBF)     L3–L7        CML (IOS-XE CSR1000v)
Lab 11: CoPP hardening                L3–L7        CML (IOS-XE CSR1000v)
Lab 12: Umbrella + Secure Endpoint    L3/L7        DevNet / cloud
Lab 13: Security automation           L7            Python + ASA REST API
Lab 14: Capstone — full topology      L1–L7        CML (all node types)
```

---

# Part 1 — Full OSI Model Lab Validation Master Table

For each of the 7 layers: the lab that tests it, the commands used, the expected output, and the failure symptom if that layer is broken.

| OSI Layer | Lab Exercise | Commands Used | Expected Output | Failure Symptom If Layer Is Broken |
|---|---|---|---|---|
| **L1 — Physical** | All labs — link verification before config | `show interface GigabitEthernet 0/0` | `GigabitEthernet0/0 is up, line protocol is up` | `is down, line protocol is down` — cable or CML link not connected |
| **L2 — Data Link** | Lab 10 (ZBF — Ethernet frames between zones); Lab 7 (802.1X Ethernet port auth) | `show interface`, `show authentication sessions` | Interface up/up; port shows Authorized | `is up, line protocol is down` — duplex/speed mismatch; 802.1X port stuck in Unauthorized |
| **L3 — Network** | Lab 9 (multi-context routing per context); Lab 10 (ZBF inter-zone routing); Lab 11 (CoPP routing protocol traffic) | `show route`, `show ip ospf neighbor`, `show policy-map control-plane` | Routes present; OSPF neighbors Up; CoPP classes showing hits | No routes — interface not in routing process; OSPF neighbor stuck in EXSTART — MTU mismatch |
| **L4 — Transport** | Lab 11 (CoPP rate-limits TCP/UDP to CPU); Lab 10 (ZBF inspects TCP sessions) | `show policy-map control-plane`, `show policy-map type inspect zone-pair` | CoPP drops showing after flood test; ZBF showing session inspect hits | CoPP class not matching — ACL wrong; ZBF blocking legitimate sessions — policy-map too restrictive |
| **L5 — Session** | Lab 10 (ZBF stateful session tracking); Lab 14 (capstone — ASA stateful failover + ZBF) | `show policy-map type inspect zone-pair sessions` | Sessions tracked; established TCP connections visible | Sessions dropped mid-stream — inspection policy match error; stateful failover not syncing sessions |
| **L6 — Presentation** | Lab 9 (SSL for context management); Lab 13 (HTTPS API calls to ASA REST API) | `show ssl`, `curl -k https://<ASA>` | SSL responds; API returns 200 OK | SSL certificate untrusted; REST API returns 401 — wrong credentials or REST API not enabled |
| **L7 — Application** | Lab 12 (Umbrella DNS policy at application layer); Lab 13 (REST API GET/POST); Lab 14 (FTD IPS detects SQLi) | `nslookup malware.example.com`, FMC → Intrusion Events, Python `resp.status_code` | Umbrella blocks malicious domain; IPS event logged; API returns 201 Created | DNS query returns IP instead of NXDOMAIN — Umbrella not receiving queries; IPS not generating events — policy not deployed |

---

# Part 2 — Lab 9: Cisco ASA Multi-Context Mode

## Topology Description

```
[Admin Context — physical ASA management]
  |
  ├─ [Context A — Finance VLAN 10 / 192.168.10.0/24]──[Finance inside Gi0/1.10]
  |   Outside: 203.0.113.1/30 (shared physical outside on Gi0/0)
  |
  └─ [Context B — HR VLAN 20 / 192.168.20.0/24]──[HR inside Gi0/1.20]
      Outside: 203.0.113.5/30 (separate outside subinterface Gi0/0.20)
```

> **CML:** one `asav` node. Multi-context does not require two physical ASAs — it virtualizes one physical ASA into multiple independent firewalls. Each context has its own routing table, NAT, and ACL.

## Enable Multi-Context Mode

```asa
! WARNING: switching to multi-context erases the running config!
! Save your current single-context config before proceeding.

ASA# write memory                             ! save current config (before conversion)
ASA# mode multiple                            ! convert to multi-context mode
WARNING: This command will change the behavior of the device
WARNING: This command will initiate a Reboot
Proceed with change mode? [confirm]           ! press Enter
! ASA reboots and comes up in multi-context mode
! You are now in the System context (admin context)
```

## Admin Context Configuration

```asa
! Mode: system context — ASA(config)# after reboot in multi-context

! Step 1 — allocate physical interfaces to contexts
ASA(config)# interface GigabitEthernet 0/0
ASA(config-if)# no shutdown
ASA(config-if)# exit

ASA(config)# interface GigabitEthernet 0/1
ASA(config-if)# no shutdown
ASA(config-if)# exit

! Step 2 — create the admin context (manages the physical ASA)
ASA(config)# admin-context admin
ASA(config)# context admin
ASA(config-ctx)# allocate-interface GigabitEthernet 0/0  ! admin context owns Gi0/0
ASA(config-ctx)# config-url disk0:/admin.cfg             ! where the context config is stored
ASA(config-ctx)# exit

! Step 3 — create Context A (Finance)
ASA(config)# context FINANCE
ASA(config-ctx)# allocate-interface GigabitEthernet 0/1.10  ! Gi0/1 subinterface for Finance inside
ASA(config-ctx)# allocate-interface GigabitEthernet 0/0.10  ! Gi0/0 subinterface for Finance outside
ASA(config-ctx)# config-url disk0:/finance.cfg
ASA(config-ctx)# exit

! Step 4 — create Context B (HR)
ASA(config)# context HR
ASA(config-ctx)# allocate-interface GigabitEthernet 0/1.20  ! Gi0/1 subinterface for HR inside
ASA(config-ctx)# allocate-interface GigabitEthernet 0/0.20  ! Gi0/0 subinterface for HR outside
ASA(config-ctx)# config-url disk0:/hr.cfg
ASA(config-ctx)# exit
```

## Configuring the Finance Context

```asa
! Switch to Finance context
ASA# changeto context FINANCE
ASA/FINANCE(config)#

ASA/FINANCE(config)# interface GigabitEthernet 0/1.10
ASA/FINANCE(config-if)# nameif inside
ASA/FINANCE(config-if)# security-level 100
ASA/FINANCE(config-if)# ip address 192.168.10.1 255.255.255.0
ASA/FINANCE(config-if)# exit

ASA/FINANCE(config)# interface GigabitEthernet 0/0.10
ASA/FINANCE(config-if)# nameif outside
ASA/FINANCE(config-if)# security-level 0
ASA/FINANCE(config-if)# ip address 203.0.113.1 255.255.255.252
ASA/FINANCE(config-if)# exit

ASA/FINANCE(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2
ASA/FINANCE(config)# object network FINANCE-HOSTS
ASA/FINANCE(config-network-object)# subnet 192.168.10.0 255.255.255.0
ASA/FINANCE(config-network-object)# nat (inside,outside) dynamic interface
ASA/FINANCE(config-network-object)# exit
```

## Verification

```asa
! From system context — view all contexts
ASA# show context
Context Name   Class   Interfaces         URL
*admin         default GigabitEthernet0/0 disk0:/admin.cfg
 FINANCE        default GigabitEthernet0/0.10,GigabitEthernet0/1.10 disk0:/finance.cfg
 HR             default GigabitEthernet0/0.20,GigabitEthernet0/1.20 disk0:/hr.cfg

ASA# show context detail FINANCE      ! interface status and resource usage for FINANCE context

! Switch to Finance context and verify
ASA# changeto context FINANCE
ASA/FINANCE# show interface ip brief  ! interfaces in Finance context only
ASA/FINANCE# show route               ! Finance context routing table (independent from HR)
ASA/FINANCE# show conn                ! Finance context active connections

! Switch back to system context
ASA/FINANCE# changeto system
ASA#
```

---

# Part 3 — Lab 10: Zone-Based Firewall (ZBF) on IOS-XE

## Why ZBF Is Different from ASA

```
ASA approach:         Interfaces get security levels (0–100)
                      Traffic policy is implicit from level comparison + explicit ACL

ZBF (IOS-XE) approach: Interfaces are assigned to named zones
                        Zone-pairs define traffic direction
                        Policy-maps define the action (inspect / drop / pass)
                        No traffic passes between zones unless explicitly permitted
```

## Topology Description

```
[Inside LAN 192.168.1.0/24]──[Router Gi0/1]──[Router Gi0/0]──[Outside / Internet]
                              INSIDE-ZONE                OUTSIDE-ZONE

Also:
  [Management PC]──[Router Gi0/2]
                   MGMT-ZONE
  
  SELF zone: the router itself (Telnet/SSH to the router's own IPs)
```

> **CML:** one `csr1000v` node. Connect Gi0/1 to an inside `ubuntu` host, Gi0/0 to an external `iosv` router (simulates internet), Gi0/2 to a management `ubuntu` host.

## ZBF Configuration — Full Syntax

```ios
! Mode: Router(config)#

! ─────── STEP 1: Define security zones ───────
Router(config)# zone security INSIDE-ZONE
Router(config-sec-zone)# description Inside trusted network
Router(config-sec-zone)# exit

Router(config)# zone security OUTSIDE-ZONE
Router(config-sec-zone)# description Untrusted internet
Router(config-sec-zone)# exit

Router(config)# zone security MGMT-ZONE
Router(config-sec-zone)# description Management access
Router(config-sec-zone)# exit

! ─────── STEP 2: Assign interfaces to zones ───────
Router(config)# interface GigabitEthernet 0/1
Router(config-if)# zone-member security INSIDE-ZONE    ! Gi0/1 belongs to INSIDE-ZONE
Router(config-if)# exit

Router(config)# interface GigabitEthernet 0/0
Router(config-if)# zone-member security OUTSIDE-ZONE
Router(config-if)# exit

Router(config)# interface GigabitEthernet 0/2
Router(config-if)# zone-member security MGMT-ZONE
Router(config-if)# exit

! ─────── STEP 3: Class-maps (what to match) ───────

! Classify HTTP and HTTPS traffic
Router(config)# class-map type inspect match-any INSIDE-TRAFFIC
Router(config-cmap)# match protocol http
Router(config-cmap)# match protocol https
Router(config-cmap)# match protocol dns
Router(config-cmap)# match protocol icmp
Router(config-cmap)# exit

! Classify SSH for management zone
Router(config)# class-map type inspect match-any MGMT-TRAFFIC
Router(config-cmap)# match protocol ssh
Router(config-cmap)# exit

! ─────── STEP 4: Policy-maps (what action to take) ───────

! Allow inside to outside with stateful inspection
Router(config)# policy-map type inspect INSIDE-TO-OUTSIDE-PM
Router(config-pmap)# class type inspect INSIDE-TRAFFIC
Router(config-pmap-c)# inspect                         ! stateful inspect — allows return traffic
Router(config-pmap-c)# exit
Router(config-pmap)# class class-default
Router(config-pmap-c)# drop log                        ! drop and log everything not explicitly matched
Router(config-pmap-c)# exit
Router(config-pmap)# exit

! Allow management zone SSH to router (self zone)
Router(config)# policy-map type inspect MGMT-TO-SELF-PM
Router(config-pmap)# class type inspect MGMT-TRAFFIC
Router(config-pmap-c)# pass                            ! pass SSH from management zone to router
Router(config-pmap-c)# exit
Router(config-pmap)# class class-default
Router(config-pmap-c)# drop
Router(config-pmap-c)# exit
Router(config-pmap)# exit

! ─────── STEP 5: Zone-pairs (direction + attach policy) ───────

! Zone-pair: inside → outside
Router(config)# zone-pair security INSIDE-TO-OUT source INSIDE-ZONE destination OUTSIDE-ZONE
Router(config-sec-zone-pair)# service-policy type inspect INSIDE-TO-OUTSIDE-PM
Router(config-sec-zone-pair)# exit

! Zone-pair: outside → inside (should DENY all — no policy = default drop)
! No zone-pair needed for outside→inside if the default is drop (which it is)
! Only create this if you want to explicitly permit inbound traffic

! Zone-pair: management → self (allow SSH to the router itself)
Router(config)# zone-pair security MGMT-TO-SELF source MGMT-ZONE destination self
Router(config-sec-zone-pair)# service-policy type inspect MGMT-TO-SELF-PM
Router(config-sec-zone-pair)# exit

! Zone-pair: self → management (router initiates to management — OSPF, NTP, logging)
Router(config)# zone-pair security SELF-TO-MGMT source self destination MGMT-ZONE
Router(config-sec-zone-pair)# service-policy type inspect MGMT-TO-SELF-PM  ! reuse same policy
Router(config-sec-zone-pair)# exit
```

## Verification

```ios
! Verify zone assignments
Router# show zone security
zone self
  Description: System defined zone

zone INSIDE-ZONE
  Description: Inside trusted network
  Member Interfaces:
    GigabitEthernet0/1

zone OUTSIDE-ZONE
  Description: Untrusted internet
  Member Interfaces:
    GigabitEthernet0/0

! Verify zone-pair policies are attached
Router# show zone-pair security
Zone-pair name INSIDE-TO-OUT
  Source-Zone INSIDE-ZONE  Destination-Zone OUTSIDE-ZONE
  service-policy INSIDE-TO-OUTSIDE-PM

! Check inspection stats (session counts and packet counters)
Router# show policy-map type inspect zone-pair INSIDE-TO-OUT
  policy exists on zp INSIDE-TO-OUT
  Zone-pair: INSIDE-TO-OUT

  Service-policy inspect : INSIDE-TO-OUTSIDE-PM
    Class-map: INSIDE-TRAFFIC (match-any)
      Match: protocol http
        3267 packets, 2.1MB  ← HTTP traffic being inspected
      Match: protocol https
        1842 packets, 4.5MB
      Inspect
        Session creations since subsystem startup or last reset 142
        Current session counts (est/half-open/terminating) [142:0:0]

    Class-map: class-default (match-any)
      Drop (default action)
        0 packets               ← 0 drops means no unexpected traffic

! Check active sessions
Router# show policy-map type inspect zone-pair sessions
! shows all active TCP/UDP sessions being tracked by ZBF
```

---

# Part 4 — Lab 11: CoPP (Control Plane Policing) Hardening

## Why CoPP Matters

Without CoPP, an attacker on the network can flood the router's CPU with ICMP, crafted OSPF packets, or SNMP requests, making routing unstable. CoPP applies rate limits to traffic **destined for the router's CPU itself** — not forwarded traffic.

## Topology Description

```
[Attack PC]──[Router Gi0/0]──[Gi0/1]──[Legitimate Management PC]
              ^
              CPU protected by CoPP against flood from Attack PC
```

> **CML:** one `csr1000v` node. Connect two `ubuntu` nodes — one simulates an attacker, one the management PC.

## CoPP Configuration

```ios
! Mode: Router(config)#

! ─────── STEP 1: Classify control plane traffic ───────

! Classify OSPF (legitimate routing — give it headroom)
Router(config)# access-list 101 permit ospf any host 224.0.0.5   ! OSPF All-DR routers
Router(config)# access-list 101 permit ospf any host 224.0.0.6   ! OSPF All-routers
Router(config)# class-map match-all COPP-OSPF
Router(config-cmap)# match access-group 101
Router(config-cmap)# exit

! Classify BGP (legitimate routing — high priority)
Router(config)# access-list 102 permit tcp any any eq 179        ! BGP TCP port
Router(config)# access-list 102 permit tcp any eq 179 any
Router(config)# class-map match-all COPP-BGP
Router(config-cmap)# match access-group 102
Router(config-cmap)# exit

! Classify SSH management traffic
Router(config)# access-list 103 permit tcp 192.168.100.0 0.0.0.255 any eq 22
Router(config)# class-map match-all COPP-SSH
Router(config-cmap)# match access-group 103
Router(config-cmap)# exit

! Classify ICMP (legitimate but limited — ICMP flood is a real attack)
Router(config)# access-list 104 permit icmp any any
Router(config)# class-map match-all COPP-ICMP
Router(config-cmap)# match access-group 104
Router(config-cmap)# exit

! Classify SNMP (management polling — rate-limit to prevent exhaustion)
Router(config)# access-list 105 permit udp 192.168.100.0 0.0.0.255 any eq 161
Router(config)# class-map match-all COPP-SNMP
Router(config-cmap)# match access-group 105
Router(config-cmap)# exit

! Catch-all: everything else destined to CPU
Router(config)# class-map match-all COPP-DEFAULT
Router(config-cmap)# match any
Router(config-cmap)# exit

! ─────── STEP 2: Policy-map with rate-limit actions ───────
Router(config)# policy-map COPP-POLICY

Router(config-pmap)# class COPP-OSPF
Router(config-pmap-c)# police rate 10000 pps                  ! 10,000 pps for OSPF
Router(config-pmap-c)#   conform-action transmit              ! within rate: forward to CPU
Router(config-pmap-c)#   exceed-action drop                   ! over rate: drop (attacker floods OSPF)
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP-BGP
Router(config-pmap-c)# police rate 5000 pps
Router(config-pmap-c)#   conform-action transmit
Router(config-pmap-c)#   exceed-action drop
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP-SSH
Router(config-pmap-c)# police rate 100 pps                    ! 100 pps is plenty for SSH sessions
Router(config-pmap-c)#   conform-action transmit
Router(config-pmap-c)#   exceed-action drop
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP-ICMP
Router(config-pmap-c)# police rate 500 pps                    ! ICMP limited — prevents ICMP flood to CPU
Router(config-pmap-c)#   conform-action transmit
Router(config-pmap-c)#   exceed-action drop
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP-SNMP
Router(config-pmap-c)# police rate 100 pps
Router(config-pmap-c)#   conform-action transmit
Router(config-pmap-c)#   exceed-action drop
Router(config-pmap-c)# exit

Router(config-pmap)# class COPP-DEFAULT
Router(config-pmap-c)# police rate 100 pps                    ! catch-all: very low rate
Router(config-pmap-c)#   conform-action transmit
Router(config-pmap-c)#   exceed-action drop
Router(config-pmap-c)# exit
Router(config-pmap)# exit

! ─────── STEP 3: Apply to control plane ───────
Router(config)# control-plane
Router(config-cp)# service-policy input COPP-POLICY           ! apply to inbound control-plane traffic
Router(config-cp)# exit
```

## Test CoPP by Flooding

```bash
# From the Attack PC (Linux) — send ICMP flood to the router
sudo hping3 -1 --flood -c 100000 192.168.1.1
# -1 = ICMP mode, --flood = maximum rate, -c = packet count

# While flooding, watch the router:
Router# show policy-map control-plane
! Look for COPP-ICMP class: 'exceeded' counter should increment
! This confirms CoPP is protecting the CPU
```

## Verification

```ios
Router# show policy-map control-plane
Control Plane

  Service-policy input: COPP-POLICY
    Class-map: COPP-OSPF (match-all)
      5 minute offered rate 2000 bps, drop rate 0 bps   ← OSPF: no drops (within rate)
      Match: access-group 101
      police:
          rate 10000 pps
        conformed 4821 packets, 100000 bytes; actions: transmit
        exceeded 0 packets, 0 bytes; actions: drop

    Class-map: COPP-ICMP (match-all)
      5 minute offered rate 50000 bps, drop rate 48000 bps   ← ICMP flood: mostly dropped
      Match: access-group 104
      police:
          rate 500 pps
        conformed 500 packets, 50000 bytes; actions: transmit
        exceeded 99500 packets, 9950000 bytes; actions: drop   ← 99,500 packets dropped
```

---

# Part 5 — Lab 12: Cisco Umbrella + Secure Endpoint Integration

## Umbrella DNS Redirection on a Router

Umbrella intercepts DNS queries and blocks access to malicious/unwanted domains at the DNS layer — before a connection is even established. The router forwards DNS to Umbrella's resolvers instead of the ISP's.

```ios
! On IOS-XE router — redirect DNS to Umbrella resolvers

! Step 1 — Set Umbrella's IP as the DNS resolver
Router(config)# ip name-server 208.67.222.222   ! OpenDNS / Umbrella primary
Router(config)# ip name-server 208.67.220.220   ! Umbrella secondary

! Step 2 — Enable DNS server on the router (so LAN clients use the router as resolver)
Router(config)# ip dns server                   ! router acts as DNS relay

! Step 3 — DNS forwarding: forward all queries to Umbrella
Router(config)# ip domain lookup                ! ensure domain lookup is enabled
Router(config)# no ip domain lookup             ! toggle off then on resets the resolver list
Router(config)# ip domain lookup source-interface GigabitEthernet 0/0  ! use outside interface for queries

! Step 4 — DHCP option: push Umbrella resolver IP to LAN clients
Router(config)# ip dhcp pool LAN-POOL
Router(dhcp-config)# dns-server 208.67.222.222 208.67.220.220
Router(dhcp-config)# exit
```

## Umbrella Dashboard Walkthrough

```
1. Sign in: https://dashboard.umbrella.com
   (Use Cisco DevNet Umbrella trial — register at developer.cisco.com)

2. Policy → DNS Policies:
   - Default Policy: Cisco recommended blocking (malware, botnets, phishing)
   - Add a custom policy:
     Name: Lab-Block-Policy
     Block categories: Gambling, Adult Content, Peer-to-Peer
     Allow list: your corporate domains (lab.local, etc.)

3. Policy → Destination Lists:
   - Create "Block-Custom" list
   - Add: malware-test.example.com, 192.0.2.0/24
   - Attach to Lab-Block-Policy

4. Reporting → Security Overview:
   - View blocked domains, top categories, top identity (the router or network)

5. Deployments → Roaming Clients:
   - Download Secure Endpoint connector for Windows/Mac/Linux
   - Install on a test endpoint
   - Endpoint registers with Umbrella and enforces policy even off-network
```

## Verification: nslookup Test via Router

```bash
# From a LAN PC (DNS pointing to router or Umbrella directly)

# Test that a known-safe domain resolves:
nslookup cisco.com 208.67.222.222
# Should return: Address: 72.163.4.185 (or current Cisco IP)

# Test that a blocked category domain is blocked:
nslookup malware.test.eicar.com 208.67.222.222
# Umbrella returns: 146.112.61.104 (Umbrella block page IP) instead of the real IP
# This confirms Umbrella is intercepting and blocking the query

# From the router CLI:
Router# debug ip dns view                       ! watch DNS queries the router processes
Router# show hosts                              ! DNS cache on the router
```

## Secure Endpoint Connector Deployment Concept

```
Cisco Secure Endpoint (formerly AMP for Endpoints) provides:
  - File reputation: SHA-256 hash checked against cloud AMP database
  - Behavioral monitoring: process activity monitored for malware indicators
  - Device trajectory: full timeline of file/process/network activity on endpoint

Deployment steps (GUI — Secure Endpoint console):
1. Sign in: https://console.amp.cisco.com (DevNet trial available)
2. Management → Computers → Add Group: "Lab-Endpoints"
3. Management → Policies → New Policy for Windows:
   - Audit mode (no blocking) for initial deployment
   - Detection engines: Cloud Lookup, Behavioral Protection
4. Management → Download Connector:
   - Select: Windows Connector → Lab-Endpoints group
   - Install .exe on test endpoint
5. After installation: endpoint appears in Management → Computers
   - File scan and behavioral monitoring begins immediately
6. Analysis → Events:
   - View detections (if any malware is present in the lab VM — use EICAR test file)
```

---

# Part 6 — Lab 13: Security Automation with ASA REST API

## Enable REST API on ASA

```asa
! Mode: ASA(config)#

ASA(config)# rest-api agent                                   ! enable REST API agent
! In newer ASAv, the REST API is on HTTPS at port 443 or 55443
! Verify:
ASA# show rest-api agent                                       ! shows running/stopped status
! You can also upload the REST API OVA:
! ASA# rest-api image disk0:/rest-api-7.17.1.pkg              ! if separate image required
! ASA# rest-api agent                                          ! start the agent after image installed
```

## Python Script: Authenticate, GET ACL, POST New ACE

```python
#!/usr/bin/env python3
"""
ASA REST API Lab — Security Automation
Demonstrates: authenticate, read ACL config, add a new ACE, verify.

Requires: requests library (pip install requests)
Target: Cisco ASA with REST API enabled, management IP 192.168.100.1
"""

import requests
import json
import urllib3

# Suppress TLS certificate warnings for self-signed cert (lab only)
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

ASA_HOST    = "https://192.168.100.1"      # ASA management IP
USERNAME    = "admin"
PASSWORD    = "Str0ngP@ss"
ACL_NAME    = "OUTSIDE-IN"                 # the ACL we're managing

# ─────── STEP 1: Authenticate ───────
# ASA REST API uses HTTP Basic Auth — credentials sent with every request
# No session token is needed (unlike FMC)
auth = (USERNAME, PASSWORD)
base_url = f"{ASA_HOST}/api"

# Test authentication by getting device info
resp = requests.get(
    f"{base_url}/cli",                     # the /api/cli endpoint accepts raw CLI commands
    auth=auth,
    verify=False                           # skip cert verification (lab only)
)
print(f"Auth test status: {resp.status_code}")  # 200 = authenticated; 401 = wrong creds

# ─────── STEP 2: GET current ACL configuration ───────
resp = requests.get(
    f"{base_url}/access/in/{ACL_NAME}/rules",   # GET rules for the inbound ACL
    auth=auth,
    verify=False
)
print(f"\nCurrent ACL '{ACL_NAME}' rules (HTTP {resp.status_code}):")
if resp.status_code == 200:
    rules = resp.json()
    for rule in rules.get("items", []):         # 'items' contains the list of ACEs
        print(f"  Permit: {rule.get('permit')}  "
              f"Src: {rule.get('sourceAddress', {}).get('value', 'any')}  "
              f"Dst: {rule.get('destinationAddress', {}).get('value', 'any')}  "
              f"Port: {rule.get('destinationService', {}).get('value', 'any')}")

# ─────── STEP 3: POST a new ACE (allow ICMP from specific source) ───────
new_ace = {
    "permit": True,                             # True = permit; False = deny
    "sourceAddress": {
        "kind": "IPv4Network",
        "value": "10.100.0.0/24"               # source: AnyConnect VPN pool
    },
    "destinationAddress": {
        "kind": "AnyIPAddress",
        "value": "any4"
    },
    "destinationService": {
        "kind": "NetworkProtocol",
        "value": "icmp"
    },
    "remarks": ["Allow ICMP from VPN pool — added by automation"],
    "position": 1,                             # insert at top of ACL
    "isAccessRule": True,
    "interface": {
        "kind": "objectRef#Interface",
        "name": "outside"
    },
    "direction": "in"
}

resp = requests.post(
    f"{base_url}/access/in/{ACL_NAME}/rules",   # POST new ACE to this ACL
    auth=auth,
    json=new_ace,
    verify=False
)
print(f"\nPOST new ACE status: {resp.status_code}")  # 201 Created = success
if resp.status_code == 201:
    new_rule_id = resp.headers.get("Location", "").split("/")[-1]
    print(f"New ACE created with ID: {new_rule_id}")

# ─────── STEP 4: Verify the new ACE was added ───────
resp = requests.get(
    f"{base_url}/access/in/{ACL_NAME}/rules",
    auth=auth,
    verify=False
)
print(f"\nVerification — ACL '{ACL_NAME}' after addition:")
if resp.status_code == 200:
    rules = resp.json()
    print(f"  Total rules: {rules.get('rangeInfo', {}).get('total', 0)}")
    for rule in rules.get("items", []):
        print(f"  Position {rule.get('position')}: "
              f"{'PERMIT' if rule.get('permit') else 'DENY'}  "
              f"{rule.get('destinationService', {}).get('value', 'any')}")
```

## Run the Script

```bash
# In CML: open a terminal on the management Ubuntu node
# Install requests if not present
pip3 install requests

# Run the automation script
python3 asa_automation.py

# Expected output:
# Auth test status: 200
# Current ACL 'OUTSIDE-IN' rules (HTTP 200):
#   Permit: True  Src: any  Dst: 203.0.113.10  Port: 80
#   Permit: True  Src: any  Dst: 203.0.113.10  Port: 443
#   Permit: False Src: any  Dst: any            Port: ip
#
# POST new ACE status: 201
# New ACE created with ID: 3762568454
#
# Verification — ACL 'OUTSIDE-IN' after addition:
#   Total rules: 4
#   Position 1: PERMIT  icmp   ← new rule at top
#   Position 2: PERMIT  tcp(80)
#   Position 3: PERMIT  tcp(443)
#   Position 4: DENY    ip
```

---

# Part 7 — Lab 14: Full CCNP Security Network Lab Capstone

## Capstone Topology Description

```
                              ┌─────────────────────────────┐
                              │    HQ SITE                   │
                              │                              │
[Internet/WAN]──[ASA-Primary (Active) + ASA-Secondary (Standby)]
                                    |           |
                             [outside]     [dmz]──[FTD-inline]──[DMZ Server 172.16.1.10]
                                    |
                             [inside 192.168.1.0/24]
                                    |
                           [Core-Switch (ISE 802.1X)]
                           /         \
                [PC-Admin]           [PC-User]
                           \
                        [ISE 192.168.100.10]

[Branch1 ASA Gi0/0 203.0.113.5]──┐
                                    ├── IKEv2 IPsec to HQ ASA
[Branch2 (IOS-XE DMVPN Spoke)]───┘

HQ also has:
  DMVPN Hub (IOS-XE R1) for DMVPN connections to Branch2
  AnyConnect on HQ ASA (outside, 203.0.113.1) for remote users
```

## Capstone Component Checklist — Build in This Order

### Phase 1 — Foundation (OSI L1–L3)

```
[ ] 1. CML topology built: all nodes created, links connected
[ ] 2. All interfaces up/up (show interface ip brief on each node)
[ ] 3. ASA-Primary interfaces configured: inside/dmz/outside/management
[ ] 4. ASA-Primary default route: route outside 0.0.0.0 0.0.0.0 <ISP GW>
[ ] 5. Inside PC can ping ASA inside IP (192.168.1.1)
[ ] 6. ASA inside can ping ISP (203.0.113.2)
```

### Phase 2 — ASA HA (OSI L3–L7)

```
[ ] 7. ASA failover configured (Primary + Secondary)
[ ] 8. show failover → "Standby Ready" on secondary
[ ] 9. Test failover: 'no failover active' on primary → secondary becomes active
[ ] 10. show conn on new active → existing sessions preserved
```

### Phase 3 — NAT and ACLs (OSI L3/L4)

```
[ ] 11. PAT for inside hosts configured (object network INSIDE-HOSTS + nat dynamic interface)
[ ] 12. Static NAT for DMZ server (203.0.113.10 → 172.16.1.10)
[ ] 13. ACL OUTSIDE-IN: permit tcp any host 203.0.113.10 eq 80/443
[ ] 14. Inside PC pings 8.8.8.8 through PAT (show xlate confirms translation)
[ ] 15. External PC reaches DMZ server port 80 (show conn shows TCP established)
```

### Phase 4 — IKEv2 IPsec to Branch ASA (OSI L3/L4)

```
[ ] 16. Branch1 ASA configured: IKEv2 proposal/policy/keyring/profile matching HQ
[ ] 17. show crypto ikev2 sa on HQ → UP-ACTIVE with Branch1 peer
[ ] 18. show crypto ipsec sa on HQ → pkts encaps/decaps incrementing
[ ] 19. HQ inside PC pings Branch1 inside PC through VPN
```

### Phase 5 — DMVPN Hub (OSI L2/L3)

```
[ ] 20. DMVPN Hub (R1) Tunnel0 configured: mGRE, NHRP network-id 100, IPsec profile
[ ] 21. Branch2 (Spoke) registered: show dmvpn on hub shows Branch2 as Dynamic
[ ] 22. EIGRP neighbor from Branch2 shown in: show ip eigrp neighbors on R1
[ ] 23. Branch2 LAN reachable from HQ: ping from R1 to 10.2.0.1
```

### Phase 6 — AnyConnect (OSI L4–L7)

```
[ ] 24. Self-signed cert enrolled on HQ ASA
[ ] 25. webvpn enable outside, AnyConnect image in disk0
[ ] 26. Tunnel-group and group-policy configured, VPN pool 10.100.0.0/24
[ ] 27. AnyConnect client connects from "internet" PC: show vpn-sessiondb anyconnect
[ ] 28. VPN client pings inside PC (192.168.1.x) through VPN tunnel
```

### Phase 7 — ISE 802.1X (OSI L2)

```
[ ] 29. ISE reachable from Core-Switch: ping 192.168.100.10 from switch
[ ] 30. test aaa group radius on switch → authentication succeeds
[ ] 31. dot1x system-auth-control enabled on switch
[ ] 32. Fa0/1 configured: dot1x pae authenticator, authentication port-control auto
[ ] 33. PC-User connects, 802.1X runs: show authentication sessions shows Authorized
[ ] 34. Dynamic VLAN assignment: PC-User lands in VLAN 10 (DATA) per ISE policy
```

### Phase 8 — FTD Inline in DMZ (OSI L3–L7)

```
[ ] 35. FTD registered to FMC: show managers on FTD → Completed
[ ] 36. FTD interfaces assigned to zones in FMC
[ ] 37. Access control policy deployed with Allow rule + Intrusion Policy
[ ] 38. HTTP traffic from outside to DMZ server passes through FTD: FMC → Connection Events shows entry
[ ] 39. EICAR test file download blocked by File Policy: FMC → Security Intelligence events
```

### Phase 9 — CoPP on All Routers (OSI L3/L4)

```
[ ] 40. CoPP policy applied to R1 (DMVPN hub) control-plane
[ ] 41. ICMP flood test from inside PC to R1: show policy-map control-plane shows drops in COPP-ICMP
[ ] 42. OSPF and BGP classes show no drops (legitimate routing unaffected)
```

## End-to-End Verification Checklist

| Component | Verification Command | Expected Output |
|---|---|---|
| ASA HA | `show failover` | Primary Active, Secondary Standby Ready |
| NAT/PAT | `show xlate` | Translation entries for inside hosts |
| Inbound ACL | `show access-list OUTSIDE-IN` | Hit counts incrementing on permit rules |
| MPF inspection | `show service-policy global` | Packet counts on inspect classes |
| IKEv2 Phase 1 | `show crypto ikev2 sa` | UP-ACTIVE with Branch1 peer |
| IPsec Phase 2 | `show crypto ipsec sa` | pkts encaps/decaps > 0 |
| DMVPN | `show dmvpn` | Branch2 shown as Dynamic, Up |
| EIGRP over DMVPN | `show ip eigrp neighbors` | Branch2 as EIGRP neighbor on Tunnel0 |
| AnyConnect | `show vpn-sessiondb anyconnect` | Active session with assigned IP |
| 802.1X | `show authentication sessions` | PC-User: Authorized, VLAN 10 |
| FTD/FMC | FMC → Connection Events | Traffic visible; intrusion events if attack simulated |
| CoPP | `show policy-map control-plane` | COPP-ICMP drops after flood test |

---

# Part 8 — Numbered Logical Order: End-to-End Security Lab Build

This sequence builds the capstone topology from scratch in dependency order.

---

## Step 0 — CML Topology Creation (OSI: Pre-L1)

```
In CML UI:
  1. Create a new lab: "CCNP-Security-Capstone"
  2. Add nodes: 2x asav, 1x csr1000v (DMVPN hub), 1x iosv (Branch2 spoke),
                1x ftdv, 1x fmcv, 1x ise, 1x iosv (access switch), 4x ubuntu
  3. Connect links as per topology diagram
  4. Start all nodes (allow 5–10 minutes for ASAv and ISEv to boot)
```

**Why before anything:** no configuration is possible until nodes are running and console is accessible.

---

## Step 1 — ASA-Primary Baseline (OSI: L1–L3)

```asa
ASA-Primary(config)# hostname ASA-HQ-Primary
ASA-Primary(config)# domain-name lab.local
! Configure interfaces: inside/outside/dmz/management (see Lab 1 for full config)
! Verify: show interface ip brief → all up/up
```

**Why before HA:** failover sync fails if the primary has no config to sync.

---

## Step 2 — ASA HA Failover (OSI: L3–L7)

```asa
! Configure failover on primary, then secondary (see Lab 3 for full config)
! Verify: show failover → Standby Ready
```

**Why before NAT:** HA must be functioning before testing any traffic policy, so that failover does not disrupt ongoing tests.

---

## Step 3 — NAT, ACLs, and MPF (OSI: L3–L7)

```asa
! Configure PAT, static NAT, ACLs, MPF (see Lab 1 and Lab 2 for full config)
! Verify: inside PC pings internet, outside PC reaches DMZ server on port 80
```

**Why before VPN:** VPN requires NAT exemption. You must have NAT configured to know which flows need exemption rules.

---

## Step 4 — IKEv2 IPsec to Branch1 ASA (OSI: L3/L4)

```asa
! Configure IKEv2 on both HQ and Branch1 ASAs (see Lab 4 for full config)
! Verify: show crypto ikev2 sa → UP-ACTIVE
```

**Why after NAT:** NAT exemption for VPN traffic must be configured after NAT is in place. Configuring IKEv2 before NAT is set up means the exemption rule references undefined objects.

---

## Step 5 — DMVPN Hub and Spokes (OSI: L2/L3)

```ios
! Configure DMVPN on R1 (hub) and Branch2 (spoke) (see Lab 6 for full config)
! Verify: show dmvpn → all spokes Dynamic/Up; show ip eigrp neighbors → Branch2 present
```

**Why after underlay routing:** underlay (physical IP reachability) must exist before DMVPN tunnels can register.

---

## Step 6 — AnyConnect SSL VPN (OSI: L4–L7)

```asa
! Configure AnyConnect on HQ ASA (see Lab 5 for full config)
! Verify: AnyConnect client connects, show vpn-sessiondb anyconnect shows session
```

**Why after basic connectivity:** AnyConnect connects to the ASA's outside IP. Outside IP must be reachable and NAT exemption for VPN pool must be in place (from Step 3).

---

## Step 7 — ISE 802.1X (OSI: L2)

```ios
! Configure ISE Network Device and policy, then configure switch (see Lab 7)
! Verify: show authentication sessions → authorized
```

**Why after IP connectivity:** ISE RADIUS communication uses IP. If the switch cannot reach ISE at Layer 3, 802.1X cannot authenticate any user.

---

## Step 8 — FTD Registration and Policy (OSI: L3–L7)

```
! Complete FTD initial setup, register to FMC, deploy access control policy (see Lab 8)
! Verify: FMC → Connection Events → traffic visible
```

**Why after everything else:** FTD sits inline in the DMZ. If it goes into bypass mode (due to misconfiguration) during earlier tests, it passes all traffic anyway. Add FTD last so earlier tests are not affected by an incomplete FTD policy.

---

## Step 9 — CoPP on All Routers (OSI: L3/L4)

```ios
! Apply CoPP to R1 and any other IOS-XE routers (see Lab 11)
! Verify: flood test shows drops in COPP-ICMP, routing classes unaffected
```

**Why last:** CoPP controls traffic to the router CPU. If applied too early during lab build, rate limits on SSH or OSPF can break your management access or routing adjacencies. Apply and tune CoPP after all routing and management is verified working.

---

# Part 9 — CML Topology File Description (Capstone)

To recreate this capstone in CML, use the following node and link description:

```yaml
# CML YAML topology description — import via CML UI (File → Import)
# This is a description; actual YAML import format may vary by CML version

nodes:
  - id: asav-primary
    type: asav
    label: ASA-HQ-Primary
    interfaces: [Gi0/0 outside, Gi0/1 inside, Gi0/2 dmz, Gi0/3 management, Gi0/4 failover, Gi0/5 stateful]

  - id: asav-secondary
    type: asav
    label: ASA-HQ-Secondary
    interfaces: [Gi0/0 outside, Gi0/1 inside, Gi0/2 dmz, Gi0/3 management, Gi0/4 failover, Gi0/5 stateful]

  - id: asav-branch1
    type: asav
    label: ASA-Branch1
    interfaces: [Gi0/0 outside, Gi0/1 inside]

  - id: csr1
    type: csr1000v
    label: DMVPN-Hub-R1
    interfaces: [Gi0/0 outside, Gi0/1 inside-LAN]

  - id: iosv-branch2
    type: iosv
    label: Branch2-Spoke
    interfaces: [Gi0/0 outside, Gi0/1 LAN]

  - id: ftdv
    type: ftdv
    label: FTD-DMZ
    interfaces: [Gi1/1 outside-inline, Gi1/2 inside-inline, management0]

  - id: fmcv
    type: fmcv
    label: FMC
    interfaces: [management0]

  - id: ise
    type: ise
    label: ISE-Policy-Node
    interfaces: [management]

  - id: iosv-switch
    type: iosv
    label: Core-Access-Switch
    interfaces: [Fa0/0 uplink, Fa0/1 PC-User, Fa0/2 PC-Admin]

  - id: ubuntu-mgmt
    type: ubuntu
    label: Management-PC
    interfaces: [eth0]

  - id: ubuntu-inside
    type: ubuntu
    label: Inside-PC
    interfaces: [eth0]

  - id: ubuntu-dmz
    type: ubuntu
    label: DMZ-Server
    interfaces: [eth0]

management_network:
  subnet: 192.168.100.0/24
  nodes:
    - ASA-HQ-Primary: 192.168.100.1
    - FMC: 192.168.100.20
    - FTD-DMZ: 192.168.100.30
    - ISE: 192.168.100.10
    - Management-PC: 192.168.100.100

links:
  - ASA-HQ-Primary Gi0/0  ↔  ASA-Branch1 Gi0/0 (via shared external segment)
  - ASA-HQ-Primary Gi0/0  ↔  DMVPN-Hub-R1 Gi0/0 (same external segment)
  - ASA-HQ-Primary Gi0/1  ↔  Core-Access-Switch Fa0/0
  - ASA-HQ-Primary Gi0/2  ↔  FTD-DMZ Gi1/1
  - FTD-DMZ Gi1/2         ↔  DMZ-Server eth0
  - ASA-HQ-Primary Gi0/4  ↔  ASA-HQ-Secondary Gi0/4  (failover link)
  - ASA-HQ-Primary Gi0/5  ↔  ASA-HQ-Secondary Gi0/5  (stateful link)
  - Core-Access-Switch Fa0/1 ↔ Inside-PC eth0
  - Core-Access-Switch Fa0/2 ↔ Management-PC eth0
  - DMVPN-Hub-R1 Gi0/0  ↔  Branch2-Spoke Gi0/0 (same external segment)
```

---

# Part 10 — Exam Simulation Tips

## Common CCNP Security Lab Exam Scenarios

| Scenario | What Verifiers Look For | Time Estimate |
|---|---|---|
| ASA interface + NAT from scratch | Nameif, security-level, PAT, static NAT, default route — all in correct order | 15 min |
| IKEv2 site-to-site VPN between two ASAs | Phase 1 UP-ACTIVE, Phase 2 pkts encaps > 0, end-to-end ping works | 20 min |
| AnyConnect SSL VPN | Client connects, assigned IP, pings inside resource | 15 min |
| DMVPN Phase 2 | NHRP registration, EIGRP neighbors, spoke-to-spoke ping works | 20 min |
| ISE 802.1X | Port authorized, correct VLAN assigned | 15 min |
| FTD policy via FMC | Rule deployed, connection events appear in FMC | 20 min |

## What Verifiers Look for

```
1. Correct show command output — not just "it looks like it's working" but specific fields:
   - show crypto ikev2 sa → UP-ACTIVE (not NEGOTIATING or READY)
   - show authentication sessions → Authorized (not Unauthorized or Failed)
   - show dmvpn → Dynamic/Up (not Attempting or Down)

2. No debug output left running — always turn off debugs before finishing:
   Router# undebug all   or   Router# no debug all

3. Config saved — always write memory before declaring a task complete

4. Verification is part of the score — running the right verification commands matters as much as the config
```

## Time Management

```
Lab exam time management discipline:
  1. Read ALL tasks before starting — identify dependencies
  2. Build in dependency order (L1 → L7, underlay → overlay)
  3. Use show commands immediately after each major config — catch mistakes early
  4. If a task is blocked (missing prerequisite), skip it and return — do not spend > 5 min stuck
  5. Leave 15 minutes at the end to verify all running configs are saved (write memory on all nodes)
```

---

# Part 11 — Series Summary and Path Forward

## This Lab Series

| File | Scope | Key Labs |
|---|---|---|
| `basic-ccnp-security-lab.md` | ASA fundamentals, hands-on | Labs 1–3: Baseline, DMZ, HA |
| `advanced-ccnp-security-lab.md` | VPN, 802.1X, FTD | Labs 4–8: IKEv2, AnyConnect, DMVPN, ISE, FTD |
| `top-level-ccnp-security-lab.md` | Advanced, automation, capstone | Labs 9–14: Multi-context, ZBF, CoPP, Umbrella, automation, capstone |

## Companion Theory Series (read alongside labs)

| File | Scope |
|---|---|
| `/home/hakara/Documents/ccna/CCNP Security/basic-ccnp-security.md` | Threat landscape, ASA architecture, MPF, OSI security table |
| `/home/hakara/Documents/ccna/CCNP Security/advanced-ccnp-security.md` | IKEv2 deep-dive, DMVPN, FlexVPN, ISE, SSL inspection |
| `/home/hakara/Documents/ccna/CCNP Security/top-level-ccnp-security.md` | HA, cloud, Zero Trust, automation, compliance |

## Path to CCIE Security

CCIE Security builds on every topic in this series. The lab exam adds:

- **Multi-vendor** — integration with non-Cisco firewalls, identity providers
- **Complex topology** — 15+ nodes, overlapping address spaces, full BGP routing
- **Full automation** — Python, Ansible, NSO-level orchestration
- **All CCNP topics at greater depth** — multi-context clustering, TrustSec SGT tagging, pxGrid, SecureX integration
- **Troubleshooting under time pressure** — given a broken topology, find and fix within the lab window

The discipline built in these labs — OSI-layer-first troubleshooting, dependency-ordered deployment, verification at each step — is the core skill CCIE examiners test, applied to larger and more complex topologies.

---

## Golden Rules for Top-Level Security Labs

> **1. Complexity scales with discipline.** A 14-node capstone topology behaves exactly like a 2-node lab — it just has more components. Apply the same L1→L7 troubleshooting order. Each component is independently verifiable before the next is added.

> **2. Automate what you repeat.** CoPP, ACLs, and NAT rules applied across dozens of devices should be automated with Python or Ansible. Lab 13 shows the pattern — the REST API calls for ASA are the same pattern used for FMC, ISE, and IOS-XE RESTCONF.

> **3. Test failover, not just setup.** An HA pair that has never failed over has not been tested. Force failover in the lab and verify sessions survive before claiming HA is working.

> **4. Write memory on every node before declaring done.** CML nodes can lose configs on reload. `write memory` (or `copy run start`) on each node is part of the completion checklist.

> **5. Capture lab evidence.** Screenshot `show` command output for each lab component before marking it complete. These become your personal reference for the exam.

---

## Cross-References

- **Previous lab files:** `basic-ccnp-security-lab.md` and `advanced-ccnp-security-lab.md`
- **Theory series:** `/home/hakara/Documents/ccna/CCNP Security/` (all three theory docs)
- **CCNA foundation:** `cisco-network-packet-tracer/top-level-security.md`
- **Attacker perspective:** `kali-logical-order/Metasploit-logial-order.md` and `aircrack-ng-logical-order.md`
