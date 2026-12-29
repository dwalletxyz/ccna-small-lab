# Top-Level Network Automation — Complete Study Guide (Logical Order)

> **Series:** Network Automation Study Path — Part 3 of 3
>
> **Prerequisites — read these first:**
> - `basic-network-automation.md` — Python, Netmiko, NAPALM, JSON/YAML/XML
> - `advanced-network-automation.md` — Ansible, NETCONF, RESTCONF, YANG, Git for network
>
> **This file covers everything not already in those two docs.** Cross-references point
> back to them rather than repeating content.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

Before any top-level automation task, ask yourself:

1. Have I validated the lower automation layers (SSH, Ansible, NETCONF) first?
2. Is this pipeline idempotent — will running it twice corrupt the network state?
3. Do I have a rollback procedure for every step that changes production?

---

## How This File Fits in the Study Path

```
basic-network-automation.md           → Python, Netmiko, NAPALM (manual scripting)
advanced-network-automation.md        → Ansible, NETCONF, RESTCONF, YANG, Git
  ↓
top-level-network-automation.md       ← YOU ARE HERE
  (pyATS/Genie, CI/CD, MDT, DevNet, IaC, event-driven automation, full capstone)
  ↓
CCNP Security/                        → production-grade security automation
CCNP Enterprise/                      → SD-WAN and advanced routing automation
```

---

## Full OSI Model Integration for Automation — Master Consolidated Table

This is the master reference for the entire series. Every automation tool maps to the
OSI layers it configures or monitors.

| OSI Layer | Layer Name | Automation Protocol / Tool | What it configures or monitors at this layer | Python / Ansible module | Verification method |
|---|---|---|---|---|---|
| **L1** | Physical | gNMI (gRPC Network Management Interface), SNMP `ifAdminStatus` OID | Optical power level, interface error counters, physical link state | `gnmi-py`, `pysnmp` | `gnmi get /interfaces/interface/state/oper-status` |
| **L2** | Data Link | NETCONF (`ietf-interfaces` YANG), Ansible `cisco.ios.ios_vlans` | VLAN membership, STP state, port security, MAC table | `ncclient`, `cisco.ios.ios_vlans` | `show vlan brief`, `show spanning-tree` |
| **L3** | Network | NETCONF (`ietf-routing` YANG), RESTCONF PATCH, NAPALM `load_merge_candidate` | Route injection, ACLs, prefix-lists, IP addressing | `ncclient`, `requests`, NAPALM | `show ip route`, `show ip access-lists` |
| **L4** | Transport | RESTCONF over HTTPS (TCP 443), NETCONF over SSH (TCP 830) | ACL rules filtering TCP/UDP ports, QoS policies | `requests`, `ncclient` | `show ip access-lists`, `show policy-map` |
| **L5** | Session | SSH (Paramiko / Netmiko / Ansible `network_cli`), NETCONF session | SSH session establishment, keepalive, channel multiplexing | `paramiko`, Netmiko | `show ssh`, `show netconf-yang sessions` |
| **L6** | Presentation | JSON / XML / YANG encoding, gRPC protobuf serialization | Data format for API payloads, telemetry encoding | `json`, `xmltodict`, `pyang`, `grpc` | Inspect raw API response body encoding |
| **L7** | Application | pyATS/Genie, Ansible playbooks, DNA Center Intent API, NSO service models, Terraform | Full device policy, service lifecycle, intent-based provisioning, state validation | `pyats`, `genie`, `cisco.ios.*`, `requests`, Terraform `cisco-aci` | pyATS `assert`, Genie diff, Catalyst Center dashboard |

---

# Part 1 — Cisco pyATS and Genie

> pyATS (Python Automated Test Systems) is Cisco's internal test framework, open-sourced
> and freely available. Genie is the library that sits on top of pyATS and provides
> parsers, learners, and diff tools for network state.

---

## Section 1A — Installing pyATS and Genie

```bash
pip install pyats              # core framework
pip install genie              # parsers and learners (depends on pyats)
pip install pyats[full]        # everything including the easypy runner

# Verify
pyats version                  # show pyATS version
genie --version
```

---

## Section 1B — Testbed YAML: The pyATS Device Inventory

The testbed YAML file is pyATS's equivalent of Ansible's inventory. It describes every
device the test framework should connect to.

```yaml
# testbed.yml — pyATS testbed file
testbed:
  name: CCNA-Lab-Testbed

devices:
  R1:                                      # logical device name
    alias: core-router-1
    type: router
    os: iosxe                              # OS type: iosxe, iosxr, nxos, ios
    platform: CSR1000v
    connections:
      defaults:
        class: unicon.Unicon              # Unicon: pyATS connection library
      cli:
        protocol: ssh
        ip: 192.168.1.1
        port: 22
    credentials:
      default:
        username: admin
        password: Lab@12345
      enable:
        password: Lab@12345

  R2:
    alias: core-router-2
    type: router
    os: iosxe
    platform: CSR1000v
    connections:
      defaults:
        class: unicon.Unicon
      cli:
        protocol: ssh
        ip: 192.168.1.2
        port: 22
    credentials:
      default:
        username: admin
        password: Lab@12345
      enable:
        password: Lab@12345
```

> **OSI note:** the testbed YAML defines L4 (IP/port) and L5 (SSH) connection parameters.
> pyATS reads this and establishes sessions that it then uses to send L7 (CLI) commands.

---

## Section 1C — Connect, Parse, and Assert

```python
#!/usr/bin/env python3
"""
pyats_basic.py — connect to a device and parse 'show ip interface brief' with Genie
"""

from pyats.topology import loader   # loads the testbed YAML

# --- Load the testbed ---
testbed = loader.load("testbed.yml")   # reads testbed.yml from the current directory

# --- Get the device object ---
router = testbed.devices["R1"]        # access the R1 device by its testbed name

# --- Connect to the device ---
router.connect(
    log_stdout=False,   # suppress connection log to keep output clean
    init_config_commands=[],   # don't send any config on connect
)

# --- Genie parser: device.parse() runs the command and returns structured data ---
parsed = router.parse("show ip interface brief")
# parsed is a Python dict — no manual text parsing required

print(parsed)
# Example output:
# {
#   'interface': {
#     'GigabitEthernet1': {
#       'ip_address': '192.168.1.1',
#       'interface_is_ok': 'YES',
#       'method': 'NVRAM',
#       'status': 'up',
#       'protocol': 'up'
#     }
#   }
# }

# --- Assert that GigabitEthernet1 is up/up ---
iface = parsed["interface"]["GigabitEthernet1"]
assert iface["status"] == "up", f"Interface status is {iface['status']}, expected up"
assert iface["protocol"] == "up", f"Interface protocol is {iface['protocol']}, expected up"
print("PASS: GigabitEthernet1 is up/up")

router.disconnect()
```

---

## Section 1D — Genie `learn()`: Deep State Snapshot

Where `device.parse()` runs one specific command, `device.learn()` runs the full set of
commands for a feature and builds a comprehensive structured model.

```python
from pyats.topology import loader

testbed = loader.load("testbed.yml")
router = testbed.devices["R1"]
router.connect(log_stdout=False, init_config_commands=[])

# --- learn('ospf') runs all relevant OSPF show commands and returns a unified model ---
ospf_state = router.learn("ospf")
# ospf_state.info contains the structured OSPF state

for process_id, process_data in ospf_state.info.get("vrf", {}).get("default", {}).get("address_family", {}).get("ipv4", {}).get("instance", {}).items():
    print(f"OSPF Process {process_id}")
    for area_id, area_data in process_data.get("areas", {}).items():
        print(f"  Area {area_id}")
        for iface in area_data.get("interfaces", {}).keys():
            print(f"    Interface: {iface}")

# --- learn supports many features ---
# router.learn("bgp")       → BGP state: peers, prefixes, attributes
# router.learn("vlan")      → VLAN database
# router.learn("interface") → all interface state
# router.learn("routing")   → routing table

router.disconnect()
```

---

## Section 1E — Genie Diff: Before/After State Comparison

The diff feature is where pyATS becomes a production-grade change validation tool.

```python
from pyats.topology import loader
from genie.utils.diff import Diff   # the Genie diff class

testbed = loader.load("testbed.yml")
router = testbed.devices["R1"]
router.connect(log_stdout=False, init_config_commands=[])

# --- Snapshot state BEFORE the change ---
pre_state = router.learn("ospf")

# --- (Make a configuration change here — e.g., add a new OSPF network) ---
# In a real script: push the change via Netmiko or NAPALM here

# --- Snapshot state AFTER the change ---
post_state = router.learn("ospf")

# --- Compute the diff ---
diff = Diff(pre_state.info, post_state.info)
diff.findDiff()   # compute the differences

print(diff)
# Lines starting with + are new (added after the change)
# Lines starting with - are removed (were present before the change)

router.disconnect()
```

---

## Section 1F — pyATS Test Script Structure

A formal pyATS test follows the `Testcase / setup / test / cleanup` pattern. This
structure integrates with the easypy runner for CI/CD pipelines.

```python
#!/usr/bin/env python3
"""
ospf_test.py — formal pyATS test for OSPF neighbor state
"""

from pyats import aetest              # Ansible Test (aetest) test framework
from pyats.topology import loader

# --- Load testbed at module level ---
testbed = loader.load("testbed.yml")


class CommonSetup(aetest.CommonSetup):
    """Runs once before any test — connect to all devices."""

    @aetest.subsection
    def connect_to_devices(self):
        """Connect to every device in the testbed."""
        for device_name, device in testbed.devices.items():
            device.connect(log_stdout=False, init_config_commands=[])
            self.parent.parameters.update({device_name: device})
            # Store device objects in parameters so test classes can access them


class VerifyOSPFNeighbors(aetest.Testcase):
    """Test that OSPF neighbors are in Full state."""

    @aetest.setup
    def parse_ospf_neighbors(self):
        """Gather OSPF neighbor data before the test assertions."""
        self.r1 = self.parent.parameters["R1"]
        self.r2 = self.parent.parameters["R2"]
        self.r1_ospf = self.r1.parse("show ip ospf neighbor")
        self.r2_ospf = self.r2.parse("show ip ospf neighbor")

    @aetest.test
    def verify_r1_has_neighbors(self):
        """R1 must have at least one OSPF neighbor in FULL state."""
        interfaces = self.r1_ospf.get("interfaces", {})
        full_found = False
        for iface_data in interfaces.values():
            for neighbor in iface_data.get("neighbors", {}).values():
                if neighbor.get("state") == "FULL":
                    full_found = True
                    break
        assert full_found, "R1 has no OSPF neighbors in FULL state"

    @aetest.test
    def verify_r2_has_neighbors(self):
        """R2 must have at least one OSPF neighbor in FULL state."""
        interfaces = self.r2_ospf.get("interfaces", {})
        full_found = any(
            neighbor.get("state") == "FULL"
            for iface_data in interfaces.values()
            for neighbor in iface_data.get("neighbors", {}).values()
        )
        assert full_found, "R2 has no OSPF neighbors in FULL state"


class CommonCleanup(aetest.CommonCleanup):
    """Runs once after all tests — disconnect from all devices."""

    @aetest.subsection
    def disconnect_from_devices(self):
        for device in testbed.devices.values():
            device.disconnect()


if __name__ == "__main__":
    aetest.main()   # run the test script directly
```

---

# Part 2 — CI/CD for Network Automation

---

## Section 2A — Why CI/CD for Network

Manual Ansible runs have the same problem as manual CLI: a human must remember to lint,
test, and verify. CI/CD automates that discipline — every push to the repo automatically
runs the full test pipeline before anything touches production.

```
Every git push to a branch triggers:
  Stage 1: Lint        → catch syntax errors and style violations immediately
  Stage 2: Lab test    → run the playbook against a sandbox/lab inventory
  Stage 3: State test  → pyATS/Genie validates the lab state after the playbook
  Stage 4: Approval    → human reviews the diff; approves for production
  Stage 5: Deploy      → Ansible runs against production inventory
  Stage 6: Post-verify → pyATS validates production state matches expected
```

---

## Section 2B — GitLab CI Pipeline YAML

The `.gitlab-ci.yml` file is the pipeline definition. GitLab reads it on every push.

```yaml
# .gitlab-ci.yml — full network automation CI/CD pipeline

image: python:3.11-slim    # the Docker container image all jobs run inside

variables:
  ANSIBLE_FORCE_COLOR: "1"                       # colored output in CI logs
  ANSIBLE_STDOUT_CALLBACK: "yaml"                # readable YAML output format

stages:                                          # pipeline stage order
  - lint
  - lab-test
  - approve
  - deploy
  - verify

# --- Shared setup: install dependencies before each job ---
.install_deps: &install_deps
  before_script:
    - pip install ansible netmiko napalm pyats genie yamllint ansible-lint --quiet

# ============================================================
# STAGE 1: LINT
# ============================================================
yamllint:
  stage: lint
  <<: *install_deps
  script:
    - yamllint -c .yamllint inventory.yml       # validate YAML syntax in inventory
    - yamllint -c .yamllint playbooks/           # validate all playbook YAML files
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push"'       # run on every push

ansible-lint:
  stage: lint
  <<: *install_deps
  script:
    - ansible-lint playbooks/                   # check Ansible best practices
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push"'

# ============================================================
# STAGE 2: LAB TEST
# ============================================================
lab-playbook-check:
  stage: lab-test
  <<: *install_deps
  script:
    # Dry-run against the lab inventory — no production device is touched
    - ansible-playbook -i inventories/lab.yml playbooks/ospf_playbook.yml --check --diff
  environment:
    name: lab
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push"'

lab-pyats-verify:
  stage: lab-test
  <<: *install_deps
  script:
    # Run the pyATS state test against the lab topology
    - python3 tests/ospf_test.py --testbed testbeds/lab.yml
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push"'
  needs:
    - job: lab-playbook-check           # only run after the playbook check passes

# ============================================================
# STAGE 3: APPROVAL GATE
# ============================================================
approve-for-production:
  stage: approve
  script:
    - echo "Waiting for manual approval before production deployment"
  when: manual                           # a human must click 'approve' in the GitLab UI
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'  # approval only on the main branch

# ============================================================
# STAGE 4: DEPLOY
# ============================================================
deploy-to-production:
  stage: deploy
  <<: *install_deps
  script:
    - ansible-playbook -i inventories/production.yml playbooks/ospf_playbook.yml
      --vault-password-file $VAULT_PASSWORD_FILE   # vault password from CI secret variable
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  needs:
    - job: approve-for-production       # only run after approval

# ============================================================
# STAGE 5: POST-DEPLOY VERIFICATION
# ============================================================
post-deploy-verify:
  stage: verify
  <<: *install_deps
  script:
    - python3 tests/ospf_test.py --testbed testbeds/production.yml
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  needs:
    - job: deploy-to-production
```

---

## Section 2C — `.yamllint` Configuration File

```yaml
# .yamllint — yamllint config (place in repo root)
extends: default
rules:
  line-length:
    max: 120           # allow longer lines in network automation files
  truthy:
    allowed-values: ["true", "false", "yes", "no"]
  braces:
    min-spaces-inside: 0
    max-spaces-inside: 1
```

---

# Part 3 — Model-Driven Telemetry

---

## Section 3A — MDT vs Traditional SNMP Polling

Traditional SNMP polling forces you to decide how often to ask — too slow and you miss
brief anomalies, too fast and you flood the management plane. MDT inverts this: the
device streams data to your collector continuously, at whatever granularity you configure.

| Attribute | SNMP Polling | Model-Driven Telemetry |
|---|---|---|
| Transport | UDP (unreliable) | gRPC (TCP, reliable, encrypted) |
| Data model | Proprietary MIB OIDs | YANG models (standardized) |
| Latency | Polling interval (5–15 min typical) | Subsecond to seconds |
| Scalability | Limited by polling threads | Push-based; device-initiated |
| Encoding | ASN.1 (BER/DER) | JSON or Protocol Buffers (Protobuf) |
| Subscription | Poll per OID | Subscribe to a YANG path once |

---

## Section 3B — IOS-XE MDT Configuration

```
! Enable gRPC on the IOS-XE device
Router(config)# telemetry ietf subscription 101
Router(config-mdt-subs)# encoding encode-kvgpb        ! Key-Value Google Protocol Buffers
Router(config-mdt-subs)# filter xpath /process-cpu-ios-xe-oper:cpu-usage/cpu-utilization/five-seconds
!                        ^ YANG XPath — what to stream: CPU utilization every 5 seconds
Router(config-mdt-subs)# source-address 192.168.1.1   ! source IP for the stream
Router(config-mdt-subs)# stream yang-push             ! push-based (device-initiated)
Router(config-mdt-subs)# update-policy periodic 500   ! 500 centiseconds = 5 second interval
Router(config-mdt-subs)# receiver ip address 192.168.100.10 57000 protocol grpc-tcp
!                        ^ the collector IP and gRPC port
Router(config-mdt-subs)# exit

! Verify
Router# show telemetry ietf subscription all
Router# show telemetry ietf subscription 101 detail
Router# show telemetry internal connection
```

---

## Section 3C — TIG Stack for Telemetry Visualization

The TIG stack (Telegraf + InfluxDB + Grafana) is the standard open-source pipeline for
consuming and visualizing MDT data.

```
IOS-XE Device
    │  gRPC dial-out (device pushes to Telegraf)
    ▼
Telegraf
    │  parses gRPC/Protobuf → InfluxDB line protocol
    ▼
InfluxDB
    │  time-series database: stores every metric with a timestamp
    ▼
Grafana
    │  queries InfluxDB; renders dashboards
    ▼
Engineer's browser (dashboard: CPU %, interface utilization, OSPF state)
```

**Telegraf configuration for Cisco MDT (`telegraf.conf` snippet):**

```toml
# telegraf.conf — Telegraf input plugin for Cisco MDT via gRPC
[[inputs.cisco_telemetry_mdt]]
  transport = "grpc"             # accept gRPC dial-out connections
  service_address = ":57000"     # listen on port 57000 for device streams
  ## Optional: TLS (comment out for lab)
  # tls_cert = "/etc/telegraf/cert.pem"
  # tls_key  = "/etc/telegraf/key.pem"

[[outputs.influxdb_v2]]
  urls = ["http://localhost:8086"]
  token = "$INFLUX_TOKEN"
  organization = "netops"
  bucket = "network_telemetry"
```

> **OSI note:** MDT gRPC runs over TCP (L4). The device connects from its L3 source IP to
> the Telegraf collector IP. gRPC uses HTTP/2 as its framing (L7), which runs over TLS (L6)
> over TCP (L4). Every layer must be reachable and correctly configured.

---

# Part 4 — Cisco DevNet

---

## Section 4A — What DevNet Is

DevNet (developer.cisco.com) is Cisco's developer program. It provides:
- **Always-on sandboxes:** free, perpetually running lab instances (IOS-XE, DNA Center, NX-OS, ACI)
- **Reservable sandboxes:** full-featured environments you reserve for a time window
- **Learning labs:** guided tutorials that use the sandbox devices
- **Code Exchange:** community-contributed automation code and templates
- **DevNet certifications:** vendor-neutral developer credentials

---

## Section 4B — Sandbox Types

| Sandbox type | Cost | Reservation | Uptime | Best for |
|---|---|---|---|---|
| Always-on | Free | None — connect anytime | Perpetual | Quick API tests, Netmiko scripts, RESTCONF practice |
| Reservable | Free | 2–4 hour window | On-demand | Full topology labs, NSO, ACI, DNA Center |
| Bring Your Own Device | Free | None | Your hardware | Real device testing |

**Always-on sandbox credentials (update from the DevNet page — they rotate):**

| Sandbox | Hostname / IP | Username | SSH Port | NETCONF Port | RESTCONF Port |
|---|---|---|---|---|---|
| IOS XE CSR1kv | `ios-xe-mgmt.cisco.com` | `developer` | 8181 | 10000 | 9443 |
| NX-OS Nexus 9k | `sbx-nxos-mgmt.cisco.com` | `admin` | 8022 | 10000 | 443 |

---

## Section 4C — DevNet Certifications

| Certification | Level | Key topics | Key tools |
|---|---|---|---|
| **DevNet Associate** | Associate | Python, REST APIs, Git, Ansible basics, NETCONF/RESTCONF concepts, Cisco DNA Center APIs | Python 3, `requests`, Ansible, `ncclient`, Postman |
| **DevNet Professional** | Professional | CI/CD pipelines, pyATS/Genie, NSO, Terraform, Kubernetes for network apps, advanced API design | pyATS, Genie, Jenkins/GitLab CI, Terraform, NSO |
| **DevNet Expert (CCIE DevNet)** | Expert | Full platform depth: all Professional topics plus complex multi-platform automation, custom Genie parsers, NSO package development | Full stack: Terraform, NSO NEDs, pyATS custom testcases |

---

## Section 4D — Using Always-On Sandboxes for the Labs in This Series

```bash
# For Labs 1–3 (basic-network-automation.md, advanced-network-automation.md):
# IOS XE always-on sandbox is sufficient

# 1. Confirm the current sandbox credentials at:
#    https://devnetsandbox.cisco.com/DevNet/catalog/ios-xe-on-csr1kv

# 2. Test SSH connectivity
ssh developer@ios-xe-mgmt.cisco.com -p 8181

# 3. Test NETCONF connectivity
ssh developer@ios-xe-mgmt.cisco.com -p 10000 -s netconf
# You should receive the NETCONF hello message with a list of capabilities

# 4. Test RESTCONF with curl
curl -k -u developer:C1sco12345 \
  -H "Accept: application/yang-data+json" \
  https://ios-xe-mgmt.cisco.com:9443/restconf/data/ietf-interfaces:interfaces

# If curl returns JSON, RESTCONF is working
```

---

# Part 5 — Infrastructure as Code for Networking

---

## Section 5A — Declarative vs Imperative Automation

| Attribute | Imperative | Declarative (IaC) |
|---|---|---|
| You specify | The sequence of steps ("do this, then this") | The desired end state ("I want this to exist") |
| Idempotency | Manual — you must code "skip if already done" | Built-in — the tool figures out what needs to change |
| Examples | Bash scripts, raw Netmiko loops | Terraform, Ansible (resource modules), NSO |
| Drift detection | None — script always runs all steps | Built-in — `terraform plan` shows drift from desired state |
| Rollback | Manual — write a cleanup script | Built-in — `terraform destroy` or NSO rollback |

---

## Section 5B — Terraform for Cisco Network Infrastructure

Terraform is HashiCorp's declarative IaC tool. Cisco providers exist for ACI (data center
fabric), Intersight (compute/UCS management), and Meraki (cloud-managed networking).

```hcl
# main.tf — Terraform config for a Cisco ACI tenant

terraform {
  required_providers {
    aci = {
      source  = "CiscoDevNet/aci"       # Cisco ACI Terraform provider
      version = ">= 2.0"
    }
  }
}

provider "aci" {
  username = var.aci_username            # ACI APIC username
  password = var.aci_password            # keep secrets in environment variables
  url      = "https://aci-apic.lab.local"
  insecure = true                        # skip TLS verification in lab
}

# --- Declare a Tenant (the top-level ACI container) ---
resource "aci_tenant" "customer_a" {
  name        = "CUSTOMER-A"
  description = "Managed by Terraform"   # Terraform stores this state
}

# --- Declare a VRF inside the tenant ---
resource "aci_vrf" "customer_a_vrf" {
  tenant_dn = aci_tenant.customer_a.id   # reference the tenant resource
  name      = "CUSTOMER-A-VRF"
}
```

```bash
# --- Terraform workflow ---
terraform init       # download the ACI provider plugin
terraform plan       # show what will be created/changed/destroyed (dry-run)
terraform apply      # create or update the declared resources
terraform destroy    # remove all resources declared in this config
terraform state list # show all resources Terraform is tracking
```

---

# Part 6 — Event-Driven Automation

---

## Section 6A — What Event-Driven Automation Solves

Standard automation is schedule-driven or manually triggered. Event-driven automation
fires in response to real-time network events:

```
An interface goes down on a router
        │
        │  EEM (Embedded Event Manager) detects the event
        ▼
EEM applet fires: runs a show command and sends a syslog message
        │
        │  Syslog forwarded to Ansible EDA (Event-Driven Ansible)
        ▼
EDA rulebook matches the event pattern
        │
        ▼
EDA triggers an Ansible playbook: creates a ServiceNow incident + sends a Slack alert
```

---

## Section 6B — Cisco EEM (Embedded Event Manager) on IOS

EEM is built into IOS and IOS-XE. It detects events (syslog messages, CLI input,
interface state changes, timers) and runs a response (show commands, config commands,
SNMP traps, Python scripts on IOS-XE).

```
! Detect an interface going down and log a syslog message with extra context
Router(config)# event manager applet INTERFACE-DOWN
Router(config-applet)# event syslog pattern "LINEPROTO.*changed state to down"
!                      ^ match any syslog message containing this pattern
Router(config-applet)# action 1.0 syslog priority critical msg "EEM: Interface down detected"
Router(config-applet)# action 2.0 cli command "enable"
Router(config-applet)# action 3.0 cli command "show ip interface brief"
!                      ^ run a show command to gather context
Router(config-applet)# action 4.0 syslog msg "EEM: Interface brief captured — see above"
Router(config-applet)# exit

! Verify EEM applets are loaded
Router# show event manager policy registered
Router# show event manager history events
```

---

## Section 6C — Ansible Event-Driven Ansible (EDA)

EDA listens for events from various sources (syslog, webhooks, Kafka, Cisco network
events) and triggers Ansible playbooks automatically.

```yaml
# rulebook.yml — EDA rulebook for interface-down events
---
- name: React to Cisco interface-down syslog events
  hosts: all
  sources:
    - ansible.eda.syslog:                 # EDA source plugin: listen for syslog messages
        host: 0.0.0.0                     # listen on all interfaces
        port: 514                         # syslog UDP port

  rules:
    - name: Interface went down           # rule name
      condition: event.message contains "LINEPROTO-5-UPDOWN" and event.message contains "down"
      # trigger when the syslog message matches this pattern
      action:
        run_playbook:
          name: playbooks/create_incident.yml    # Ansible playbook to run
```

```yaml
# playbooks/create_incident.yml — triggered by EDA when interface goes down
---
- name: Create ServiceNow incident and send Slack alert
  hosts: localhost   # runs locally — calls external APIs, not network devices
  gather_facts: no

  tasks:
    - name: Send Slack notification
      uri:                                       # HTTP POST to Slack incoming webhook
        url: "{{ slack_webhook_url }}"
        method: POST
        body_format: json
        body:
          text: "ALERT: Network interface down — {{ ansible_eda.event.message }}"

    - name: Create ServiceNow incident
      servicenow.itsm.incident:                  # ServiceNow Ansible collection
        instance:
          host: "{{ snow_instance }}"
          username: "{{ snow_user }}"
          password: "{{ snow_password }}"
        short_description: "Network interface down"
        description: "Event: {{ ansible_eda.event.message }}"
        urgency: "1"                             # High urgency
        impact: "1"                              # High impact
        state: new
```

---

# Part 7 — Numbered Logical Order: End-to-End Automation Pipeline Build Sequence

This is the master dependency order for the entire three-file series. Each step builds
on all previous steps. Never skip a step and blame the next one.

---

### Step 1 — Manual SSH baseline

**What:** connect to every device manually via SSH and confirm you can run `show` commands.

```bash
ssh admin@192.168.1.1          # manual SSH — the minimum proof of reachability
# If this fails, nothing in steps 2–9 will work
```

**Why first:** SSH is the transport for Netmiko, Ansible, NETCONF, and pyATS. Confirm L4
(TCP/22 reachable), L5 (SSH auth works), and L7 (IOS responds to commands) before writing
a single line of automation code.

**Dependency:** IOS SSH config from `basic-network-automation.md` Step 3.

---

### Step 2 — Netmiko scripts

**What:** Python + Netmiko scripts that SSH to devices, run `show` commands, and save output.

```python
from netmiko import ConnectHandler
conn = ConnectHandler(device_type="cisco_ios", host="192.168.1.1",
                      username="admin", password="Lab@12345")
conn.enable()
print(conn.send_command("show version | include Version"))
conn.disconnect()
```

**Why here:** Netmiko scripts are the simplest form of automation — one script, one SSH
session. Proving they work establishes that Python, SSH, and device credentials are all
correct before introducing Ansible's additional abstraction layer.

**Dependency:** Step 1 (manual SSH working).

---

### Step 3 — NAPALM abstraction

**What:** replace Netmiko's text-parsing scripts with NAPALM getters (`get_facts`,
`get_interfaces`) and config diff/commit for change management.

```python
from napalm import get_network_driver
d = get_network_driver("ios")("192.168.1.1", "admin", "Lab@12345")
d.open(); print(d.get_facts()); d.close()
```

**Why here:** NAPALM's structured output removes the brittle text-parsing from Step 2.
Prove NAPALM works on one device before building Ansible inventory around it.

**Dependency:** Step 2 (Netmiko baseline confirms SSH and device credentials).

---

### Step 4 — Ansible playbooks

**What:** convert the Netmiko/NAPALM scripts into idempotent Ansible playbooks with an
inventory file, `ios_facts`, `ios_config`, Jinja2 templates, and Vault secrets.

```bash
ansible-playbook -i inventory.yml ospf_playbook.yml --check --diff --limit R1
```

**Why here:** Ansible adds inventory management, idempotency, and loop-over-fleet
capability. It requires that SSH (Step 1) and credentials (Steps 2–3) are confirmed.

**Dependency:** Steps 1–3 and all of `advanced-network-automation.md` Part 1.

---

### Step 5 — NETCONF / RESTCONF

**What:** replace CLI-based Ansible config with structured YANG data model operations via
ncclient and `requests`. Prove `get-config`, `edit-config`, and RESTCONF PATCH work.

```python
from ncclient import manager
with manager.connect(host="192.168.1.1", port=830, username="admin",
                     password="Lab@12345", hostkey_verify=False,
                     device_params={"name": "iosxe"}) as conn:
    print(conn.get_config(source="running").xml[:500])
```

**Why here:** NETCONF/RESTCONF require IOS-XE with `netconf-yang` and `restconf` configured.
This is a stricter requirement than plain SSH. Confirm it works independently before wiring
it into a CI/CD pipeline.

**Dependency:** Step 4 (Ansible working confirms IOS-XE is reachable and credentialed);
`advanced-network-automation.md` Part 2 and 3.

---

### Step 6 — pyATS testing

**What:** add a pyATS testbed and write `Testcase` / `assert` scripts that validate device
state after Ansible playbooks run.

```python
from pyats.topology import loader
tb = loader.load("testbed.yml")
router = tb.devices["R1"]
router.connect(log_stdout=False, init_config_commands=[])
parsed = router.parse("show ip ospf neighbor")
router.disconnect()
```

**Why here:** pyATS tests are the validation layer. They must come after Steps 4–5 so
there is real state on the devices to validate. A pyATS test with no Ansible config to
verify is testing an empty network.

**Dependency:** Step 4 (Ansible config has set up the state pyATS will verify); Step 1–3
(SSH reachability confirmed).

---

### Step 7 — CI/CD pipeline

**What:** add a `.gitlab-ci.yml` (or `Jenkinsfile`) that runs lint → lab test (Ansible
`--check`) → pyATS verify → approval gate → production deploy on every push.

```yaml
# .gitlab-ci.yml — see Part 2 Section 2B for the full file
stages: [lint, lab-test, approve, deploy, verify]
```

**Why here:** the CI/CD pipeline only adds value once Steps 4–6 are working and
repeatable. A pipeline that runs broken automation faster is not an improvement.

**Dependency:** Steps 4–6 all stable; Git repo with Ansible inventory and pyATS testbed.

---

### Step 8 — Model-Driven Telemetry

**What:** configure `telemetry ietf subscription` on IOS-XE to stream CPU and interface
data to a Telegraf collector, store in InfluxDB, and visualize in Grafana.

```
Router(config)# telemetry ietf subscription 101
Router(config-mdt-subs)# receiver ip address 192.168.100.10 57000 protocol grpc-tcp
```

**Why here:** MDT is monitoring, not provisioning. It makes no sense to stream telemetry
from a device that has not been correctly provisioned (Steps 4–5) and validated (Step 6).
Set up the telemetry pipeline after the network state is known-good.

**Dependency:** Steps 4–6 (device config is correct); a Telegraf/InfluxDB/Grafana stack
running on the collector.

---

### Step 9 — Event-driven automation

**What:** add EEM applets on IOS devices and EDA rulebooks on the Ansible control node.
Wire events (interface down, syslog threshold) to playbook triggers and notification
integrations (Slack, ServiceNow).

```
Router(config)# event manager applet INTERFACE-DOWN
Router(config-applet)# event syslog pattern "LINEPROTO.*down"
Router(config-applet)# action 1.0 syslog priority critical msg "EEM triggered"
```

**Why last:** event-driven automation is the capstone — it combines all previous layers.
The EEM applet depends on the device config being correct (Step 4), the EDA rulebook
triggers an Ansible playbook (Step 4), which may push a NETCONF change (Step 5), and
the post-event state is validated with pyATS (Step 6), all logged in the CI/CD pipeline
(Step 7) and reflected in telemetry dashboards (Step 8).

---

# Part 8 — Hands-on Lab 4: pyATS + Genie State Verification

> **Lab environment:** Cisco DevNet always-on IOS-XE sandbox (CSR1kv).
> See Part 4 Section 4D for connection details.
> Alternatively: Packet Tracer topology with routers SSH-enabled and OSPF already
> configured (use the Ansible playbook from Lab 2 to set it up).

---

## Lab Objective

Write a pyATS script that:
1. Connects to a router via the testbed file
2. Parses `show ip ospf neighbor` using Genie
3. Asserts that expected OSPF neighbors are present in FULL state
4. Prints PASS or FAIL per neighbor with a summary

---

## `testbed.yml`

```yaml
# testbed.yml — pyATS testbed for DevNet sandbox
testbed:
  name: DevNet-Lab

devices:
  CSR1:
    alias: devnet-csr1
    type: router
    os: iosxe
    platform: CSR1000v
    connections:
      defaults:
        class: unicon.Unicon
      cli:
        protocol: ssh
        ip: ios-xe-mgmt.cisco.com
        port: 8181
    credentials:
      default:
        username: developer
        password: C1sco12345
      enable:
        password: C1sco12345
```

---

## `lab4_ospf_verify.py`

```python
#!/usr/bin/env python3
"""
lab4_ospf_verify.py
pyATS + Genie: verify OSPF neighbor state.
Prints PASS/FAIL per expected neighbor and exits with code 0 (all pass) or 1 (any fail).
"""

import sys
from pyats.topology import loader   # testbed loader

# --- Expected neighbors: a list of neighbor Router IDs we expect to see in FULL state ---
# Update this list to match your actual lab topology
EXPECTED_NEIGHBORS = [
    "2.2.2.2",   # R2's OSPF Router ID
    "3.3.3.3",   # R3's OSPF Router ID
]


def get_ospf_full_neighbors(device):
    """
    Parse 'show ip ospf neighbor' and return a set of Router IDs in FULL state.
    """
    parsed = device.parse("show ip ospf neighbor")
    # Genie returns a nested dict: parsed['interfaces'][iface_name]['neighbors'][rid]['state']

    full_neighbors = set()
    for iface_data in parsed.get("interfaces", {}).values():
        for rid, neighbor_data in iface_data.get("neighbors", {}).items():
            state = neighbor_data.get("state", "")
            if "FULL" in state.upper():
                full_neighbors.add(rid)   # add the Router ID to the set
    return full_neighbors


def main():
    testbed = loader.load("testbed.yml")
    device = testbed.devices["CSR1"]

    print(f"Connecting to {device.name} ({device.connections.cli.ip})...")
    device.connect(
        log_stdout=False,          # suppress connection noise
        init_config_commands=[],   # don't send any commands on connect
    )

    print("Parsing OSPF neighbor table...")
    full_neighbors = get_ospf_full_neighbors(device)
    print(f"Found FULL neighbors: {full_neighbors}")

    # --- Assert each expected neighbor ---
    results = {}
    for expected_rid in EXPECTED_NEIGHBORS:
        if expected_rid in full_neighbors:
            results[expected_rid] = "PASS"
        else:
            results[expected_rid] = "FAIL"

    # --- Print results ---
    print("\n--- OSPF Neighbor Verification Results ---")
    all_pass = True
    for rid, result in results.items():
        status_marker = "✓" if result == "PASS" else "✗"
        print(f"  {status_marker} {rid}: {result}")
        if result == "FAIL":
            all_pass = False

    if all_pass:
        print("\nOVERALL: PASS — all expected OSPF neighbors are in FULL state")
    else:
        print("\nOVERALL: FAIL — one or more expected neighbors missing or not FULL")

    device.disconnect()
    sys.exit(0 if all_pass else 1)   # exit code used by CI/CD pipeline to detect failure


if __name__ == "__main__":
    main()
```

**Running the lab:**

```bash
pip install pyats genie
python3 lab4_ospf_verify.py

# Expected output (when OSPF is correctly configured):
# Connecting to CSR1 (ios-xe-mgmt.cisco.com)...
# Parsing OSPF neighbor table...
# Found FULL neighbors: {'2.2.2.2', '3.3.3.3'}
#
# --- OSPF Neighbor Verification Results ---
#   ✓ 2.2.2.2: PASS
#   ✓ 3.3.3.3: PASS
#
# OVERALL: PASS — all expected OSPF neighbors are in FULL state
```

---

# Part 9 — Hands-on Lab 5: CI/CD Pipeline Concept Lab

---

## Lab Objective

Build a GitLab CI pipeline that:
- Lints YAML files and Ansible playbooks
- Runs the Ansible OSPF playbook in `--check` (dry-run) mode against a mock inventory
- Requires manual approval before production deployment
- Runs pyATS verification after deployment

---

## Repository Structure

```
network-automation-repo/
├── .gitlab-ci.yml              ← the pipeline definition (see Part 2 Section 2B)
├── .yamllint                   ← yamllint config (see Part 2 Section 2C)
├── inventory/
│   ├── lab.yml                 ← lab inventory (sandbox devices)
│   └── production.yml          ← production inventory (guarded by approval gate)
├── playbooks/
│   └── ospf_playbook.yml       ← the Ansible playbook from Lab 2
├── templates/
│   └── ospf.j2                 ← the Jinja2 OSPF template from Lab 2
├── testbeds/
│   ├── lab.yml                 ← pyATS testbed for the lab environment
│   └── production.yml          ← pyATS testbed for production
└── tests/
    └── ospf_test.py            ← the pyATS test script from Part 1F
```

---

## `.gitlab-ci.yml` (complete, annotated)

```yaml
# .gitlab-ci.yml — full annotated pipeline for network automation
# See Part 2 Section 2B for the full pipeline YAML
# This lab version focuses on the core stages

image: python:3.11-slim

variables:
  ANSIBLE_FORCE_COLOR: "1"
  ANSIBLE_HOST_KEY_CHECKING: "False"   # disable SSH host key check in CI lab

stages:
  - lint           # catch mistakes before anything touches a device
  - lab-test       # dry-run against sandbox
  - approve        # human gate before production
  - deploy         # push to production
  - verify         # validate production state with pyATS

before_script:
  - pip install ansible pyats genie yamllint ansible-lint --quiet

yamllint-check:
  stage: lint
  script:
    - yamllint -c .yamllint inventory/ playbooks/ .gitlab-ci.yml
  # Fails the pipeline immediately if any YAML file has syntax errors

ansible-lint-check:
  stage: lint
  script:
    - ansible-lint playbooks/ospf_playbook.yml
  # Checks for Ansible anti-patterns and style violations

lab-dry-run:
  stage: lab-test
  script:
    - ansible-playbook -i inventory/lab.yml playbooks/ospf_playbook.yml --check --diff
  # --check: does not modify any device; --diff: shows what would change

lab-state-verify:
  stage: lab-test
  script:
    - python3 tests/ospf_test.py --testbed testbeds/lab.yml
  needs: [lab-dry-run]   # run only after the dry-run passes

approve-production:
  stage: approve
  script:
    - echo "Manual approval required"
  when: manual            # engineer clicks 'Approve' in the GitLab UI
  only:
    - main                # approval gate only on the main branch

deploy-production:
  stage: deploy
  script:
    - ansible-playbook -i inventory/production.yml playbooks/ospf_playbook.yml
  needs: [approve-production]
  only:
    - main

verify-production:
  stage: verify
  script:
    - python3 tests/ospf_test.py --testbed testbeds/production.yml
  needs: [deploy-production]
  only:
    - main
```

---

# Part 10 — Hands-on Lab 6: Full Automation Capstone

---

## Lab Objective

End-to-end automation pipeline:
1. Git repository stores all config as code
2. Ansible provisions 3 routers: OSPF + ACL + syslog config
3. pyATS validates the resulting network state
4. EEM detects a simulated anomaly (interface bounced manually)
5. Webhook fires a Slack alert

---

## Step-by-Step with Verification Checklist

### Step 1 — Initialize Git repo

```bash
mkdir capstone-lab && cd capstone-lab
git init
git checkout -b main
```

**Verification:** `git status` shows clean working directory.

---

### Step 2 — Ansible: provision OSPF + ACL + syslog

```yaml
# playbooks/provision.yml
---
- name: Full provisioning — OSPF + ACL + syslog
  hosts: routers
  gather_facts: no

  handlers:
    - name: save config
      cisco.ios.ios_command:
        commands: [write memory]

  tasks:

    - name: Configure OSPF
      cisco.ios.ios_config:
        src: templates/ospf.j2
      notify: save config

    - name: Configure syslog server
      cisco.ios.ios_config:
        lines:
          - "logging host 192.168.100.10"       # syslog collector IP
          - "logging trap informational"
          - "service timestamps log datetime msec"
      notify: save config

    - name: Configure management ACL
      cisco.ios.ios_config:
        lines:
          - "10 permit 192.168.100.0 0.0.0.255"  # management subnet
          - "20 deny   any log"                   # deny and log everything else
        parents: "ip access-list standard MGMT-ACCESS"
      notify: save config

    - name: Apply management ACL to vty lines
      cisco.ios.ios_config:
        lines:
          - "access-class MGMT-ACCESS in"
        parents: "line vty 0 4"
      notify: save config
```

**Verification:** `ansible-playbook -i inventory.yml playbooks/provision.yml --check --diff`

---

### Step 3 — pyATS validation

```bash
python3 tests/ospf_test.py --testbed testbeds/lab.yml
# Expected: OVERALL: PASS
```

**Verification checklist:**

```
[ ] All expected OSPF neighbors in FULL state
[ ] Management ACL applied to vty lines (show running-config | section line vty)
[ ] Syslog host configured (show logging | include Logging to)
[ ] All interfaces up/up (show ip interface brief)
[ ] Running config saved (show startup-config | include last config)
```

---

### Step 4 — EEM anomaly detection

```
! Simulate the anomaly on a router (manually bounce an interface)
Router(config)# interface GigabitEthernet0/1
Router(config-if)# shutdown
Router(config-if)# no shutdown

! The EEM applet fires on the syslog "changed state to down" event
! Check the EEM history to confirm it fired
Router# show event manager history events | include INTERFACE-DOWN
```

---

### Step 5 — Webhook to Slack

```python
# webhook_test.py — simulate the EDA → Slack webhook
import requests

SLACK_WEBHOOK = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
# Generate a free Slack incoming webhook at api.slack.com/apps

payload = {
    "text": "⚠ CAPSTONE LAB: Interface GigabitEthernet0/1 went down on R1 — EEM triggered"
}
response = requests.post(SLACK_WEBHOOK, json=payload)
print(f"Slack response: {response.status_code}")   # 200 = delivered
```

**Verification:** Slack channel shows the alert message.

---

### Step 6 — Commit everything to Git

```bash
git add .
git commit -m "feat: capstone lab — full automation pipeline"
git log --oneline
# Should show: feat: capstone lab — full automation pipeline
```

---

# Part 11 — Exam and Certification Quick Reference

---

## DevNet Associate (200-901 DEVASC) Key Topics

| Topic | Key tools / concepts | Where covered |
|---|---|---|
| Python fundamentals | str/int/list/dict, control flow, functions, file I/O, json | `basic-network-automation.md` Part 1 |
| REST API basics | HTTP methods, status codes, `requests`, JSON encoding | `advanced-network-automation.md` Part 3 |
| NETCONF / RESTCONF | YANG, ncclient, HTTP verbs on YANG paths | `advanced-network-automation.md` Parts 2–3 |
| Ansible basics | Inventory, playbook, module, variable, Vault | `advanced-network-automation.md` Part 1 |
| Git | init, add, commit, branch, diff, merge | `advanced-network-automation.md` Part 6 |
| Cisco DevNet | Sandbox types, always-on vs reservable | This file, Part 4 |
| DNA Center Intent API | Northbound REST API for Catalyst Center | This file, OSI master table |

---

## DevNet Professional (300-910 DEVOPS, 300-915 DEVIOT, 300-920 DEVWBX) Key Topics

| Topic | Key tools / concepts | Where covered |
|---|---|---|
| CI/CD pipelines | GitLab CI, Jenkins, pipeline YAML, approval gates | This file, Part 2 |
| pyATS / Genie | Testbed, `device.parse()`, `device.learn()`, Diff, Testcase | This file, Part 1 |
| NSO | Service model, NED, CDB, commit queue, dry-run, rollback | `advanced-network-automation.md` Part 5 |
| Terraform | Declarative IaC, Cisco providers (ACI, Intersight, Meraki) | This file, Part 5 |
| Model-Driven Telemetry | gRPC, dial-in/out, YANG paths, TIG stack | This file, Part 3 |
| Event-driven automation | EEM, EDA, webhooks, Slack/ServiceNow integration | This file, Part 6 |

---

# Part 12 — Series Summary and Study Path

```
LEVEL 1 — MANUAL CLI BASELINE (prerequisite)
  basic-device-security-day4.md
  → SSH working, IOS credentialed, devices reachable

LEVEL 2 — SCRIPTING (basic-network-automation.md)
  → Python + Netmiko: SSH to device, run show commands, save CSV
  → NAPALM: multi-vendor structured getters, config diff/commit
  → JSON / YAML / XML: parse API and tool output
  → Lab 1: Netmiko inventory audit script

LEVEL 3 — ORCHESTRATION (advanced-network-automation.md)
  → Ansible: inventory, playbooks, ios_facts/ios_config, Jinja2, Vault
  → NETCONF: ncclient, get-config, edit-config, candidate datastore
  → RESTCONF: requests, GET/PATCH/PUT on YANG paths
  → YANG: model families, pyang, MDT concept
  → Git: branching, diff, CI/CD concept
  → Lab 2: Ansible OSPF playbook
  → Lab 3: NETCONF get + RESTCONF PATCH

LEVEL 4 — TESTING + PIPELINES (this file)
  → pyATS / Genie: testbed, parse, learn, diff, Testcase
  → CI/CD: GitLab pipeline YAML, lint/test/approve/deploy/verify stages
  → MDT: gRPC subscriptions, TIG stack
  → DevNet: sandbox types, certifications
  → Terraform IaC, EEM + EDA event-driven automation
  → Lab 4: pyATS OSPF verification
  → Lab 5: CI/CD pipeline
  → Lab 6: Full capstone (Git → Ansible → pyATS → EEM → Slack)

NEXT STEPS
  → CCNP Enterprise: SD-WAN automation, advanced BGP/OSPF at scale
  → CCNP Security:   security policy automation, Cisco ISE API, Firepower REST API
  → DevNet Associate exam (200-901)
  → DevNet Professional exam (300-910 / 300-915 / 300-920)
```

---

## Golden Rules

> **Automate the validation, not just the provisioning.** A playbook that pushes config without a pyATS test to verify it is a one-way trip. Lab 2 and Lab 4 belong together — always pair the config push with the state check.

> **The pipeline is the change management process.** Every `git push` should run the full lint → lab-test → approve → deploy → verify cycle. If a step is boring to run manually, automate it. If it is risky to skip manually, the pipeline should enforce it.

> **YANG is the vocabulary; NETCONF and RESTCONF are the transport.** When a NETCONF `edit-config` is rejected, the problem is usually the XML not matching the YANG model — check the model with `pyang -f tree` before debugging the Python code.

> **MDT replaces polling — but only after the config is correct.** Streaming telemetry from a misconfigured device shows you a perfect real-time view of the wrong state. Build the correct state first (Levels 2–3), then add the visibility layer (MDT).

> **DevNet sandboxes are free and always on.** There is no excuse for not having a lab. Every script, playbook, NETCONF RPC, and pyATS testbed in this file can be run against the DevNet IOS-XE sandbox today, without reservation, without cost.

> **This file completes the automation trilogy.** The progression from `basic-network-automation.md` through `advanced-network-automation.md` to this file mirrors the real-world path from junior network engineer to network automation engineer. Each level builds directly on the previous one — the dependencies are intentional.
