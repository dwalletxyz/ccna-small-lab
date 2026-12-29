# Top-Level Enterprise Operations — Complete Study Guide (Logical Order)

> **Series:** Enterprise Operations Study Path — Level 3 of 3 (Final)
>
> **Prerequisites — read these first:**
> - `basic-enterprise-operations.md` — NOC, ITIL, DNA Center fundamentals, SNMP, syslog,
>   NetFlow, change management, 6-step monitoring stack build, Lab 1.
> - `advanced-enterprise-operations.md` — DNA Center SWIM/templates/assurance, SD-WAN Day 2
>   operations, IP SLA, EEM automation, Flexible NetFlow, HA operations, Labs 2 and 3.
>
> **This file covers everything not already in those two documents.** Cross-references point
> back to them rather than repeating content.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important operations lesson:

Before implementing any top-level automation or AI-driven feature, ask yourself:

1. Is the full monitoring baseline (Levels 1 and 2) in place and healthy?
2. What data does this tool consume — and is that data being collected accurately?
3. What is the blast radius if the automation makes a wrong decision?

---

## How This File Fits in the Study Path

```
basic-enterprise-operations.md         → monitoring stack, SNMP, syslog, basic DNA Center
advanced-enterprise-operations.md      → SWIM, SD-WAN Day 2, IP SLA, EEM, FNF, HA
  ↓
top-level-enterprise-operations.md     ← YOU ARE HERE
  ↓
Further reading: network_security_engineer.md, ccna.md, resources/osi-layer.md
```

---

## Overview

This file covers the operational ceiling of enterprise networking:

1. **DNA Center as a Platform** — the REST API: authenticate, query device inventory, webhooks.
2. **AIOps and AI-Driven Operations** — Cisco AI Network Analytics, Cisco ThousandEyes.
3. **Cisco Crosswork** — topology, change automation, NSO integration.
4. **Disaster Recovery and Business Continuity** — RTO/RPO, OOB management, backup/restore.
5. **Network Lifecycle Management** — EoL/EoS planning, software release strategy, PSIRT.
6. **Full OSI Master Table** — per-layer: operational tool, failure mode, automated response,
   verification command.
7. **Numbered Logical Order** — reactive → proactive → predictive → automated maturity path.
8. **Labs 4, 5, and 6** — DNA Center REST API, EEM + IP SLA capstone, full operations capstone.

---

## Part 1 — Cisco DNA Center as a Platform

### Section 1A — Why the REST API Matters

DNA Center is not just a GUI — it exposes a full REST API that allows external systems
(Python scripts, ServiceNow, Ansible, custom dashboards) to query inventory, trigger workflows,
and receive notifications programmatically. The API is the foundation of network automation at
enterprise scale.

```
Traditional model:
  Engineer → browser → DNA Center GUI → southbound → devices

API model:
  Python script → HTTP POST/GET → DNA Center REST API → southbound → devices
  Ansible playbook → REST → DNA Center → devices
  ServiceNow workflow → REST → DNA Center → devices
```

**API base URL:**
```
https://<DNA-Center-IP>/dna/intent/api/v1/
```

The `/dna/intent/` path is the **Intent API** — the high-level, intent-abstracted set of
endpoints. A separate `/dna/system/api/v1/` path provides system-level and integration APIs.

---

### Section 1B — Intent API vs Integration API

| API family | Path prefix | Purpose |
|---|---|---|
| Intent API | `/dna/intent/api/v1/` | Day-to-day operations: device inventory, topology, issues, templates, compliance |
| Integration API | `/dna/system/api/v1/` | Platform integration: users, roles, webhooks, event subscriptions |
| Multivendor | `/api/v1/` (via Cisco Spaces, etc.) | Third-party ecosystem connectors |

**Common Intent API endpoints:**

| Endpoint | Method | Returns |
|---|---|---|
| `/dna/intent/api/v1/network-device` | GET | List of all managed devices |
| `/dna/intent/api/v1/network-device/{id}` | GET | Single device details |
| `/dna/intent/api/v1/topology/physical-topology` | GET | Physical topology graph |
| `/dna/intent/api/v1/issues` | GET | Active assurance issues |
| `/dna/intent/api/v1/template-programmer/template` | GET | Template list |
| `/dna/intent/api/v1/compliance/detail` | GET | Compliance check results |

---

### Section 1C — Authentication Walkthrough

DNA Center uses token-based authentication. Every API session starts by calling the auth
endpoint to receive a Bearer token, then includes that token in all subsequent requests.

**Authentication flow:**

```
1. Client → POST /dna/system/api/v1/auth/token
            Authorization: Basic base64(username:password)
            Content-Type: application/json

2. DNA Center → 200 OK
                { "Token": "eyJhbGciOiJSUzI1NiIs..." }

3. Client → GET /dna/intent/api/v1/network-device
            X-Auth-Token: eyJhbGciOiJSUzI1NiIs...

4. DNA Center → 200 OK
                { "response": [ { "hostname": "...", ... } ] }
```

Tokens expire (default: 1 hour). Your script must re-authenticate when it receives a 401
Unauthorized response.

---

### Section 1D — Python REST API Example (Annotated)

This script authenticates to the Cisco DevNet always-on DNA Center sandbox, retrieves the
device list, and prints hostname, management IP, and platform for each device.

**Cisco DevNet Always-On Sandbox:**
- URL: `https://sandboxdnac.cisco.com`
- Username: `devnetuser`
- Password: `Cisco123!`
- Note: the sandbox is shared and read-only. Data changes between sessions. No registration
  required for read-only API calls.

```python
#!/usr/bin/env python3
"""
DNA Center Device Inventory — Basic REST API Example
Connects to the Cisco DevNet always-on sandbox.
Requires: requests library  (pip install requests)
"""

import requests                        # standard HTTP library for Python
import json                            # for pretty-printing the response
import urllib3                         # to suppress TLS certificate warnings

# Suppress InsecureRequestWarning — the sandbox uses a self-signed certificate.
# In production, use a trusted CA cert and remove this suppression.
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

# ── Configuration ────────────────────────────────────────────────────────────
DNAC_URL  = "https://sandboxdnac.cisco.com"   # DevNet always-on sandbox base URL
USERNAME  = "devnetuser"                       # sandbox username
PASSWORD  = "Cisco123!"                        # sandbox password
VERIFY_TLS = False                             # False = accept self-signed cert
                                               # True  = verify against CA (use in production)

# ── Step 1: Authenticate and retrieve a token ────────────────────────────────
def get_auth_token(base_url, username, password, verify):
    """
    POST to the auth endpoint.
    Returns the token string on success; raises an exception on failure.
    """
    auth_url = f"{base_url}/dna/system/api/v1/auth/token"

    response = requests.post(
        auth_url,
        auth=(username, password),         # HTTP Basic Auth — requests encodes base64 automatically
        headers={"Content-Type": "application/json"},
        verify=verify                       # TLS certificate verification flag
    )

    if response.status_code == 200:
        token = response.json()["Token"]   # extract the token from the JSON response body
        print(f"[+] Authentication successful. Token (first 20 chars): {token[:20]}...")
        return token
    else:
        raise Exception(
            f"[-] Authentication failed: HTTP {response.status_code} — {response.text}"
        )


# ── Step 2: Retrieve the device list ─────────────────────────────────────────
def get_network_devices(base_url, token, verify):
    """
    GET /dna/intent/api/v1/network-device
    Returns the list of device objects from the response.
    """
    devices_url = f"{base_url}/dna/intent/api/v1/network-device"

    response = requests.get(
        devices_url,
        headers={
            "X-Auth-Token": token,          # token from Step 1 — required on every request
            "Content-Type": "application/json"
        },
        verify=verify
    )

    if response.status_code == 200:
        devices = response.json()["response"]  # the device list is under the "response" key
        return devices
    else:
        raise Exception(
            f"[-] Device list request failed: HTTP {response.status_code} — {response.text}"
        )


# ── Step 3: Print a formatted device table ───────────────────────────────────
def print_device_table(devices):
    """
    Prints a formatted table: hostname, management IP, platform model, software version.
    """
    if not devices:
        print("[-] No devices returned by DNA Center.")
        return

    print(f"\n{'=' * 80}")
    print(f"  DNA CENTER DEVICE INVENTORY — {len(devices)} devices found")
    print(f"{'=' * 80}")
    print(f"  {'Hostname':<30} {'Mgmt IP':<18} {'Platform':<25} {'SW Version'}")
    print(f"  {'-' * 75}")

    for device in devices:
        hostname    = device.get("hostname",          "N/A")
        mgmt_ip     = device.get("managementIpAddress", "N/A")
        platform    = device.get("platformId",         "N/A")
        sw_version  = device.get("softwareVersion",    "N/A")

        print(f"  {hostname:<30} {mgmt_ip:<18} {platform:<25} {sw_version}")

    print(f"{'=' * 80}\n")


# ── Main execution ────────────────────────────────────────────────────────────
if __name__ == "__main__":
    try:
        # Step 1 — Get the auth token
        token = get_auth_token(DNAC_URL, USERNAME, PASSWORD, VERIFY_TLS)

        # Step 2 — Get the device list (uses the token)
        devices = get_network_devices(DNAC_URL, token, VERIFY_TLS)

        # Step 3 — Display the results
        print_device_table(devices)

    except Exception as error:
        print(f"\n[ERROR] {error}")
```

**Setup instructions for the DevNet sandbox:**

```
1. Install Python 3.8+ (python3 --version to verify)
2. Install the requests library:
       pip install requests
3. Save the script as dnac_inventory.py
4. Run:
       python3 dnac_inventory.py
5. Expected output:
       [+] Authentication successful. Token (first 20 chars): eyJhbGciOiJSUzI1Ni...
       ======================================================
         DNA CENTER DEVICE INVENTORY — 10 devices found
       ======================================================
         Hostname                       Mgmt IP           Platform                  SW Version
         -------------------------------------------------------------------------
         asr1001x.abc.inc               10.10.20.81       ASR1001-X                 16.11.1b
         cat_9k_1.abc.inc               10.10.20.82       C9KV-UADP-8P              16.12.1s
         ...
```

> **Packet Tracer note:** DNA Center itself is not available in Packet Tracer. Use this script
> against the DevNet always-on sandbox. The sandbox is free, requires no registration for
> read-only use, and runs continuously. URL and credentials are verified accurate as of 2024;
> check `developer.cisco.com/docs/dna-center/` for updated sandbox details.

---

### Section 1E — Webhooks and Event Notifications

Instead of polling DNA Center for issues repeatedly, webhooks let DNA Center push notifications
to your systems the moment an event occurs.

**Webhook configuration in DNA Center:**

```
DNA Center → System → Settings → External Services → Destinations
  → Add: Type = REST (Webhook)
         URL = https://your-server.company.com/dnac-events
         Method = POST
         Auth = None / Basic / Token (match your receiver)
         Headers: Content-Type: application/json
         → Save

DNA Center → Platform → Developer Toolkit → Event Management
  → Select event types to subscribe (issue created, device down, compliance failure)
  → Assign the webhook destination
  → Activate subscription
```

**Webhook payload example (JSON POST body DNA Center sends):**
```json
{
  "version": "1.0.0",
  "instanceId": "ea6e28c5-b7f3-43a2-9e5f-2b0a7e8c1234",
  "eventId": "NETWORK-NOC-EVENT-5004",
  "namespace": "ASSURANCE",
  "name": "Physical Link Down",
  "description": "Physical Link Down on interface GigabitEthernet1/0/1",
  "type": "NETWORK",
  "category": "ALERT",
  "domain": "Availability",
  "subDomain": "Physical Layer",
  "severity": 1,
  "source": "Assurance",
  "timestamp": 1703764800000,
  "details": {
    "deviceName": "core-switch-01",
    "ipAddress": "10.10.0.5",
    "interface": "GigabitEthernet1/0/1"
  }
}
```

---

## Part 2 — AIOps and AI-Driven Operations

### Section 2A — Cisco AI Network Analytics

AI Network Analytics is embedded in DNA Center Assurance. It uses machine learning models
trained on the telemetry from the managed network to detect anomalies and generate predictive
insights without requiring manual threshold configuration.

**What it does:**

| Feature | How it works | Operational value |
|---|---|---|
| Baselining | Builds per-device, per-metric behavioral models automatically over 7–14 days | No manual threshold tuning — the model learns what "normal" is |
| Anomaly detection | Flags deviations from the learned baseline in real time | Catches subtle degradation that static thresholds miss |
| Root cause analysis | Correlates multiple anomalies to identify the most likely cause | Reduces MTTR by giving Tier 1 a probable cause, not just a symptom list |
| Predictive insights | Forecasts when a resource (memory, storage, capacity) will reach critical level | Enables planned maintenance before an outage |
| Peer comparison | Compares a device's behavior to similar devices in the network | Identifies configuration drift or hardware issues unique to one device |

**Accessing AI Analytics in DNA Center:**
```
DNA Center → Assurance → Intelligent Network Analytics
  → Anomaly Explorer: timeline of detected anomalies per site/device
  → Insight Center: predictive insights sorted by urgency
  → Issue Detail: AI-generated probable cause + suggested remediation steps
```

---

### Section 2B — Cisco ThousandEyes

ThousandEyes is Cisco's internet and cloud monitoring platform. Where DNA Center monitors the
internal network (devices, links, routing), ThousandEyes monitors the network *outside* your
control — the internet, cloud providers (AWS, Azure, Microsoft 365), SaaS applications, and
BGP routing.

**ThousandEyes agent types:**

| Agent type | Runs on | Monitors |
|---|---|---|
| Cloud Agent | Cisco-operated nodes worldwide | Internet paths from external vantage points |
| Enterprise Agent | Physical or VM deployed in your network | The path from your sites to external services |
| Endpoint Agent | Installed on end-user workstations/laptops | The end-user experience from their actual device |

**What ThousandEyes measures:**

| Test type | Measures | Use case |
|---|---|---|
| Agent-to-Server | Latency, loss, jitter, path trace | General reachability to any IP/hostname |
| HTTP Server | HTTP response code, response time, fetch time | Web application availability |
| BGP Route Visualization | BGP path changes, route hijacks, prefix withdrawal | Internet routing health |
| DNS Server | DNS resolution time, response correctness | DNS infrastructure health |
| FTP | File transfer time | Backup/distribution server reachability |

**BGP routing visibility** is a ThousandEyes differentiator: it aggregates BGP routing tables
from hundreds of globally distributed BGP monitors and can detect route hijacks, leaks, and
path changes affecting your prefixes — invisible to any internal monitoring tool.

> **OSI Layer callout:** ThousandEyes operates at L3 (IP path analysis), L4 (TCP/UDP test
> traffic), and L7 (HTTP/DNS application tests). Its BGP monitoring is specifically L3 control-
> plane visibility from an external perspective.

**Integration with DNA Center:**
ThousandEyes integrates with DNA Center Assurance to provide external path context alongside
internal device health. When DNA Center shows a client can't reach an application, ThousandEyes
shows whether the problem is in the internal network, at the ISP, at the CDN, or at the
application origin.

---

## Part 3 — Cisco Crosswork Network Automation

### Section 3A — What Crosswork Is

Crosswork is Cisco's carrier-grade (SP and large enterprise) network automation platform. While
DNA Center targets campus/branch/SD-WAN, Crosswork targets WAN core, service provider, and
complex multi-domain environments.

**Crosswork components:**

| Component | Purpose |
|---|---|
| Crosswork Network Controller | Topology visualization, segment routing, traffic engineering |
| Crosswork Health Insights | Telemetry-based health monitoring and anomaly detection |
| Crosswork Change Automation | Pre-tested, pre-validated configuration change playbooks |
| Crosswork Optimization Engine | Automated traffic engineering optimization |

---

### Section 3B — NSO (Network Services Orchestrator) Integration

NSO is Cisco's service orchestration platform — it abstracts device configuration into
service models. When an operator defines a "VPN service," NSO translates that into the correct
device-specific configuration for every device in the service path, regardless of vendor or OS.

```
Operator request: "Create L3VPN between Site A and Site B"
       ↓
NSO Service Model (YANG data model for L3VPN)
       ↓
NSO generates device-specific config:
  - IOS-XE config for site A PE router
  - NX-OS config for DC switch
  - ASA config for firewall
       ↓
NSO pushes config via NETCONF/YANG to each device simultaneously
       ↓
NSO tracks all changes in a transaction log — full rollback available
```

**NSO with Crosswork Change Automation:**
```
Crosswork Change Automation → Playbook Designer
  → Define pre-checks (verify BGP state, interface health)
  → Define change actions (call NSO to push service config)
  → Define post-checks (verify new BGP routes, test connectivity)
  → Schedule during maintenance window
  → Crosswork executes playbook with automatic rollback if post-checks fail
```

---

## Part 4 — Disaster Recovery and Business Continuity

### Section 4A — RTO and RPO for Network Infrastructure

**RTO (Recovery Time Objective):** the maximum acceptable time for the network to be restored
after a failure. An RTO of 2 hours means the business can tolerate a 2-hour network outage.

**RPO (Recovery Point Objective):** the maximum acceptable age of the last backup. An RPO of
1 day means losing up to 24 hours of configuration changes is acceptable.

| Component | Typical RTO | Typical RPO | Mechanism |
|---|---|---|---|
| Core/distribution switch | < 1 minute | Near-zero | VSS/StackWise, ISSU, NSF |
| WAN router | 2–5 minutes | < 1 day | IP SLA failover, floating static, BGP GR |
| SD-WAN fabric | < 30 seconds | Config in vManage | BFD fast failure, automatic OMP reroute |
| DNA Center platform | 2–4 hours (single node) | < 1 day | 3-node HA cluster, snapshot backup |
| Configuration backup | N/A (restore drive RTO) | 24 hours | Archive + TFTP/SCP scheduled backup |

---

### Section 4B — Out-of-Band (OOB) Management

OOB management means managing devices through a path that is completely separate from the
production network. When the production network is down, the OOB path is still available.

**OOB architecture:**

```
Production network   ←── manages via SSH/SNMP ───→  Network devices
                                                             ↑
Out-of-band network  ←── manages via console/IPMI ──→  Console servers
(separate management                                   (Cisco Catalyst CSR,
 VLAN or dedicated                                      OpenGear CM4100, etc.)
 network segment)                                            ↑
                                                       CIMC / iDRAC / iLO
                                                       (server IPMI interfaces)
```

**Console servers** provide remote console port access to network device CON ports — the
equivalent of plugging in a physical console cable, but accessible over IP from the OOB network.

**Cisco CIMC (Cisco Integrated Management Controller):** the out-of-band management interface
on Cisco UCS servers (including DNA Center appliances). Accessible on a dedicated CIMC port.

**OOB access in IOS (AUX port as backup console):**
```
Router(config)# line aux 0
Router(config-line)# password <strong-pass>
Router(config-line)# login local
Router(config-line)# exec-timeout 5 0
Router(config-line)# transport input telnet
!   AUX port typically uses an async modem or console server — not SSH-capable in all configs
```

---

### Section 4C — Backup and Restore Procedures

**Complete configuration backup sequence:**

```
! 1 — Manual backup before any change
R1# copy running-config tftp://10.10.0.50/backups/R1-prechange-20240115.cfg
!   Prompts for confirmation; transfers via TFTP

! 2 — Verify the backup arrived on the TFTP server
!   (check the server filesystem or syslog for TFTP transfer complete)

! 3 — Save running config to startup
R1# copy running-config startup-config

! 4 — Scheduled archive backup (from basic-enterprise-operations.md Part 6B)
R1(config)# archive
R1(config-archive)# path tftp://10.10.0.50/archive/$h-$t
!                                                  ^^^ $t = timestamp substitution
R1(config-archive)# write-memory
R1(config-archive)# time-period 1440
!                              ^^^^ every 24 hours (1440 minutes)
```

**Restore from backup:**

```
! Restoring startup config from TFTP (device must be reachable)
R1# copy tftp startup-config
Address or name of remote host []? 10.10.0.50
Source filename []? backups/R1-prechange-20240115.cfg
Destination filename [startup-config]?   ← press Enter
Accessing tftp://10.10.0.50/backups/R1-prechange-20240115.cfg...
Loading R1-prechange-20240115.cfg from 10.10.0.50 (via GigabitEthernet0/0): !
[OK - 4823 bytes]
4823 bytes copied in 0.093 secs (51860 bytes/sec)
R1# reload
!   Reload to boot into the restored startup config
```

**DNA Center configuration backup:**
```
DNA Center → System → Backup & Restore
  → Schedule Backup
  → Location: remote NFS share or local
  → Frequency: daily
  → Retention: 7 days

! Restore:
DNA Center → System → Backup & Restore → Restore → Select backup file
```

---

## Part 5 — Network Lifecycle Management

### Section 5A — End-of-Life and End-of-Sale Planning

Cisco follows a formal EoL (End-of-Life) process for hardware and software:

| Milestone | Meaning | Action required |
|---|---|---|
| End of Sale (EoS) | No new units can be ordered | Begin planning replacement |
| End of SW Maintenance (EoSWM) | No more software updates/patches | Plan software migration or accept risk |
| End of Security Vulnerability Support | No more PSIRT advisories or CVE fixes | Highest risk — upgrade or isolate device |
| Last Day of Support (LDoS) | Cisco TAC support ends entirely | Full replacement required |

**Where to check EoL status:**
```
https://www.cisco.com/c/en/us/products/eos-eol-policy.html
!   Search by product ID or software version
!   Also: DNA Center → Design → Software Image Management → EoL Status column
```

---

### Section 5B — Software Release Train Strategy

Cisco IOS-XE follows a train-based release model:

| Track | Name | Stability | Use case |
|---|---|---|---|
| **ED** (Extended Deployment) | Deferred Maintenance | High — most field testing | Production networks wanting stability |
| **MD** (Maintenance Deployment) | Long-term support | Very high — maximum stability | Regulated environments, critical infrastructure |
| Polaris / Gibraltar / Amsterdam | Train names | Varies by train | Match to platform-specific guidance |

**Release naming example:** `16.12.4a`
```
16     = major version (IOS-XE generation)
12     = minor version (feature set)
4      = maintenance release (bug fixes only)
a      = rebuild (critical fix applied to maintenance release)
```

**Release selection guidance:**
```
[ ] Check the release notes for the specific platform (C9300, ISR4451, etc.)
[ ] Verify the release is "Suggested" or "MD" on the Cisco Software Download page
[ ] Cross-reference with any active PSIRT advisories for that version
[ ] Test in a lab environment before production deployment
[ ] Schedule SWIM-based upgrade via DNA Center for consistency
```

---

### Section 5C — Cisco PSIRT Security Advisory Process

**PSIRT (Product Security Incident Response Team)** publishes security advisories when
vulnerabilities are discovered in Cisco products.

**Advisory severity levels (CVSS-based):**

| Severity | CVSS Score | Typical response time |
|---|---|---|
| Critical | 9.0–10.0 | Emergency patch within 1 business day |
| High | 7.0–8.9 | Patch within 7–14 days |
| Medium | 4.0–6.9 | Patch in next maintenance window |
| Low | 0.1–3.9 | Address in next planned upgrade |

**Where to find PSIRT advisories:**
```
https://tools.cisco.com/security/center/publicationListing.x
!   Subscribe to email alerts for specific product families
!   Also: DNA Center → Tools → PSIRT → View active advisories for managed devices
```

**Automated patching via DNA Center SWIM:**
```
DNA Center → Design → Software Image Management → PSIRT
  → Devices with active advisories are flagged automatically
  → Golden Image update: select the PSIRT-clean version → Tag as Golden
  → Provision → Software Images → Distribute + Activate affected devices
```

---

## Part 6 — Full OSI Model Integration: Master Enterprise Operations Table

For each of the 7 OSI layers: the operational tool that monitors it, the failure mode it
detects, the automated response mechanism available, and the verification command.

| OSI Layer | Layer Name | Operational Tool / Feature | Failure Mode Detected | Automated Response | Verification Command |
|---|---|---|---|---|---|
| **L1** | Physical | `show interfaces` DOM, SNMP ifOperStatus trap | CRC errors, optic power low, transceiver failure, cable fault | EEM syslog trigger → alert NOC; SNMP linkDown trap → NMS ticket | `show interfaces Gi0/0` `show controllers` |
| **L2** | Data Link | SNMP MAC table poll, STP topology change traps, RMON | MAC table overflow, STP TCN storm, duplicate MAC, duplex mismatch | EEM cli + syslog → STP root guard enable; DNA Center flags topology change | `show mac address-table` `show spanning-tree detail` |
| **L3** | Network | IP SLA icmp-echo, OMP route monitoring, OSPF/BGP syslog | Missing prefix, routing loop, OMP route loss, BFD session down | IP SLA track → floating static failover; EEM → alert + diagnostic CLI | `show ip route` `show sdwan omp routes` `show ip sla statistics` |
| **L4** | Transport | FNF flow cache, ACL hit counters, `show ip access-lists` | High TCP RST rate, port blocked, abnormal flow count, SYN flood | EEM syslog → alert; DNA Center App Experience flags app latency | `show flow monitor cache` `show ip access-lists` |
| **L5** | Session | AAA syslog, `show aaa sessions`, `show users` | Auth failures, session not established, AAA server unreachable | EEM syslog trigger → alert NOC; login block-for auto-lockout | `show aaa sessions` `show logging \| include AUTH` |
| **L6** | Presentation | DNA Center PSIRT advisory, certificate monitor | TLS cert expired, cipher downgrade, encoding mismatch | DNA Center SWIM advisory → auto-push patch; certificate alert webhook | DNA Center Assurance dashboard, `openssl s_client` |
| **L7** | Application | DNA Center App Experience, ThousandEyes HTTP test, IP SLA http | App response slow, DNS failure, HTTP 5xx, BGP route hijack | IP SLA http threshold → EEM alert; ThousandEyes → NOC notification webhook | `show ip sla statistics` ThousandEyes dashboard |

---

## Part 7 — Numbered Logical Order: Enterprise Operations Maturity Sequence

This sequence describes the progression from a reactive NOC (break-fix only) to a fully
automated, AI-driven operations model. Each stage builds on the one before it. No stage can
be skipped — an AI anomaly detection system built on bad telemetry produces bad alerts.

---

**Stage 1 — Reactive (Break-Fix)**

*What it is:* the network is monitored only when something breaks. No persistent monitoring.
Engineers log in after a user complaint and diagnose from scratch each time.

*What to implement:*
```
Step 1: Deploy SNMP v2c on all devices (basic-enterprise-operations.md Part 4B)
Step 2: Configure syslog to a central server (basic-enterprise-operations.md Part 4C)
Step 3: Enable NTP on all devices — timestamps become meaningful (Part 7, Step 1)
Step 4: Document current device inventory in a CMDB (DNA Center or spreadsheet)
```

*Why this order:* without SNMP and syslog, you are blind. Without NTP, your logs are out of
order. Without inventory, you don't know what you're responsible for.

---

**Stage 2 — Proactive (Monitoring and Alerting)**

*What it is:* the NOC sees problems before users call. Dashboards, thresholds, and alert
routing exist. Changes follow a documented change management process.

*What to implement:*
```
Step 5: Deploy an NMS (DNA Center or equivalent) — inventory, topology, alerting
Step 6: Configure SNMP traps for critical events: linkDown, bgpEstablished, ospfNbrState
Step 7: Set utilization thresholds at 70% of measured baseline (Part 5A)
Step 8: Deploy Flexible NetFlow on WAN interfaces for traffic visibility (advanced doc Part 3F)
Step 9: Configure IP SLA probes for critical paths (advanced doc Part 3B)
Step 10: Implement change management discipline: pre-checks, maintenance windows, rollbacks
```

*Why this order:* NMS before traps — the NMS needs to exist to receive them. Baseline before
thresholds — otherwise thresholds are guesses. IP SLA before EEM — the probe must be working
before you automate a response to it.

---

**Stage 3 — Predictive (AI/ML Baselining)**

*What it is:* the system predicts problems before they cause impact. AI analytics identifies
anomalies that static thresholds miss.

*What to implement:*
```
Step 11: Ensure DNA Center Assurance has ≥ 14 days of telemetry data
         (AI models need data history to build baselines — do not use on day 1)
Step 12: Enable AI Network Analytics in DNA Center Assurance
Step 13: Deploy ThousandEyes Enterprise Agents at all sites
         (configure tests to critical internal and external applications)
Step 14: Integrate DNA Center and ThousandEyes for correlated internal/external view
Step 15: Review AI-generated Insights weekly; tune dismissed vs. acknowledged issues
```

*Why this order:* 14 days of telemetry is the minimum for meaningful AI baselines. ThousandEyes
only adds value after the internal monitoring baseline is healthy — otherwise you can't
distinguish internal from external problems.

---

**Stage 4 — Automated (EEM / NSO / DNA Center)**

*What it is:* the network self-heals for defined failure scenarios. Human engineers focus on
policy and architecture, not on routine response actions.

*What to implement:*
```
Step 16: Deploy EEM applets for defined automated responses
         (WAN failover, config backup, alert escalation — advanced doc Part 3E)
Step 17: Implement DNA Center template deployment for all new device onboarding
         (zero manual CLI — every device gets the Golden Config on day 1)
Step 18: Use DNA Center SWIM for all software upgrades
         (no ad-hoc manual image management — every upgrade is tracked and compliant)
Step 19: Deploy NSO for service-level automation (new VPN, new site provisioning)
Step 20: Implement full Crosswork Change Automation for WAN changes
         (pre-check → change → post-check with automatic rollback)
```

*Why this order:* EEM handles simple, single-device reactions. DNA Center templates handle
consistent provisioning. SWIM handles software. NSO handles multi-device service changes.
Crosswork handles complex, multi-step, multi-device orchestration with safety checks. Each
layer handles a different scope; they are complementary, not competitive.

---

## Part 8 — Hands-on Lab 4: DNA Center REST API — Python Script

### Setup Instructions

```
Prerequisites:
  - Python 3.8 or newer installed (python3 --version to check)
  - pip install requests  (or: pip3 install requests)
  - Internet access to reach sandboxdnac.cisco.com

Sandbox details:
  URL:      https://sandboxdnac.cisco.com
  User:     devnetuser
  Password: Cisco123!
  Note:     The sandbox is shared — device data is real but read-only.
            It resets periodically. If authentication fails, the credentials
            may have changed; check developer.cisco.com/docs/dna-center/
```

**Save the script from Part 1D as `dnac_inventory.py` and run it:**

```bash
python3 dnac_inventory.py
```

**Expected output (device list from the sandbox):**

```
[+] Authentication successful. Token (first 20 chars): eyJhbGciOiJSUzI1Ni...

================================================================================
  DNA CENTER DEVICE INVENTORY — 10 devices found
================================================================================
  Hostname                       Mgmt IP           Platform                  SW Version
  ---------------------------------------------------------------------------
  asr1001x.abc.inc               10.10.20.81       ASR1001-X                 16.11.1b
  cat_9k_1.abc.inc               10.10.20.82       C9KV-UADP-8P              16.12.1s
  cat_9k_2.abc.inc               10.10.20.83       C9KV-UADP-8P              16.12.1s
  cs3850.abc.inc                 10.10.20.85       WS-C3850-24P-E            16.11.1a
  ...
================================================================================
```

**Extension exercise — retrieve issues:**

```python
# Add this function to the script after get_network_devices():

def get_active_issues(base_url, token, verify):
    """GET /dna/intent/api/v1/issues — returns active assurance issues."""
    issues_url = f"{base_url}/dna/intent/api/v1/issues"
    response = requests.get(
        issues_url,
        headers={"X-Auth-Token": token, "Content-Type": "application/json"},
        verify=verify
    )
    if response.status_code == 200:
        return response.json().get("response", [])
    else:
        raise Exception(f"Issues request failed: HTTP {response.status_code}")

# In __main__:
# issues = get_active_issues(DNAC_URL, token, VERIFY_TLS)
# print(f"\nActive issues: {len(issues)}")
# for issue in issues[:5]:                      # print first 5
#     print(f"  [{issue.get('priority','?')}] {issue.get('name','?')}")
```

---

## Part 9 — Hands-on Lab 5: EEM + IP SLA Capstone (3-Device Topology)

### Lab Topology

```
ISP-Primary (simulates primary WAN)         ISP-Backup (simulates backup WAN)
  10.20.0.1/30                                 10.30.0.1/30
       |                                              |
   WAN-Gi0/0                                    WAN-Gi0/1
       |____________ R1 (Branch Router) ___________|
                          |
                       LAN-Gi0/2
                          |
                   10.10.0.0/24
                          |
                       LAN-PC
                    10.10.0.100/24
```

**Packet Tracer setup:**
- 3 × 2911 Routers (R1, ISP-Primary, ISP-Backup)
- 1 × PC (LAN-PC)

**Goal:** IP SLA monitors the primary WAN gateway. EEM automatically switches the default
route to ISP-Backup when primary fails, and restores it when primary recovers.

---

### Lab Step 1 — Configure ISP routers

```
ISP-Primary> enable
ISP-Primary# configure terminal
ISP-Primary(config)# hostname ISP-Primary
ISP-Primary(config)# interface GigabitEthernet 0/0
ISP-Primary(config-if)# ip address 10.20.0.1 255.255.255.252
ISP-Primary(config-if)# no shutdown
ISP-Primary(config-if)# exit
ISP-Primary(config)# ip route 0.0.0.0 0.0.0.0 Null0
!   Null0 route prevents R1 traffic from bouncing back — simulates upstream routing
```

```
ISP-Backup> enable
ISP-Backup# configure terminal
ISP-Backup(config)# hostname ISP-Backup
ISP-Backup(config)# interface GigabitEthernet 0/0
ISP-Backup(config-if)# ip address 10.30.0.1 255.255.255.252
ISP-Backup(config-if)# no shutdown
ISP-Backup(config-if)# exit
ISP-Backup(config)# ip route 0.0.0.0 0.0.0.0 Null0
```

---

### Lab Step 2 — Configure R1

```
R1> enable
R1# configure terminal
R1(config)# hostname R1

R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip address 10.20.0.2 255.255.255.252
R1(config-if)# description PRIMARY-WAN
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip address 10.30.0.2 255.255.255.252
R1(config-if)# description BACKUP-WAN
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface GigabitEthernet 0/2
R1(config-if)# ip address 10.10.0.1 255.255.255.0
R1(config-if)# description LAN
R1(config-if)# no shutdown
R1(config-if)# exit
```

---

### Lab Step 3 — Configure IP SLA for primary WAN health

```
R1(config)# ip sla 10
R1(config-ip-sla)# icmp-echo 10.20.0.1 source-interface GigabitEthernet 0/0
R1(config-ip-sla)# frequency 10
R1(config-ip-sla)# timeout 3000
R1(config-ip-sla)# exit

R1(config)# ip sla schedule 10 life forever start-time now

R1(config)# track 10 ip sla 10 reachability
!           Track object 10 follows IP SLA 10
```

---

### Lab Step 4 — Configure tracked default route and floating backup

```
R1(config)# ip route 0.0.0.0 0.0.0.0 10.20.0.1 track 10
!           Primary default: via ISP-Primary, only when track 10 is UP

R1(config)# ip route 0.0.0.0 0.0.0.0 10.30.0.1 254
!           Backup default: via ISP-Backup, AD 254 (only used when primary track DOWN)
```

---

### Lab Step 5 — Configure EEM applets for alerting

```
R1(config)# event manager applet PRIMARY-WAN-FAIL
R1(config-applet)# event track 10 state down
R1(config-applet)# action 1.0 syslog priority critical msg "FAILOVER: Primary WAN DOWN. Default route now via ISP-Backup 10.30.0.1"
R1(config-applet)# action 2.0 syslog priority critical msg "IP SLA 10 track DOWN — WAN gateway 10.20.0.1 unreachable"
R1(config-applet)# exit

R1(config)# event manager applet PRIMARY-WAN-RESTORE
R1(config-applet)# event track 10 state up
R1(config-applet)# action 1.0 syslog priority notice msg "RESTORE: Primary WAN UP. Default route restored via ISP-Primary 10.20.0.1"
R1(config-applet)# action 2.0 syslog priority notice msg "IP SLA 10 track UP — primary path restored, backup route de-preferred"
R1(config-applet)# exit
```

---

### Lab Step 6 — Verify baseline

```
R1# show ip sla statistics
!   Operation 10: return code OK, 0 failures

R1# show track 10
!   Reachability is Up

R1# show ip route 0.0.0.0
!   Routing entry for 0.0.0.0/0
!     Known via "static", distance 1, metric 0
!     * 10.20.0.1, via GigabitEthernet0/0   ← primary is active

R1# ping 10.20.0.1
!   Success rate is 100%
```

---

### Lab Step 7 — Simulate primary WAN failure

```
ISP-Primary(config)# interface GigabitEthernet 0/0
ISP-Primary(config-if)# shutdown
```

**Wait 15–20 seconds, then verify on R1:**

```
R1# show ip sla statistics
!   Return code: Timeout

R1# show track 10
!   Reachability is Down

R1# show ip route 0.0.0.0
!   * 10.30.0.1, via GigabitEthernet0/1   ← backup is now active (AD 254 installed)

R1# show logging
!   %HA_EM-2-LOG: PRIMARY-WAN-FAIL: FAILOVER: Primary WAN DOWN. Default route now via ISP-Backup 10.30.0.1
```

---

### Lab Step 8 — Restore primary WAN

```
ISP-Primary(config-if)# no shutdown
```

**Wait 15 seconds, then verify:**

```
R1# show ip route 0.0.0.0
!   * 10.20.0.1, via GigabitEthernet0/0   ← primary restored, AD 1 wins again

R1# show logging
!   %HA_EM-5-LOG: PRIMARY-WAN-RESTORE: RESTORE: Primary WAN UP.
```

---

### Lab 5 Verification Checklist

```
[ ] show ip sla statistics — SLA 10 OK at baseline, Timeout during failure
[ ] show track 10 — transitions Up → Down → Up matching ISP-Primary interface state
[ ] show ip route 0.0.0.0 — primary route (AD 1) active at baseline; backup (AD 254) during failure
[ ] show event manager policy registered — both applets registered
[ ] show logging — EEM CRITICAL syslog on failure, NOTICE syslog on restoration
[ ] Running-config saved after all configuration is complete
```

---

## Part 10 — Hands-on Lab 6: Full Enterprise Operations Capstone

### Lab Topology

```
ISP-Router                 Core-R1                 Dist-R2               LAN-PC
 10.20.0.1/30  ──────── 10.20.0.2/30  ────────  10.10.0.2/24  ───────  10.10.0.100/24
 (8.8.8.8/32              10.10.0.1/24
  loopback)
                      NMS-Server (syslog + SNMP + NetFlow collector)
                        10.20.0.100/24 (connected to Core-R1 Gi0/2)
```

**Goal:** Apply SNMP, syslog, NetFlow, IP SLA, and EEM in dependency order across two
routers. This capstone confirms all skills from all three files work together.

---

### Configuration sequence (dependency order)

**Phase 1 — Foundation (Core-R1 and Dist-R2)**

```
! Both routers: hostname, NTP, timestamps
Core-R1(config)# hostname Core-R1
Core-R1(config)# ntp server 10.20.0.100 prefer
Core-R1(config)# service timestamps log datetime msec

Dist-R2(config)# hostname Dist-R2
Dist-R2(config)# ntp server 10.20.0.100 prefer
Dist-R2(config)# service timestamps log datetime msec
```

**Phase 2 — Syslog (after NTP is synchronized)**

```
Core-R1(config)# logging buffered 51200 informational
Core-R1(config)# logging host 10.20.0.100
Core-R1(config)# logging trap informational

Dist-R2(config)# logging buffered 51200 informational
Dist-R2(config)# logging host 10.20.0.100
Dist-R2(config)# logging trap informational
```

**Phase 3 — SNMP (after syslog, so SNMP auth failures are logged)**

```
Core-R1(config)# snmp-server community N0C-R0 ro
Core-R1(config)# snmp-server host 10.20.0.100 version 2c N0C-R0
Core-R1(config)# snmp-server enable traps snmp linkdown linkup

Dist-R2(config)# snmp-server community N0C-R0 ro
Dist-R2(config)# snmp-server host 10.20.0.100 version 2c N0C-R0
Dist-R2(config)# snmp-server enable traps snmp linkdown linkup
```

**Phase 4 — Flexible NetFlow on Core-R1 WAN interface**

```
Core-R1(config)# flow record CAPSTONE-RECORD
Core-R1(config-flow-record)# match ipv4 source address
Core-R1(config-flow-record)# match ipv4 destination address
Core-R1(config-flow-record)# match ipv4 protocol
Core-R1(config-flow-record)# match transport source-port
Core-R1(config-flow-record)# match transport destination-port
Core-R1(config-flow-record)# collect counter bytes
Core-R1(config-flow-record)# collect counter packets
Core-R1(config-flow-record)# exit

Core-R1(config)# flow exporter CAPSTONE-EXP
Core-R1(config-flow-exporter)# destination 10.20.0.100
Core-R1(config-flow-exporter)# source GigabitEthernet 0/0
Core-R1(config-flow-exporter)# transport udp 9995
Core-R1(config-flow-exporter)# exit

Core-R1(config)# flow monitor CAPSTONE-MON
Core-R1(config-flow-monitor)# record CAPSTONE-RECORD
Core-R1(config-flow-monitor)# exporter CAPSTONE-EXP
Core-R1(config-flow-monitor)# exit

Core-R1(config)# interface GigabitEthernet 0/0
Core-R1(config-if)# ip flow monitor CAPSTONE-MON input
Core-R1(config-if)# ip flow monitor CAPSTONE-MON output
Core-R1(config-if)# exit
```

**Phase 5 — IP SLA + EEM on Core-R1**

```
Core-R1(config)# ip sla 100
Core-R1(config-ip-sla)# icmp-echo 10.20.0.1 source-interface GigabitEthernet 0/0
Core-R1(config-ip-sla)# frequency 15
Core-R1(config-ip-sla)# timeout 3000
Core-R1(config-ip-sla)# exit
Core-R1(config)# ip sla schedule 100 life forever start-time now

Core-R1(config)# track 100 ip sla 100 reachability

Core-R1(config)# ip route 0.0.0.0 0.0.0.0 10.20.0.1 track 100

Core-R1(config)# event manager applet CAPSTONE-WAN-DOWN
Core-R1(config-applet)# event track 100 state down
Core-R1(config-applet)# action 1.0 syslog priority critical msg "CAPSTONE ALERT: WAN DOWN - ISP unreachable"
Core-R1(config-applet)# exit

Core-R1(config)# event manager applet CAPSTONE-WAN-UP
Core-R1(config-applet)# event track 100 state up
Core-R1(config-applet)# action 1.0 syslog priority notice msg "CAPSTONE NOTICE: WAN RESTORED - ISP reachable"
Core-R1(config-applet)# exit
```

---

### End-to-End Verification Checklist

```
Phase 1 — Foundation
[ ] show ntp status (Core-R1) — Clock is synchronized
[ ] show ntp status (Dist-R2) — Clock is synchronized
[ ] show logging — timestamps appear as human-readable datetime

Phase 2 — Syslog
[ ] show logging (Core-R1) — Logging to 10.20.0.100 shown, message count > 0
[ ] show logging (Dist-R2) — Logging to 10.20.0.100 shown

Phase 3 — SNMP
[ ] show snmp (Core-R1) — community N0C-R0, trap destination 10.20.0.100
[ ] show snmp (Dist-R2) — community N0C-R0, trap destination 10.20.0.100
[ ] Generate linkdown (shutdown Gi0/0 on Dist-R2 briefly) — SNMP trap fires

Phase 4 — NetFlow
[ ] show flow record CAPSTONE-RECORD — match/collect fields visible
[ ] show flow monitor CAPSTONE-MON cache — flows appear after traffic generation
[ ] show flow exporter CAPSTONE-EXP statistics — data records sent > 0

Phase 5 — IP SLA + EEM
[ ] show ip sla statistics — SLA 100 return code: OK
[ ] show track 100 — Reachability is Up
[ ] Shut ISP-Router Gi0/0 → show track 100 → Reachability is Down
[ ] show logging — CRITICAL EEM message visible
[ ] No shut ISP-Router Gi0/0 → show logging — NOTICE EEM message visible
[ ] show ip route 0.0.0.0 — primary route restored after ISP-Router recovery

Final
[ ] copy running-config startup-config (both routers)
[ ] show running-config | section ip sla (Core-R1) — SLA 100 visible
[ ] show running-config | section event manager (Core-R1) — both applets visible
```

---

## Part 11 — Exam Quick-Reference Table (All Three Files)

| Domain | Command | File |
|---|---|---|
| SNMP community | `snmp-server community <str> ro` | Basic |
| SNMP trap target | `snmp-server host <IP> version 2c <community>` | Basic |
| Syslog target | `logging host <IP>` | Basic |
| Syslog severity | `logging trap informational` | Basic |
| NTP server | `ntp server <IP> prefer` | Basic |
| NetFlow export | `ip flow-export destination <IP> <port>` | Basic |
| Check log buffer | `show logging` | Basic |
| Check SNMP state | `show snmp` | Basic |
| Check NetFlow cache | `show ip cache flow` | Basic |
| Check NTP | `show ntp status` | Basic |
| DNA Center discovery | GUI: Design → Network Settings → Discovery | Basic |
| SD-WAN control plane | `show sdwan control connections` | Advanced |
| SD-WAN OMP routes | `show sdwan omp routes` | Advanced |
| SD-WAN BFD tunnels | `show sdwan bfd sessions` | Advanced |
| IP SLA probe | `ip sla <id>` → `icmp-echo <IP>` | Advanced |
| IP SLA schedule | `ip sla schedule <id> life forever start-time now` | Advanced |
| IP SLA check | `show ip sla statistics` | Advanced |
| IP SLA track | `track <id> ip sla <id> reachability` | Advanced |
| Track state | `show track <id>` | Advanced |
| EEM applet | `event manager applet <name>` | Advanced |
| EEM check | `show event manager policy registered` | Advanced |
| FNF record | `flow record <name>` | Advanced |
| FNF exporter | `flow exporter <name>` | Advanced |
| FNF monitor | `flow monitor <name>` | Advanced |
| FNF attach | `ip flow monitor <name> input` | Advanced |
| FNF check | `show flow monitor <name> cache` | Advanced |
| HA redundancy | `show redundancy` | Advanced |
| Stack state | `show switch` | Advanced |
| DNA Center API auth | POST `/dna/system/api/v1/auth/token` | Top-level |
| DNA Center device list | GET `/dna/intent/api/v1/network-device` | Top-level |
| DNA Center issues | GET `/dna/intent/api/v1/issues` | Top-level |
| Config backup | `copy running-config tftp://...` | Top-level |
| Config restore | `copy tftp startup-config` | Top-level |
| Software archive | `archive` → `path tftp://.../$h` | Top-level |
| NSF (OSPF) | `router ospf 1` → `nsf cisco` | Top-level |
| BGP graceful restart | `router bgp <AS>` → `bgp graceful-restart` | Top-level |
| ISSU state | `show issu state detail` | Top-level |

---

## Part 12 — Series Summary and Study Path

This three-document series covers enterprise operations from foundational monitoring through
AI-driven automation. Here is the complete progression:

```
basic-enterprise-operations.md
  ├── NOC structure, ITIL incident/problem/change
  ├── DNA Center: IBN, architecture, discovery, hierarchy
  ├── OSI model: monitoring tools per layer
  ├── SNMP v2c/v3 configuration and verification
  ├── Syslog: severity levels, local vs remote
  ├── Traditional NetFlow: flow records, collector, exporter
  ├── RMON overview
  ├── IOS monitoring commands: show interfaces, show logging, show snmp, show ip cache flow
  ├── Change management: pre-checks, maintenance windows, archive
  ├── Logical Order: 6-step NOC monitoring stack build
  └── Lab 1: SNMP + Syslog in Packet Tracer

advanced-enterprise-operations.md
  ├── DNA Center advanced: SWIM, Jinja2/Velocity templates, compliance, Path Trace, Assurance
  ├── SD-WAN Day 2: control connections, OMP routes, BFD, app-aware policy tuning
  ├── IP SLA: icmp-echo, udp-jitter, dns, tcp-connect probes
  ├── IP SLA object tracking with floating static routes
  ├── EEM: event sources, applet configuration, cli/syslog/track/timer events
  ├── Flexible NetFlow: flow record, flow exporter, flow monitor, interface attachment
  ├── HA operations: NSF/NSR, graceful restart, VSS/StackWise, ISSU concept
  ├── Capacity planning and baseline with DNA Center Assurance reports
  ├── Updated OSI tool map (DNA Center Assurance = L2–L7, IP SLA = L3–L7, FNF = L3–L4)
  ├── Logical Order: SD-WAN Day 2 operations sequence (5 steps)
  ├── Lab 2: IP SLA + EEM in Packet Tracer
  └── Lab 3: Flexible NetFlow in Packet Tracer

top-level-enterprise-operations.md
  ├── DNA Center REST API: auth flow, Intent vs Integration API, Python script
  ├── Webhooks and event notifications
  ├── AIOps: AI Network Analytics (baselining, anomaly detection, predictive insights)
  ├── ThousandEyes: agent types, test types, BGP routing visibility
  ├── Cisco Crosswork: components, NSO integration, Change Automation
  ├── Disaster recovery: RTO/RPO, OOB management, console servers, CIMC
  ├── Backup and restore: running-config to TFTP, archive, DNA Center backup
  ├── Lifecycle management: EoL/EoS milestones, software release tracks (ED/MD)
  ├── PSIRT advisory process and SWIM-automated patching
  ├── Master OSI table: 7 layers × (tool, failure mode, automated response, verification)
  ├── Logical Order: 4-stage maturity path (reactive → proactive → predictive → automated)
  ├── Lab 4: DNA Center REST API — Python script against DevNet sandbox
  ├── Lab 5: EEM + IP SLA capstone — 3-device WAN failover topology
  └── Lab 6: Full Enterprise Operations Capstone — SNMP + syslog + FNF + IP SLA + EEM
```

**Recommended study sequence:**

1. Read `basic-enterprise-operations.md` end to end. Complete Lab 1.
2. Configure SNMP and syslog on a real IOS device or GNS3 router. Verify with `show snmp`
   and `show logging`.
3. Read `advanced-enterprise-operations.md`. Complete Labs 2 and 3.
4. Set up a 3-device GNS3 or CML topology and implement the full IP SLA + EEM failover
   from Lab 5.
5. Read this file. Run the Python REST API script (Lab 4) against the DevNet sandbox.
6. Complete Lab 6 — the capstone — confirming all five protocols in dependency order.
7. Review the master OSI table (Part 6) until you can reproduce the tool for every layer
   from memory.
8. Review the maturity stages (Part 7) and identify which stage your current lab environment
   is at.

---

## Part 13 — Golden Rules for Top-Level Enterprise Operations

> **Telemetry quality determines insight quality.** AI anomaly detection is only as good as
> the SNMP, syslog, and NetFlow data it consumes. Build the monitoring baseline first; deploy
> AI analytics after at least 14 days of clean telemetry.

> **The API is not the goal — the outcome is.** A Python script that retrieves a device list
> is not valuable by itself. It is valuable when it feeds a dashboard, triggers a workflow, or
> sends a notification. Always build toward an operational outcome.

> **RTO and RPO are business commitments, not technical guesses.** Confirm RTO/RPO numbers
> with the business before designing the HA/DR architecture. A network that recovers in
> 5 minutes is not better than one that recovers in 1 hour if the business committed to 1 hour
> and the extra cost of 5-minute recovery was not approved.

> **Never upgrade software without a rollback plan.** SWIM is safer than manual upgrades, but
> it still reloads the device. Backup the config, confirm the ISSU compatibility matrix, and
> schedule the maintenance window before triggering any activation.

> **Lifecycle management is a continuous process, not an annual review.** A device that is
> EoSWM today starts accumulating unpatched CVEs immediately. Subscribe to Cisco PSIRT alerts
> for every platform family in the network; review DNA Center's PSIRT column weekly.

> **External monitoring (ThousandEyes) is not optional for SaaS-dependent organizations.**
> If users access Microsoft 365, Salesforce, or any public cloud service, internal monitoring
> alone cannot determine whether a problem is on your network or theirs. ThousandEyes fills
> that gap.

---

*This completes the Enterprise Operations study series. Cross-reference with:*
- *`resources/network_security_engineer.md` — defense-in-depth model and SIEM integration*
- *`resources/ccna.md` — foundational routing, switching, and protocol reference*
- *`resources/osi-layer.md` — full OSI layer reference card*
