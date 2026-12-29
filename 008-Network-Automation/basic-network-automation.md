# Basic Network Automation — Complete Study Guide (Logical Order)

> **Series:** Network Automation Study Path — Part 1 of 3
>
> **Prerequisites:** Comfortable with Cisco IOS CLI, SSH configuration, IP addressing,
> and basic Python syntax. If you need to review SSH setup first, see
> `cisco-network-packet-tracer/basic-device-security-day4.md`.
>
> **Continuation:**
> - `advanced-network-automation.md` — Ansible, NETCONF, RESTCONF, YANG, Git CI/CD
> - `top-level-network-automation.md` — pyATS/Genie, MDT, DevNet, IaC, event-driven, CI/CD pipelines

---

## Recommend these rules

- **Ask before you automate:** "What does this script change, and can I undo it?"
- **Test on one device first:** loop over a fleet only after the single-device case works.
- **Read is safer than write:** `show` commands before `configure` commands, always.

Before writing any automation script, ask yourself:

1. What is the target device and what credentials does it need?
2. Am I reading state or pushing a change?
3. Have I tested on a single sandbox device before iterating over production?

---

## How This File Fits in the Study Path

```
basic-device-security-day4.md          → SSH prerequisite — IOS SSH config the scripts rely on
  ↓
basic-network-automation.md            ← YOU ARE HERE
  (Python fundamentals, Netmiko, NAPALM, JSON/YAML/XML, first automation project)
  ↓
advanced-network-automation.md         → Ansible, NETCONF, RESTCONF, YANG, Git for network
  ↓
top-level-network-automation.md        → pyATS/Genie, CI/CD, MDT, DevNet, IaC, event-driven
  ↓
CCNP Security/                         → security hardening automated at scale
```

---

## Why Automate: The Case Against Manual CLI

Before writing a single line of Python, understand the problem being solved. Manual CLI management has four compounding failure modes:

| Failure mode | Real-world cost | Automation remedy |
|---|---|---|
| Human error | A typo in an ACL at 2 a.m. takes a data center segment offline | Config rendered from a template — the template is reviewed once, not per-device |
| Inconsistency | 50 routers configured by 10 engineers over 3 years have 50 slightly different configs | A single playbook or script produces the same result on every device |
| Scale ceiling | One engineer can manually touch ~10–15 devices per hour reliably | A Python loop or Ansible playbook touches 500 devices in the same time |
| No audit trail | "Who changed that ACL?" has no answer without automation logs | Every change is code — committed to Git, with author and timestamp |

### Automation Maturity Model

```
Level 0 — Manual CLI
  ↓ Engineer types every command on every device; no record
Level 1 — Scripting (THIS FILE)
  ↓ Python + Netmiko/NAPALM; SSH-based; output saved to files
Level 2 — Orchestration (advanced-network-automation.md)
  ↓ Ansible playbooks; idempotent; structured inventory; roles
Level 3 — API-driven automation (advanced-network-automation.md)
  ↓ NETCONF/RESTCONF; structured YANG data models; config-as-data
Level 4 — Intent-Based Networking (top-level-network-automation.md)
  ↓ DNA Center / Catalyst Center; policy declared at business level;
    platform continuously validates and corrects state
```

---

## OSI Model and Automation — Where Each Layer Is Touched

Network automation does not operate only at the application layer. Every layer has automation entry points:

| OSI Layer | Layer Name | What automation touches here | Tool / Protocol |
|---|---|---|---|
| **L1** | Physical | Interface up/down state, optical power (SFP health) | SNMP `ifOperStatus`, gRPC streaming telemetry |
| **L2** | Data Link | VLAN provisioning, MAC table queries, port security | NETCONF edit-config, REST API (DNA Center), Netmiko `show mac`) |
| **L3** | Network | Route injection, ACL push, prefix-list changes | NETCONF (`ietf-routing` YANG), REST API, NAPALM `load_merge_candidate` |
| **L4** | Transport | ACL rules (TCP/UDP port filters), QoS class-maps | RESTCONF PATCH on `ietf-access-control-list` YANG model |
| **L5** | Session | SSH session establishment used by Netmiko/Ansible | Paramiko (SSH library), Netmiko session handling |
| **L6** | Presentation | Data encoding: JSON / XML / YANG | `json.loads()`, `xmltodict`, ncclient XML parser |
| **L7** | Application | Intent API, NTP/syslog config, device policy | DNA Center Intent API, Cisco NSO service layer |

> **Study rule:** when you write a Netmiko script, your Python code lives at L7, the SSH session at L5/L4, and the IOS command it runs modifies state at L2/L3. Keep the full stack in mind when troubleshooting.

---

# Part 1 — Python Fundamentals for Network Engineers

> You do not need to be a software engineer. You need to be fluent in the patterns
> that appear in network scripts — the same way you are fluent in IOS without knowing
> the kernel internals.

---

## Section 1A — Data Types (with network examples)

```python
# --- Strings: device names, IP addresses, command output ---
hostname = "R1"
ip_address = "192.168.1.1"
interface = "GigabitEthernet0/0"
command = "show ip interface brief"

# --- Integers: VLAN IDs, port numbers, timeout values ---
vlan_id = 100
ssh_port = 22
timeout = 30

# --- Lists: a fleet of devices, a set of commands to push ---
devices = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]  # three router IPs
commands = [
    "interface GigabitEthernet0/0",
    "description UPLINK",
    "no shutdown",
]

# --- Dictionaries: a device record (the core data structure in Netmiko) ---
device = {
    "device_type": "cisco_ios",          # tells Netmiko what CLI it is talking to
    "host": "192.168.1.1",               # the IP or hostname to SSH to
    "username": "admin",                 # SSH username
    "password": "Str0ngP@ss",            # SSH password (move to env vars in production)
    "port": 22,                          # SSH port — default is 22
    "timeout": 30,                       # seconds before the connection gives up
}

# --- Booleans: flags used in conditional logic ---
ssh_only = True
verbose = False
```

---

## Section 1B — Control Flow (with network examples)

```python
# --- if/elif/else: branch on interface state ---
status = "up"

if status == "up":
    print("Interface is operational")
elif status == "administratively down":
    print("Interface has been shut down — check config")
else:
    print(f"Unknown status: {status}")  # f-string: variable in curly braces

# --- for loop: iterate over a device inventory ---
devices = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

for device_ip in devices:
    print(f"Connecting to {device_ip}...")   # f"..." = formatted string literal
    # (Netmiko connection would go here — see Part 2)

# --- while loop: retry until a device is reachable ---
import time

attempts = 0
max_retries = 3

while attempts < max_retries:
    # simulate a connection check
    reachable = True   # replace with actual ping/SSH check
    if reachable:
        print("Device is reachable — proceeding")
        break
    attempts += 1
    print(f"Attempt {attempts} failed — waiting 10 seconds")
    time.sleep(10)
else:
    print("Device unreachable after all retries")
```

---

## Section 1C — Functions (wrapping reusable device logic)

```python
def get_device_record(ip, username, password):
    """
    Build the dictionary Netmiko expects for a Cisco IOS device.
    Returns a dict — ready to pass to ConnectHandler().
    """
    return {
        "device_type": "cisco_ios",
        "host": ip,
        "username": username,
        "password": password,
        "timeout": 30,
    }


def parse_interface_status(show_output):
    """
    Accept the raw text from 'show ip interface brief'.
    Return a list of interfaces that are NOT up/up.
    """
    problem_interfaces = []
    lines = show_output.splitlines()       # split the string into a list of lines
    for line in lines[1:]:                 # skip the header line (index 0)
        if line.strip() == "":             # skip blank lines
            continue
        parts = line.split()               # split on whitespace
        if len(parts) >= 6:
            iface = parts[0]               # first column: interface name
            status = parts[4]              # fifth column: line status
            protocol = parts[5]            # sixth column: protocol status
            if status != "up" or protocol != "up":
                problem_interfaces.append(f"{iface}: {status}/{protocol}")
    return problem_interfaces
```

---

## Section 1D — File I/O and JSON Parsing

```python
import json

# --- Reading a list of device IPs from a plain text file ---
with open("devices.txt", "r") as f:    # 'with' ensures the file closes automatically
    device_ips = [line.strip() for line in f if line.strip()]
    # list comprehension: strip whitespace from each line; skip blank lines

# devices.txt format (one IP per line):
# 192.168.1.1
# 192.168.1.2
# 192.168.1.3

# --- Writing output to a file ---
with open("results.txt", "w") as f:
    for ip in device_ips:
        f.write(f"{ip}: checked\n")    # \n = newline

# --- Parsing a JSON string from an API response ---
json_string = '{"hostname": "R1", "version": "16.9.3", "uptime": "3 days"}'

data = json.loads(json_string)         # parse JSON text → Python dictionary
print(data["hostname"])                # → R1
print(data["version"])                 # → 16.9.3

# --- Reading a JSON inventory file ---
with open("inventory.json", "r") as f:
    inventory = json.load(f)           # json.load() reads directly from a file object

# inventory.json format:
# {
#   "devices": [
#     {"host": "192.168.1.1", "role": "core-router"},
#     {"host": "192.168.1.2", "role": "access-switch"}
#   ]
# }

for device in inventory["devices"]:
    print(f"{device['host']} is a {device['role']}")
```

---

# Part 2 — Netmiko: SSH Automation for Cisco IOS

> Netmiko is a Python library built on top of Paramiko (the low-level SSH library). It
> handles the IOS-specific prompt waiting, paging, and mode navigation that raw Paramiko
> requires you to write yourself.

---

## Section 2A — IOS Prerequisite: SSH Must Be Configured First

Before any Netmiko script can connect, the target IOS device must have SSH enabled.
See `basic-device-security-day4.md` Part 7 for the full walkthrough. Quick reference:

```
! On the IOS device — run these before any Python script
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# username admin privilege 15 secret Str0ngP@ss
R1(config)# line vty 0 4
R1(config-line)#  login local
R1(config-line)#  transport input ssh
R1(config-line)#  exec-timeout 10 0
R1(config-line)#  exit
R1(config)# ip access-list standard MGMT-HOSTS
R1(config-std-nacl)#  permit 192.168.1.0 0.0.0.255   ! your automation host's subnet
R1(config-std-nacl)#  exit
```

> **OSI note:** Netmiko operates at L5 (Session — SSH) and L7 (Application — IOS CLI).
> The TCP connection it uses lives at L4 (port 22). The IOS config above is the L4–L7
> prerequisite for the Python code below.

---

## Section 2B — Installing Netmiko

```bash
# In your terminal (Kali Linux, Ubuntu, macOS — anywhere Python is installed)
pip install netmiko           # install Netmiko and its dependencies
pip install netmiko[full]     # optional: extra device type support

# Verify the install
python3 -c "import netmiko; print(netmiko.__version__)"
```

---

## Section 2C — `send_command`: Reading State from a Device

```python
from netmiko import ConnectHandler   # import the main connection class

# --- Define the target device ---
device = {
    "device_type": "cisco_ios",      # Netmiko device type string — must match the OS
    "host": "192.168.1.1",           # IP of the router
    "username": "admin",             # local account from the IOS config above
    "password": "Str0ngP@ss",        # keep this in an environment variable in real scripts
    "secret": "Str0ngP@ss",          # enable secret — needed if the script must enter priv exec
    "port": 22,                      # SSH port (default 22)
}

# --- Open the connection ---
connection = ConnectHandler(**device)   # ** unpacks the dict into keyword arguments
connection.enable()                     # enter Privileged EXEC (#) mode

# --- Run a show command and capture output ---
output = connection.send_command("show ip interface brief")
# send_command() sends the command, waits for the prompt, and returns the text

print(output)

# --- Always close the connection when done ---
connection.disconnect()
```

**Expected output (truncated):**

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.1.1     YES NVRAM  up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
```

---

## Section 2D — `send_config_set`: Pushing Configuration

```python
from netmiko import ConnectHandler

device = {
    "device_type": "cisco_ios",
    "host": "192.168.1.1",
    "username": "admin",
    "password": "Str0ngP@ss",
    "secret": "Str0ngP@ss",
}

connection = ConnectHandler(**device)
connection.enable()   # must be in privileged exec to enter config mode

# --- Define the config changes as a list of commands ---
config_commands = [
    "interface GigabitEthernet0/1",
    "description AUTOMATED-BY-PYTHON",   # set a description on the interface
    "no shutdown",                        # bring the interface up
]

# --- Push the config ---
output = connection.send_config_set(config_commands)
# send_config_set() enters config mode, sends each command in order, then exits config mode

print(output)

# --- Save the running config to startup config ---
connection.save_config()   # equivalent to 'write memory' or 'copy run start'

connection.disconnect()
```

> **send_command vs send_config_set:**
> - `send_command` — sends one exec-mode command (`show`, `ping`, `debug`); returns the text output
> - `send_config_set` — takes a list; enters `config t` automatically; sends each command; exits config mode; returns all output

---

## Section 2E — Handling Prompts (confirmation dialogs)

Some IOS commands ask for confirmation (Y/N) or additional input. Netmiko handles this with `expect_string`:

```python
# 'clear ip arp' on some IOS versions asks for confirmation
output = connection.send_command(
    "clear ip arp",
    expect_string=r"\[confirm\]",   # wait for this string instead of the CLI prompt
)
connection.send_command("\n")       # send Enter to confirm

# For commands that display '--More--' pagination, Netmiko handles it automatically
# when strip_command=True (default) and strip_prompt=True (default)
output = connection.send_command("show running-config")   # handles --More-- automatically
```

---

## Section 2F — Multi-Device Loop

```python
from netmiko import ConnectHandler

# --- Inventory: list of device dicts ---
inventory = [
    {"device_type": "cisco_ios", "host": "192.168.1.1", "username": "admin", "password": "Str0ngP@ss"},
    {"device_type": "cisco_ios", "host": "192.168.1.2", "username": "admin", "password": "Str0ngP@ss"},
    {"device_type": "cisco_ios", "host": "192.168.1.3", "username": "admin", "password": "Str0ngP@ss"},
]

results = {}  # dict to hold output keyed by device IP

for device in inventory:
    ip = device["host"]
    print(f"Connecting to {ip}...")
    try:
        conn = ConnectHandler(**device)
        conn.enable()
        output = conn.send_command("show version | include uptime")   # targeted grep
        results[ip] = output.strip()
        conn.disconnect()
        print(f"  {ip}: OK")
    except Exception as e:
        results[ip] = f"ERROR: {e}"   # record the error but continue the loop
        print(f"  {ip}: FAILED — {e}")

# --- Print a summary ---
for ip, result in results.items():
    print(f"\n--- {ip} ---")
    print(result)
```

---

## Section 2G — Paramiko vs Netmiko: Comparison Table

| Attribute | Paramiko | Netmiko |
|---|---|---|
| What it is | Low-level SSH library for Python | Built on Paramiko; adds network CLI abstraction |
| Prompt handling | Manual — you must detect prompts yourself | Automatic per device type |
| Paging (`--More--`) | Manual — you must send spacebar | Automatic |
| `enable` / `config t` | You implement it | Built-in methods |
| Multi-vendor support | Transport only — you code the CLI | 60+ device types (`cisco_ios`, `arista_eos`, `juniper_junos`, …) |
| Use case | Custom SSH tools; non-network devices | Network device automation |
| Learning curve | Higher — requires SSH protocol knowledge | Lower — start in an afternoon |
| When to use Paramiko | You need raw SSH control; non-network targets | Almost never for pure network automation |
| When to use Netmiko | Whenever you SSH to a network device | The default choice for SSH-based scripts |

> **OSI note:** both Paramiko and Netmiko operate at L4 (TCP/22) and L5 (SSH session). The
> difference is purely at L7 — how they handle the application-layer dialog with the CLI.

---

# Part 3 — NAPALM: Multi-Vendor Network Abstraction

> NAPALM (Network Automation and Programmability Abstraction Layer with Multivendor support)
> provides a unified Python API across Cisco IOS, IOS-XE, IOS-XR, NX-OS, Arista EOS, and
> Juniper JunOS. The same Python code works on all of them.

---

## Section 3A — Installing NAPALM

```bash
pip install napalm          # installs NAPALM with all supported drivers
```

---

## Section 3B — Connecting and Reading Facts

```python
from napalm import get_network_driver   # factory function that returns a driver class

# --- Select the driver for your device OS ---
driver = get_network_driver("ios")       # "ios" for Cisco IOS/IOS-XE
                                         # other options: "eos", "junos", "nxos", "iosxr"

# --- Create a device object ---
device = driver(
    hostname="192.168.1.1",
    username="admin",
    password="Str0ngP@ss",
)

# --- Open the connection ---
device.open()

# --- get_facts(): standard structured data about the device ---
facts = device.get_facts()
# Returns a Python dict — same keys regardless of vendor:
print(facts["hostname"])        # → R1
print(facts["os_version"])      # → Cisco IOS Software, Version 15.6...
print(facts["uptime"])          # → uptime in seconds (integer)
print(facts["interface_list"])  # → ['GigabitEthernet0/0', 'GigabitEthernet0/1']

# --- get_interfaces(): structured interface data ---
interfaces = device.get_interfaces()
for iface_name, iface_data in interfaces.items():
    state = "UP" if iface_data["is_up"] else "DOWN"
    print(f"{iface_name}: {state} | {iface_data['description']}")

# --- get_bgp_neighbors(): BGP peer state (on routers running BGP) ---
bgp = device.get_bgp_neighbors()
for peer_ip, peer_data in bgp.get("global", {}).get("peers", {}).items():
    up = "Established" if peer_data["is_up"] else "Down"
    print(f"BGP peer {peer_ip}: {up}")

device.close()
```

---

## Section 3C — Config Diff and Commit (the killer NAPALM feature)

NAPALM can compare a desired config against the running config and show you the diff before committing — the same logic as `git diff` before `git commit`.

```python
from napalm import get_network_driver

driver = get_network_driver("ios")
device = driver(hostname="192.168.1.1", username="admin", password="Str0ngP@ss")
device.open()

# --- Load a candidate config (what you WANT it to look like) ---
# Option A: load from a string
device.load_merge_candidate(config="""
interface GigabitEthernet0/1
 description WAN-UPLINK-AUTOMATED
 ip address 10.0.0.1 255.255.255.252
 no shutdown
""")
# load_merge_candidate = merge these changes into the running config
# load_replace_candidate = replace the entire config (use with extreme care)

# --- Compare the candidate against running config ---
diff = device.compare_config()
# Returns a unified diff — lines starting with + are new, - are removed
print(diff)

# --- Commit if the diff looks correct ---
if diff:
    confirm = input("Apply this config? (yes/no): ")
    if confirm.lower() == "yes":
        device.commit_config()       # push the candidate config
        print("Config committed")
    else:
        device.discard_config()      # throw away the candidate without changing anything
        print("Config discarded")
else:
    print("No changes — device already matches desired state")

device.close()
```

**Example diff output:**

```
+interface GigabitEthernet0/1
+ description WAN-UPLINK-AUTOMATED
+ ip address 10.0.0.1 255.255.255.252
+ no shutdown
```

> **OSI note:** NAPALM's config push ultimately operates at L3 (IP addressing), L2 (interface config),
> or L7 (device policy), depending on what config you are loading. The transport is SSH (L4/L5) for
> IOS and IOS-XE. For NX-OS and IOS-XR, NAPALM can also use NETCONF (L7 over SSH), configured
> automatically by the driver.

---

# Part 4 — Data Formats: JSON, XML, and YAML

Network automation constantly converts between three data formats. Knowing each one and how
to parse it in Python is a prerequisite for Sections 2 and 3 of `advanced-network-automation.md`.

---

## Section 4A — Format Comparison Table

| Attribute | JSON | XML | YAML |
|---|---|---|---|
| Full name | JavaScript Object Notation | Extensible Markup Language | YAML Ain't Markup Language |
| Human readable | Good | Moderate — verbose with tags | Excellent — minimal syntax |
| Machine parse speed | Fast | Moderate | Fast |
| Used in | REST APIs, Netmiko TextFSM output, Genie parsers | NETCONF RPCs, SOAP, legacy network APIs | Ansible inventory/playbooks, pyATS testbeds |
| Native Python type | dict / list (via `json` module) | ElementTree / `xmltodict` | dict / list (via `pyyaml`) |
| Config vs state use | Both | Dominant in NETCONF config data | Dominant in automation tooling config |
| Nesting | Yes — with `{}` and `[]` | Yes — with open/close tags | Yes — with indentation (spaces only, no tabs) |

---

## Section 4B — JSON in Python

```python
import json

# --- Parsing a JSON string (from an API response body) ---
raw_json = '''
{
  "ietf-interfaces:interface": {
    "name": "GigabitEthernet1",
    "description": "MGMT",
    "enabled": true,
    "ietf-ip:ipv4": {
      "address": [
        {"ip": "192.168.1.1", "prefix-length": 24}
      ]
    }
  }
}
'''

data = json.loads(raw_json)             # loads() = load from a string
iface = data["ietf-interfaces:interface"]
print(iface["name"])                    # → GigabitEthernet1
print(iface["ietf-ip:ipv4"]["address"][0]["ip"])   # → 192.168.1.1

# --- Writing a dict to a JSON file ---
inventory = {
    "devices": [
        {"host": "192.168.1.1", "role": "core"},
        {"host": "192.168.1.2", "role": "access"},
    ]
}
with open("inventory.json", "w") as f:
    json.dump(inventory, f, indent=2)   # indent=2 makes the file human-readable
```

---

## Section 4C — XML in Python (for NETCONF)

```python
import xml.etree.ElementTree as ET   # standard library — no install needed

xml_string = """
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
      <interface>
        <name>GigabitEthernet1</name>
        <description>UPLINK</description>
        <enabled>true</enabled>
      </interface>
    </interfaces>
  </data>
</rpc-reply>
"""

root = ET.fromstring(xml_string)      # parse the XML string into an Element tree

# --- Define the namespace (required for namespaced XML) ---
ns = {
    "nc":   "urn:ietf:params:xml:ns:netconf:base:1.0",
    "ietf": "urn:ietf:params:xml:ns:yang:ietf-interfaces",
}

# --- Navigate the tree ---
for iface in root.findall(".//ietf:interface", ns):
    name = iface.find("ietf:name", ns).text
    desc = iface.find("ietf:description", ns).text
    print(f"{name}: {desc}")          # → GigabitEthernet1: UPLINK
```

---

## Section 4D — YAML in Python (for Ansible/pyATS)

```python
import yaml   # pip install pyyaml

yaml_string = """
devices:
  R1:
    host: 192.168.1.1
    username: admin
    password: Str0ngP@ss
    platform: cisco_ios
  R2:
    host: 192.168.1.2
    username: admin
    password: Str0ngP@ss
    platform: cisco_ios
"""

data = yaml.safe_load(yaml_string)   # safe_load: does not execute arbitrary Python
# data is now a Python dict

for device_name, attrs in data["devices"].items():
    print(f"{device_name} → {attrs['host']} ({attrs['platform']})")
# → R1 → 192.168.1.1 (cisco_ios)
# → R2 → 192.168.1.2 (cisco_ios)

# --- Reading YAML from a file ---
with open("inventory.yml", "r") as f:
    inventory = yaml.safe_load(f)
```

---

# Part 5 — Numbered Logical Order: Your First Automation Project

The steps below are in strict dependency order. Each step must succeed before the next
starts. Skip any step and you will hit an error that looks like a tool problem but is
actually a prerequisite problem.

---

### Step 1 — Verify Python is installed and create a virtual environment

```bash
python3 --version          # must be 3.8 or later
python3 -m venv netauto    # create an isolated environment called 'netauto'
source netauto/bin/activate   # activate it (Linux/macOS)
# netauto\Scripts\activate    # Windows equivalent
```

**Why first:** a virtual environment keeps your automation dependencies separate from the
system Python. If you install Netmiko at the system level, version conflicts with other
tools will eventually break your scripts.

---

### Step 2 — Install Netmiko and test the import

```bash
pip install netmiko paramiko   # install Netmiko and its SSH dependency
```

```python
# quick_test.py — run this before writing any device-touching code
from netmiko import ConnectHandler   # if this doesn't ImportError, Netmiko is installed
import json
import yaml   # pip install pyyaml
print("All imports OK")
```

**Why before connecting to devices:** confirm the tool is working in isolation before adding
network connectivity to the equation.

---

### Step 3 — Configure SSH on the IOS target device

```
! Do this on the IOS device (paste into console or existing SSH session)
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# username admin privilege 15 secret Str0ngP@ss
R1(config)# line vty 0 4
R1(config-line)#  login local
R1(config-line)#  transport input ssh
R1(config-line)#  exec-timeout 10 0
R1(config-line)#  exit
```

**Why before the Python script:** `ConnectHandler` connects via SSH. If SSH is not
configured on the device, the script gets a `NetmikoTimeoutException` or
`NetmikoAuthenticationException`. Always fix the IOS config before debugging Python code.

---

### Step 4 — Test SSH connectivity from the command line before coding

```bash
ssh admin@192.168.1.1          # manual SSH test from your automation host
# If this works, Netmiko will work. If this fails, Netmiko will also fail.
```

**Why before Netmiko:** if manual SSH fails, the problem is network reachability or IOS SSH
config — not Python. Confirm L4 connectivity (TCP port 22 reachable) before writing code
against it.

---

### Step 5 — Write and test against ONE device

```python
# single_device_test.py
from netmiko import ConnectHandler

device = {
    "device_type": "cisco_ios",
    "host": "192.168.1.1",
    "username": "admin",
    "password": "Str0ngP@ss",
    "secret": "Str0ngP@ss",
}

conn = ConnectHandler(**device)
conn.enable()
output = conn.send_command("show ip interface brief")
print(output)
conn.disconnect()
```

**Why one device first:** if the script has a bug, one device fails. If you jump straight to
looping over 50 devices, 50 devices get the same failure, and the error log is 50 pages long.
Fix the single-device case completely before introducing the loop.

---

### Step 6 — Parse `json.loads` before data manipulation

```python
# If you are consuming API or Genie JSON output, parse it before accessing keys
import json

raw = '{"hostname": "R1", "interfaces": {"Gi0/0": {"is_up": true}}}'
data = json.loads(raw)                     # always parse FIRST
iface_state = data["interfaces"]["Gi0/0"]["is_up"]   # then navigate
```

**Why parse explicitly:** Python treats the raw string as text. Accessing `data["hostname"]`
on a string raises a `TypeError`. Always `json.loads()` before key access.

---

### Step 7 — Add the multi-device loop only after Step 5 and 6 are verified

```python
# multi_device.py — extend the working single-device script
from netmiko import ConnectHandler

devices = [
    {"device_type": "cisco_ios", "host": "192.168.1.1", "username": "admin", "password": "Str0ngP@ss"},
    {"device_type": "cisco_ios", "host": "192.168.1.2", "username": "admin", "password": "Str0ngP@ss"},
    {"device_type": "cisco_ios", "host": "192.168.1.3", "username": "admin", "password": "Str0ngP@ss"},
]

for d in devices:
    try:
        conn = ConnectHandler(**d)
        conn.enable()
        output = conn.send_command("show version | include uptime")
        print(f"{d['host']}: {output.strip()}")
        conn.disconnect()
    except Exception as e:
        print(f"{d['host']}: ERROR — {e}")   # never let one device failure abort the whole loop
```

**Why try/except here:** one device being unreachable should not stop the script from reaching
the other 49. Always wrap multi-device loops in exception handling.

---

# Part 6 — Hands-on Lab 1: Netmiko Multi-Device Inventory Script

> **Lab environment:** Cisco DevNet always-on sandbox (free, no reservation needed)
> URL: `https://devnetsandbox.cisco.com/` → search "IOS XE on CSR1kv"
> Always-on sandbox credentials are published on the sandbox page and rotate periodically.
>
> **Alternatively:** use Cisco Packet Tracer with 3 routers, all SSH-enabled as per Step 3.

---

## Lab Objective

Write a Python script that:
1. Connects to 3 routers via SSH using Netmiko
2. Runs `show ip interface brief` on each
3. Parses the output to find interfaces that are NOT `up/up`
4. Writes the results to a CSV file for review

---

## IOS SSH Prerequisite (run this on each of the 3 routers before the script)

```
! Apply to R1, R2, and R3 — replace IP addresses to match your topology
Router(config)# hostname R1
Router(config)# ip domain-name lab.local
Router(config)# crypto key generate rsa modulus 2048
Router(config)# ip ssh version 2
Router(config)# username admin privilege 15 secret Lab@12345
Router(config)# line vty 0 4
Router(config-line)#  login local
Router(config-line)#  transport input ssh
Router(config-line)#  exec-timeout 10 0
Router(config-line)#  exit
Router(config)# end
Router# write memory
```

---

## Python Script: `inventory_audit.py`

```python
#!/usr/bin/env python3
"""
inventory_audit.py
Connects to 3 routers, checks interface status, writes results to CSV.
"""

import csv                            # standard library CSV writer
from netmiko import ConnectHandler   # SSH automation library
from datetime import datetime         # for timestamping the CSV

# --- Device inventory ---
# In production: load this from a YAML or JSON file (see Part 4)
DEVICES = [
    {
        "device_type": "cisco_ios",
        "host": "192.168.1.1",          # R1 — replace with your device IP or DevNet sandbox IP
        "username": "admin",
        "password": "Lab@12345",
        "secret": "Lab@12345",
    },
    {
        "device_type": "cisco_ios",
        "host": "192.168.1.2",          # R2
        "username": "admin",
        "password": "Lab@12345",
        "secret": "Lab@12345",
    },
    {
        "device_type": "cisco_ios",
        "host": "192.168.1.3",          # R3
        "username": "admin",
        "password": "Lab@12345",
        "secret": "Lab@12345",
    },
]


def parse_interface_brief(output):
    """
    Parse the text output of 'show ip interface brief'.
    Returns a list of dicts, one per interface line.
    """
    interfaces = []
    lines = output.splitlines()           # split into individual lines
    for line in lines[1:]:                # skip the header row (line index 0)
        line = line.strip()
        if not line:
            continue                       # skip blank lines
        parts = line.split()
        if len(parts) < 6:
            continue                       # skip malformed lines
        interfaces.append({
            "interface": parts[0],         # e.g. GigabitEthernet0/0
            "ip_address": parts[1],        # e.g. 192.168.1.1 or unassigned
            "status": parts[4],            # e.g. up or administratively down
            "protocol": parts[5],          # e.g. up or down
        })
    return interfaces


def audit_device(device_config):
    """
    Connect to one device, collect interface data, return structured results.
    Returns a list of row dicts ready for CSV writing.
    """
    rows = []
    host = device_config["host"]
    try:
        print(f"Connecting to {host}...")
        conn = ConnectHandler(**device_config)   # open SSH connection
        conn.enable()                            # enter privileged exec mode
        raw = conn.send_command("show ip interface brief")   # run the command
        conn.disconnect()                        # close the connection cleanly
        interfaces = parse_interface_brief(raw)
        for iface in interfaces:
            rows.append({
                "host": host,
                "interface": iface["interface"],
                "ip_address": iface["ip_address"],
                "status": iface["status"],
                "protocol": iface["protocol"],
                "healthy": "YES" if iface["status"] == "up" and iface["protocol"] == "up" else "NO",
            })
        print(f"  {host}: collected {len(interfaces)} interfaces")
    except Exception as e:
        rows.append({
            "host": host,
            "interface": "CONNECTION_ERROR",
            "ip_address": "",
            "status": str(e),
            "protocol": "",
            "healthy": "ERROR",
        })
        print(f"  {host}: FAILED — {e}")
    return rows


def main():
    all_rows = []
    for device in DEVICES:
        all_rows.extend(audit_device(device))   # extend appends a list into another list

    # --- Write results to CSV ---
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")   # e.g. 20250101_143000
    filename = f"interface_audit_{timestamp}.csv"
    with open(filename, "w", newline="") as csvfile:
        fieldnames = ["host", "interface", "ip_address", "status", "protocol", "healthy"]
        writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
        writer.writeheader()                   # write the column header row
        writer.writerows(all_rows)             # write all data rows

    print(f"\nResults written to {filename}")

    # --- Print a summary of unhealthy interfaces ---
    unhealthy = [r for r in all_rows if r["healthy"] == "NO"]
    if unhealthy:
        print(f"\nWARNING: {len(unhealthy)} interface(s) not up/up:")
        for row in unhealthy:
            print(f"  {row['host']} — {row['interface']}: {row['status']}/{row['protocol']}")
    else:
        print("All interfaces up/up — no issues found")


if __name__ == "__main__":
    main()   # only run when this script is executed directly (not when imported)
```

---

## Running the Lab

```bash
# From your terminal with the netauto virtual environment active:
python3 inventory_audit.py

# Expected output:
# Connecting to 192.168.1.1...
#   192.168.1.1: collected 4 interfaces
# Connecting to 192.168.1.2...
#   192.168.1.2: collected 3 interfaces
# Connecting to 192.168.1.3...
#   192.168.1.3: collected 3 interfaces
#
# Results written to interface_audit_20250101_143000.csv
# WARNING: 2 interface(s) not up/up:
#   192.168.1.1 — GigabitEthernet0/1: administratively down/down
#   192.168.1.2 — GigabitEthernet0/2: down/down
```

---

## DevNet Always-On Sandbox Instructions

1. Go to `https://devnetsandbox.cisco.com` and create a free account.
2. Search for "IOS XE on CSR1kv" — select the always-on sandbox (no reservation needed).
3. The sandbox page shows the current IP, username, and password.
4. Update the `DEVICES` list in the script with the sandbox credentials.
5. Run the script — the sandbox devices are real IOS-XE, not simulated.

> **OSI note for this lab:** the script operates at L7 (IOS CLI parsing), over L5 (SSH
> session), over L4 (TCP port 22), over L3 (IP routing to the sandbox), over L1/L2 (your
> local network or VPN). Every layer must work for the lab to succeed.

---

# Part 7 — Command and Code Quick Reference

```python
# --- Netmiko one-liner cheatsheet ---
from netmiko import ConnectHandler
conn = ConnectHandler(device_type="cisco_ios", host="IP", username="U", password="P", secret="S")
conn.enable()                                        # → R1#
output = conn.send_command("show ip route")          # exec command → returns string
conn.send_config_set(["int gi0/0", "no shut"])       # config commands → returns string
conn.save_config()                                   # write memory
conn.disconnect()                                    # close the SSH session

# --- NAPALM one-liner cheatsheet ---
from napalm import get_network_driver
d = get_network_driver("ios")("192.168.1.1", "admin", "pass")
d.open()
facts = d.get_facts()           # structured device info
ifaces = d.get_interfaces()     # structured interface info
d.load_merge_candidate(config="interface Gi0/1\n description UPLINK")
diff = d.compare_config()       # show what will change
d.commit_config()               # apply the change
d.close()

# --- JSON ---
import json
data = json.loads(string)       # string → dict
json.dump(data, file, indent=2) # dict → file
json.loads / json.dumps         # string ↔ dict

# --- YAML ---
import yaml
data = yaml.safe_load(string)   # string → dict
yaml.dump(data)                 # dict → YAML string

# --- File I/O ---
with open("file.txt", "r") as f: lines = f.readlines()
with open("file.txt", "w") as f: f.write("text\n")
```

---

## Golden Rules

> **SSH first, Python second.** If manual `ssh admin@192.168.1.1` fails, Netmiko will also fail. Fix the network before fixing the script.

> **One device before many.** Test every script against a single device — including the error handling — before looping over a fleet.

> **Never hardcode credentials.** Use environment variables (`os.environ["NET_PASSWORD"]`) or a secrets manager. Credentials in a Python file will eventually end up in Git.

> **Read before write.** Run `show` commands and inspect the diff before pushing config. `compare_config()` and `send_command()` are your friends.

> **Parse, don't grep.** Use NAPALM getters, Genie parsers, or TextFSM rather than string-splitting raw CLI output. Parsers handle edge cases; `split()[4]` does not.

> **This file is the foundation.** Every concept in `advanced-network-automation.md` and `top-level-network-automation.md` builds on SSH connectivity, Python data types, and the loop patterns here.
