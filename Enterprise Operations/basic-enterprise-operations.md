# Basic Enterprise Operations — Foundational Study Guide (Logical Order)

> **Series:** Enterprise Operations Study Path — Level 1 of 3
>
> **Prerequisites:** Solid grounding in IOS CLI modes, IP addressing, routing basics, and device
> security fundamentals. See `cisco-network-packet-tracer/basic-device-security-day4.md` for the
> CLI mode ladder and three-question checklist used throughout this file.
>
> **Continuation:** `advanced-enterprise-operations.md` — DNA Center SWIM, SD-WAN Day 2 ops,
> IP SLA, EEM automation, Flexible NetFlow, and HA verification. Everything here is the assumed
> baseline for that document.
>
> **Top level:** `top-level-enterprise-operations.md` — DNA Center REST API, AIOps, Crosswork,
> disaster recovery, and the lifecycle management capstone.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important operations lesson:

Before configuring any monitoring feature, always ask yourself:

1. Is the prerequisite reachability in place? (NTP, routing, DNS)
2. What OSI layer does this tool observe?
3. Where does the data go, and how will I verify it arrived?

---

## Where This File Sits in the Study Path

```
basic-device-security-day4.md          → CLI, SSH, AAA, baseline IOS hardening
advanced_basic_device_security.md      → port security, L2 guards, NTP/syslog hardening
  ↓
basic-enterprise-operations.md         ← YOU ARE HERE
  ↓
advanced-enterprise-operations.md      → DNA Center advanced, SD-WAN Day 2, IP SLA, EEM
  ↓
top-level-enterprise-operations.md     → REST APIs, AIOps, ThousandEyes, lifecycle management
```

---

## Overview — What Enterprise Operations Means

Enterprise operations is the ongoing discipline of keeping a production network healthy, visible,
and change-safe after it is built. It has three distinct concerns:

**1. Visibility** — knowing what the network is doing at every moment. Monitoring tools (SNMP,
syslog, NetFlow) make the invisible traffic, errors, and state changes observable.

**2. Change safety** — making configuration changes without causing outages. ITIL-aligned change
management (pre-checks, maintenance windows, rollback plans) structures this.

**3. Automation** — reducing the toil of manual tasks. Cisco DNA Center embeds this directly
into the management platform, translating business intent into device configuration.

This file teaches the foundational layer: standing up a NOC monitoring stack, understanding the
protocols involved, and operating Cisco DNA Center at the inventory and hierarchy level.

---

## Part 1 — The Network Operations Center (NOC)

### Section 1A — NOC Roles and Responsibilities

A NOC is the team (and the room or virtual equivalent) responsible for 24/7 monitoring and
first-response to network events. The roles are hierarchical:

| Tier | Title | Responsibility |
|---|---|---|
| Tier 1 | NOC Analyst | Monitor dashboards, acknowledge alerts, log incidents, escalate |
| Tier 2 | Network Engineer | Diagnose root cause, implement fixes, coordinate change windows |
| Tier 3 | Senior/Principal Engineer | Complex root cause, vendor escalation, architecture recommendations |
| Management | NOC Manager / Service Delivery | SLA tracking, process improvement, vendor relationships |

**Key NOC tools:**

| Category | Purpose | Examples |
|---|---|---|
| Network Management System (NMS) | Central polling, inventory, alerts | Cisco DNA Center, SolarWinds, PRTG |
| Syslog Server | Collect and store log messages from all devices | Graylog, Splunk, syslog-ng |
| NetFlow Collector/Analyzer | Traffic flow accounting | Cisco Stealthwatch, ntopng, nfdump |
| Ticketing System | Track incidents and changes | ServiceNow, Jira Service Management |
| Configuration Management DB (CMDB) | Authoritative record of device inventory | ServiceNow CMDB |

---

### Section 1B — ITIL Concepts Applied to Networking

ITIL (IT Infrastructure Library) provides a process framework for IT service management. Three
processes appear directly in every network operations environment:

**Incident Management** — restore service as quickly as possible.
```
Trigger: alert fires (interface down, CPU > 90%, BGP peer lost)
Response: acknowledge → diagnose → restore service → document
Goal: minimize MTTR (Mean Time to Restore)
```

**Problem Management** — find and fix the underlying root cause so the incident does not recur.
```
Trigger: same incident happens repeatedly, or post-incident review flags a risk
Response: root-cause analysis → permanent fix → known-error record
Goal: reduce incident frequency
```

**Change Management** — make changes without causing new incidents.
```
Trigger: planned work (software upgrade, topology change, new device)
Process: change request → risk/impact assessment → approval → scheduled maintenance window
         → pre-change verification → change execution → post-change verification → close
Goal: change with zero unplanned impact
```

> **OSI Layer relevance:** Incident management operates at all 7 layers simultaneously (a downed
> interface is L1; a BGP peer loss is L3; an application timeout is L7). The ITIL framework
> itself is layer-independent — the engineer applies it at whatever layer the event lives on.

---

## Part 2 — Cisco DNA Center Fundamentals

### Section 2A — What Intent-Based Networking (IBN) Means

Traditional network management: an engineer figures out every device-level command needed to
implement a business policy, then configures each device individually. If the business policy
changes, the engineer reconfigures every device again.

Intent-Based Networking reverses this: the engineer expresses the desired outcome (the
*intent*), and the system translates that into device-specific configuration automatically.
DNA Center is Cisco's IBN platform. The business intent is captured in DNA Center; the platform
generates and deploys the IOS configuration.

```
Business intent (expressed in DNA Center UI):
  "Sales VLAN can reach the internet but not the Finance VLAN"
       ↓
DNA Center translates to:
  VLAN config on switches
  ACLs on distribution layer
  Policy on firewalls
       ↓
Devices receive configuration automatically via southbound APIs
```

---

### Section 2B — DNA Center Architecture

```
                        ┌──────────────────────────────────┐
                        │       DNA Center Appliance       │
                        │  (Cisco UCS / DN2-HW-APL)        │
                        │                                  │
  External apps ──────► │  Northbound REST API             │
  (Python/ITSM)         │  (HTTPS port 443)                │
                        │                                  │
                        │  IBN Engine / Assurance          │
                        │  (MAGLEV microservices)          │
                        │                                  │
                        │  Southbound Protocols:           │
  Network devices ◄───► │  - NETCONF/YANG (IOS-XE 16.9+)  │
                        │  - SSH + CLI (legacy)            │
                        │  - SNMP (read inventory)         │
                        │  - Cisco PnP (zero-touch)        │
                        └──────────────────────────────────┘
```

**Key architectural components:**

| Component | Purpose |
|---|---|
| Cluster Appliance | Physical/virtual compute running DNA Center (1 or 3-node HA cluster) |
| Northbound REST API | Programmatic interface for external automation and integration |
| NETCONF/YANG | The preferred southbound channel for IOS-XE devices (structured, model-driven) |
| Cisco PnP | Zero-touch provisioning for new devices (day 0) |
| Assurance | Telemetry-driven correlation of client, device, and application health |

> **OSI Layer callout:** DNA Center's southbound protocols operate at multiple layers
> simultaneously. NETCONF rides TCP (L4). PnP uses DHCP option 43 (L3) to locate the DNA Center
> server. The Assurance engine correlates telemetry from L2 (VLAN/MAC) through L7 (application
> response time) in a single dashboard.

---

### Section 2C — Discovery and Inventory

Before DNA Center can manage a device, it must discover and onboard it. Discovery uses one of
two methods:

| Method | How it works | When to use |
|---|---|---|
| CDP-based discovery | DNA Center sends a seed IP; discovers neighbours via CDP | Well-structured topology with CDP enabled |
| IP range discovery | DNA Center scans an IP range using SNMP and SSH | Mixed environments, CDP not universal |

**What DNA Center collects during discovery:**

- Device hostname, platform, serial number, software version
- Interface inventory (all physical and logical interfaces)
- Neighbor topology (CDP/LLDP)
- IP address inventory
- Running configuration (via SSH or NETCONF)

**Discovery prerequisite checklist:**

```
[ ] DNA Center has IP reachability to every seed/range device
[ ] SNMP community string or SNMPv3 credentials configured on devices
[ ] SSH enabled on devices (see basic-device-security-day4.md Part 7)
[ ] Credentials (SSH username/password or key) entered in DNA Center
[ ] NTP synchronized (clocks within 5 minutes — discovery timestamps rely on this)
```

---

### Section 2D — Network Hierarchy

DNA Center organizes managed devices in a geographic hierarchy. This is not cosmetic: the
hierarchy drives location-based policy, floor maps for wireless, and where site-wide templates
apply.

```
Global
  └── Area (region or country: "North America", "APAC")
       └── Building (physical building: "HQ Building A")
            └── Floor (floor plan: "Floor 3")
                 └── Devices (switches, routers, APs assigned to this floor)
```

**Why hierarchy matters for operations:**

- Templates and policies are assigned at any level and inherited downward.
- A "Building" outage shows all affected devices in a single click.
- Wireless floor maps (heatmaps, AP placement) require the Building/Floor structure.
- DNA Center Assurance health scores are aggregated per site level.

---

## Part 3 — The 7-Layer OSI Model in Enterprise Operations

Every monitoring and operations tool addresses specific OSI layers. Understanding which tool
watches which layer is the foundation of systematic troubleshooting.

### Section 3A — OSI Layers and Their Operational Tools

| OSI Layer | Layer Name | What fails here | Monitoring tool | Key command / indicator |
|---|---|---|---|---|
| **L1** | Physical | Bad cable, optic, transceiver, power; interface down | Physical alarms, `show interfaces` | `Input errors`, `CRC`, `runts`, `giants` |
| **L2** | Data Link | MAC table overflow, STP topology change, duplex mismatch | MAC table, SNMP, STP events | `show mac address-table`, `show spanning-tree` |
| **L3** | Network | Routing table incorrect, prefix missing, OSPF/BGP issue | NMS routing table poll, BGP syslog | `show ip route`, `show ip ospf neighbor` |
| **L4** | Transport | TCP retransmits, port unreachable, ACL blocking | NetFlow/IPFIX, ACL hit counters | `show ip flow cache`, `show ip access-lists` |
| **L5** | Session | Session establishment failures, auth issues | Application logs, AAA syslog | `show aaa sessions`, application logs |
| **L6** | Presentation | TLS cert errors, encoding mismatch | App health probe, certificate monitor | Browser/client error, `openssl s_client` |
| **L7** | Application | App response slow, DNS failure, HTTP 5xx | DNA Center App Experience, ThousandEyes | App response time dashboards, synthetic tests |

> **Practical rule:** when an alert fires, identify its OSI layer first. A `show interfaces`
> CRC error tells you L1/L2. A `show ip route` missing prefix tells you L3. Work the layers
> in order (L1 → L7) before jumping to complex explanations — most real-world outages are
> single-layer failures.

---

### Section 3B — Layer-Specific Monitoring Tool Map

```
L1 ── Physical alarms ── Transceiver DOM ── show interfaces (input/output errors, CRC)
L2 ── SNMP MAC table polls ── STP topology change traps ── RMON
L3 ── Routing protocol syslog ── SNMP routing table polls ── show ip route
L4 ── NetFlow/IPFIX ── TCP analysis ── show ip flow cache
L5 ── AAA syslog ── show aaa sessions
L6 ── Certificate monitoring ── TLS inspection logs
L7 ── DNA Center App Experience ── ThousandEyes ── synthetic HTTP probes
```

---

## Part 4 — Network Monitoring Fundamentals

### Section 4A — SNMP: The Polling Engine

SNMP (Simple Network Management Protocol) lets a management station (the NMS) pull statistics
from managed devices (agents) and receive asynchronous alerts (traps/informs).

**SNMP versions comparison:**

| Attribute | SNMPv2c | SNMPv3 |
|---|---|---|
| Security model | Community string (clear text) | USM: username + auth + privacy |
| Authentication | None — community string is a password in plain text | HMAC-MD5 or HMAC-SHA |
| Encryption | None | DES or AES-128 |
| Message integrity | None | HMAC digest |
| Trap support | Traps (no acknowledgement) | Traps + Informs (acknowledged) |
| CCNA exam recommendation | Know the config; use v3 in production | Preferred for all production use |
| Packet Tracer support | Full | Partial (auth/priv may not fully work in PT) |

**MIB (Management Information Base):** a hierarchical database of objects a device exposes via
SNMP. Each object has an OID (Object Identifier). Example OIDs the exam references:

| OID description | Example |
|---|---|
| System uptime | `1.3.6.1.2.1.1.3.0` |
| Interface description | `1.3.6.1.2.1.2.2.1.2.<ifIndex>` |
| Interface in-octets | `1.3.6.1.2.1.2.2.1.10.<ifIndex>` |
| Interface operational status | `1.3.6.1.2.1.2.2.1.8.<ifIndex>` |

---

### Section 4B — SNMP Configuration on IOS

**SNMPv2c (read-only community, with trap destination):**

```
R1# configure terminal

R1(config)# snmp-server community Publ!cR0 ro
!                                  ^^^^^^^^ community string — treat as a password
!                                             ^^ ro = read-only (NMS can poll, not write)

R1(config)# snmp-server community Pr!vat3W rw
!                                           ^^ rw = read-write (NMS can also set OIDs)
!            Use read-only for monitoring; read-write only when NMS needs config access

R1(config)# snmp-server location "HQ Building A - Floor 3 - Rack 7"
!           Human-readable location string stored in sysObjectID — appears in NMS inventory

R1(config)# snmp-server contact noc@company.com
!           Contact info stored in MIB; displayed in NMS device details

R1(config)# snmp-server host 10.10.0.100 version 2c Publ!cR0
!                             ^^^^^^^^^^^ the syslog/NMS server IP
!                                                    ^^^^^^^^^ send v2c traps with this community

R1(config)# snmp-server enable traps
!           Enable all trap types — refine with 'snmp-server enable traps <type>' in production
```

**SNMPv3 (authentication + privacy):**

```
R1(config)# snmp-server group NOC-GROUP v3 priv
!                                           ^^^^ security level: priv = authenticated + encrypted
!           auth = authenticated only; noauth = neither (effectively v2c)

R1(config)# snmp-server user noc-user NOC-GROUP v3 auth sha Auth@Pass priv aes 128 Priv@Pass
!                            ^^^^^^^^ username
!                                     ^^^^^^^^^ group defined above
!                                               ^^ SNMPv3
!                                                      ^^^ HMAC-SHA authentication
!                                                           ^^^^^^^^^ auth passphrase
!                                                                    ^^^ AES-128 encryption
!                                                                             ^^^^^^^^^ privacy passphrase
```

---

### Section 4C — Syslog: Logging Everything

Syslog is a standard protocol for forwarding log messages from network devices to a centralized
log server. Every IOS event — interface state change, authentication failure, ACL hit, OSPF
neighbor change — can generate a syslog message.

**Syslog severity levels (CCNA must-memorize):**

| Severity | Level | Keyword | Meaning | Example |
|---|---|---|---|---|
| 0 | Emergency | emerg | System unusable | Device crash / OS panic |
| 1 | Alert | alert | Immediate action required | Temperature critical |
| 2 | Critical | crit | Critical condition | Interface hardware failure |
| 3 | Error | err | Error condition | Interface line protocol down |
| 4 | Warning | warning | Warning condition | Config change, low memory |
| 5 | Notification | notice | Normal but significant | Interface up, neighbor formed |
| 6 | Informational | info | Informational messages | OSPF SPF run, ACL permit |
| 7 | Debugging | debug | Debug-level output | Per-packet trace (never on production) |

> **Memory trick:** "Every Awful Condition Eventually Warrants Nasty Debugging"
> (Emergency, Alert, Critical, Error, Warning, Notice, Debug → 0 through 7)

**Local vs remote syslog:**

| Attribute | Local (buffer) | Remote (syslog server) |
|---|---|---|
| Storage | RAM buffer (lost on reload) | Persistent disk on server |
| Capacity | Small (default 4096 bytes, up to 1MB) | Effectively unlimited |
| Searchable | Only via CLI | Full-text search, alerting, dashboards |
| Correlation | Single device | Aggregate across all devices |
| Use | Immediate troubleshooting | Long-term audit and analysis |

**Syslog IOS configuration:**

```
R1(config)# logging buffered 51200 informational
!                             ^^^^^ local buffer size in bytes
!                                    ^^^^^^^^^^^^^ minimum severity stored locally (6 = info and above)

R1(config)# logging host 10.10.0.100
!                         ^^^^^^^^^^^ the remote syslog server IP

R1(config)# logging trap informational
!                      ^^^^^^^^^^^^^ severity threshold for messages sent to the syslog server

R1(config)# logging source-interface loopback 0
!           ensure syslog packets carry the loopback IP, not the egress-interface IP
!           critical for multi-interface routers: the NMS always sees the same source address

R1(config)# service timestamps log datetime msec
!           add a human-readable timestamp to every log entry
!           REQUIRES NTP to be working — otherwise timestamps are meaningless (Step 1 in Part 6)
```

---

### Section 4D — NetFlow and IPFIX: Who Is Talking to Whom

SNMP answers "how much traffic?" NetFlow answers "who is sending what to whom, on which port,
how often?" NetFlow exports flow records (summaries of conversations) to a collector for
analysis.

**What is a flow?** A flow is a unidirectional sequence of packets sharing five values:
source IP, destination IP, source port, destination port, IP protocol. These are the "five
tuple" that identify a conversation.

**NetFlow components:**

| Component | Role | IOS implementation |
|---|---|---|
| Flow cache | Per-interface table of active flows on the device | Maintained by IOS automatically once configured |
| Flow exporter | Sends UDP datagrams of expired flows to the collector | Configured with `ip flow-export` commands |
| Flow collector | Receives and stores exported flow records | External server (nfdump, ntopng, Stealthwatch) |
| Flow analyzer | Queries the collector to produce reports | Same server or separate (Stealthwatch Management Console) |

**Traditional NetFlow IOS configuration:**

```
R1(config)# ip flow-export version 9
!                              ^^^^^ IPFIX is version 10; v9 is the most common traditional format

R1(config)# ip flow-export destination 10.10.0.200 2055
!                                       ^^^^^^^^^^^ collector IP
!                                                   ^^^^ UDP port (2055 is the convention)

R1(config)# ip flow-export source loopback 0
!           export packets originate from the loopback — consistent source across failovers

R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip flow ingress
!              monitor inbound flows on this interface
R1(config-if)# ip flow egress
!              monitor outbound flows — both directions needed for full visibility
```

> **Packet Tracer note:** NetFlow configuration commands are accepted in PT but the flow cache
> does not populate in all versions. Use the commands to practice syntax; validate flow data
> on real IOS, GNS3, or CML.

---

### Section 4E — RMON: Remote Monitoring

RMON (Remote MONitoring) extends SNMP with pre-defined statistics groups that the device
calculates locally, reducing polling load on the NMS. RMON1 operates at L2 (Ethernet statistics,
history, alarms). RMON2 extends to L3–L7 (network-layer and application-layer traffic).

| RMON group | Function | Layer |
|---|---|---|
| Statistics | Per-interface error/utilization counters | L2 |
| History | Periodic samples stored on device | L2 |
| Alarm | Threshold alerts — SNMP trap when threshold crossed | L2–L3 |
| Filter/Capture | Packet capture to buffer (like a mini embedded sniffer) | L2–L7 |

> RMON is conceptual-level on the CCNA exam. Know what it does and that it supplements SNMP.

---

## Part 5 — IOS Monitoring Command Reference

### Section 5A — Interface Health

```
R1# show interfaces GigabitEthernet 0/0
!   The single most important troubleshooting command. Read every counter.

! Key error counters to know:
! Input errors    = sum of all input error types
! CRC             = frame arrived with a bad checksum → cable/transceiver issue (L1)
! Runts           = frames smaller than 64 bytes → duplex mismatch or bad cable (L1/L2)
! Giants          = frames larger than MTU → misconfigured MTU or malfunctioning NIC (L2)
! Input drops     = frames dropped because the input queue was full → congestion (L4 effect)
! Output drops    = frames dropped in output queue → congestion, QoS needed (L4 effect)
! 5 minute input rate  = current bandwidth utilization in bps and pps
```

```
R1# show interfaces GigabitEthernet 0/0 counters
!   Summary counter table — faster scan when checking multiple interfaces
```

```
R1# show ip interface brief
!   Quick operational status: up/up, up/down, administratively down
!   Run this first on every troubleshooting session
```

---

### Section 5B — Logging Verification

```
R1# show logging
!   Displays the local logging buffer (most recent messages at the bottom)
!   Shows: logging state, buffer size, trap level, remote server, and log entries

! Key lines to read in the output:
!   "Logging to 10.10.0.100 (udp port 514, ...): X message lines"
!   ← confirms remote syslog is working and how many messages have been sent
!   "Trap logging: level informational, 847 message lines logged"
!   ← confirms the severity threshold and message count
```

---

### Section 5C — SNMP Verification

```
R1# show snmp
!   Displays SNMP community strings (masked), configured trap destinations,
!   packet counters (inPkts, outPkts, inBadVersions, etc.)

R1# show snmp community
!   Lists configured community strings with read/write privilege and access list (if any)

R1# show snmp user
!   Lists SNMPv3 users with their auth/priv protocols

R1# show snmp group
!   Lists SNMPv3 groups and security models
```

---

### Section 5D — NetFlow Verification

```
R1# show ip flow export
!   Displays export configuration: version, destination, port, source interface,
!   and packet/byte counters for exported data

R1# show ip cache flow
!   Displays the active flow cache — the conversations IOS is currently tracking
!   Each row: source IP:port, destination IP:port, protocol, bytes, packets

R1# show ip flow interface
!   Shows which interfaces have NetFlow enabled (ingress/egress)
```

---

## Part 6 — Change Management in IOS

### Section 6A — Pre-Change Verification

Before any configuration change, capture the current state so you can verify the change worked
and can prove you have a rollback baseline.

```
R1# show running-config             ! full current configuration
R1# show ip route                   ! routing table before the change
R1# show ip interface brief         ! interface states before the change
R1# show ip ospf neighbor           ! routing protocol adjacencies
R1# show spanning-tree              ! STP state on switches
R1# show version                    ! software version and hardware details
```

> **Golden rule:** copy the output of these commands to a text file before making any change.
> If the change breaks something, you have documented evidence of what "normal" looked like.

---

### Section 6B — Saving Configuration

```
R1# copy running-config startup-config
!   Writes the current running config to NVRAM (the startup config)
!   This is the ONLY way to persist changes across a reload in basic IOS
!   Shorthand: 'wr' (write memory) is equivalent

R1# copy running-config tftp
!   Backs up the running config to a TFTP server
!   Prompts for server IP and destination filename
!   Use this before every change that could need a manual rollback

R1# copy startup-config running-config
!   Restores startup config to running (soft rollback if changes are reversible)
!   Does NOT overwrite running-config — it merges, so it cannot remove added lines
```

**Configuration archiving (automated backup):**

```
R1(config)# archive
R1(config-archive)#  path tftp://10.10.0.50/configs/$h
!                                            ^^^^^^^^^^^^ $h = hostname substitution variable
R1(config-archive)#  time-period 10080
!                                 ^^^^^ auto-backup every 10080 minutes (one week)
R1(config-archive)#  write-memory
!                    ^^^^^^^^^^ also archive every time 'copy run start' is executed
R1(config-archive)#  maximum 14
!                    ^^^^^^^^ keep 14 archived versions (two weeks of weekly backups)
```

---

### Section 6C — Maintenance Window Practice

```
! 1 — Announce the window (syslog message so logs reflect the planned activity)
R1# send log 5 "MAINTENANCE WINDOW START: firmware upgrade by admin1 - change CR-20240115"

! 2 — Run pre-checks (save outputs externally before touching anything)
R1# show ip interface brief
R1# show ip route summary

! 3 — Execute the change
!    (perform the planned commands here)

! 4 — Verify the change achieved its goal
R1# show ip interface brief         ! same command as pre-check — compare outputs
R1# show ip route summary

! 5 — Save and announce closure
R1# copy running-config startup-config
R1# send log 5 "MAINTENANCE WINDOW END: change CR-20240115 completed successfully"
```

---

## Part 7 — Numbered Logical Order: Building a Basic NOC Monitoring Stack

Each step depends on the ones before it. Follow this sequence on any new device before
declaring it "monitored." The dependency chain matches what DNA Center's discovery engine
also requires internally.

---

**Step 0 — Establish device identity and IP reachability**

```
R1(config)# hostname Core-R1
R1(config)# ip domain-name noc.company.com
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip address 10.10.0.1 255.255.255.0
R1(config-if)# no shutdown
```

**Why first:** every subsequent monitoring tool (SNMP, syslog, NetFlow) needs the device to
have a reachable IP. DNA Center discovery also requires IP reachability before it can SSH to
the device. Hostname is the display label in every NMS and in syslog entries.

---

**Step 1 — Synchronize clocks with NTP before enabling syslog**

```
R1(config)# ntp server 10.10.0.10 prefer
!           Point to the internal NTP server (or a stratum-2 public server)

R1(config)# service timestamps log datetime msec
!           Attach a timestamp to every log entry — meaningless without NTP in sync

R1(config)# service timestamps debug datetime msec
!           Same for debug output
```

**Why NTP must precede syslog:** a syslog message without a correct timestamp is almost
useless for incident correlation. When comparing events across five devices to find which one
failed first, all five clocks must agree. Set NTP in Step 1; enable the timestamp service here;
configure the syslog destination in Step 2.

```
! Verify NTP sync before proceeding:
R1# show ntp status
!   "Clock is synchronized, stratum 3, reference is 10.10.0.10" = ready
!   "Clock is unsynchronized" = wait or fix the NTP reachability first
```

---

**Step 2 — Configure syslog to establish a baseline event stream**

```
R1(config)# logging buffered 51200 informational
R1(config)# logging host 10.10.0.100
R1(config)# logging trap informational
R1(config)# logging source-interface loopback 0
```

**Why syslog before SNMP polling:** syslog catches asynchronous events (interface state
changes, AAA failures) that SNMP polling can miss between poll intervals. Establish the event
stream first so you have an audit trail from the moment the device is live.

**Why syslog before NetFlow:** syslog is your baseline — it tells you *what happened*.
NetFlow tells you *who caused it*. When you get your first interface-down syslog, you can
correlate it with the NetFlow conversation that was happening at that moment. Without syslog,
you lose the event anchor.

---

**Step 3 — Configure SNMP community and trap destination**

```
R1(config)# snmp-server community Publ!cR0 ro
R1(config)# snmp-server location "HQ - DC - Rack 3"
R1(config)# snmp-server contact noc@company.com
R1(config)# snmp-server host 10.10.0.100 version 2c Publ!cR0
R1(config)# snmp-server enable traps snmp linkdown linkup
!           Focus traps on the most operationally important events first
```

**Why SNMP community before the NMS polls:** if the NMS polls with a community string that
does not match, every poll returns an authentication error and your NMS inventory shows the
device as unreachable. Configure the community on the device first, then enter it in the NMS.

**Why after syslog:** you now have a log stream to capture SNMP authentication failure
messages (`%SNMP-3-AUTHFAIL`) when the community is wrong — a critical debugging aid during
initial setup.

---

**Step 4 — Enable NetFlow on WAN-facing interfaces**

```
R1(config)# ip flow-export version 9
R1(config)# ip flow-export destination 10.10.0.200 2055
R1(config)# ip flow-export source loopback 0

R1(config)# interface GigabitEthernet 0/1
!           Apply NetFlow on the WAN interface where traffic analysis matters most
R1(config-if)# ip flow ingress
R1(config-if)# ip flow egress
```

**Why NetFlow after SNMP:** establish the utilization baseline (SNMP) before you start
analysing individual conversations (NetFlow). This ordering also means if the collector is
unreachable, SNMP and syslog are already working independently — you have not put all
visibility into one protocol.

**Why on WAN-facing interfaces first:** WAN links are capacity-constrained and expensive;
they are where traffic analysis delivers the highest operational value. Apply NetFlow to LAN
interfaces only if you have a specific need and sufficient collector capacity.

---

**Step 5 — Confirm IP reachability to DNA Center before initiating discovery**

```
! From the device itself:
R1# ping 10.10.0.50 source loopback 0
!   Verify the device can reach DNA Center's management IP from the loopback
!   (the source interface DNA Center uses for NETCONF/SSH sessions)

! From DNA Center:
!   Navigate: Design → Network Hierarchy → Add Device → Discovery
!   Enter seed IP: 10.10.0.1
!   SNMP credentials: community Publ!cR0
!   SSH credentials: admin / <password>
!   Start discovery
```

**Why IP reachability is confirmed last before DNA Center:** DNA Center discovery will fail
silently if routing is broken. By confirming reachability manually with a ping (from the
correct source interface) before starting discovery, you eliminate the most common cause of
discovery failure without having to dig through DNA Center logs.

---

**Step 6 — Verify all monitoring layers are operational**

```
R1# show snmp                   ! confirm SNMP is running, community configured
R1# show logging                ! confirm syslog messages are flowing to 10.10.0.100
R1# show ip flow export         ! confirm NetFlow exports are being sent
R1# show ntp status             ! confirm clock is synchronized
R1# show ip interface brief     ! confirm all expected interfaces are up/up
```

**Save the verified configuration:**

```
R1# copy running-config startup-config
```

---

## Part 8 — Hands-on Lab 1: SNMP + Syslog Monitoring in Packet Tracer

### Lab Topology

```
PC (Syslog/SNMP Server)     Router R1           PC (Admin)
  10.10.0.100/24    ──────  10.10.0.1/24  ────  10.10.0.200/24
  (Server services:          (GigEth 0/0)
   syslog, SNMP)
```

**Packet Tracer setup:**
- 1 × 2911 Router (R1)
- 1 × Generic Server (Server0 — enable Syslog and SNMP services)
- 1 × PC (Admin-PC)
- Straight-through Ethernet cables

---

### Lab Step 1 — Configure the server and PC

**On Server0:**
1. Click Server0 → Services tab
2. Enable **Syslog** (turns on syslog listener on UDP 514)
3. Enable **SNMP** (community "public" is default; note it for polling)

**On Admin-PC:**
- IP: `10.10.0.200`, Subnet: `255.255.255.0`, Gateway: `10.10.0.1`

---

### Lab Step 2 — Configure R1 interfaces

```
R1> enable
R1# configure terminal
R1(config)# hostname R1

R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip address 10.10.0.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

**Expected output after `no shutdown`:**
```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

---

### Lab Step 3 — Configure syslog

```
R1(config)# service timestamps log datetime msec
R1(config)# logging buffered 51200 informational
R1(config)# logging host 10.10.0.100
R1(config)# logging trap informational
R1(config)# logging source-interface GigabitEthernet 0/0
```

**Verify:**
```
R1# show logging
```

**Expected key lines:**
```
Syslog logging: enabled (0 messages dropped, 3 flushes, 0 overruns)
    Console logging: level debugging, 12 messages logged
    Buffer logging:  level informational, 51200 bytes, 12 messages logged
    Trap logging: level informational, 12 message lines logged
        Logging to 10.10.0.100  (udp port 514, ...): 12 message lines logged
```

> On Server0 → Services → Syslog, you should see messages appearing in the log panel.

---

### Lab Step 4 — Configure SNMP

```
R1(config)# snmp-server community Publ!cR0 ro
R1(config)# snmp-server location "PT Lab Rack 1"
R1(config)# snmp-server contact student@lab.local
R1(config)# snmp-server host 10.10.0.100 version 2c Publ!cR0
R1(config)# snmp-server enable traps snmp linkdown linkup
```

**Verify:**
```
R1# show snmp
```

**Expected output includes:**
```
Chassis: FTX1234ABCD
Contact: student@lab.local
Location: PT Lab Rack 1
0 SNMP packets input
    0 Bad SNMP version errors
    0 Unknown community name
    0 Illegal operation for community name supplied
    0 Encoding errors
1 SNMP packets output
    0 Too big errors (Max packet size 1500)
    0 No such name errors
    ...
SNMP Trap Linkdown: enabled
SNMP Trap Linkup: enabled
```

---

### Lab Step 5 — Generate events and observe logs

**Generate a linkdown trap:**
```
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# shutdown
```

**Expected syslog output:**
```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
```

> These messages appear in `show logging` and in the Server0 Syslog panel.
> An SNMP linkdown trap is also sent to the server.

**Bring the interface back up:**
```
R1(config-if)# no shutdown
R1(config-if)# exit
```

**Verify on the Admin-PC:** open a web browser to `http://10.10.0.100` to view the syslog
entries if Server0 supports a web UI in your PT version. Alternatively, verify via:

```
R1# show logging
```

**Expected final `show logging` output includes:**
```
Dec 28 14:23:11.456: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
Dec 28 14:23:14.012: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
Dec 28 14:23:15.001: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

---

### Lab Step 6 — Save configuration

```
R1# copy running-config startup-config
Destination filename [startup-config]?   ← press Enter
Building configuration...
[OK]
```

---

### Lab Verification Checklist

```
[ ] show interfaces GigabitEthernet 0/0 — status is up/up, no input errors
[ ] show logging — syslog messages visible including the linkdown/linkup events
[ ] show snmp — community string configured, trap destination 10.10.0.100 shown
[ ] Server0 Syslog panel — events visible with correct timestamps
[ ] show ntp status — synchronized (if NTP server is in topology)
[ ] Running-config saved to startup-config
```

> **Packet Tracer caveat:** SNMP trap delivery confirmation and the SNMP MIB walk from the
> server to R1 vary by PT version. Focus on IOS-side verification (`show snmp`, `show logging`)
> as the authoritative check. Real collector verification is best done on GNS3 or CML.

---

## Part 9 — Command Quick-Reference Table

| Purpose | Command | Mode |
|---|---|---|
| Enable SNMP read-only | `snmp-server community <string> ro` | `(config)#` |
| Set SNMP trap destination | `snmp-server host <IP> version 2c <community>` | `(config)#` |
| Enable SNMP traps | `snmp-server enable traps` | `(config)#` |
| Set syslog server | `logging host <IP>` | `(config)#` |
| Set syslog severity | `logging trap informational` | `(config)#` |
| Set log buffer size | `logging buffered 51200 informational` | `(config)#` |
| Add timestamps to logs | `service timestamps log datetime msec` | `(config)#` |
| Set NTP server | `ntp server <IP> prefer` | `(config)#` |
| Set NetFlow export target | `ip flow-export destination <IP> <port>` | `(config)#` |
| Enable NetFlow on interface | `ip flow ingress` / `ip flow egress` | `(config-if)#` |
| Check interface errors | `show interfaces` | `#` |
| Check log buffer | `show logging` | `#` |
| Check SNMP state | `show snmp` | `#` |
| Check NetFlow cache | `show ip cache flow` | `#` |
| Check NTP sync | `show ntp status` | `#` |
| Save configuration | `copy running-config startup-config` | `#` |

---

## Part 10 — Golden Rules for Enterprise Operations

> **Monitor before you manage.** Establish SNMP, syslog, and NTP before attempting DNA Center
> discovery. Tools that cannot see clearly cannot help you.

> **NTP first, always.** Every log-correlation, incident-timeline, and audit task depends on
> accurate timestamps. Without NTP sync, syslog is a pile of unsorted events.

> **Never configure what you cannot verify.** For every command you enter, know the `show`
> command that proves it worked. `snmp-server community` → `show snmp`. `logging host` →
> `show logging`.

> **The OSI layer is not optional context — it is the first diagnostic decision.** When an
> alert fires, place it on the OSI layer before anything else. That determines which tool you
> reach for first.

> **Document before, during, and after every change.** Pre-change `show` output, the change
> itself, post-change verification, and a syslog marker log entry — four artifacts per change.

> **Unused ports and protocols are attack surface.** SNMP read-write community strings, Telnet
> syslog, and unauthenticated SNMP v1/v2 are all liabilities on a production device. This file
> teaches you what they do; production deployment demands SNMPv3 and encrypted syslog.

---

*Next: `advanced-enterprise-operations.md` — DNA Center SWIM, template deployment, SD-WAN Day 2
operations, IP SLA with EEM automation, and Flexible NetFlow.*
