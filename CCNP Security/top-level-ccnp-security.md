# Top-Level CCNP Security — Complete Study Guide (Logical Order)

> **Series position:** This is **File 3 of 3** in the CCNP Security study trilogy.
>
> **Prerequisites — read these first (in order):**
> - `basic-ccnp-security.md` (File 1) — threat landscape, OSI security controls, ASA fundamentals, MPF, Firepower overview
> - `advanced-ccnp-security.md` (File 2) — IKEv2 VTI, DMVPN, FlexVPN, AnyConnect, ISE, SSL inspection
>
> **Next level:** CCIE Security — full-lab depth, complex multi-vendor, automation at scale

---

## Recommend these rules

- Treat every new technology through the same OSI lens: *which layer does it operate at?*
- Automation tools (Python, Ansible) are configuration tools — verify what they deploy just as you verify manual CLI configs
- Cloud security requires the same zone/trust thinking as ASA zones, applied to cloud constructs

---

## How This File Fits in Your Study Path

```
basic-ccnp-security.md              → ASA fundamentals, threat landscape, OSI table (File 1)
advanced-ccnp-security.md           → VPN deep-dive, ISE, DMVPN, SSL inspection (File 2)
  ↓
top-level-ccnp-security.md          ← YOU ARE HERE
  ↓                                    HA, cloud, Zero Trust, automation, compliance, capstone
CCIE Security                       → Full lab depth, all CCNP topics plus multi-vendor, complex scenarios
```

```
How this file aligns with your other guides
────────────────────────────────────────────
kali-logical-order/Metasploit-logial-order.md  → Section 9B maps attacker actions to defenses;
                                                  this file adds automation of those defenses
advanced-ccnp-security.md           → ISE TrustSec, DMVPN, AnyConnect built on here
basic-ccnp-security.md              → ASA, MPF, security zones extended to HA and clustering
```

| Topic in this file | OSI layer | Prerequisite |
|---|---|---|
| ASA HA (Active/Standby, Active/Active) | L3–L7 | ASA interfaces and NAT from File 1 |
| Security contexts (multi-context) | L3–L7 | Single ASA context understood (File 1) |
| Cloud security (Umbrella, CASB, SASE) | L3–L7 | Zone/trust model (File 1) |
| Zero Trust architecture | All layers | ISE, TrustSec from File 2 |
| Security automation (Python, Ansible) | L7 (management plane) | FMC REST API basics; ISE pxGrid |
| Threat hunting and SIEM | L3–L7 | NetFlow, Stealthwatch concepts |
| Compliance frameworks (PCI-DSS, HIPAA, NIST) | All layers | Full trilogy understood |
| Capstone lab | All layers | All three files completed |

---

# Part 1 — Cisco Secure Firewall Advanced: HA and Clustering

## Section 1A — Active/Standby Failover

Active/Standby is the most common ASA high-availability design. One ASA is active (passes all traffic), one is standby (passes no traffic, monitors the active unit). If the active unit fails, the standby takes over in seconds — connection state is preserved for stateful failover.

### How Failover Works

```
Active ASA                    Standby ASA
  ↕  Failover link (stateful sync) ↕
  ↕  State link (optional, separate) ↕

Active ASA passes all traffic.
Standby ASA monitors:
  - Failover link hellos (default 1 second interval)
  - Interface monitoring (each monitored interface)

If active fails:
  Standby promotes itself to active
  Takes over the IP and MAC addresses of the failed unit
  Existing TCP/UDP connections are preserved (stateful failover)
```

### Failover Configuration

```
! On both ASAs — shared configuration:
! Both must have identical hardware, software version, and interface configuration

! Active ASA:
ASA-PRIMARY(config)# failover lan unit primary              ! this ASA is the primary (preferred active)
ASA-PRIMARY(config)# failover lan interface FAILOVER GigabitEthernet 0/3   ! dedicated failover link
ASA-PRIMARY(config)# failover link FAILOVER GigabitEthernet 0/3            ! also the state link
ASA-PRIMARY(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
!                                            ^^^^^^^^ link name   ^ active IP                ^ standby IP
ASA-PRIMARY(config)# failover key SharedFailoverKey!       ! authentication between the pair
ASA-PRIMARY(config)# failover                              ! enable failover
```

```
! Standby ASA:
ASA-SECONDARY(config)# failover lan unit secondary
ASA-SECONDARY(config)# failover lan interface FAILOVER GigabitEthernet 0/3
ASA-SECONDARY(config)# failover link FAILOVER GigabitEthernet 0/3
ASA-SECONDARY(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
ASA-SECONDARY(config)# failover key SharedFailoverKey!     ! MUST match primary exactly
ASA-SECONDARY(config)# failover                            ! the secondary syncs config from primary automatically
```

### Verification

```
ASA# show failover                          ! overall failover state: Active or Standby
ASA# show failover state                    ! brief status: Primary - Active / Secondary - Standby
ASA# show failover interface                ! failover link state and IP addresses
```

**Expected output on healthy pair:**

```
ASA# show failover state
                State          Last Failure Reason      Date/Time
This host  -   Primary
               Active          None                     n/a
Other host -   Secondary
               Standby Ready   None                     n/a
```

### Testing Failover

```
! Simulate a failure by shutting an interface on the primary:
ASA-PRIMARY(config)# interface GigabitEthernet 0/0
ASA-PRIMARY(config-if)# shutdown
! The secondary promotes to Active within ~15 seconds
! Verify on secondary:
ASA-SECONDARY# show failover state          ! should now show: Primary - Active (after takeover)
! Restore:
ASA-PRIMARY(config-if)# no shutdown
! Primary becomes Standby (does not automatically take back active role unless:)
ASA-PRIMARY# failover active                ! force primary back to active role
```

## Section 1B — Active/Active Failover

Active/Active failover uses two **failover groups**, with each unit active for one group and standby for the other. This requires **multi-context mode** (Section 1C) — each context is assigned to a failover group.

| Feature | Active/Standby | Active/Active |
|---|---|---|
| Contexts required | No (works in single context) | Yes — requires multi-context mode |
| Load distribution | No — standby is idle | Yes — each unit handles traffic for some contexts |
| Complexity | Lower | Higher |
| Exam focus | CCNP primary — understand configuration | CCNP secondary — understand concept and when to use |

## Section 1C — Security Contexts (Multi-Context Mode)

Multi-context mode partitions one physical ASA into multiple virtual ASAs (contexts). Each context has its own interfaces, ACLs, NAT, and routing — from outside, each context appears to be a separate firewall.

**Use cases:**
- An MSSP (Managed Security Service Provider) uses one physical ASA to serve multiple customers — each customer gets their own context with complete isolation
- A large enterprise separates DMZ security policy from internal zone security policy on the same physical device

### Key Multi-Context Concepts

| Concept | Description |
|---|---|
| System context | The admin context that manages other contexts; has no interfaces assigned for data traffic |
| Admin context | A named context with management access; often the same as system context |
| User contexts | Named contexts with assigned interfaces and their own configuration |
| Shared interfaces | An interface can be shared among contexts using sub-interfaces (dot1q) |
| Resource classes | CPU, connections, and memory quotas per context (prevents one noisy context from starving others) |

### Enabling Multi-Context Mode

```
ASA(config)# mode multiple              ! converts to multi-context mode — WARNING: erases running config
! After reload, you are in the System context:
ASA# changeto system
ASA/system# context CUSTOMER-A
ASA/system(config-ctx)# allocate-interface GigabitEthernet 0/0.100   ! VLAN 100 to context A
ASA/system(config-ctx)# config-url disk0:/ctxA.cfg                    ! context config file location
ASA/system(config-ctx)# exit
ASA/system# changeto context CUSTOMER-A    ! switch into context A's CLI
ASA/CUSTOMER-A# show interface              ! only interfaces allocated to this context are visible
```

## Section 1D — ASA Clustering

Clustering joins multiple ASAs into a single logical device. All units pass traffic, with one elected as the **master** and the others as **data units**. Unlike Active/Standby, all units are active simultaneously — this provides both redundancy and horizontal scaling.

**Key exam points for clustering:**
- Requires Cisco Cluster Control Link (CCL) between all units
- Spanned EtherChannel (port-channel across cluster members) on the upstream switch
- Supported on ASA 5585-X and Firepower 4100/9300 series only
- Configuration is pushed from master to all data units automatically

---

# Part 2 — Cloud Security (SASE and Cloud Concentration Scope)

## Section 2A — Cloud Security Threat Model

Cloud changes the network perimeter: there is none. Instead of a physical boundary (ASA + DMZ), cloud security requires controls at the application layer, the identity layer, and the DNS/network layer.

```
Traditional model:
  Internet → [Firewall perimeter] → Internal network
  
Cloud model:
  Users anywhere → [Identity verification] → [Application layer controls] → SaaS/IaaS
  Users anywhere → [DNS-layer inspection] → [Cloud proxy/CASB] → Internet
```

## Section 2B — CASB (Cloud Access Security Broker)

A CASB sits between users and cloud services (Office 365, Salesforce, Box) to enforce security policy. It answers the question: *what cloud services are your users actually using, and are they doing so safely?*

| CASB capability | Description | Cisco product |
|---|---|---|
| Cloud application discovery | Identifies unsanctioned apps (Shadow IT) | Cisco Umbrella / SecureX |
| Data loss prevention (DLP) | Blocks sensitive data from being uploaded to unsanctioned apps | Cisco Umbrella CASB |
| Threat protection | Scans cloud-stored files for malware | Cisco Secure Cloud Analytics |
| Compliance enforcement | Enforces DLP policies for GDPR, HIPAA data in cloud storage | Umbrella CASB |

## Section 2C — Cloud-Native Firewalls: AWS Comparison

| AWS construct | Layer | What it filters | Stateful? |
|---|---|---|---|
| Security Groups | L3/L4 | Instance-level inbound and outbound rules | Yes — return traffic auto-permitted |
| Network ACLs (NACLs) | L3/L4 | Subnet-level inbound and outbound rules | No — explicit allow needed for return traffic |
| AWS WAF | L7 | HTTP/HTTPS web application traffic | Yes (session-aware) |
| AWS Gateway Load Balancer | L3–L7 | Integrates third-party virtual appliances (e.g., Cisco FTDv) | Depends on appliance |

**Mapping to ASA concepts:**
- Security Groups ≈ ASA security levels + stateful inspection (per-instance, stateful)
- NACLs ≈ ACL on a router interface (stateless, explicit deny required)
- AWS WAF ≈ FTD application inspection policy at L7

## Section 2D — Cisco Umbrella

Umbrella is a cloud-delivered security platform anchored at DNS. Every DNS query from every endpoint (wherever the user is — office, home, coffee shop) is resolved by Umbrella, which applies threat intelligence to block malicious domains before the connection is established.

**Umbrella capabilities:**

| Feature | Description | OSI layer |
|---|---|---|
| DNS-layer security | Blocks DNS queries to known malicious domains | L7 (DNS application) |
| Secure Web Gateway (SWG) | Proxy for HTTP/HTTPS; full URL filtering + SSL inspection | L7 |
| CASB | Shadow IT discovery and cloud app control | L7 |
| Cloud-delivered Firewall | IP/port-based filtering for all outbound traffic | L3/L4 |
| Intelligent Proxy | Routes to deeper inspection only when needed (by domain reputation) | L7 |

**How Umbrella blocks at DNS before a connection forms:**

```
User types: www.malware-c2.example.com
  ↓
Device sends DNS query
  ↓
Umbrella evaluates: domain in threat feed? YES → returns NXDOMAIN or sinkhole IP
  ↓
No TCP connection is ever established — the malware cannot reach its C2
```

## Section 2E — Cisco+ Secure Connect (SASE Framework)

SASE (Secure Access Service Edge) combines network connectivity and security into a single cloud-delivered service:

```
SASE components:
  Network connectivity:
    SD-WAN                → optimized path selection for branch traffic
    Secure tunnel         → encrypted connectivity for all users to SASE PoP
  
  Security controls:
    FWaaS (Firewall as a Service)   → cloud-delivered L3–L7 inspection (Umbrella cloud firewall)
    SWG (Secure Web Gateway)        → proxy + URL filter + SSL inspection (Umbrella SWG)
    CASB                            → cloud application control (Umbrella CASB)
    Zero Trust Network Access (ZTNA)→ identity-based application access (Duo + Umbrella)
```

**Why SASE matters for CCNP Security:**
Traditional models route all branch traffic back to a corporate data center for security inspection. SASE moves the inspection to the cloud PoP closest to the user, reducing latency and eliminating the hairpin. The security controls are identical — the enforcement point is different.

---

# Part 3 — Zero Trust Architecture

## Section 3A — Zero Trust Principles (NIST SP 800-207)

Zero Trust is a security philosophy: "Never trust, always verify." The traditional model trusted anything inside the network perimeter. Zero Trust eliminates the concept of a trusted interior:

| Zero Trust principle | Traditional model (failure) | Zero Trust enforcement |
|---|---|---|
| Verify explicitly | IP address inside the network = trusted | Every request must authenticate identity and device |
| Least privilege access | VLAN membership = access to everything in that VLAN | Access only to the specific resource needed, for the duration needed |
| Assume breach | Perimeter is defense; inside is safe | Monitor everything; treat east-west traffic as untrusted |
| Continuous verification | One login = session trusted for 8 hours | Re-verify on context change (new device, new location, sensitive resource) |

**NIST SP 800-207 tenets** (paraphrased):
1. All data sources and computing services are considered resources
2. All communication is secured regardless of network location
3. Access to individual enterprise resources is granted on a per-session basis
4. Access is determined by dynamic policy (identity + device health + other attributes)
5. The enterprise monitors and measures the integrity and security posture of all owned assets
6. All resource authentication and authorization is dynamic and strictly enforced before access is allowed
7. The enterprise collects as much information as possible to improve its security posture

## Section 3B — Micro-Segmentation

Micro-segmentation divides the network into small zones, enforcing policy at each zone boundary — even for east-west (server-to-server) traffic.

**Without micro-segmentation:**

```
VLAN 10 (Production servers)
  Web server (compromised) → can connect directly to → Database server (same VLAN, no L3 check)
  Lateral movement proceeds undetected
```

**With micro-segmentation (TrustSec SGT):**

```
Web server (SGT 100) → attempts connection → Database server (SGT 200)
Switch checks SGACL: SGT 100 → SGT 200: PERMIT TCP 1433 only
Any other traffic from Web server to DB server is DENIED
Lateral movement blocked even within the same VLAN
```

## Section 3C — Cisco Zero Trust Portfolio

| Use case | Cisco product | What it enforces |
|---|---|---|
| User identity verification + MFA | Cisco Duo | Multi-factor authentication before access to any application |
| Network access control | Cisco ISE | 802.1X, profiling, posture, TrustSec SGT assignment |
| DNS and cloud access | Cisco Umbrella | DNS-layer blocking, ZTNA for cloud apps |
| Workload segmentation | Cisco Secure Workload (Tetration) | Application-level micro-segmentation; east-west policy |
| Security analytics | Cisco Secure Network Analytics (Stealthwatch) | Behavioral analysis of all NetFlow data |

**Cisco Zero Trust deployment sequence:**

```
1. Establish identity foundation    → Duo MFA + AD/LDAP integration
2. Secure device access             → ISE posture assessment + certificate-based auth
3. Secure network access            → 802.1X + TrustSec SGT assignment
4. Secure cloud access              → Umbrella ZTNA + CASB
5. Monitor continuously             → Stealthwatch + SecureX correlation
```

---

# Part 4 — Security Automation (SAUTO Concentration Scope)

## Section 4A — pxGrid for ISE Integration

pxGrid (Platform Exchange Grid) is Cisco's context-sharing framework. It allows third-party security tools to subscribe to ISE events and act on them in real time.

**Example workflow:**

```
1. SIEM (Splunk) detects suspicious login pattern from IP 192.168.1.10
2. SIEM sends pxGrid message to ISE: "quarantine this device"
3. ISE sends CoA to the switch: move port to quarantine VLAN
4. Device is isolated — no manual intervention needed
```

**pxGrid enables:**
- Adaptive Network Control (ANC) — quarantine/restrict/unquarantine from any pxGrid subscriber
- Session directory sharing — SIEM can correlate IP address to username without polling ISE
- Profiling data sharing — Stealthwatch knows the device type for better behavioral modeling

## Section 4B — Cisco SecureX / XDR

SecureX is Cisco's extended detection and response (XDR) platform. It integrates data from all Cisco security products (FTD, Secure Endpoint, Umbrella, Secure Email, ISE) into a single console.

**Key SecureX capabilities:**

| Capability | Description |
|---|---|
| Threat hunting ribbon | Single search across all products by IP, domain, file hash, or username |
| Orchestration | Pre-built and custom playbooks that automate response actions across products |
| Incident management | Ticket-like incident workflow with response action log |
| Dashboard | Unified security posture view across the entire Cisco security portfolio |

## Section 4C — REST API Calls to FMC (Python)

FMC exposes a full REST API. Every configuration task available in the GUI is available via the API — access control policies, objects, intrusion policies, deployments.

**FMC REST API prerequisites:**
1. FMC is reachable from the script host (IP connectivity)
2. An FMC user account with API access enabled
3. A valid FMC license (the sandbox FMC at [DevNet Sandbox](https://devnetsandbox.cisco.com) provides a free, pre-licensed instance)
4. Python 3 with the `requests` library installed (`pip install requests`)

**DevNet sandbox note:** Cisco DevNet provides a free "FMC Sandbox" at devnetsandbox.cisco.com. Reserve an "NGFW" sandbox (usually 4-hour reservation). The API endpoint, username, and password are provided on the sandbox page. All examples below work directly against the DevNet FMC sandbox.

### Python Script: Authenticate and List Access Control Policies

```python
#!/usr/bin/env python3
"""
FMC REST API — Authenticate and list Access Control Policies
Prerequisites:
  pip install requests
  Set FMC_HOST, FMC_USER, FMC_PASSWORD to match your FMC or DevNet sandbox.
"""

import requests
import json

# ─── Configuration ───────────────────────────────────────────────────
FMC_HOST = "fmc.example.com"      # Replace with your FMC IP or DevNet sandbox hostname
FMC_USER = "admin"                 # FMC username with API access
FMC_PASSWORD = "Admin123!"         # FMC password
FMC_PORT = 443
BASE_URL = f"https://{FMC_HOST}:{FMC_PORT}/api/fmc_config/v1"
AUTH_URL = f"https://{FMC_HOST}:{FMC_PORT}/api/fmc_platform/v1/auth/generatetoken"

# Disable SSL warnings for lab/self-signed cert (remove in production)
requests.packages.urllib3.disable_warnings()

# ─── Step 1: Authenticate — get token and domain UUID ────────────────
def get_token():
    """Authenticate to FMC and return (auth_token, domain_uuid)."""
    response = requests.post(
        AUTH_URL,
        auth=(FMC_USER, FMC_PASSWORD),   # HTTP Basic auth for the token endpoint only
        verify=False                       # Set to True with a valid CA cert in production
    )
    response.raise_for_status()           # raises HTTPError if status is 4xx/5xx

    auth_token = response.headers.get("X-auth-access-token")  # token in response header
    domain_uuid = response.headers.get("DOMAIN_UUID")          # domain UUID also in header

    if not auth_token:
        raise ValueError("Authentication failed — check username/password")

    print(f"[+] Authenticated. Token acquired. Domain UUID: {domain_uuid}")
    return auth_token, domain_uuid


# ─── Step 2: List Access Control Policies ────────────────────────────
def list_access_control_policies(auth_token, domain_uuid):
    """Retrieve and print all Access Control Policy names and UUIDs."""
    url = f"{BASE_URL}/domain/{domain_uuid}/policy/accesspolicies"
    headers = {
        "X-auth-access-token": auth_token,  # bearer token from Step 1
        "Content-Type": "application/json"
    }

    response = requests.get(url, headers=headers, verify=False)
    response.raise_for_status()

    policies = response.json()   # FMC returns JSON with an "items" list

    print("\n[+] Access Control Policies:")
    print(f"{'Name':<40} {'UUID'}")
    print("-" * 80)
    for policy in policies.get("items", []):
        print(f"{policy['name']:<40} {policy['id']}")

    return policies


# ─── Main ─────────────────────────────────────────────────────────────
if __name__ == "__main__":
    token, domain = get_token()
    policies = list_access_control_policies(token, domain)
    print(f"\n[+] Total policies found: {policies.get('paging', {}).get('count', 0)}")
```

**Example output:**

```
[+] Authenticated. Token acquired. Domain UUID: e276abec-e0f2-11e3-8169-6d9ed49b625f

[+] Access Control Policies:
Name                                     UUID
────────────────────────────────────────────────────────────────────────────────
Block_All_Inbound                        005056A4-72F7-0ed3-0000-068719477177
Allow_Internal_Outbound                  005056A4-72F7-0ed3-0000-068719479214
DMZ_Web_Policy                           005056A4-72F7-0ed3-0000-068719481003

[+] Total policies found: 3
```

## Section 4D — Ansible Security Modules

Ansible automates configuration management across network devices. The Cisco-maintained Ansible collections cover ASA, IOS, and FTD.

**Install Ansible collections:**

```bash
ansible-galaxy collection install cisco.asa       # Cisco ASA modules
ansible-galaxy collection install cisco.ios       # Cisco IOS/IOS-XE modules
ansible-galaxy collection install cisco.ftd       # Cisco FTD modules
```

**Example playbook — push an ASA ACL:**

```yaml
---
# deploy_asa_acl.yml
# Apply or update an ACL on a Cisco ASA
# Usage: ansible-playbook deploy_asa_acl.yml -i inventory.yml

- name: Deploy ACL on ASA
  hosts: firewalls                        # inventory group defined in inventory.yml
  connection: network_cli                 # SSH-based connection for ASA
  gather_facts: no

  vars:
    acl_name: "OUTSIDE-IN"
    acl_entries:
      - "extended permit tcp any host 203.0.113.10 eq 80"
      - "extended permit tcp any host 203.0.113.10 eq 443"
      - "extended deny ip any any log"

  tasks:
    - name: Configure ACL entries
      cisco.asa.asa_acls:                 # cisco.asa collection module
        config:
          - acls:
              - name: "{{ acl_name }}"
                acl_type: extended
                aces: "{{ acl_entries }}"
        state: merged                     # 'merged' adds entries; 'replaced' rewrites the ACL
      notify: Save ASA config

  handlers:
    - name: Save ASA config
      cisco.asa.asa_command:
        commands:
          - write memory                  ! save after any change
```

## Section 4E — SOAR Playbook Concept

SOAR (Security Orchestration, Automation, and Response) platforms execute automated response playbooks when security events are detected. The workflow:

```
SIEM detects event
  → SOAR trigger
    → Playbook step 1: query FMC API — is source IP already blocked?
    → Playbook step 2 (if not blocked): add IP to FMC Security Intelligence block list via API
    → Playbook step 3: query ISE pxGrid — is device currently authenticated?
    → Playbook step 4 (if authenticated): send CoA to quarantine the port
    → Playbook step 5: open JIRA ticket with all gathered context
    → Playbook step 6: notify SOC analyst via Webex
Total response time: seconds instead of hours
```

---

# Part 5 — Threat Hunting and Incident Response

## Section 5A — NetFlow / IPFIX for Threat Hunting

NetFlow records metadata about every conversation: source IP, destination IP, source port, destination port, bytes, packets, start time, end time. It does not capture the payload — this is what makes it scalable for high-volume analysis.

**Cisco Stealthwatch (Secure Network Analytics) uses NetFlow to detect:**

| Threat indicator | NetFlow pattern | Stealthwatch alarm |
|---|---|---|
| C2 beaconing | Periodic outbound connections to same IP, identical byte count, regular interval | "Encrypted Traffic Analytics — Suspect Data Hoarding" |
| Data exfiltration | Unusually large outbound transfer from an internal host | "Data Exfiltration" |
| Internal scan / lateral movement | One source IP scanning many internal destinations on common ports | "Port Scan" or "Host Lock" |
| Brute-force authentication | High rate of connection attempts to SSH/RDP | "Brute Force" alarm |
| Encrypted malware | ETA (Encrypted Traffic Analytics) uses TLS metadata (record length distribution) | "Malware" alarm without decrypting |

**Enabling NetFlow on IOS for export to Stealthwatch:**

```
! Configure NetFlow export:
R1(config)# ip flow-export version 9                      ! NetFlow v9 (flexible, Stealthwatch preferred)
R1(config)# ip flow-export destination 10.0.0.200 2055    ! Stealthwatch Flow Collector IP:port
R1(config)# ip flow-export source GigabitEthernet 0/0

! Apply on interfaces (collect ingress AND egress):
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip flow ingress
R1(config-if)# ip flow egress
R1(config-if)# exit

! Verification:
R1# show ip cache flow                    ! flow cache: active conversations
R1# show ip flow export                   ! export statistics: flows exported to collector
```

## Section 5B — SIEM Integration

A SIEM (Security Information and Event Management) system collects logs from all security devices, correlates them, and generates alerts when patterns indicate a threat.

| Data source | What it provides to SIEM | Integration method |
|---|---|---|
| ASA / FTD | Firewall allow/deny events, connection logs, IPS alerts | Syslog to SIEM; FMC eStreamer API |
| ISE | Authentication success/failure, posture status, CoA events | pxGrid or Syslog |
| Stealthwatch | NetFlow-based behavior alerts | REST API or Syslog |
| Umbrella | DNS-layer block events, cloud app usage | Cisco Umbrella API or S3 log export |
| Cisco Secure Endpoint | Malware detections, process events | AMP API or Syslog |

## Section 5C — IR (Incident Response) Playbook Structure

A structured IR playbook prevents "fire drill" response where responders act without coordination:

```
Phase 1: Preparation
  - IR team roles and contacts defined
  - Playbooks written and tested
  - Logging and monitoring confirmed operational

Phase 2: Detection and Analysis
  - Triage: is this a true positive or a false positive?
  - Scope: how many systems are affected? What data was accessed?
  - Classification: severity (Critical / High / Medium / Low)

Phase 3: Containment
  - Short-term: isolate the affected system (ISE CoA, firewall block)
  - Long-term: prevent spread while preserving evidence

Phase 4: Eradication
  - Remove malware, unauthorized accounts, persistence mechanisms
  - Patch the exploited vulnerability

Phase 5: Recovery
  - Restore from known-good backup or rebuild
  - Verify system integrity before returning to production

Phase 6: Post-Incident Activity
  - Lessons learned document
  - Update playbooks, detection rules, patch policy
  - Report to stakeholders / regulators (if required)
```

## Section 5D — Threat Hunting Hypothesis-Driven Approach

Threat hunting is proactive — the analyst forms a hypothesis about attacker behavior and searches for evidence, rather than waiting for an alert.

**Hypothesis format:** "If attacker TTP [X] is occurring in my environment, I expect to see [Y] in data source [Z]."

**Example hypotheses mapped to CCNP Security controls:**

| Hypothesis | Data source | Search |
|---|---|---|
| An APT is beaconing to a C2 server over DNS | Umbrella DNS logs | Domains with high query rate + low TTL + not in Alexa top 1M |
| Lateral movement via SMB is occurring post-breach | Stealthwatch NetFlow | Internal hosts scanning port 445; source not a file server |
| A VPN credential has been compromised (AnyConnect) | ISE authentication logs | Same user authenticating from two different countries within 1 hour |
| A malicious insider is exfiltrating data | Stealthwatch + DLP | Large outbound transfers from an insider's device to personal cloud storage |

---

# Part 6 — Compliance Frameworks

## Section 6A — PCI-DSS Network Segmentation Requirements

PCI-DSS (Payment Card Industry Data Security Standard) mandates controls for any system that stores, processes, or transmits cardholder data (CHD).

**Key network segmentation requirements:**

| PCI-DSS requirement | Implementation | Cisco control |
|---|---|---|
| 1.2 — Restrict inbound and outbound traffic to only what is necessary | Deny-all with explicit permits | ASA ACL / FTD access control policy |
| 1.3 — Prohibit direct public access to cardholder data environment | DMZ design between internet and CHD zone | ASA three-zone design (File 1 Lab 1) |
| 1.4 — Firewall between untrusted networks and all wireless networks | Wireless on separate VLAN/zone | VLAN + ASA interface for wireless |
| 7.1 — Limit access to system components to only those individuals whose job requires it | RBAC at the network level | ISE TrustSec SGACL, 802.1X |

**Cardholder Data Environment (CDE) zone design:**

```
Internet → [ASA outside, security-level 0]
                 ↓
       [DMZ, security-level 50] ← Payment gateway server
                 ↓
       [CDE zone, security-level 90] ← Card database, POS systems
                 ↓
       [Internal zone, security-level 100] ← All other internal hosts

CDE-to-Internal: DENIED (CDE servers cannot initiate to general internal — scope isolation)
DMZ-to-CDE: Restricted — only specific application ports (payment protocol)
```

## Section 6B — HIPAA Technical Safeguards

HIPAA Technical Safeguards (45 CFR § 164.312) define technical controls for systems that handle PHI (Protected Health Information):

| Safeguard | Requirement | Cisco control |
|---|---|---|
| Access control | Unique user IDs; emergency access procedure; automatic logoff; encryption/decryption | ISE 802.1X (unique user ID); ASA exec-timeout; AnyConnect (encryption) |
| Audit controls | Hardware/software/procedure mechanisms that record and examine access | Syslog to SIEM, ISE accounting, FMC event logging |
| Integrity | Authenticate that PHI has not been altered or destroyed | IPsec integrity (SHA HMAC), TLS in transit, checksums at rest |
| Transmission security | Encrypt PHI over open networks | IPsec VPN (site-to-site), AnyConnect (remote access), TLS for applications |

## Section 6C — NIST CSF Mapping to Cisco Security Products

The NIST Cybersecurity Framework organizes security into five functions:

| NIST CSF Function | Description | Cisco product mapping |
|---|---|---|
| **Identify** | Know your assets, risks, and vulnerabilities | Cisco Secure Network Analytics (asset inventory), ISE (device profiling), Secure Workload |
| **Protect** | Implement safeguards to limit attack impact | ASA/FTD (perimeter), ISE (access control), AnyConnect (VPN), Umbrella (DNS), Duo (MFA) |
| **Detect** | Identify cybersecurity events | Stealthwatch (NetFlow anomaly), FMC (IPS alerts), Cisco SecureX (XDR correlation) |
| **Respond** | Take action when an event is detected | SecureX orchestration (SOAR), pxGrid CoA (ISE), FMC API block |
| **Recover** | Restore affected systems | ASA HA (failover), firewall backup configs, documented recovery playbooks |

---

# Part 7 — Full OSI Model Integration: Master CCNP Security Table

## Section 7A — The Master Consolidated Table

For each OSI layer: protocol/technology, CCNP-level attack, Cisco control, verification command, and the compliance framework that mandates the control.

| OSI Layer | Technology | CCNP Attack Vector | Cisco Control | Verification | Compliance Framework |
|---|---|---|---|---|---|
| **L1 — Physical** | Cables, fiber, RF, USB | Physical tap, hardware keylogger, RF jamming | Physical access controls, MACsec (802.1AE), port lock | `show interfaces` (admin down = secured) | PCI-DSS 9.x (physical access); HIPAA 164.310 |
| **L2 — Data Link** | Ethernet, 802.11, ARP, STP, DMVPN overlay | ARP spoofing, MAC flooding, VLAN hopping, rogue AP, unauthorized 802.1X bypass | DAI, 802.1X (ISE), TrustSec SGT, BPDU Guard, DMVPN mGRE isolation | `show authentication sessions`, `show ip arp inspection` | PCI-DSS 1.3 (network segmentation); NIST Protect |
| **L3 — Network** | IPv4, IPv6, IPsec headers, OSPF/EIGRP/BGP | IP spoofing, route injection, ICMP redirect, unencrypted WAN | IPsec (IKEv2 VTI/DMVPN), uRPF, routing auth (SHA OSPF/BGP), ASA ACL | `show crypto ipsec sa`, `show ip bgp`, `show ip interface` | PCI-DSS 1.2 (restrict traffic); NIST Protect |
| **L4 — Transport** | TCP, UDP, IKE (UDP 500/4500), RADIUS (UDP 1812) | SYN flood, UDP amplification, IKE pre-share brute-force, session exhaustion | ASA connection limits (MPF), CoPP, IKEv2 DPD, `login block-for` (vty) | `show conn count`, `show policy-map control-plane` | PCI-DSS 1.2; NIST Protect / Detect |
| **L5 — Session** | IKEv2 SA, TLS session, NetBIOS | Session hijacking, replay attacks, session fixation | IKEv2 replay protection, TLS session renegotiation protection, stateful firewall inspection | `show crypto ikev2 sa detail`, `show conn detail` | HIPAA 164.312(a)(2)(iii) auto logoff; NIST Detect |
| **L6 — Presentation** | TLS/SSL, certificate encoding, data encoding | SSL stripping, TLS downgrade, certificate spoofing, encrypted malware delivery | FTD SSL inspection (decrypt-resign), minimum TLS version policy, certificate pinning | `show tls-proxy sessions`, FMC SSL policy events | PCI-DSS 4.1 (encrypt CHD in transit); NIST Protect |
| **L7 — Application** | HTTP, DNS, SMTP, FTP, Snort/IPS, REST API | XSS, SQLi, DNS poisoning, phishing, file malware, C2 over HTTPS | Firepower IPS (Snort), Umbrella DNS-layer, Cisco Secure Email, AMP/Secure Endpoint, DAP (posture) | FMC Intrusion Events, `show service-policy inspect`, AMP dashboard | PCI-DSS 6.6 (WAF/code review); HIPAA 164.312(b) audit; NIST Detect/Respond |

---

# Part 8 — Logical Order: End-to-End Enterprise Security Architecture Build

This is the master deployment sequence for a full enterprise security architecture. Each step depends on the previous. The numbers map to the files in this trilogy.

---

## Step 0 — Design: Zone Architecture and Addressing Plan

```
Before any configuration:
  - Define security zones: internet, DMZ, inside, management, CDE (if PCI-relevant)
  - Assign security levels: 0 (outside), 50 (DMZ), 100 (inside), 90 (CDE)
  - Assign IP subnets to each zone
  - Define which traffic is allowed between each zone pair (trust matrix)
  - Document: who approves exceptions to the trust matrix?
```

**Why before anything else:** changing zone architecture after deployment requires reconfiguring NAT, ACLs, ISE policies, and routing. Plan once; configure once.

---

## Step 1 — Perimeter Firewall (ASA / FTD) — from File 1

```
1a. Set interfaces and security levels (nameif, security-level, ip address)
1b. Configure default route (route outside 0.0.0.0 0.0.0.0 ISP-IP)
1c. Configure NAT (PAT for inside, static NAT for DMZ servers)
1d. Write ACLs for inbound services (reference public NAT IPs)
1e. Configure MPF (class-map → policy-map → service-policy global)
1f. Verify: show xlate, show conn, show access-list
```

---

## Step 2 — ISE / NAC Deployment — from File 2

```
2a. Install ISE and configure RADIUS shared secret
2b. Create ISE network device entries (switch management IPs)
2c. Configure switch AAA: aaa new-model, aaa authentication dot1x default group radius
2d. Enable dot1x system-auth-control globally
2e. Configure 802.1X on access ports (authentication port-control auto)
2f. Create ISE policy sets: 802.1X → AD lookup → assign VLAN/SGT
2g. Configure CoA (aaa server radius dynamic-author)
2h. Verify: show authentication sessions
```

---

## Step 3 — VPN Deployment — from File 2

```
3a. Configure IKEv2 proposal, policy, keyring, profile (both peers)
3b. Configure IPsec transform-set and profile
3c. Create VTI tunnel interface with tunnel protection ipsec profile
3d. Add routes over the tunnel (or configure OSPF/EIGRP on tunnel interface)
3e. For DMVPN: hub mGRE first → NHRP → spoke registration → IGP → IPsec overlay
3f. Verify: show crypto ikev2 sa (READY), show crypto ipsec sa (encrypt/decrypt > 0)
3g. Test end-to-end: ping LAN-B from LAN-A sourced from LAN-A address
```

---

## Step 4 — IPS Deployment (Firepower / FTD)

```
4a. Deploy FTD in inline mode (traffic passes through the sensor)
4b. Create Access Control Policy: default action = block
4c. Add rules: permit known-good traffic (internal DNS, internal HTTPS) explicitly
4d. Associate Intrusion Policy (use "Balanced Security and Connectivity" as baseline)
4e. Associate File/Malware Policy (block known malware, alert on unknown)
4f. Configure SSL Policy: decrypt-resign for outbound HTTPS
4g. Deploy the policy from FMC
4h. Verify: FMC → Analysis → Intrusion Events (expect hits on test traffic)
```

---

## Step 5 — SSL Inspection Enablement

```
5a. Generate or import the inspection CA certificate on FMC
5b. Deploy CA certificate to all managed endpoints via GPO (before enabling)
5c. Create SSL policy: decrypt-resign for outbound HTTPS from inside hosts
5d. Add do-not-decrypt rules for banking, healthcare domains (privacy exceptions)
5e. Apply SSL policy in Access Control Policy
5f. Verify: FMC → Analysis → SSL logs; browser shows inspection CA in certificate chain
```

---

## Step 6 — Cloud Security Integration

```
6a. Register organization with Cisco Umbrella
6b. Deploy Umbrella client or DNS pointer (configure DNS 208.67.222.222 on endpoints)
6c. Create Umbrella DNS policy: block malware/C2 categories
6d. Configure CASB: identify sanctioned cloud apps, create DLP policy
6e. Enable Umbrella SWG for full HTTP/HTTPS proxy inspection
6f. Verify: test block by visiting a Cisco test domain flagged in Umbrella
```

---

## Step 7 — Automation and Monitoring

```
7a. Configure NetFlow on all border routers: ip flow-export to Stealthwatch
7b. Install and license Stealthwatch Flow Collector and Management Console
7c. Create behavior alarms in Stealthwatch (data exfiltration, C2 beacon, internal scan)
7d. Configure syslog from ASA, FTD, ISE, and routers to SIEM
7e. Set up SecureX integration: connect FTD, Umbrella, Secure Endpoint, ISE to SecureX
7f. Test API access to FMC with the Python script from Section 4C
7g. Create a SOAR playbook for one use case (e.g., auto-quarantine on IPS alert)
7h. Verify: SecureX dashboard shows all integrated products healthy
```

---

# Part 9 — Hands-on Lab 4: Cisco ASA HA Active/Standby in Packet Tracer

> **Packet Tracer caveat:** ASA failover is supported in some Packet Tracer versions with the ASA 5505 device. Failover link configuration and state sync behavior may differ from real IOS. If failover commands are not accepted in your PT version, use CML with two ASAv instances.

## Lab Topology

```
[Inside PC]  192.168.1.10/24 ──────────────────────────────────────────────
                                   ↕                              ↕
                            ASA-PRIMARY Gi0/0 (inside)   ASA-SECONDARY Gi0/0 (inside)
                            192.168.1.1                   (standby IP, same subnet)
                            ASA-PRIMARY Gi0/1 (outside)  ASA-SECONDARY Gi0/1 (outside)
                            203.0.113.1/30               (standby IP)
                            ASA-PRIMARY Gi0/3 (failover)  ASA-SECONDARY Gi0/3 (failover)
                            10.0.0.1/30                  10.0.0.2/30
```

## Step-by-Step Configuration

### ASA-PRIMARY

```
ASA-PRIMARY(config)# hostname ASA-PRIMARY
ASA-PRIMARY(config)# interface GigabitEthernet 0/0
ASA-PRIMARY(config-if)# nameif inside
ASA-PRIMARY(config-if)# security-level 100
ASA-PRIMARY(config-if)# ip address 192.168.1.1 255.255.255.0 standby 192.168.1.2
!                                                               ^^^^^^^^^^^^^^^^^ standby IP for the pair
ASA-PRIMARY(config-if)# no shutdown
ASA-PRIMARY(config-if)# exit

ASA-PRIMARY(config)# interface GigabitEthernet 0/1
ASA-PRIMARY(config-if)# nameif outside
ASA-PRIMARY(config-if)# security-level 0
ASA-PRIMARY(config-if)# ip address 203.0.113.1 255.255.255.252 standby 203.0.113.2
ASA-PRIMARY(config-if)# no shutdown
ASA-PRIMARY(config-if)# exit

! Failover link interface:
ASA-PRIMARY(config)# failover lan unit primary
ASA-PRIMARY(config)# failover lan interface FAILOVER GigabitEthernet 0/3
ASA-PRIMARY(config)# failover link FAILOVER GigabitEthernet 0/3
ASA-PRIMARY(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
ASA-PRIMARY(config)# failover key HA-Lab-Key!
ASA-PRIMARY(config)# failover                              ! enable failover — secondary syncs config
```

### ASA-SECONDARY

```
ASA-SECONDARY(config)# hostname ASA-SECONDARY
! Configure the failover interface only — the rest syncs from primary:
ASA-SECONDARY(config)# failover lan unit secondary
ASA-SECONDARY(config)# failover lan interface FAILOVER GigabitEthernet 0/3
ASA-SECONDARY(config)# failover link FAILOVER GigabitEthernet 0/3
ASA-SECONDARY(config)# failover interface ip FAILOVER 10.0.0.1 255.255.255.252 standby 10.0.0.2
ASA-SECONDARY(config)# failover key HA-Lab-Key!            ! MUST match primary
ASA-SECONDARY(config)# failover
```

## Verification

```
ASA-PRIMARY# show failover
Expected:
  Failover On
  Primary - Active
  Secondary - Standby Ready

ASA-PRIMARY# show failover state
  This host   - Primary - Active
  Other host  - Secondary - Standby Ready

! Test by shutting inside interface on primary:
ASA-PRIMARY(config)# interface GigabitEthernet 0/0
ASA-PRIMARY(config-if)# shutdown
! Wait ~15 seconds, then on secondary:
ASA-SECONDARY# show failover state
Expected: Secondary - Active (failover occurred)

! Verify connection state preserved (from Inside PC):
Inside PC> ping 203.0.113.1              ! should still succeed via secondary
```

---

# Part 10 — Hands-on Lab 5: Security Automation — Python FMC API

Refer to the full Python script in **Part 4, Section 4C** above. This lab extends it to also create a Host Object via the FMC API and add it to an access control policy.

```python
#!/usr/bin/env python3
"""
FMC REST API — Create a Network Object
Extends the script from Section 4C.
"""

import requests

FMC_HOST = "fmc.example.com"
FMC_USER = "admin"
FMC_PASSWORD = "Admin123!"
FMC_PORT = 443
BASE_URL = f"https://{FMC_HOST}:{FMC_PORT}/api/fmc_config/v1"
AUTH_URL = f"https://{FMC_HOST}:{FMC_PORT}/api/fmc_platform/v1/auth/generatetoken"
requests.packages.urllib3.disable_warnings()


def get_token():
    """Return (auth_token, domain_uuid) from FMC."""
    r = requests.post(AUTH_URL, auth=(FMC_USER, FMC_PASSWORD), verify=False)
    r.raise_for_status()
    return r.headers["X-auth-access-token"], r.headers["DOMAIN_UUID"]


def create_host_object(token, domain_uuid, name, ip_address):
    """Create a Host network object on FMC and return its UUID."""
    url = f"{BASE_URL}/domain/{domain_uuid}/object/hosts"
    headers = {"X-auth-access-token": token, "Content-Type": "application/json"}
    payload = {
        "name": name,
        "value": ip_address,       # the host IP address
        "type": "Host"
    }
    r = requests.post(url, headers=headers, json=payload, verify=False)
    r.raise_for_status()
    obj_id = r.json()["id"]
    print(f"[+] Created host object '{name}' ({ip_address}) — UUID: {obj_id}")
    return obj_id


if __name__ == "__main__":
    token, domain = get_token()
    # Create a host object for a new DMZ server:
    create_host_object(token, domain, "DMZ-WEB-SERVER-NEW", "172.16.1.20")
```

**To test against DevNet FMC sandbox:**
1. Reserve a "NGFW Sandbox" at [devnetsandbox.cisco.com](https://devnetsandbox.cisco.com)
2. Update `FMC_HOST`, `FMC_USER`, `FMC_PASSWORD` to match the sandbox credentials
3. Run: `python3 fmc_api.py`
4. Verify: log into the FMC web GUI and confirm the new Host object appears under Objects → Network

---

# Part 11 — Hands-on Lab 6: Full CCNP Security Capstone

> **Packet Tracer caveat:** This capstone uses all three files' technologies. For the full experience, deploy in CML (Cisco Modeling Labs) or GNS3. Packet Tracer can simulate the ASA, basic routing, and ACL sections but cannot simulate ISE 802.1X, Firepower IPS, or the Python API.

## Capstone Topology

```
                    [Internet / Simulated WAN]
                              |
                    [ASA outside / security 0]
                     203.0.113.1/30
                     |                |
         [DMZ / security 50]   [ASA inside / security 100]
         172.16.1.0/24          192.168.1.0/24
            |                         |
        [Web Server]           [Internal LAN Switch]
        172.16.1.10              |          |
        (HTTP/HTTPS)        [PC-A]        [PC-B]
                        192.168.1.10   192.168.1.20
                           (802.1X auth via ISE)

                    [Branch Site]
                    IPsec VTI over internet
                    [R1 Tunnel10 → R2 Tunnel10]
                    10.1.0.0/24 ↔ 10.2.0.0/24

                    [FTD Inline] (between ISP and ASA — traffic passes through)
                    Intrusion Policy: Balanced
                    SSL Policy: decrypt-resign outbound HTTPS
```

## Capstone Verification Checklist

```
[ ] File 1 — ASA three-zone design operational:
    ASA# show nameif      → inside (100), dmz (50), outside (0)
    ASA# show xlate       → PAT entries for inside PCs
    PC-A> ping 203.0.113.2  → success (PAT working)
    Internet> http://203.0.113.10 → web page loads (static NAT + ACL)
    ASA# show service-policy  → HTTP inspection hit count > 0

[ ] File 2 — VPN between HQ and Branch:
    HQ-R1# show crypto ikev2 sa  → Status: READY
    HQ-R1# show crypto ipsec sa  → encrypt/decrypt pkts > 0
    HQ-R1# ping 10.2.0.1 source 10.1.0.1  → success

[ ] File 2 — 802.1X on access switch:
    Switch# show authentication sessions  → PC-A: Authorized (dot1x)
    ISE GUI → Live Sessions  → PC-A session visible

[ ] File 3 — HA failover:
    ASA-PRIMARY# show failover state  → Primary - Active, Secondary - Standby Ready
    (Shut primary inside interface → verify secondary becomes Active)

[ ] File 3 — Automation:
    Python script successfully authenticates to FMC REST API
    Policy list printed without errors
    New host object visible in FMC GUI

[ ] File 3 — Threat visibility:
    NetFlow exported to Stealthwatch collector: show ip flow export → packets exported > 0
    FMC → Analysis → Intrusion Events → at least one test event visible after simulated attack traffic
```

---

# Part 12 — CCNP Security Exam Quick-Reference Table

| Domain | Key command(s) | File |
|---|---|---|
| **ASA Interfaces** | `show nameif`, `show interface ip brief` | File 1 |
| **ASA NAT** | `show xlate`, `show nat`, `show nat detail` | File 1 |
| **ASA ACL** | `show access-list`, `show access-group` | File 1 |
| **ASA MPF** | `show service-policy`, `show conn count` | File 1 |
| **ASA HA** | `show failover`, `show failover state` | File 3 |
| **IKEv2 VPN** | `show crypto ikev2 sa`, `show crypto ipsec sa` | File 2 |
| **DMVPN** | `show dmvpn`, `show ip nhrp`, `show ip nhrp detail` | File 2 |
| **FlexVPN** | `show crypto ikev2 sa`, `show interface virtual-access N` | File 2 |
| **ISE / 802.1X** | `show authentication sessions`, `debug radius` | File 2 |
| **TrustSec** | `show cts interface`, `show cts role-based policy` | File 2 |
| **Firepower IPS** | FMC → Analysis → Intrusion Events; `show module sfr stats` (classic ASA) | File 2/3 |
| **NetFlow** | `show ip cache flow`, `show ip flow export` | File 3 |
| **REST API** | `curl -k -X POST .../generatetoken -u admin:pass` | File 3 |
| **Ansible ASA** | `cisco.asa.asa_acls`, `cisco.asa.asa_command` | File 3 |
| **Threat model** | Kill chain (7 phases), ATT&CK tactics (TA000x) | File 1 |
| **Compliance** | PCI-DSS 1.2/1.3, HIPAA 164.312, NIST CSF 5 functions | File 3 |

---

# Series Summary and Study Path

## What You Have Built Across All Three Files

```
File 1 — basic-ccnp-security.md
  Threat landscape (kill chain, ATT&CK, threat actors)
  OSI model at CCNP depth (attack + control + verification per layer)
  ASA fundamentals (security levels, NAT, ACL, MPF)
  Firepower / FTD overview
  Hands-on Lab 1: ASA three-zone design in Packet Tracer

File 2 — advanced-ccnp-security.md
  VPN deep-dive: IKEv2 VTI, DMVPN Phase 2, FlexVPN, AnyConnect, GET VPN
  Cisco ISE: 802.1X (EAP-TLS/PEAP/EAP-FAST), MAB, CoA, TrustSec SGT
  Advanced firewall: DPI, URL filtering, SSL/TLS inspection, IPS tuning
  Security Intelligence (Talos)
  Hands-on Lab 2: IKEv2 IPsec VTI
  Hands-on Lab 3: DMVPN Phase 2

File 3 — top-level-ccnp-security.md
  ASA HA (Active/Standby, Active/Active, clustering), multi-context mode
  Cloud security: CASB, AWS security constructs, Umbrella, SASE
  Zero Trust architecture (NIST SP 800-207, micro-segmentation, Cisco portfolio)
  Security automation: pxGrid, SecureX, FMC Python REST API, Ansible, SOAR
  Threat hunting: NetFlow, Stealthwatch, SIEM, IR playbook
  Compliance: PCI-DSS, HIPAA, NIST CSF
  Master OSI table (all three files consolidated)
  Hands-on Lab 4: ASA Active/Standby HA
  Hands-on Lab 5: Python FMC REST API
  Hands-on Lab 6: Full capstone
```

## Recommended Study Order

```
1. Read File 1 completely — build Lab 1 in Packet Tracer
2. Practice File 1's ASA commands until they are second nature
3. Read File 2 Section 1 (IKEv2) — build Lab 2 in Packet Tracer or CML
4. Read File 2 Section 1C (DMVPN) — build Lab 3
5. Read File 2 Sections 2–4 (ISE, SSL inspection) — test against DevNet ISE sandbox
6. Read File 3 Sections 1–3 (HA, cloud, Zero Trust)
7. Read File 3 Section 4 (automation) — run the Python script against DevNet FMC sandbox
8. Attempt Lab 6 (Capstone) in CML
9. Review the exam quick-reference table (Part 12) — test yourself against each command
10. Pursue CCIE Security when you can build the capstone topology from memory
```

## Path to CCIE Security

```
CCNP Security (this trilogy)
  ↓
CCIE Security Written (350-701 SCOR — same as CCNP core, but deeper)
  ↓
CCIE Security Lab Exam
  - 8-hour lab exam
  - Multi-vendor (ASA, IOS-XE, FTD, ISE, AnyConnect, Stealthwatch)
  - Complex scenarios: HA under failure, automation under time pressure,
    TrustSec at scale, incident response in a live-fire environment
  - All three files in this trilogy are the foundation — the CCIE adds:
    * Full BGP security (RPKI, BFD)
    * Complex multi-context ASA configurations
    * Automation: advanced Python, NETCONF/YANG, RESTCONF
    * Cisco Identity Private Network (complete SD-Access security)
    * Full cloud workload security (Secure Workload)
```

---

# Golden Rules — Top-Level CCNP Security

> **Zone architecture is permanent. Plan before you configure.** Changing trust zones after deployment cascades into NAT, ACL, ISE policy, and routing changes across every device. The 30 minutes spent on a whiteboard before configuration saves 30 hours of reconfiguration later.

> **HA failover only works if both units are identical.** ASA failover requires the same hardware model, same software version, and same interface configuration before the first `failover` command. A version mismatch causes the secondary to never reach "Standby Ready."

> **Cloud security uses the same trust model as ASA zones — just the enforcement point moves.** An Umbrella policy that blocks malware DNS is the same concept as an ASA ACL blocking port 23 — an explicit deny at the boundary. Think in trust zones, then find the cloud tool that enforces at that layer.

> **REST API failures are configuration problems in code.** A 401 response = wrong credentials or expired token. A 404 = wrong URL (check domain UUID). A 422 = payload schema mismatch. Debug APIs the same way you debug network configs: read the error message carefully before changing anything.

> **Compliance frameworks do not replace security judgment.** PCI-DSS says "restrict traffic to what is necessary." It does not say which firewall to use or what port numbers to allow. The framework defines the requirement; your CCNP skills define the implementation.

> **Study both sides of every control.** The kill chain, ATT&CK, and the kali-logical-order guides show how attackers use the same infrastructure you are protecting. A CCNP Security engineer who understands both sides writes better IPS rules, designs stronger zones, and hunts threats more effectively than one who only knows the defensive tools.
