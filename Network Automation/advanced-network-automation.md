# Advanced Network Automation — Complete Study Guide (Logical Order)

> **Series:** Network Automation Study Path — Part 2 of 3
>
> **Prerequisites:** Everything in `basic-network-automation.md` — Python fundamentals,
> Netmiko SSH automation, NAPALM config diff/commit, JSON/XML/YAML parsing.
> SSH must already be configured on target devices before any lab here will work.
>
> **Continuation:** `top-level-network-automation.md` — pyATS/Genie, CI/CD pipelines,
> Model-Driven Telemetry, DevNet sandboxes, IaC, event-driven automation.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

Before writing any playbook or NETCONF script, ask yourself:

1. Am I gathering state before I change anything?
2. Is this operation idempotent — will running it twice break something?
3. Have I tested in the lab sandbox before touching a production device?

---

## How This File Fits in the Study Path

```
basic-network-automation.md           → Python, Netmiko, NAPALM, JSON/YAML/XML
  ↓
advanced-network-automation.md        ← YOU ARE HERE
  (Ansible, NETCONF, RESTCONF, YANG, Git for network, NSO concepts)
  ↓
top-level-network-automation.md       → pyATS/Genie, CI/CD, MDT, DevNet, IaC, event-driven
  ↓
CCNP Security/                        → security controls automated at scale
```

---

## OSI Model — Advanced Automation Protocol Mapping

Each automation protocol operates at specific OSI layers. Knowing this helps you
troubleshoot: a NETCONF failure can be a L4 TCP problem, a L5 SSH problem, or a
L7 XML encoding problem — the layer tells you where to look.

| OSI Layer | Layer Name | Automation Protocol / Tool | What it configures or monitors | Python / Ansible module |
|---|---|---|---|---|
| **L1** | Physical | gRPC + gNMI streaming telemetry | Optical power, interface error counters | `grpc` / `gnmi-py` |
| **L2** | Data Link | SNMP (OID `.ifAdminStatus`) | VLAN membership, STP state, port security | `pysnmp`, Ansible `community.general.snmp_facts` |
| **L3** | Network | NETCONF (`ietf-routing` YANG model) | Route injection, prefix-lists, ACLs | `ncclient`, Ansible `cisco.ios.ios_config` |
| **L4** | Transport | RESTCONF over HTTPS (TCP 443) | ACL rules with TCP/UDP port matching | `requests`, Ansible `ansible.netcommon.restconf_config` |
| **L5** | Session | SSH (all NETCONF and Ansible transports) | Session establishment, keepalives | Paramiko (underlying Netmiko / Ansible) |
| **L6** | Presentation | JSON / XML / YANG encoding | Data serialization for API payloads | `json`, `xmltodict`, `pyang` |
| **L7** | Application | Ansible playbooks, NSO service models, DNA Center Intent API | Full device policy, service lifecycle | `cisco.ios.*`, `nso` module, `requests` |

> **Study rule:** SNMP is often called a "Layer 7 management protocol" in general networking
> texts. For automation, it straddles L2–L7 — it queries data at any layer, but its own
> transport is UDP at L4 and its data encoding is ASN.1 at L6.

---

# Part 1 — Ansible for Network Automation

> Ansible is an agentless automation framework. It connects to devices over SSH (or
> API), runs a declared task list, and exits. No agent runs permanently on the device.

---

## Section 1A — Installing Ansible and the Cisco IOS Collection

```bash
pip install ansible                           # install Ansible itself
ansible-galaxy collection install cisco.ios   # install the Cisco IOS module collection
ansible-galaxy collection install cisco.nxos  # optional: NX-OS
ansible --version                             # verify install
```

---

## Section 1B — Inventory File: Telling Ansible What to Target

An inventory file lists the devices Ansible will connect to and groups them logically.

**INI format (`inventory.ini`):**

```ini
# inventory.ini — simple ini-style inventory
[routers]
R1 ansible_host=192.168.1.1
R2 ansible_host=192.168.1.2
R3 ansible_host=192.168.1.3

[switches]
SW1 ansible_host=192.168.1.10
SW2 ansible_host=192.168.1.11

[cisco_devices:children]      ; a group that contains both routers and switches groups
routers
switches

[cisco_devices:vars]           ; variables that apply to every host in the group
ansible_network_os=cisco.ios.ios
ansible_connection=ansible.netcommon.network_cli
ansible_user=admin
ansible_password=Lab@12345
ansible_become=yes             ; enter privileged EXEC mode
ansible_become_method=enable
ansible_become_pass=Lab@12345
```

**YAML format (`inventory.yml`) — preferred for large inventories:**

```yaml
# inventory.yml — YAML inventory (more readable, easier to extend)
all:
  children:
    routers:
      hosts:
        R1:
          ansible_host: 192.168.1.1
        R2:
          ansible_host: 192.168.1.2
        R3:
          ansible_host: 192.168.1.3
    switches:
      hosts:
        SW1:
          ansible_host: 192.168.1.10
  vars:
    ansible_network_os: cisco.ios.ios
    ansible_connection: ansible.netcommon.network_cli
    ansible_user: admin
    ansible_password: "{{ vault_password }}"   # reference a vault-encrypted variable
    ansible_become: yes
    ansible_become_method: enable
    ansible_become_pass: "{{ vault_enable_pass }}"
```

> **OSI note:** Ansible's `network_cli` connection plugin connects via SSH (L4/L5). The
> `httpapi` plugin (used for NX-OS and DNA Center) connects via HTTPS (L4/L7). The
> inventory variable `ansible_connection` selects which transport Ansible uses.

---

## Section 1C — Playbook Structure: Play / Task / Module

```yaml
# site.yml — a minimal but complete Ansible playbook
---
- name: Gather IOS facts and verify hostname    # Play name — describes intent
  hosts: routers                               # which inventory group to target
  gather_facts: no                             # disable default fact gathering (network devices need explicit modules)

  tasks:                                       # ordered list of actions in this play

    - name: Collect IOS device facts           # Task name — shown in output
      cisco.ios.ios_facts:                     # Module — the action to perform
        gather_subset:
          - "!all"                             # don't gather everything
          - "min"                              # just the minimum (hostname, OS version)
      register: device_facts                   # store the result in a variable

    - name: Print the hostname                 # second task
      debug:
        msg: "Hostname is {{ ansible_net_hostname }}"   # Jinja2 variable substitution
```

**Run the playbook:**

```bash
ansible-playbook -i inventory.yml site.yml      # run against the inventory
ansible-playbook -i inventory.yml site.yml -v   # verbose: show each task's output
ansible-playbook -i inventory.yml site.yml --check   # dry-run: show what WOULD change
ansible-playbook -i inventory.yml site.yml --limit R1  # run against R1 only
```

---

## Section 1D — Key cisco.ios Collection Modules

| Module | What it does | Use case |
|---|---|---|
| `cisco.ios.ios_command` | Runs exec-mode commands (`show`, `ping`) and captures output | State verification, pre/post checks |
| `cisco.ios.ios_config` | Pushes configuration lines into IOS (enters `config t` automatically) | Idempotent config changes |
| `cisco.ios.ios_facts` | Collects structured device facts (hostname, OS, interfaces, routing) | Inventory, pre-change state snapshot |
| `cisco.ios.ios_interfaces` | Manages interface config in a structured, idempotent way | Interface description, admin state |
| `cisco.ios.ios_vlans` | Manages VLAN database (IOS and IOS-XE) | VLAN provisioning at scale |
| `cisco.ios.ios_ospf_interfaces` | Manages OSPF interface parameters | Routing automation |
| `cisco.ios.ios_banner` | Manages MOTD/login/exec banners | Security hardening playbooks |

---

## Section 1E — Variables and Jinja2 Templates

**Variables in a playbook:**

```yaml
# playbook with inline variables
---
- name: Configure interface descriptions
  hosts: routers
  gather_facts: no
  vars:
    uplink_description: "UPLINK-TO-CORE"       # play-level variable
    mgmt_description: "MGMT-OUT-OF-BAND"

  tasks:
    - name: Set Gi0/0 description
      cisco.ios.ios_config:
        lines:
          - "description {{ uplink_description }}"   # Jinja2 substitution
        parents: "interface GigabitEthernet0/0"      # the parent config context
```

**Jinja2 template for OSPF config (`templates/ospf.j2`):**

```jinja2
{# templates/ospf.j2 — Jinja2 template for OSPF configuration #}
router ospf {{ ospf_process_id }}
 router-id {{ ospf_router_id }}
{% for network in ospf_networks %}
 network {{ network.prefix }} {{ network.wildcard }} area {{ network.area }}
{% endfor %}
 passive-interface default
{% for active_iface in ospf_active_interfaces %}
 no passive-interface {{ active_iface }}
{% endfor %}
```

**Variable file (`host_vars/R1.yml`) that fills the template:**

```yaml
# host_vars/R1.yml — variables specific to R1
ospf_process_id: 1
ospf_router_id: 1.1.1.1
ospf_networks:
  - prefix: 192.168.1.0
    wildcard: 0.0.0.255
    area: 0
  - prefix: 10.0.0.0
    wildcard: 0.0.0.3
    area: 0
ospf_active_interfaces:
  - GigabitEthernet0/0
  - GigabitEthernet0/1
```

---

## Section 1F — Handlers

Handlers are tasks that run only when notified by another task — typically used to save config
after a change is made:

```yaml
# playbook with a handler
---
- name: Configure OSPF
  hosts: routers
  gather_facts: no

  handlers:
    - name: save running config      # handler name — referenced in notify
      cisco.ios.ios_command:
        commands:
          - write memory             # saves running-config to startup-config

  tasks:
    - name: Push OSPF config
      cisco.ios.ios_config:
        src: templates/ospf.j2       # render the Jinja2 template and push it
      notify: save running config    # trigger the handler if this task made a change
```

Handlers only fire if the task that notifies them reported `changed`. If the config was already
correct (idempotent — no change needed), the handler does not run and `write memory` is not
wasted.

---

## Section 1G — Ansible Vault: Protecting Secrets

Credentials must never appear as plain text in playbooks or inventory files committed to Git.
Ansible Vault encrypts variable values with AES-256.

```bash
# Create an encrypted variable file
ansible-vault create group_vars/all/vault.yml
# Enter a vault password when prompted, then add your variables:
# vault_password: Lab@12345
# vault_enable_pass: Lab@12345

# Edit an existing vault file
ansible-vault edit group_vars/all/vault.yml

# Run a playbook that uses vault variables (Ansible asks for the vault password)
ansible-playbook -i inventory.yml site.yml --ask-vault-pass

# Or store the vault password in a file (never commit this file to Git)
ansible-playbook -i inventory.yml site.yml --vault-password-file ~/.vault_pass
```

---

# Part 2 — NETCONF: Structured Configuration via SSH + XML

> NETCONF (RFC 6241) is the protocol that lets you configure and query devices using
> structured YANG data models over SSH, rather than parsing human-readable CLI text.
> It is the foundation of modern Cisco programmability.

---

## Section 2A — NETCONF Architecture

```
Your Python script
    │
    │  SSH (port 830)
    ▼
NETCONF Agent on IOS-XE
    │
    │  YANG data model
    ▼
Device configuration datastore
```

| Concept | Explanation |
|---|---|
| **YANG** | The data modeling language — defines what a config looks like as structured data |
| **RPC** | Remote Procedure Call — the operations NETCONF supports (get, get-config, edit-config, commit) |
| **Datastore** | The config store being accessed: `running`, `startup`, or `candidate` |
| **ncclient** | Python library for NETCONF — handles SSH session, XML encoding, and RPC framing |

---

## Section 2B — IOS-XE Prerequisites for NETCONF

```
! Enable NETCONF on the IOS-XE device
Router(config)# netconf-yang               ! enable the NETCONF agent
Router(config)# netconf max-sessions 10    ! optional: limit concurrent sessions

! Verify NETCONF is running
Router# show netconf-yang sessions
Router# show netconf-yang status
```

NETCONF runs over SSH on port 830 (not port 22). Your firewall/ACL must permit TCP 830
from the automation host to the device.

---

## Section 2C — Installing ncclient

```bash
pip install ncclient         # the Python NETCONF library
pip install xmltodict        # optional: makes XML → dict conversion easier
```

---

## Section 2D — `get-config`: Reading Configuration via NETCONF

```python
from ncclient import manager   # import the NETCONF manager

# --- Connect to the device (port 830 for NETCONF, not 22) ---
with manager.connect(
    host="192.168.1.1",
    port=830,                                # NETCONF SSH port
    username="admin",
    password="Lab@12345",
    hostkey_verify=False,                   # disable host key check for lab (enable in production)
    device_params={"name": "iosxe"},        # device type hint for ncclient
) as conn:                                   # 'with' block auto-closes the session

    # --- Define an XPath/subtree filter to get only interface config ---
    interface_filter = """
    <filter>
      <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
        <interface>
          <name>GigabitEthernet1</name>    <!-- only get config for this interface -->
        </interface>
      </interfaces>
    </filter>
    """

    # --- Send the get-config RPC ---
    response = conn.get_config(source="running", filter=interface_filter)
    # source="running" = read the running configuration datastore

    print(response.xml)   # print the raw XML response from the device
```

**Example XML response:**

```xml
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="101">
  <data>
    <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
      <interface>
        <name>GigabitEthernet1</name>
        <description>MGMT</description>
        <enabled>true</enabled>
        <ietf-ip:ipv4 xmlns:ietf-ip="urn:ietf:params:xml:ns:yang:ietf-ip">
          <address>
            <ip>192.168.1.1</ip>
            <prefix-length>24</prefix-length>
          </address>
        </ietf-ip:ipv4>
      </interface>
    </interfaces>
  </data>
</rpc-reply>
```

> **OSI note:** The NETCONF session runs over SSH (L5) on TCP port 830 (L4). The XML
> payload is L6 (Presentation) encoding of YANG-modeled config data (L7 Application).
> A failure at any of these layers requires a different troubleshooting approach:
> L4 TCP reachability first, then L5 SSH auth, then L6/L7 XML/YANG syntax.

---

## Section 2E — `edit-config`: Pushing Configuration via NETCONF

```python
from ncclient import manager

with manager.connect(
    host="192.168.1.1",
    port=830,
    username="admin",
    password="Lab@12345",
    hostkey_verify=False,
    device_params={"name": "iosxe"},
) as conn:

    # --- Define the config change as XML matching the YANG model ---
    new_config = """
    <config>
      <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
        <interface>
          <name>GigabitEthernet2</name>
          <description>AUTOMATED-BY-NETCONF</description>
          <enabled>true</enabled>
        </interface>
      </interfaces>
    </config>
    """

    # --- Send the edit-config RPC to the running datastore ---
    response = conn.edit_config(target="running", config=new_config)
    # target="running" = edit the running config directly
    # For candidate datastore: target="candidate", then follow with conn.commit()

    print(response)   # <ok/> in the reply means the change was accepted
```

**Using the candidate datastore (safer — commit explicitly):**

```python
with manager.connect(...) as conn:
    # Edit the candidate config
    conn.edit_config(target="candidate", config=new_config)

    # Validate the candidate before committing
    conn.validate(source="candidate")

    # Commit makes the candidate config the new running config
    conn.commit()

    # If something is wrong, discard without touching running config
    # conn.discard_changes()
```

---

## Section 2F — Verifying NETCONF Sessions on the Device

```
Router# show netconf-yang sessions
!
! Output shows active NETCONF sessions:
! Number of NETCONF sessions : 1
! session-id  transport  username    source-host      login-time
! 32          ssh        admin       192.168.1.100    2025-01-01T14:30:00+00:00

Router# show netconf-yang statistics
Router# debug netconf all    ! verbose — disable after troubleshooting
```

---

# Part 3 — RESTCONF: HTTP-Based Configuration API

> RESTCONF (RFC 8040) exposes the same YANG data models as NETCONF, but over HTTPS
> using standard HTTP verbs. It is easier to test interactively (you can use a browser
> or `curl`) and integrates naturally with REST-aware tooling.

---

## Section 3A — IOS-XE Prerequisites for RESTCONF

```
! Enable RESTCONF on the IOS-XE device
Router(config)# restconf                    ! enable the RESTCONF API server
Router(config)# ip http secure-server       ! HTTPS must be enabled (RESTCONF runs over HTTPS)
Router(config)# ip http authentication local   ! authenticate with local user database

! Verify
Router# show platform software yang-management process state
! NETCONF SSH daemon: Running
! RESTCONF daemon: Running
```

RESTCONF listens on HTTPS port 443 (or 80 for plain HTTP, which you should not use).

---

## Section 3B — RESTCONF URL Structure

```
https://{device-ip}/restconf/data/{yang-module}:{container}/{leaf}

Examples:
https://192.168.1.1/restconf/data/ietf-interfaces:interfaces
  → get all interfaces (GET)
https://192.168.1.1/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet1
  → get one interface (GET), update it (PUT/PATCH), or delete it (DELETE)
https://192.168.1.1/restconf/data/Cisco-IOS-XE-native:native/hostname
  → get the hostname using the Cisco native YANG model
```

---

## Section 3C — HTTP Methods on YANG-Modeled Data

| HTTP Method | RESTCONF Operation | Use case |
|---|---|---|
| `GET` | Read a resource | Retrieve interface config, routing table, device facts |
| `PUT` | Replace a resource entirely | Idempotent full replacement of a config block |
| `PATCH` | Update part of a resource | Change one field (e.g., interface description) without replacing everything |
| `POST` | Create a new resource | Add a new VLAN, a new BGP neighbor |
| `DELETE` | Remove a resource | Remove an interface config, delete a static route |

---

## Section 3D — Python requests Examples Against IOS-XE

```python
import requests                       # HTTP library — pip install requests
import json
import urllib3

urllib3.disable_warnings()            # suppress SSL certificate warnings in the lab

BASE_URL = "https://192.168.1.1/restconf/data"
HEADERS = {
    "Content-Type": "application/yang-data+json",   # RESTCONF JSON media type
    "Accept": "application/yang-data+json",
}
AUTH = ("admin", "Lab@12345")         # HTTP Basic Authentication


# --- GET: read the running interface config ---
def get_interface(interface_name):
    url = f"{BASE_URL}/ietf-interfaces:interfaces/interface={interface_name}"
    response = requests.get(url, headers=HEADERS, auth=AUTH, verify=False)
    # verify=False: skip TLS certificate verification in lab (always use proper certs in production)
    response.raise_for_status()         # raise an exception if the HTTP status is 4xx or 5xx
    return response.json()              # parse the JSON response body → Python dict


# --- PATCH: update the description of an interface ---
def patch_interface_description(interface_name, new_description):
    url = f"{BASE_URL}/ietf-interfaces:interfaces/interface={interface_name}"
    payload = {
        "ietf-interfaces:interface": {
            "name": interface_name,
            "description": new_description,   # only the field we want to change
        }
    }
    response = requests.patch(url, headers=HEADERS, auth=AUTH, json=payload, verify=False)
    response.raise_for_status()
    return response.status_code          # 204 No Content = success for PATCH


# --- PUT: replace an interface config block entirely ---
def put_interface(interface_name, ip_address, prefix_length, description):
    url = f"{BASE_URL}/ietf-interfaces:interfaces/interface={interface_name}"
    payload = {
        "ietf-interfaces:interface": {
            "name": interface_name,
            "description": description,
            "type": "iana-if-type:ethernetCsmacd",
            "enabled": True,
            "ietf-ip:ipv4": {
                "address": [
                    {"ip": ip_address, "prefix-length": prefix_length}
                ]
            }
        }
    }
    response = requests.put(url, headers=HEADERS, auth=AUTH, json=payload, verify=False)
    response.raise_for_status()
    return response.status_code


# --- Run the examples ---
if __name__ == "__main__":
    # Read current state
    iface = get_interface("GigabitEthernet1")
    print(json.dumps(iface, indent=2))

    # Update the description
    status = patch_interface_description("GigabitEthernet2", "AUTOMATED-BY-RESTCONF")
    print(f"PATCH status: {status}")    # 204 = success
```

> **OSI note:** RESTCONF runs over HTTPS (HTTP at L7, TLS at L6, TCP at L4). The URL path
> encodes the YANG data model hierarchy — `/restconf/data/ietf-interfaces:interfaces` is an
> L7 identifier for a specific piece of L2/L3 config data.

---

## Section 3E — JSON vs XML Encoding in RESTCONF

RESTCONF supports both JSON and XML encoding. The `Accept` and `Content-Type` headers select which one:

| Encoding | Content-Type header | Accept header | Use case |
|---|---|---|---|
| JSON | `application/yang-data+json` | `application/yang-data+json` | Default for Python scripts — easier to parse |
| XML | `application/yang-data+xml` | `application/yang-data+xml` | When integrating with NETCONF-based tooling |

```python
# Request XML encoding instead of JSON
HEADERS_XML = {
    "Content-Type": "application/yang-data+xml",
    "Accept": "application/yang-data+xml",
}
response = requests.get(url, headers=HEADERS_XML, auth=AUTH, verify=False)
print(response.text)   # returns XML instead of JSON
```

---

# Part 4 — YANG Models

---

## Section 4A — What YANG Is and Why It Matters

YANG (RFC 6020, 7950) is the data modeling language that defines the structure of configuration
and state data on a device. Think of it as the schema that NETCONF and RESTCONF enforce:
it defines what fields exist, what types they have, and how they relate.

```
YANG model defines:   "An interface has a name (string), a description (string),
                       an enabled flag (boolean), and an IPv4 address block"

NETCONF/RESTCONF enforce that structure when you send config — if you send
the wrong field name or the wrong type, the device rejects the RPC.
```

---

## Section 4B — The Three Model Families

| Model family | Maintained by | Use case | Example module |
|---|---|---|---|
| **IETF** | IETF (standards body) | Vendor-neutral, interoperable | `ietf-interfaces`, `ietf-routing`, `ietf-ip` |
| **OpenConfig** | OpenConfig working group (Google + operators) | Multi-vendor, operationally focused | `openconfig-interfaces`, `openconfig-bgp` |
| **Cisco Native** | Cisco | Full feature access, Cisco-specific | `Cisco-IOS-XE-native`, `Cisco-IOS-XR-*` |

**Rule of thumb:** use IETF or OpenConfig models when you want your code to work on
multiple vendors. Use Cisco Native models when you need features that IETF/OpenConfig
do not cover, or on an all-Cisco environment.

---

## Section 4C — Browsing YANG Models with pyang

```bash
pip install pyang              # YANG model browser and validator

# Browse a YANG file (download models from https://github.com/YangModels/yang)
pyang -f tree ietf-interfaces.yang       # print a tree view of the model
pyang -f tree --tree-path /interfaces/interface ietf-interfaces.yang  # zoom into one node
```

**Example `pyang -f tree` output:**

```
module: ietf-interfaces
  +--rw interfaces
     +--rw interface* [name]
        +--rw name           string
        +--rw description?   string
        +--rw type           identityref
        +--rw enabled?       boolean
        +--ro admin-status   enumeration
        +--ro oper-status    enumeration
```

The `+--rw` prefix means read-write (configurable). `+--ro` means read-only (state only).

---

## Section 4D — Model-Driven Telemetry Concept

Traditional monitoring polls devices (SNMP `get`). Model-Driven Telemetry (MDT) inverts this:
the device streams data to a collector at a configured interval or on change.

| Attribute | SNMP Polling | MDT Streaming |
|---|---|---|
| Direction | Collector asks → device responds | Device pushes → collector receives |
| Latency | Polling interval (typically 5–10 min) | Subsecond to seconds |
| Transport | UDP (unreliable) | gRPC (reliable, encrypted) |
| Data model | MIB OIDs (flat, proprietary) | YANG-modeled (structured, standardized) |
| Scale | Limited by polling threads | Push-based scales well |

**Two MDT subscription modes:**

```
Dial-in:   the collector connects TO the device and subscribes
           → collector initiates; device streams to that connection
           → better for small fleets where the collector manages sessions

Dial-out:  the device connects TO the collector and starts streaming
           → device initiates; collector listens on a gRPC port
           → better for large fleets; devices reconnect after collector restart
```

Full MDT configuration and the TIG (Telegraf + InfluxDB + Grafana) stack are covered in
`top-level-network-automation.md` Part 3.

---

# Part 5 — Cisco NSO Concepts

> NSO (Network Services Orchestrator) is Cisco's service orchestration platform.
> It abstracts the differences between devices behind service models, so you define
> what you want (a VPN service with these parameters) and NSO figures out the
> device-level commands to achieve it.

---

## Section 5A — NSO Architecture Overview

```
Operator / Northbound API
        │
        │  REST / NETCONF / CLI
        ▼
    NSO Service Layer
     (service models in YANG — defines the "what")
        │
        │  Service-to-Device mapping (templates + code)
        ▼
    NSO CDB (Configuration Database)
        │
        │  NEDs (Network Element Drivers)
        ▼
    Physical Devices
     (IOS, IOS-XR, NX-OS, Junos, ASA, F5, ...)
```

| NSO Component | Role |
|---|---|
| **Service model** | YANG model that defines the input parameters for a service (e.g., a VPN needs: site name, VRF, CE IP, PE IP) |
| **NED** | A driver per device OS — translates NSO's internal representation into device-native CLI or NETCONF |
| **CDB** | NSO's internal database that tracks the intended state of every device; source of truth for rollback |
| **Commit queue** | Queues changes to devices; retries on failure; ensures transactional semantics across a fleet |
| **Dry-run** | Shows what commands would be sent to devices without actually sending them |
| **Rollback** | Reverts to any previous committed state — per-service or entire network |

---

## Section 5B — NSO Workflow (Conceptual)

```bash
# 1. Add devices to NSO (sync their configs into the CDB)
ncs_cli -C
# admin@ncs> devices sync-from

# 2. Check the sync status
# admin@ncs> show devices sync-status

# 3. Create a service instance (using the CLI or REST API)
# admin@ncs> services l3vpn CUSTOMER-A create ...

# 4. Dry-run to see the device-level commands NSO would send
# admin@ncs> commit dry-run

# 5. Commit — NSO pushes changes to all affected devices simultaneously
# admin@ncs> commit

# 6. Rollback if something is wrong
# admin@ncs> rollback configuration
```

NSO is an enterprise product (not free for production), but Cisco provides a free NSO
evaluation and a DevNet sandbox for learning. See `top-level-network-automation.md`
Part 4 (DevNet section) for sandbox access.

---

# Part 6 — Git for Network Automation

> Version-controlling your automation code is not optional. Without Git, you have no
> record of what changed, who changed it, or how to get back to a working state.

---

## Section 6A — Why Git for Network Automation

| Problem without Git | Git solution |
|---|---|
| "Who changed the OSPF playbook last week?" | `git log --oneline playbook/ospf.yml` |
| "What changed in the inventory since the outage?" | `git diff HEAD~1 inventory.yml` |
| "The last deploy broke things — revert" | `git revert HEAD` or `git checkout` |
| "Two engineers edited the same playbook" | `git merge` or pull request conflict resolution |
| "Prove compliance: what was the config 90 days ago?" | `git show <commit-hash>:configs/R1.cfg` |

---

## Section 6B — Git Basics for Network Engineers

```bash
# --- Initial setup (one time) ---
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# --- Create a new repo for your automation project ---
mkdir network-automation && cd network-automation
git init                           # initialise an empty git repository

# --- Daily workflow ---
git status                         # see what has changed
git add inventory.yml              # stage a specific file
git add playbooks/                 # stage a whole directory
git commit -m "feat: add OSPF playbook for routers"   # commit staged changes

# --- Reviewing history ---
git log --oneline                  # compact history
git diff HEAD~1 playbooks/ospf.yml # what changed since the previous commit
git show abc1234                   # full content of a specific commit

# --- Branching for network changes (treat each change as a branch) ---
git checkout -b feature/vlan-100   # create and switch to a new branch
# ... make changes, test in lab ...
git add vlan_config.yml
git commit -m "feat: add VLAN 100 provisioning playbook"
git checkout main                  # return to main
git merge feature/vlan-100         # merge after review
```

---

## Section 6C — Branching Strategy for Network Changes

```
main (or master)
  │   ← always deployable; passes all tests
  │
  ├── feature/vlan-100-provisioning    ← one branch per change
  ├── feature/ospf-area-1-routers
  ├── hotfix/acl-correction-R2         ← urgent fix branch
  └── release/2025-Q1                  ← optional: group features for a release window
```

**Rule:** never commit directly to `main` for production changes. Use branches, test in
the lab sandbox, get a code review, then merge. This mirrors the change management process
networks already use — the branch IS the change request.

---

## Section 6D — git diff for Config Review

```bash
# Show the diff of a proposed Ansible inventory change before merging
git diff main feature/new-routers inventory.yml

# Example output — lines starting with + are additions, - are removals
# --- a/inventory.yml
# +++ b/inventory.yml
# @@ -5,6 +5,9 @@ routers:
#  R2:
#    ansible_host: 192.168.1.2
# +R4:
# +  ansible_host: 192.168.1.4
# +  ansible_host: 192.168.1.5    ← reviewer would catch duplicate key here
```

---

## Section 6E — CI/CD Pipeline Concept for Network

A CI/CD (Continuous Integration / Continuous Deployment) pipeline automates testing before
any change reaches production. The full pipeline is built in `top-level-network-automation.md`
Part 2. The concept:

```
Developer pushes to a branch
        │
        ▼
CI Pipeline Stage 1: Lint
  yamllint inventory.yml          ← check YAML syntax
  ansible-lint playbooks/         ← check Ansible best practices
        │ PASS
        ▼
CI Pipeline Stage 2: Lab Test
  ansible-playbook --check -i lab-inventory.yml playbooks/
  ← dry-run against a lab/sandbox environment
        │ PASS
        ▼
CI Pipeline Stage 3: Approval Gate
  Human review of git diff
        │ APPROVED
        ▼
CI Pipeline Stage 4: Deploy
  ansible-playbook -i prod-inventory.yml playbooks/
  ← push to production only after all gates pass
```

---

# Part 7 — Numbered Logical Order: Ansible Network Automation Deployment

The steps below are in strict dependency order. Each step must succeed before the next.

---

### Step 1 — Set up SSH keys for Ansible (replace password auth)

```bash
# Generate an SSH key pair on your automation host
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ansible_netauto -N ""
# -t rsa: RSA key type
# -b 4096: 4096-bit key
# -f: output file path
# -N "": no passphrase (required for unattended Ansible runs)

# Copy the public key to the IOS device
# (Paste the content of ~/.ssh/ansible_netauto.pub into the IOS config)
```

```
! On the IOS device:
Router(config)# ip ssh pubkey-chain
Router(conf-ssh-pubkey)# username admin
Router(conf-ssh-pubkey-user)# key-string
Router(conf-ssh-pubkey-data)# AAAA... (paste the public key content)
Router(conf-ssh-pubkey-data)# exit
Router(conf-ssh-pubkey-user)# exit
```

**Why first:** Ansible can use password authentication, but SSH key auth is faster, more
secure, and does not require storing passwords in inventory files or Vault.

---

### Step 2 — Create and validate the inventory before writing any playbook

```bash
# Test that Ansible can reach all devices in the inventory
ansible -i inventory.yml routers -m ping
# 'ping' here is Ansible's connection test module — it does not send ICMP; it verifies
# the SSH connection and Python interpreter (or network CLI for network devices)

ansible -i inventory.yml routers -m cisco.ios.ios_facts -a "gather_subset=min"
# Verify facts collection works before writing a playbook that depends on it
```

**Why before playbooks:** a playbook that references `ansible_net_hostname` will silently
produce empty strings if `ios_facts` is not working. Confirm the inventory and connection
before adding logic that depends on them.

---

### Step 3 — Run `ios_facts` before `ios_config` (gather state before changing)

```yaml
# Always start a playbook with a facts-gathering task
tasks:
  - name: Gather IOS facts (pre-change state snapshot)
    cisco.ios.ios_facts:
      gather_subset: "all"
    register: pre_change_facts

  - name: Store pre-change hostname
    debug:
      msg: "Pre-change hostname: {{ ansible_net_hostname }}"

  # ... config tasks go here ...

  - name: Gather IOS facts again (post-change verification)
    cisco.ios.ios_facts:
      gather_subset: "all"
    register: post_change_facts
```

**Why gather first:** pre/post fact comparison is how you verify a change worked. If you
skip the pre-facts task, you have no baseline to compare against.

---

### Step 4 — Build the Jinja2 template before the playbook references it

```bash
# Create the template directory
mkdir -p templates

# Create templates/ospf.j2 (see Section 1E above)
# Render it locally to verify the output before running against a device
ansible -i inventory.yml R1 -m template \
  -a "src=templates/ospf.j2 dest=/tmp/ospf_rendered.txt"
# Check /tmp/ospf_rendered.txt on R1 — does it look correct?
```

**Why template before playbook:** a template syntax error (`{% for` without `{% endfor %}`)
aborts the playbook mid-run, leaving the device in a partially configured state. Validate
the template render output before the playbook runs `ios_config`.

---

### Step 5 — Use Vault before storing any secrets

```bash
# Never commit plain-text passwords. Encrypt secrets before the first commit.
ansible-vault create group_vars/all/vault.yml
# Add: vault_password: Lab@12345
#      vault_enable_pass: Lab@12345

# Reference them in inventory.yml as:
# ansible_password: "{{ vault_password }}"

# Add .vault_pass to .gitignore — never commit the vault password file
echo ".vault_pass" >> .gitignore
```

**Why vault before commit:** once a credential is committed to Git history, it is
effectively public — even after deletion. Set up Vault before the first `git commit`.

---

### Step 6 — Run with `--check` before the first production run

```bash
ansible-playbook -i inventory.yml ospf_playbook.yml --check --diff
# --check: dry-run — show what WOULD change without changing anything
# --diff: show the actual line-level diff for config changes
```

**Why check mode first:** dry-run on a production device has zero risk. It shows you
exactly what the playbook will do. If the diff looks wrong, fix the playbook before
the actual run.

---

### Step 7 — Run against one device before the full inventory

```bash
ansible-playbook -i inventory.yml ospf_playbook.yml --limit R1
# --limit: apply the playbook to R1 only, even if the inventory has 100 routers
```

**Why limit first:** same reason as the single-device Netmiko test in
`basic-network-automation.md` Step 5. Fix issues on one device before scaling.

---

# Part 8 — Hands-on Lab 2: Ansible Playbook to Configure OSPF on 3 Routers

> **Lab environment:** Cisco DevNet always-on sandbox OR Packet Tracer topology with
> 3 routers, all SSH-enabled. See `basic-network-automation.md` Part 6 for sandbox setup.

---

## Lab Objective

Write an Ansible playbook that:
1. Gathers pre-change facts from 3 routers
2. Pushes an OSPF configuration rendered from a Jinja2 template
3. Verifies OSPF neighbors formed with `show ip ospf neighbor`
4. Saves the config on each device

---

## `inventory.yml`

```yaml
# inventory.yml
all:
  children:
    routers:
      hosts:
        R1:
          ansible_host: 192.168.1.1
          ospf_process_id: 1
          ospf_router_id: 1.1.1.1
          ospf_networks:
            - {prefix: "192.168.1.0", wildcard: "0.0.0.255", area: 0}
            - {prefix: "10.0.12.0",   wildcard: "0.0.0.3",   area: 0}
          ospf_active_interfaces:
            - GigabitEthernet0/0
            - GigabitEthernet0/1
        R2:
          ansible_host: 192.168.1.2
          ospf_process_id: 1
          ospf_router_id: 2.2.2.2
          ospf_networks:
            - {prefix: "192.168.1.0", wildcard: "0.0.0.255", area: 0}
            - {prefix: "10.0.23.0",   wildcard: "0.0.0.3",   area: 0}
          ospf_active_interfaces:
            - GigabitEthernet0/0
            - GigabitEthernet0/1
        R3:
          ansible_host: 192.168.1.3
          ospf_process_id: 1
          ospf_router_id: 3.3.3.3
          ospf_networks:
            - {prefix: "192.168.1.0", wildcard: "0.0.0.255", area: 0}
          ospf_active_interfaces:
            - GigabitEthernet0/0
  vars:
    ansible_network_os: cisco.ios.ios
    ansible_connection: ansible.netcommon.network_cli
    ansible_user: admin
    ansible_password: "Lab@12345"
    ansible_become: yes
    ansible_become_method: enable
    ansible_become_pass: "Lab@12345"
```

---

## `templates/ospf.j2`

```jinja2
{# templates/ospf.j2 — Jinja2 template for OSPF configuration #}
{# Variables are injected per-host from inventory.yml #}
router ospf {{ ospf_process_id }}
 router-id {{ ospf_router_id }}
{% for net in ospf_networks %}
 network {{ net.prefix }} {{ net.wildcard }} area {{ net.area }}
{% endfor %}
 passive-interface default
{% for iface in ospf_active_interfaces %}
 no passive-interface {{ iface }}
{% endfor %}
 auto-cost reference-bandwidth 1000
```

---

## `ospf_playbook.yml`

```yaml
# ospf_playbook.yml
---
- name: Configure OSPF on all routers
  hosts: routers
  gather_facts: no

  handlers:
    - name: save config
      cisco.ios.ios_command:
        commands:
          - write memory     # saves running-config → startup-config

  tasks:

    - name: Gather pre-change IOS facts
      cisco.ios.ios_facts:
        gather_subset: "min"
      register: pre_facts
      # Stores device facts in pre_facts variable; logs the before-state

    - name: Display pre-change hostname
      debug:
        msg: "Pre-change: {{ ansible_net_hostname }} running {{ ansible_net_version }}"

    - name: Push OSPF configuration from Jinja2 template
      cisco.ios.ios_config:
        src: "templates/ospf.j2"   # render template with this host's variables and push
      notify: save config           # trigger 'save config' handler if anything changed
      register: ospf_config_result  # capture the change result

    - name: Show whether OSPF config changed
      debug:
        msg: "OSPF config changed: {{ ospf_config_result.changed }}"

    - name: Verify OSPF neighbors formed
      cisco.ios.ios_command:
        commands:
          - show ip ospf neighbor   # run the verification command
      register: ospf_neighbors
      # OSI note: OSPF Hello messages are L3 (IP multicast 224.0.0.5/224.0.0.6)
      # Neighbor adjacency requires L3 reachability before this task can pass

    - name: Display OSPF neighbor output
      debug:
        var: ospf_neighbors.stdout_lines   # print the command output line by line

    - name: Assert OSPF neighbors exist
      assert:
        that:
          - "'Full' in ospf_neighbors.stdout[0] or 'FULL' in ospf_neighbors.stdout[0]"
        fail_msg: "No OSPF Full adjacency found on {{ inventory_hostname }} — check L3 reachability"
        success_msg: "OSPF neighbors confirmed on {{ inventory_hostname }}"
```

---

## Running the Lab

```bash
# Dry-run first (see Step 6 in the logical order section)
ansible-playbook -i inventory.yml ospf_playbook.yml --check --diff

# Run against R1 only first (Step 7)
ansible-playbook -i inventory.yml ospf_playbook.yml --limit R1

# Full run when R1 looks good
ansible-playbook -i inventory.yml ospf_playbook.yml
```

---

# Part 9 — Hands-on Lab 3: NETCONF and RESTCONF Against IOS-XE

> **Lab environment:** Cisco DevNet always-on IOS-XE sandbox (CSR1kv).
> NETCONF and RESTCONF require IOS-XE — they are not supported on classic IOS in Packet Tracer.
> DevNet sandbox URL: `https://devnetsandbox.cisco.com` → "IOS XE on CSR1kv"

---

## Lab 3A: Get Interface Config via NETCONF (`netconf_get_interface.py`)

```python
#!/usr/bin/env python3
"""
netconf_get_interface.py
Gets interface configuration from IOS-XE using NETCONF + ncclient.
Run against the DevNet always-on IOS-XE sandbox.
"""

from ncclient import manager   # NETCONF client library
import xml.etree.ElementTree as ET

# --- DevNet sandbox credentials (update from the sandbox page) ---
DEVICE = {
    "host": "ios-xe-mgmt.cisco.com",    # DevNet sandbox hostname
    "port": 10000,                       # DevNet sandbox NETCONF port
    "username": "developer",
    "password": "C1sco12345",
    "hostkey_verify": False,
    "device_params": {"name": "iosxe"},
}

# --- Filter: only retrieve GigabitEthernet1 ---
FILTER = """
<filter type="subtree">
  <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
    <interface>
      <name>GigabitEthernet1</name>
    </interface>
  </interfaces>
</filter>
"""

def main():
    print(f"Connecting to {DEVICE['host']} via NETCONF (port {DEVICE['port']})...")
    with manager.connect(**DEVICE) as conn:
        print("Connected — sending get-config RPC...")
        response = conn.get_config(source="running", filter=FILTER)
        # Parse and pretty-print the XML response
        root = ET.fromstring(str(response))
        ET.indent(root, space="  ")         # add indentation (Python 3.9+)
        print(ET.tostring(root, encoding="unicode"))

if __name__ == "__main__":
    main()
```

---

## Lab 3B: Patch Interface Description via RESTCONF (`restconf_patch_interface.py`)

```python
#!/usr/bin/env python3
"""
restconf_patch_interface.py
Updates an interface description on IOS-XE using RESTCONF + Python requests.
Run against the DevNet always-on IOS-XE sandbox.
"""

import requests
import json
import urllib3

urllib3.disable_warnings()   # suppress certificate warnings in the lab sandbox

# --- DevNet sandbox credentials (update from the sandbox page) ---
BASE_URL = "https://ios-xe-mgmt.cisco.com:9443/restconf/data"
AUTH = ("developer", "C1sco12345")
HEADERS = {
    "Content-Type": "application/yang-data+json",
    "Accept": "application/yang-data+json",
}


def get_interface(name):
    """Read the current config of one interface."""
    url = f"{BASE_URL}/ietf-interfaces:interfaces/interface={name}"
    r = requests.get(url, headers=HEADERS, auth=AUTH, verify=False)
    r.raise_for_status()
    return r.json()


def patch_description(name, description):
    """Update only the description field — PATCH leaves other fields unchanged."""
    url = f"{BASE_URL}/ietf-interfaces:interfaces/interface={name}"
    payload = {
        "ietf-interfaces:interface": {
            "name": name,
            "description": description,   # only sending the field we want to change
        }
    }
    r = requests.patch(url, headers=HEADERS, auth=AUTH, json=payload, verify=False)
    r.raise_for_status()
    return r.status_code   # 204 = success (no body in response)


def main():
    interface_name = "GigabitEthernet1"

    print(f"Reading current config for {interface_name}...")
    before = get_interface(interface_name)
    print(json.dumps(before, indent=2))

    new_desc = "AUTOMATED-BY-RESTCONF"
    print(f"\nPatching description to: {new_desc}")
    status = patch_description(interface_name, new_desc)
    print(f"PATCH HTTP status: {status}")   # 204 = success

    print(f"\nReading config after PATCH...")
    after = get_interface(interface_name)
    print(json.dumps(after, indent=2))


if __name__ == "__main__":
    main()
```

---

## Running Lab 3

```bash
# Install dependencies
pip install ncclient requests

# Run the NETCONF script
python3 netconf_get_interface.py

# Run the RESTCONF script
python3 restconf_patch_interface.py
```

---

# Part 10 — Command and Code Quick Reference

```bash
# --- Ansible ---
ansible-galaxy collection install cisco.ios
ansible -i inventory.yml all -m ping
ansible-playbook -i inventory.yml playbook.yml --check --diff
ansible-playbook -i inventory.yml playbook.yml --limit R1
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml

# --- NETCONF (ncclient) ---
pip install ncclient
# Connect: manager.connect(host, port=830, username, password, hostkey_verify=False, device_params={"name":"iosxe"})
# Read:    conn.get_config(source="running", filter=xml_filter)
# Write:   conn.edit_config(target="running", config=xml_config)
# Commit:  conn.commit()   (when using candidate datastore)

# --- RESTCONF (requests) ---
# GET    requests.get(url, headers={"Accept":"application/yang-data+json"}, auth=AUTH, verify=False)
# PATCH  requests.patch(url, headers=HEADERS, auth=AUTH, json=payload, verify=False)
# PUT    requests.put(url, headers=HEADERS, auth=AUTH, json=payload, verify=False)
# DELETE requests.delete(url, headers=HEADERS, auth=AUTH, verify=False)

# --- Git workflow ---
git init && git add . && git commit -m "initial commit"
git checkout -b feature/new-change
git diff main feature/new-change
git merge feature/new-change

# --- pyang (YANG browsing) ---
pyang -f tree ietf-interfaces.yang
pyang -f tree --tree-path /interfaces/interface ietf-interfaces.yang
```

---

## Golden Rules

> **Idempotency is not automatic.** `ios_config` is idempotent because Cisco wrote it that way. Raw `ios_command` with `configure terminal` and hand-crafted commands is not. Use purpose-built modules where they exist.

> **NETCONF speaks XML; RESTCONF speaks JSON (or XML).** Mixing up the Content-Type header on RESTCONF is the first bug every engineer hits. `application/yang-data+json` for JSON, `application/yang-data+xml` for XML.

> **Port 830 is NETCONF, not 22.** If your NETCONF script gets a connection refused, check that the device has `netconf-yang` configured and that TCP 830 is reachable.

> **Gather facts before config, verify after.** The pre/post fact pattern in Lab 2 is not optional — it is how you prove a change did what you intended and left the device healthy.

> **Vault before the first commit.** There is no git history edit that fully removes a credential once it has been pushed to a remote. Never commit plain-text passwords.

> **This file builds on `basic-network-automation.md`.** SSH connectivity, Python data types, and the single-device-first loop discipline from that file are assumed here. If Ansible reports `UNREACHABLE`, the fix is in that file, not this one. Continue to `top-level-network-automation.md` for pyATS, CI/CD, and MDT.
