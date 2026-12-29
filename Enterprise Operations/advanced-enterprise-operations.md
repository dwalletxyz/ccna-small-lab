# Advanced Enterprise Operations — Complete Study Guide (Logical Order)

> **Series:** Enterprise Operations Study Path — Level 2 of 3
>
> **Prerequisites — read these first:**
> - `basic-enterprise-operations.md` — NOC roles, ITIL, DNA Center fundamentals, SNMP v2c/v3,
>   syslog severity levels, traditional NetFlow, change management, the 6-step monitoring stack
>   build-out, and Lab 1 (SNMP + Syslog in Packet Tracer).
>
> **Continuation:** `top-level-enterprise-operations.md` — DNA Center REST API automation,
>   AIOps with AI Network Analytics, Cisco Crosswork, disaster recovery, and lifecycle
>   management. Everything in this file is assumed knowledge there.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important operations lesson:

Before deploying any advanced automation feature, always ask yourself:

1. Is the prerequisite monitoring baseline from Level 1 fully in place?
2. What OSI layer does this feature interact with, and what is its failure mode?
3. What is the rollback plan if this automation behaves unexpectedly?

---

## How This File Fits in the Study Path

```
basic-enterprise-operations.md         → monitoring stack, SNMP, syslog, basic DNA Center
  ↓
advanced-enterprise-operations.md      ← YOU ARE HERE
  ↓
top-level-enterprise-operations.md     → REST API, AIOps, Crosswork, lifecycle management
```

---

## Overview

This file builds directly on the foundational monitoring stack. It covers four operational
domains that appear on the CCNP Enterprise exam and in every mature NOC environment:

1. **DNA Center Advanced** — using the platform for software management, template deployment,
   compliance checking, and assurance.
2. **SD-WAN Day 2 Operations** — running a live Cisco SD-WAN fabric post-deployment: templates,
   routing visibility, app-aware policy tuning, and troubleshooting.
3. **Network Performance Management** — IP SLA for synthetic testing, EEM for automated
   response, and Flexible NetFlow for detailed flow analysis.
4. **High-Availability Operations** — NSF/NSR, graceful restart, VSS/StackWise, ISSU.

---

## Part 1 — DNA Center Advanced Operations

### Section 1A — Software Image Management (SWIM)

SWIM is DNA Center's centralized software lifecycle tool. Instead of manually downloading IOS
images, staging them on TFTP servers, and upgrading each device individually, SWIM does all of
this from a single workflow.

**SWIM workflow:**

```
Step 1 — Import image
  DNA Center → Design → Image Repository → Import
  Source: Cisco.com (direct CCO download) or local file upload
  DNA Center validates the image hash automatically

Step 2 — Mark as Golden
  Select the image → Tag as Golden Image for the device family
  "Golden" = this is the approved production version for this platform
  DNA Center flags any device running a different version as non-compliant

Step 3 — Distribute image
  DNA Center → Provision → Software Images
  Select devices → Distribute
  DNA Center SCP/TFTP the image to flash on the device (no manual staging)

Step 4 — Activate image
  Select distributed devices → Activate
  DNA Center reloads the device into the new image
  Maintenance window should be scheduled for this step

Step 5 — Verify post-upgrade
  DNA Center re-inventories the device automatically
  Running version compared to Golden Image — compliance status updates
```

> **OSI Layer callout:** SWIM operations are control-plane and management-plane (L7). The image
> distribution itself uses SCP (L4 TCP) or TFTP (L4 UDP). The activation causes a device reload
> that temporarily takes all data-plane (L2–L4) traffic through the device offline.

**Packet Tracer note:** SWIM is a DNA Center platform feature and cannot be simulated in
Packet Tracer. Practice using the Cisco DevNet sandbox (always-on DNA Center at
`sandboxdnac.cisco.com`). Lab 4 in `top-level-enterprise-operations.md` covers the sandbox.

---

### Section 1B — Template Deployment with Jinja2 and Velocity

DNA Center's Template Editor lets you define a configuration template once and push it to
hundreds of devices. Two template engines are supported:

| Engine | Syntax | Best for |
|---|---|---|
| Velocity (Apache) | `$variable` and `#if/#foreach` directives | Simple parameter substitution |
| Jinja2 (Python) | `{{ variable }}` and `{% if %}{% endif %}` | Complex logic, nested loops |

**Velocity template example (SNMP + syslog onboarding):**

```velocity
## Template: basic-noc-onboarding
## Parameters: $hostname, $snmp_community, $syslog_server, $ntp_server

hostname $hostname
!
ntp server $ntp_server prefer
service timestamps log datetime msec
!
logging buffered 51200 informational
logging host $syslog_server
logging trap informational
!
snmp-server community $snmp_community ro
snmp-server host $syslog_server version 2c $snmp_community
snmp-server enable traps snmp linkdown linkup
snmp-server location "$site_location"
snmp-server contact $noc_email
```

**Jinja2 template example (interface description loop):**

```jinja2
{# Template: interface-descriptions #}
{# Parameters: interfaces (list of dicts with name, description, vlan) #}

{% for intf in interfaces %}
interface {{ intf.name }}
 description {{ intf.description }}
 {% if intf.access_vlan is defined %}
 switchport mode access
 switchport access vlan {{ intf.access_vlan }}
 {% endif %}
 no shutdown
!
{% endfor %}
```

**Deploying a template from DNA Center:**
```
DNA Center → Tools → Template Editor
  → Select template → Bind parameters (enter variable values per device)
  → Provision → Deploy
  → Choose devices from hierarchy
  → Schedule (now or future maintenance window)
```

---

### Section 1C — Compliance Checking

DNA Center Compliance checks the running configuration of every managed device against a
defined policy baseline and reports deviations.

**What compliance checks:**

| Check type | What DNA Center verifies |
|---|---|
| Software image | Running version matches the Golden Image |
| Network profile | SSID, QoS policy, and port assignment matches the site profile |
| Template compliance | Running config matches what the last deployed template specified |
| PSIRT advisories | Running version is affected by a known Cisco security advisory |

**Running a compliance check:**
```
DNA Center → Provision → Compliance
  → Select devices (or run globally)
  → Run Compliance Check
  → Review results: Compliant / Non-Compliant / Error
```

Non-compliant devices show which specific check failed and what the expected vs. actual value
is. For template compliance, DNA Center can generate a "sync" push that re-applies the template
to bring the device back into compliance.

---

### Section 1D — Path Trace and Assurance

**Path Trace** is DNA Center's visual end-to-end path analysis tool. Given a source and
destination IP/port, it shows every hop, every interface, every ACL, and every QoS policy
along the path.

```
DNA Center → Tools → Path Trace
  → Enter: Source IP, Destination IP, Protocol, Port
  → Click Trace
  → Result: graphical hop-by-hop path with ACL hit/miss at each device
```

> **OSI Layer callout:** Path Trace reads L3 routing tables, L2 switching tables, and L4
> ACL/QoS policies simultaneously — it is a multi-layer correlation tool.

**DNA Center Assurance** provides three views that form the operational core:

| View | What it shows | Layer focus |
|---|---|---|
| Client 360 | Per-client health: association, authentication, DHCP, DNS, roaming events | L2–L7 |
| Device 360 | Per-device health: CPU, memory, interface errors, neighbor state, issues | L1–L4 |
| Network Time Travel | Historical replay of network health at any past point in time | L2–L7 |

**Assurance health scores** (0–10 scale):
- **8–10** = Good (green)
- **4–7** = Fair (yellow) — monitor closely
- **0–3** = Poor (red) — immediate action required

---

## Part 2 — SD-WAN Day 2 Operations

### Section 2A — The SD-WAN Control Plane (What to Monitor)

After SD-WAN is deployed (Day 0/1), Day 2 operations means keeping the fabric healthy, verifying
routing, and tuning application-aware policies. The three control-plane components:

| Component | Role | Failure impact |
|---|---|---|
| vManage | Centralized management, configuration, and telemetry platform | Cannot push new config; existing fabric keeps running |
| vSmart | Distributes OMP (Overlay Management Protocol) routes and policies to vEdge/cEdge routers | Fabric routing stops updating; may lose app-aware policy |
| vBond | Orchestration — NAT traversal and initial vEdge authentication | New vEdge routers cannot join; existing tunnels stay up |
| vEdge / cEdge | The data-plane routers at branch/DC; run OMP, BFD, and IPsec tunnels | Traffic disruption on affected site |

---

### Section 2B — Day 2 Troubleshooting Command Reference

All SD-WAN `show sdwan` commands run on the vEdge/cEdge router itself (IOS-XE SD-WAN mode).

**Step 1 — Verify control plane connections first:**

```
R1# show sdwan control connections
!   Displays all OMP/DTLS connections: vSmart, vManage, vBond
!   Expected state: "up" for all three controller types
!   Color column: the transport color (mpls, biz-internet, lte)

! Key fields:
!   PEER TYPE    — vsmart, vmanage, vbond
!   PEER ADDR    — controller IP
!   STATE        — up/down/connect/handshake
!   UPTM/DNTM    — uptime or downtime duration
```

**Expected healthy output:**
```
                                                          PEER                                          PEER
PEER    PEER PEER            PEER                                          PEER
TYPE    PROTO SYSTEM IP      SITE ID  DOMAIN ID  PEER PRIV  PEER PUB      PORT  ORGANIZATION
vsmart  tls   10.0.0.11      1        1          10.0.0.11  10.0.0.11     12346  company-org
  SYSTEM IP   LOCAL COLOR   PROXY    STATE       UPTM/DNTM  R   RCVD       SENT
  10.1.1.1    mpls           No       up          3d2h       0   8426       8217
```

If `STATE` shows `down` or `connect`, the control plane is failing. Check:
```
R1# show sdwan control local-properties
!   Shows the local WAN-edge certificate, system IP, site ID, organization name
!   Mismatch with vManage → authentication failure → control connection won't establish
```

---

**Step 2 — Verify OMP routes after control connections are up:**

```
R1# show sdwan omp routes
!   Shows the routing information OMP has distributed
!   STATUS field: C = chosen (installed in routing table), I = invalid, R = rejected

R1# show sdwan omp peers
!   Lists OMP peering sessions with vSmart
!   LEGIT = peer is a legitimate vSmart (certificate validated)
!   UP/DOWN = session state

R1# show ip route
!   The final routing table — OMP routes appear as 'S' (static installed by OMP)
!   or 'B OMP' depending on IOS-XE version
```

**Why verify OMP routes before testing app-aware policy:** if the route to a destination does
not exist in the routing table, app-aware policy decisions for that traffic are irrelevant —
the packet is being dropped before the policy engine sees it.

---

**Step 3 — Verify BFD sessions (data-plane connectivity between WAN edges):**

```
R1# show sdwan bfd sessions
!   BFD (Bidirectional Forwarding Detection) validates IPsec tunnel health
!   Each entry = one IPsec tunnel between this site and a remote site
!   STATE: up = tunnel active; down = tunnel failed

! Key fields:
!   SYSTEM IP    — remote vEdge/cEdge system IP
!   SITE ID      — remote site identifier
!   PROTO        — ipsec
!   LOCAL COLOR  — this router's transport (mpls, biz-internet)
!   REMOTE COLOR — remote router's transport
!   STATE        — up/down
!   ENCAP        — IPsec or GRE
```

**BFD timers:**
```
R1# show sdwan bfd sessions detail
!   Shows tx/rx timers, multiplier, and actual detected failure time
!   Default: hello 1000ms, multiplier 7 → ~7-second failure detection
!   Before tuning timers, verify BASELINE first:
!     normal BFD hello intervals, no flaps in the last 24h
```

**Why baseline BFD intervals before tuning:** aggressive BFD timers (hello 100ms) can cause
false positives on high-latency or lossy WAN links. Collect 24–48 hours of data to understand
normal jitter before tightening detection timers.

---

**Step 4 — Monitor OMP routes for specific prefixes:**

```
R1# show sdwan omp routes 10.20.0.0/24
!   Filter to one specific prefix — shows all paths OMP knows about

R1# show sdwan omp summary
!   High-level count of routes, paths, and policy hits

R1# show sdwan policy from-vsmart
!   Shows the app-aware routing policy currently pushed from vSmart
!   Each policy entry: match criteria (DSCP, app group) → action (SLA class, path preference)
```

---

**Step 5 — Real-time alerts and dashboard:**

```
vManage UI → Monitor → Network → Overview
  → Check site health heatmap (green = healthy, red = down)

vManage UI → Monitor → Alarms
  → Active alarms: control connection down, BFD session down, OMP peer down

vManage UI → Tools → SSH Terminal
  → Connect to any vEdge/cEdge without leaving vManage
  → Run show commands directly on remote devices
```

---

### Section 2C — SD-WAN OSI Layer Map

| SD-WAN component | OSI Layer | What it monitors/controls |
|---|---|---|
| BFD sessions | L3 | IPsec tunnel data-plane liveness |
| OMP route distribution | L3 | Overlay routing (which site has which prefix) |
| App-aware routing | L4–L7 | Per-flow path selection based on DSCP, app-group, SLA |
| vManage telemetry | L7 | Management and assurance aggregation |
| IPsec data tunnels | L3–L4 | Encrypted data transport |

---

## Part 3 — Network Performance Management

### Section 3A — IP SLA: Synthetic Network Testing

IP SLA (Service Level Agreement) is an IOS feature that generates synthetic test traffic — not
real user data, but controlled probes — and measures the network's performance from the router's
perspective. It answers: "can this router reach that destination right now, and how fast?"

**IP SLA probe types:**

| Probe type | Measures | Use case |
|---|---|---|
| `icmp-echo` | Round-trip time, packet loss | Basic WAN gateway reachability |
| `udp-jitter` | Jitter, latency, packet loss (UDP) | VoIP path quality baseline |
| `dns` | DNS resolution time | DNS server health |
| `tcp-connect` | TCP handshake time | Application server reachability |
| `http` | HTTP get response time | Web application availability |
| `path-jitter` | Per-hop jitter | Multi-segment voice path |

---

### Section 3B — IP SLA Configuration

**Basic icmp-echo probe:**

```
R1(config)# ip sla 1
!           Open IP SLA operation 1 (numbered 1–2147483647)
R1(config-ip-sla)# icmp-echo 10.20.0.1 source-interface GigabitEthernet 0/1
!                              ^^^^^^^^ destination IP (the WAN gateway to monitor)
!                                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ send probes from this interface
R1(config-ip-sla)# frequency 30
!                             ^^ probe every 30 seconds
R1(config-ip-sla)# timeout 5000
!                           ^^^^ probe times out after 5000ms (5 seconds)
R1(config-ip-sla)# threshold 2000
!                             ^^^^ mark the probe as over-threshold if RTT > 2000ms
R1(config-ip-sla)# exit

R1(config)# ip sla schedule 1 life forever start-time now
!                               ^^^^^^^^^^^^ run indefinitely
!                                            ^^^^^^^^^^^^^^ start immediately
```

**UDP-jitter probe (voice quality baseline):**

```
R1(config)# ip sla 2
R1(config-ip-sla)# udp-jitter 10.30.0.5 16384 source-ip 10.10.0.1 num-packets 100
!                              ^^^^^^^^ destination IP
!                                       ^^^^^ destination UDP port
!                                                              ^^^ source IP
!                                                                            ^^^ packets per probe
R1(config-ip-sla)# frequency 60
R1(config-ip-sla)# exit
R1(config)# ip sla schedule 2 life forever start-time now

! Note: UDP-jitter requires the IP SLA Responder configured on the destination device:
R2(config)# ip sla responder
!           Activates the IP SLA UDP responder — listens for probes and replies
```

---

### Section 3C — IP SLA Object Tracking

IP SLA probes become operational when linked to a tracked object that other features (routing,
EEM) can observe.

```
R1(config)# track 1 ip sla 1 reachability
!                   ^ track object 1
!                        ^^^^^^^ linked to IP SLA operation 1
!                                ^^^^^^^^^^^^ monitor reachability (up/down)

R1(config)# track 1 ip sla 1 state
!                             ^^^^^ alternative: monitor the SLA state (over/under threshold)
```

**Use tracking with static routes for automatic failover:**

```
R1(config)# ip route 0.0.0.0 0.0.0.0 10.20.0.1 track 1
!           Default route via primary WAN — only installed when track 1 is UP

R1(config)# ip route 0.0.0.0 0.0.0.0 10.30.0.1 254
!           Floating static default via backup WAN (AD 254) — used when primary track goes down
```

---

### Section 3D — EEM: Embedded Event Manager

EEM is IOS's built-in automation engine. An EEM applet defines: "when event X happens, run
actions Y and Z." It operates entirely on the device — no external controller required.

**EEM event sources:**

| Event detector | Triggers on | Example use |
|---|---|---|
| `syslog` | A specific syslog message pattern | Interface down syslog → send alert |
| `track` | An IP SLA track object state change | Track goes DOWN → switch route |
| `timer` | Periodic timer (cron-like) | Every hour → archive running config |
| `cli` | A specific CLI command being entered | Someone runs `clear ip route` → log it |
| `snmp` | An SNMP OID threshold crossing | CPU OID > 80% → notify NOC |

---

### Section 3E — EEM Applet Configuration

**Applet 1 — syslog alert when IP SLA track goes down:**

```
R1(config)# event manager applet WAN-PRIMARY-DOWN
!                                 ^^^^^^^^^^^^^^^^ applet name (descriptive)
R1(config-applet)# event track 1 state down
!                        ^^^^^^^ trigger: track object 1
!                                        ^^^^ fires when track transitions to DOWN state
R1(config-applet)# action 1.0 syslog priority critical msg "PRIMARY WAN DOWN: Failing over to backup"
!                        ^^^ action sequence number (lower = runs first)
!                              ^^^^^^ log a syslog message
!                                       ^^^^^^^^ severity level for this log entry
!                                                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
R1(config-applet)# action 2.0 syslog priority critical msg "IP SLA 1 track object: DOWN state detected"
R1(config-applet)# exit
```

**Applet 2 — automatic route restore when primary WAN recovers:**

```
R1(config)# event manager applet WAN-PRIMARY-RESTORED
R1(config-applet)# event track 1 state up
!                               fires when track 1 transitions back to UP
R1(config-applet)# action 1.0 syslog priority notice msg "PRIMARY WAN RESTORED: Track 1 UP"
R1(config-applet)# action 2.0 cli command "enable"
!                                   execute a CLI command as action
R1(config-applet)# action 3.0 cli command "show ip route 0.0.0.0"
!                                   verify the primary default route is reinstalled
R1(config-applet)# exit
```

**Applet 3 — periodic automated config backup:**

```
R1(config)# event manager applet WEEKLY-CONFIG-BACKUP
R1(config-applet)# event timer cron name weekly-backup cron-entry "0 2 * * 0"
!                                                                   ^ ^  ^ ^ ^ = minute hour dom mon dow
!                                                                   0 2  = 02:00 every Sunday
R1(config-applet)# action 1.0 cli command "enable"
R1(config-applet)# action 2.0 cli command "copy running-config tftp://10.10.0.50/backups/R1-weekly.cfg"
R1(config-applet)# action 3.0 syslog priority notice msg "Weekly config backup completed"
R1(config-applet)# exit
```

---

### Section 3F — Flexible NetFlow: Advanced Flow Analysis

Traditional NetFlow (Part 4 of `basic-enterprise-operations.md`) uses a fixed set of fields.
Flexible NetFlow (FNF) lets you define exactly which fields to capture — building a custom flow
record matched to your specific analysis need.

**FNF has three configuration objects:**

| Object | Purpose | Command |
|---|---|---|
| Flow Record | Define what to match (key fields) and what to collect (non-key fields) | `flow record` |
| Flow Exporter | Where to send the exported data | `flow exporter` |
| Flow Monitor | Ties a record and an exporter together — applied to an interface | `flow monitor` |

**Flow Record configuration:**

```
R1(config)# flow record ENTERPRISE-RECORD
!                        ^^^^^^^^^^^^^^^^ record name

R1(config-flow-record)# match ipv4 source address
!                       ^^^^^^^^^^^^^^^^^^^^^^^^^ key field: source IP (identifies the flow)
R1(config-flow-record)# match ipv4 destination address
R1(config-flow-record)# match transport source-port
R1(config-flow-record)# match transport destination-port
R1(config-flow-record)# match ipv4 protocol
!                       ^^^^^^^^^^^^^^^^^^^^ standard 5-tuple key fields

R1(config-flow-record)# collect interface input
!                       ^^^^^^^ non-key field: which interface the flow entered on
R1(config-flow-record)# collect transport tcp flags
!                       TCP flag byte — captures SYN, FIN, RST for session analysis
R1(config-flow-record)# collect counter bytes
!                       total bytes in this flow
R1(config-flow-record)# collect counter packets
!                       total packets in this flow
R1(config-flow-record)# collect timestamp sys-uptime first
!                       when the first packet of this flow was seen
R1(config-flow-record)# collect timestamp sys-uptime last
!                       when the most recent packet was seen
R1(config-flow-record)# exit
```

**Flow Exporter configuration:**

```
R1(config)# flow exporter NOC-EXPORTER
R1(config-flow-exporter)# destination 10.10.0.200
!                                     ^^^^^^^^^^^ collector IP
R1(config-flow-exporter)# source loopback 0
!                         consistent source interface
R1(config-flow-exporter)# transport udp 9995
!                                        ^^^^ IPFIX/FNF uses port 9995 (or 2055 for legacy)
R1(config-flow-exporter)# export-protocol ipfix
!                                          ^^^^^ IPFIX (NetFlow v10) format
R1(config-flow-exporter)# template data timeout 300
!                                              ^^^ send template records every 300 seconds
!                         Collectors need template records to decode the data records
R1(config-flow-exporter)# exit
```

**Flow Monitor configuration:**

```
R1(config)# flow monitor ENTERPRISE-MONITOR
R1(config-flow-monitor)# record ENTERPRISE-RECORD
!                               ^^^^^^^^^^^^^^^^^ the record defined above
R1(config-flow-monitor)# exporter NOC-EXPORTER
!                                 ^^^^^^^^^^^^ the exporter defined above
R1(config-flow-monitor)# cache timeout active 60
!                                        ^^^^^^ export active flows every 60 seconds
R1(config-flow-monitor)# cache timeout inactive 15
!                                         ^^^^^^^^ export idle flows after 15 seconds of no packets
R1(config-flow-monitor)# exit
```

**Apply the flow monitor to an interface:**

```
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip flow monitor ENTERPRISE-MONITOR input
!                                                  ^^^^^ direction: input or output
R1(config-if)# ip flow monitor ENTERPRISE-MONITOR output
R1(config-if)# exit
```

---

### Section 3G — Flexible NetFlow Verification

```
R1# show flow monitor ENTERPRISE-MONITOR
!   Displays the monitor's status, record name, exporter, and cache statistics

R1# show flow monitor ENTERPRISE-MONITOR cache
!   Dumps the current flow cache — every active conversation
!   Each row: src IP:port, dst IP:port, proto, bytes, packets, timestamps

R1# show flow record ENTERPRISE-RECORD
!   Shows the record definition — confirm match/collect fields are correct

R1# show flow exporter NOC-EXPORTER
!   Shows exporter configuration and statistics
!   Key: "Sent x packets, 0 errors" = exporter is working
!       "Could not send to collector" = network issue between router and collector

R1# show flow exporter NOC-EXPORTER statistics
!   Detailed export counts: templates sent, data records sent, bytes exported
```

---

## Part 4 — High-Availability Operations

### Section 4A — NSF and NSR (Non-Stop Forwarding / Routing)

On routers with dual route processors (RP0/RP1), a supervisor failover does not have to drop
traffic. NSF and NSR are complementary mechanisms:

| Feature | What it does | Requires |
|---|---|---|
| NSF (Non-Stop Forwarding) | The standby RP maintains the FIB so forwarding continues during RP failover | Graceful restart support on routing protocol neighbors |
| NSR (Non-Stop Routing) | The standby RP runs a full copy of the routing protocol processes | Dual RP only — no neighbor cooperation needed |
| Graceful Restart | RFC extension to OSPF/BGP/IS-IS: notifies neighbors "I'm restarting, keep forwarding" | NSF on the restarting device; GR-aware neighbors |

**NSF/NSR configuration (IOS-XE):**

```
Router(config)# router ospf 1
Router(config-router)# nsf cisco
!                           ^^^^^ enables Cisco NSF for OSPF
!                      Alternatively: nsf ietf (for RFC-compliant graceful restart)
```

```
Router(config)# router bgp 65001
Router(config-router)# bgp graceful-restart
!                          ^^^^^^^^^^^^^^^^ enables BGP graceful restart
Router(config-router)# bgp graceful-restart restart-time 120
Router(config-router)# bgp graceful-restart stalepath-time 360
```

**Verification:**

```
Router# show ip ospf
!   "OSPF Router with ID... Non-Stop Forwarding enabled"
!   Confirms NSF is active for OSPF

Router# show ip bgp neighbors 10.0.0.2
!   Look for: "Graceful Restart Capability: advertised and received"
!   Shows restart timer and stale path timer
```

> **OSI Layer callout:** NSF/NSR is a control-plane (L3) HA mechanism. Its value is entirely in
> preventing the data plane from dropping traffic during a control-plane event. L1/L2 redundancy
> (dual cables, LAG, VSS) addresses physical failures — NSF/NSR addresses routing process failures.

---

### Section 4B — VSS / StackWise Verification

**VSS (Virtual Switching System):** two Catalyst 6500/6800 chassis appear as a single logical
switch to the network. One is Active, one is Standby.

**StackWise / StackWise-480 / StackWise Virtual:** multiple Catalyst 9000 or 3850 switches
stacked into a single logical unit via stacking cables or high-speed backplane.

**Verification commands:**

```
! VSS
Switch# show switch virtual
!   Displays the VSS domain number, role (Active/Standby), and state

Switch# show switch virtual dual-active summary
!   Shows dual-active detection configuration

! StackWise
Switch# show switch
!   Stack unit number, role (Active/Standby/Member), MAC, priority, state
!   "Active" = the master, "Standby" = hot standby, "Member" = participant

Switch# show switch detail
!   Port counts, software version, uptime per stack member

Switch# show redundancy
!   Redundancy state: ACTIVE / STANDBY HOT
!   "Peer state: STANDBY HOT" = failover ready in < 1 second
```

---

### Section 4C — ISSU (In-Service Software Upgrade) Concept

ISSU allows a software upgrade on a dual-RP or stacked platform without an extended maintenance
window that takes all traffic offline.

**ISSU process (high-level):**

```
Step 1 — Load the new image on the standby RP
Step 2 — Upgrade the standby RP to the new version
Step 3 — NSF switchover: standby becomes active (running new version)
           Old active becomes new standby (now running old version)
Step 4 — Upgrade the new standby (old active) to the new version
Step 5 — Optional: switchover back to preferred active if needed
```

**Requirement:** both the old and new software versions must be ISSU-compatible (Cisco
documents this per platform/release). Not all version jumps support ISSU.

```
Router# show issu state detail
!   Current ISSU state: idle, in-transition, or complete
!   Shows active and standby software versions during the transition

Router# issu loadversion <slot> file <image-path>
!   Loads the new image onto the standby RP (use with platform-specific syntax)
```

> **Packet Tracer note:** NSF, NSR, VSS, and ISSU are not supported in Packet Tracer — they
> require physical or virtual hardware with dual RPs. Practice conceptually here; configure on
> CML (Cisco Modeling Labs) or physical lab gear.

---

## Part 5 — Capacity Planning and Baseline

### Section 5A — Establishing Traffic Baselines

A baseline is a documented record of "normal." Without it, you cannot distinguish degraded
performance from normal behavior, and you cannot set meaningful alert thresholds.

**Baseline collection using SNMP polling:**

| Metric | OID concept | Useful threshold (starting point) |
|---|---|---|
| Interface utilization | ifInOctets / ifOutOctets (calculate BPS) | Alert at 70% sustained for 5 min |
| CPU utilization | ciscoCPUTotal5minRev | Alert at 80% for 15 min |
| Memory utilization | ciscoMemoryPoolUsed | Alert at 85% |
| BGP session state | bgpPeerState | Alert on any transition from established |
| OSPF neighbor count | ospfNbrState | Alert on count change |

**Baseline collection using NetFlow / FNF:**

```
! After 24 hours of FNF data collection:
! Query the collector for:
!   - Top 10 source IPs by bytes (who is the biggest talker?)
!   - Top 10 destination ports (which applications dominate?)
!   - Peak traffic hour (when is the busiest hour?)
!   - Average daily bytes per interface

! Document these numbers. Set SNMP thresholds at 120% of the peak.
! Review and re-baseline quarterly.
```

---

### Section 5B — DNA Center Assurance Reports

DNA Center Assurance produces automated reports that replace manual SNMP queries for
trend analysis:

```
DNA Center → Assurance → Reports → Schedule Report
  → Report type: Client Distribution, Network Health, Application Health, etc.
  → Time range: last 7 days, last 30 days
  → Format: PDF or JSON
  → Delivery: email or download
```

**Key report types:**

| Report | What it shows | Used for |
|---|---|---|
| Network Health | Per-site device health score over time | Trend analysis |
| Client Distribution | Number of clients per SSID per hour | Capacity planning for wireless |
| Application Health | Per-application latency, packet loss, response time | SLA tracking |
| Issue Distribution | Most common issues across the fabric | Problem management |

---

## Part 6 — OSI Model — Advanced Operations Tool Map

The table from `basic-enterprise-operations.md` Part 3 expanded with the advanced tools from
this document:

| OSI Layer | Tool / Feature | Failure mode detected | Automated response | Verification command |
|---|---|---|---|---|
| **L1** | `show interfaces` physical counters | CRC errors, runts, giants, optical power low | EEM syslog trigger → alert NOC | `show interfaces`, `show controllers` |
| **L2** | SNMP MAC table polls, STP traps | MAC table overflow, STP topology change | None in IOS directly; DNA Center flags | `show mac address-table`, `show spanning-tree` |
| **L3** | OMP route monitoring, `show ip route` | Missing prefix, OMP route loss, BFD down | IP SLA track → floating static failover | `show sdwan omp routes`, `show ip route` |
| **L4** | FNF flow cache, `show ip access-lists` | High TCP RST rate, port blocked by ACL | EEM cli action → adjust ACL | `show flow monitor cache`, `show access-lists` |
| **L5** | AAA syslog, `show aaa sessions` | Auth failures, session not established | EEM syslog trigger → lockout alert | `show aaa sessions`, `show logging` |
| **L6** | Certificate monitoring (DNA Center) | TLS cert expiry, cipher mismatch | DNA Center PSIRT alert | DNA Center Assurance dashboard |
| **L7** | DNA Center App Experience, IP SLA http | App latency high, DNS timeout | IP SLA threshold → EEM syslog alert | `show ip sla statistics`, DNA Center |

**Condensed rule:** DNA Center Assurance = L2–L7 correlation in one platform. IP SLA = L3–L7
synthetic testing. FNF = L3–L4 flow analysis. EEM = event-driven response at any layer.

---

## Part 7 — Numbered Logical Order: SD-WAN Day 2 Operations Sequence

This is the dependency-ordered sequence for Day 2 SD-WAN operational tasks. Each step must
confirm healthy before moving to the next — the same logic as the monitoring stack build in
`basic-enterprise-operations.md` Part 7.

---

**Step 0 — Confirm vManage, vSmart, vBond are reachable before anything else**

```
! On vManage UI:
! Monitor → Network → Controllers
! All three controller types should show "Reachable" and "Certificates Valid"
```

**Why first:** if the control plane is degraded, every subsequent operational check is
unreliable. A vSmart failover mid-diagnosis gives false positives. Confirm controllers before
any device-level work.

---

**Step 1 — Verify control connections on each vEdge/cEdge before checking data plane**

```
Router# show sdwan control connections
! All entries: STATE = up
! Uptime is stable (days, not seconds — indicates no recent flap)
```

**Why before data plane:** OMP routes are distributed by vSmart via the control connection. If
the control connection is flapping, routes will be unstable. Diagnosing a "routing problem"
while the control plane is unstable leads to the wrong fix.

---

**Step 2 — Verify OMP routes before testing app-aware policy**

```
Router# show sdwan omp routes
! STATUS field: C = chosen and installed in routing table
! Count of routes matches expected topology

Router# show ip route
! Confirm OMP-learned routes appear in the RIB
```

**Why OMP routes before app-aware policy:** app-aware routing selects the *path* for a flow
that is already routable. If the prefix is not in the routing table, app-aware policy is not
the problem — basic routing is.

---

**Step 3 — Check BFD sessions to confirm data-plane tunnels are healthy**

```
Router# show sdwan bfd sessions
! All tunnels: STATE = up
! Note the tx/rx interval — this is the baseline

Router# show sdwan bfd sessions detail
! Check for any dropped hellos in the last interval
! Intermittent drops suggest WAN link quality issues (jitter/loss)
```

**Why BFD before tuning policy:** BFD state drives app-aware routing decisions. A flapping BFD
session causes routes to oscillate. Tune app-aware policy SLA thresholds only after BFD is
stable.

---

**Step 4 — Review app-aware routing policy from vSmart**

```
Router# show sdwan policy from-vsmart
! Confirm the correct policy version is installed
! Each SLA class: match criteria, preferred path, fallback path

! From vManage:
! Configuration → Policies → Activate → View Applied Policy
```

**Why after BFD:** a policy that says "prefer MPLS for voice if loss < 1%" does nothing useful
if the MPLS BFD session is currently down. Confirm the physical paths before trusting
policy-driven path selection.

---

**Step 5 — Establish normal BFD timer baseline before tuning timers**

```
Router# show sdwan bfd sessions detail
! Collect: average hello RTT, max jitter, any dropped hellos over 24h
! Document these as the site baseline

! Only after baseline documentation:
vManage → Configuration → Templates → Feature Template → BFD
  → hello-interval: start at 1000ms; reduce only if baseline shows stable <100ms RTT
  → multiplier: start at 7; reduce only after at least 72h of stable monitoring
```

**Why baseline before tuning:** aggressive BFD timers cause unnecessary tunnel flaps on links
with normal WAN jitter. Without a documented baseline, you cannot distinguish a timer that is
"too tight" from an actual link problem.

---

## Part 8 — Hands-on Lab 2: IP SLA + EEM Automation in Packet Tracer

### Lab Topology

```
ISP-Router (simulates WAN gateway)      R1 (Branch Router)      LAN-PC
  10.20.0.1/30               ──────      10.20.0.2/30
  (Loopback: 8.8.8.8)                    10.10.0.1/24    ──────  10.10.0.100/24
```

**Packet Tracer setup:**
- 2 × 2911 Routers (R1 and ISP-Router)
- 1 × PC (LAN-PC)
- Straight-through cables

**Goal:** Configure IP SLA to monitor the WAN gateway; configure an EEM applet to send a
critical syslog alert when the probe fails.

---

### Lab Step 1 — Configure ISP-Router

```
ISP-Router> enable
ISP-Router# configure terminal
ISP-Router(config)# hostname ISP-Router

ISP-Router(config)# interface GigabitEthernet 0/0
ISP-Router(config-if)# ip address 10.20.0.1 255.255.255.252
ISP-Router(config-if)# no shutdown
ISP-Router(config-if)# exit

ISP-Router(config)# interface Loopback 0
ISP-Router(config-if)# ip address 8.8.8.8 255.255.255.255
ISP-Router(config-if)# exit
```

---

### Lab Step 2 — Configure R1 interfaces

```
R1> enable
R1# configure terminal
R1(config)# hostname R1

R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip address 10.20.0.2 255.255.255.252
R1(config-if)# description WAN-to-ISP
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip address 10.10.0.1 255.255.255.0
R1(config-if)# description LAN
R1(config-if)# no shutdown
R1(config-if)# exit
```

---

### Lab Step 3 — Verify baseline connectivity

```
R1# ping 10.20.0.1
!   Should succeed — 5/5 packets
!   If this fails: check cable, check interface status with 'show ip interface brief'
```

---

### Lab Step 4 — Configure IP SLA probe

```
R1(config)# ip sla 1
R1(config-ip-sla)# icmp-echo 10.20.0.1 source-interface GigabitEthernet 0/0
!                              ^^^^^^^^ monitor the WAN gateway
R1(config-ip-sla)# frequency 10
!                             ^^ probe every 10 seconds (short for lab; 30-60s in production)
R1(config-ip-sla)# timeout 3000
!                           ^^^^ 3-second timeout
R1(config-ip-sla)# exit

R1(config)# ip sla schedule 1 life forever start-time now
```

**Verify the SLA is running:**
```
R1# show ip sla statistics
```

**Expected output:**
```
IPSLAs Latest Operation Statistics
IPSLA operation id: 1
        Latest RTT: 2 milliseconds
Latest operation start time: 14:30:05 UTC Dec 28 2024
Latest operation return code: OK           ← "OK" means probe succeeded
Number of successes: 15
Number of failures: 0
Operation time to live: Forever
```

---

### Lab Step 5 — Configure object tracking

```
R1(config)# track 1 ip sla 1 reachability
!           Track object 1 follows IP SLA 1 up/down state
```

**Verify the track:**
```
R1# show track 1
```

**Expected output:**
```
Track 1
  IP SLA 1 reachability
  Reachability is Up
    1 change, last change 00:01:30
  Latest operation return code: OK
  Latest RTT (millisecs) 2
  Tracked by:
    (none)
```

---

### Lab Step 6 — Configure EEM applet

```
R1(config)# event manager applet WAN-DOWN-ALERT
R1(config-applet)# event track 1 state down
!                        when IP SLA 1 track goes DOWN
R1(config-applet)# action 1.0 syslog priority critical msg "CRITICAL: WAN Gateway 10.20.0.1 UNREACHABLE - IP SLA 1 DOWN"
R1(config-applet)# action 2.0 syslog priority critical msg "EEM applet WAN-DOWN-ALERT triggered at event detection"
R1(config-applet)# exit

R1(config)# event manager applet WAN-RESTORED-ALERT
R1(config-applet)# event track 1 state up
R1(config-applet)# action 1.0 syslog priority notice msg "NOTICE: WAN Gateway 10.20.0.1 REACHABLE - IP SLA 1 UP"
R1(config-applet)# exit
```

**Verify the applets are registered:**
```
R1# show event manager policy registered
```

**Expected output:**
```
No.  Class     Type    Event Type          Trap  Time Registered
1    applet    system  track               Off   Mon Dec 28 14:30:00 2024
 Name        : WAN-DOWN-ALERT
 Event       : track 1 state down
 Total policy runs: 0

2    applet    system  track               Off   Mon Dec 28 14:30:00 2024
 Name        : WAN-RESTORED-ALERT
 Event       : track 1 state up
 Total policy runs: 0
```

---

### Lab Step 7 — Test the automation

**Simulate WAN failure:**
```
ISP-Router(config)# interface GigabitEthernet 0/0
ISP-Router(config-if)# shutdown
!   This takes the WAN gateway offline — IP SLA probe will fail
```

**Wait 20–30 seconds (time for IP SLA to detect failure and EEM to fire), then check:**

```
R1# show ip sla statistics
!   Latest operation return code: Timeout  ← probe is failing

R1# show track 1
!   Reachability is Down     ← track object has changed state

R1# show logging
!   Look for the EEM-generated syslog message:
!   %HA_EM-2-LOG: WAN-DOWN-ALERT: CRITICAL: WAN Gateway 10.20.0.1 UNREACHABLE - IP SLA 1 DOWN
```

**Restore the WAN:**
```
ISP-Router(config-if)# no shutdown
```

**Wait 15 seconds, then verify restoration:**
```
R1# show logging
!   %HA_EM-5-LOG: WAN-RESTORED-ALERT: NOTICE: WAN Gateway 10.20.0.1 REACHABLE - IP SLA 1 UP
```

---

### Lab 2 Verification Checklist

```
[ ] show ip sla statistics — SLA 1 showing "Latest operation return code: OK" at baseline
[ ] show ip sla statistics — SLA 1 showing "Timeout" after simulated failure
[ ] show track 1 — transitions between Up and Down matching the ISP interface state
[ ] show event manager policy registered — both applets listed
[ ] show logging — EEM-generated CRITICAL syslog visible after WAN failure
[ ] show logging — EEM-generated NOTICE syslog visible after WAN restoration
```

---

## Part 9 — Hands-on Lab 3: Flexible NetFlow in Packet Tracer

### Lab Topology (extends Lab 2)

Add a simple data flow to the Lab 2 topology by pinging from LAN-PC to ISP-Router's loopback.

**Goal:** Configure FNF on R1's WAN interface, export to a syslog/collector server, verify
the flow cache populates.

---

### Lab Step 1 — Configure FNF flow record

```
R1(config)# flow record LAB-RECORD
R1(config-flow-record)# match ipv4 source address
R1(config-flow-record)# match ipv4 destination address
R1(config-flow-record)# match ipv4 protocol
R1(config-flow-record)# match transport source-port
R1(config-flow-record)# match transport destination-port
R1(config-flow-record)# collect counter bytes
R1(config-flow-record)# collect counter packets
R1(config-flow-record)# collect interface input
R1(config-flow-record)# exit
```

---

### Lab Step 2 — Configure FNF exporter

```
R1(config)# flow exporter LAB-EXPORTER
R1(config-flow-exporter)# destination 10.10.0.100
!                           collector IP — use a server PC in the topology
R1(config-flow-exporter)# source GigabitEthernet 0/0
R1(config-flow-exporter)# transport udp 9995
R1(config-flow-exporter)# exit
```

---

### Lab Step 3 — Configure FNF monitor

```
R1(config)# flow monitor LAB-MONITOR
R1(config-flow-monitor)# record LAB-RECORD
R1(config-flow-monitor)# exporter LAB-EXPORTER
R1(config-flow-monitor)# cache timeout active 60
R1(config-flow-monitor)# cache timeout inactive 15
R1(config-flow-monitor)# exit
```

---

### Lab Step 4 — Apply to WAN interface

```
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip flow monitor LAB-MONITOR input
R1(config-if)# ip flow monitor LAB-MONITOR output
R1(config-if)# exit
```

---

### Lab Step 5 — Generate traffic and verify

```
! Generate traffic from LAN-PC: ping 8.8.8.8 (ISP loopback)
! In Packet Tracer: use PC Desktop → Command Prompt
PC> ping 8.8.8.8 -n 20
```

```
R1# show flow monitor LAB-MONITOR
!   Status should show: "Flow Monitor: LAB-MONITOR (active)"

R1# show flow monitor LAB-MONITOR cache
!   Flow cache entries — each ICMP ping flow appears as a row
!   Columns: src addr, dst addr, protocol, src port, dst port, bytes, packets
```

**Expected partial output:**
```
Processed 2 flows
IPV4 SRC ADDR    IPV4 DST ADDR    IP PROT  TRNS SRC PORT  TRNS DST PORT  bytes    pkts
10.10.0.100      8.8.8.8          1        0              0              2080     20
8.8.8.8          10.10.0.100      1        0              0              2080     20
```

> `IP PROT 1` = ICMP. Source and destination ports are 0 for ICMP (no transport-layer ports).

---

### Lab 3 Verification Checklist

```
[ ] show flow record LAB-RECORD — match and collect fields configured correctly
[ ] show flow exporter LAB-EXPORTER — destination and UDP port set
[ ] show flow monitor LAB-MONITOR — record and exporter linked
[ ] show flow monitor LAB-MONITOR cache — flow entries appear after generating traffic
[ ] show ip interface GigabitEthernet 0/0 — confirm monitor is attached (shown in output)
```

> **Packet Tracer caveat:** FNF cache population works partially in PT. `show flow monitor cache`
> may show empty results in some PT versions even with traffic flowing. If the cache is empty,
> the configuration itself is correct — verify the attach with `show ip interface` and test on
> GNS3 for real cache validation.

---

## Part 10 — Command Quick-Reference

| Purpose | Command | Mode |
|---|---|---|
| Check SD-WAN control connections | `show sdwan control connections` | `#` |
| Check OMP routes | `show sdwan omp routes` | `#` |
| Check BFD tunnels | `show sdwan bfd sessions` | `#` |
| Check pushed policy | `show sdwan policy from-vsmart` | `#` |
| Configure IP SLA probe | `ip sla <id>` → `icmp-echo <IP>` | `(config)#` |
| Schedule IP SLA | `ip sla schedule <id> life forever start-time now` | `(config)#` |
| Check IP SLA results | `show ip sla statistics` | `#` |
| Create track object | `track <id> ip sla <id> reachability` | `(config)#` |
| Check track state | `show track <id>` | `#` |
| Create EEM applet | `event manager applet <name>` | `(config)#` |
| View registered EEM applets | `show event manager policy registered` | `#` |
| Define FNF record | `flow record <name>` | `(config)#` |
| Define FNF exporter | `flow exporter <name>` | `(config)#` |
| Define FNF monitor | `flow monitor <name>` | `(config)#` |
| Apply FNF to interface | `ip flow monitor <name> input` | `(config-if)#` |
| Check FNF cache | `show flow monitor <name> cache` | `#` |
| Check NSR/NSF state | `show redundancy` | `#` |
| Check stack state | `show switch` | `#` |

---

## Part 11 — Golden Rules for Advanced Enterprise Operations

> **Verify control before data.** In SD-WAN, check control connections before OMP routes before
> BFD before app-aware policy. In any overlay network, the data plane rides on the control plane.

> **Synthetic testing (IP SLA) complements passive monitoring (NetFlow).** IP SLA tells you what
> the router can reach right now. NetFlow tells you what real users are doing. You need both.

> **EEM is a last-resort safety net, not a first-line tool.** Automate alerting and simple
> actions with EEM. Automate complex, stateful changes with DNA Center templates or NSO.
> An EEM applet that makes a wrong decision can make a bad situation worse.

> **Baseline before you threshold.** Setting a CPU alert at 80% on a router that runs at 70%
> normally will page you every hour. Collect 30 days of data, then set thresholds at 120% of
> the documented baseline peak.

> **Flexible NetFlow has a CPU cost.** Each additional match/collect field increases per-packet
> processing overhead. Start with the standard 5-tuple, then add fields only when you have a
> specific analysis need. Monitor CPU impact with `show processes cpu` after enabling FNF.

> **ISSU compatibility is not assumed.** Check the Cisco release notes for the specific
> platform/version pair before scheduling an ISSU upgrade in a production window.

---

*Next: `top-level-enterprise-operations.md` — DNA Center REST API, Python automation, AIOps
with AI Network Analytics, Cisco ThousandEyes, Crosswork, disaster recovery, network lifecycle
management, and the full enterprise operations capstone lab series.*
