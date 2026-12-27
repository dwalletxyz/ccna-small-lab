# Orchestration Design

Technical design for the Smart Network Orchestration system. This document covers how the AI agent discovers network topology, runs automated diagnostics, tracks configuration changes, integrates with observability platforms, and decides which MCP tool to use for each task.

---

## 1. Topology Awareness

The agent maintains a live model of the network by combining static YAML files (ground truth) with a Memory MCP cache (session state).

### Topology YAML Format

Topology files are stored under:
```
/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/topology/
```

Each file describes one lab environment:

```yaml
# topology/lab-007-inter-vlan.yaml
lab: "007 - Inter-VLAN Routing (ROAS)"
description: "Router-on-a-stick with 802.1Q subinterfaces"

devices:
  - name: R1
    type: router
    model: Cisco 2911
    interfaces:
      - name: Gig0/0
        description: Trunk to SW1
        subinterfaces:
          - id: Gig0/0.10
            encapsulation: dot1q
            vlan: 10
            ip: 192.168.10.1/24
          - id: Gig0/0.20
            encapsulation: dot1q
            vlan: 20
            ip: 192.168.20.1/24

  - name: SW1
    type: switch
    model: Cisco 2960
    vlans:
      - id: 10
        name: SALES
        ports: [Fa0/1, Fa0/2]
      - id: 20
        name: ENGINEERING
        ports: [Fa0/3, Fa0/4]
    trunk_ports:
      - port: Gig0/1
        allowed_vlans: [10, 20]

subnets:
  - cidr: 192.168.10.0/24
    vlan: 10
    gateway: 192.168.10.1
  - cidr: 192.168.20.0/24
    vlan: 20
    gateway: 192.168.20.1
```

### Lab File to Topology Concept Mapping

| Lab File | Topology Concept | Key YAML Fields |
|---|---|---|
| `005 - VLAN Configuration.pkt` | VLAN database: IDs, names, port assignments | `vlans[].id`, `vlans[].name`, `vlans[].ports` |
| `007 - Inter-VLAN Routing (ROAS).pkt` | Router subinterfaces, 802.1Q encapsulation | `subinterfaces[].encapsulation`, `subinterfaces[].vlan` |
| `024-026 - Static Routing.pkt` | Routing table, next-hop entries, default routes | `routes[].prefix`, `routes[].next_hop` |
| `023 - SSH.pkt` | Management access, AAA configuration | `management.access`, `aaa.authentication` |
| `029 - Standards ACLs.pkt` | ACL rules, applied interfaces | `acls[].number`, `acls[].rules`, `acls[].applied_to` |

### Filesystem MCP

The agent uses the Filesystem MCP server to read and write topology files:

```
# Read topology
filesystem.read_file("/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/topology/lab-007-inter-vlan.yaml")

# Write updated topology after a config change
filesystem.write_file(path, updated_yaml_content)
```

The Filesystem MCP is restricted to `/home/hakara/Documents/ccna/` as configured in `mcp.json`, which prevents accidental access to unrelated system files.

### Memory MCP

At the start of each session the agent loads the active topology into the Memory MCP knowledge graph:

```
# Store device state
memory.create_entity(name="R1", type="router", observations=["ip: 192.168.10.1", "vlan: 10"])

# Recall in a later session
memory.search_nodes("R1 subinterface vlan 10")
```

This means the agent can answer questions about the topology without re-reading the YAML file on every turn.

---

## 2. Automated Diagnostics

Workflow using Globalping to validate reachability for all hosts defined in a topology file.

### Target Selection

The agent reads device IPs from the topology YAML file:

```python
# Pseudo-code for target extraction
targets = [iface["ip"].split("/")[0]
           for device in topology["devices"]
           for iface in device.get("interfaces", [])
           if "ip" in iface]
```

For lab `024-026 - Static Routing.pkt`, this produces the router interface IPs that form the routing table under test.

### Ping Check

Run 5 packets to each host from at least 3 Globalping probe locations:

```
globalping.ping(target="192.168.10.1", packets=5, locations=["EU", "US", "APAC"])
```

**Threshold**: Flag the host if packet loss > 10% or average RTT > 100 ms from any probe location.

### Traceroute

Run traceroute to identify path issues for flagged hosts:

```
globalping.traceroute(target="192.168.10.1", locations=["EU"])
```

Inspect the hop count and per-hop RTT. A sudden latency spike at a specific hop narrows the fault to that segment.

### DNS Lookup

Validate hostname resolution for any device using DNS names (relevant for lab `023 - SSH.pkt` where hostnames may be configured):

```
globalping.dns(target="router1.lab.local", type="A", locations=["EU"])
```

Compare the resolved IP against the expected IP in the topology YAML. A mismatch indicates a DNS misconfiguration.

### Threshold Logic and Reporting

After all checks run, the agent produces a structured summary:

```json
{
  "host": "192.168.10.1",
  "status": "degraded",
  "packet_loss_pct": 12,
  "avg_rtt_ms": 143,
  "threshold_breach": ["packet_loss > 10%", "rtt > 100ms"],
  "traceroute_anomaly": "hop 4 RTT spike: 98ms → 143ms"
}
```

Hosts with no threshold breaches are marked `"status": "healthy"`.

---

## 3. Config Change Tracking

Git MCP workflow for versioning Cisco IOS configuration exports.

### Export and Commit

After exporting a device's running config (via `show running-config` in Packet Tracer or a real device), the agent commits it:

```
# Stage the new config file
git.add(repo="/home/hakara/Documents/ccna", files=["configs/R1-running.txt"])

# Commit with a timestamped message
git.commit(
  repo="/home/hakara/Documents/ccna",
  message="chore(config): export R1 running-config 2025-01-15T14:32:00"
)
```

Config files are stored at `/home/hakara/Documents/ccna/configs/` with one file per device: `R1-running.txt`, `SW1-running.txt`, etc.

### Diff Review

Before applying a proposed change, the agent surfaces what changed since the last commit:

```
git.diff(repo="/home/hakara/Documents/ccna", ref="HEAD~1")
```

The diff output is parsed and presented as a human-readable summary:

```
R1 config changes:
  + ip access-list standard MGMT_ACCESS
  + permit 192.168.10.0 0.0.0.255
  + deny any log
  Applied to: interface Gig0/0 in
```

This aligns with what is learned in lab `029 - Standards ACLs.pkt`.

### Branching Strategy

- **`main`**: Production-equivalent config — only merged after review.
- **`feature/<change-name>`**: Proposed config changes (e.g., `feature/add-ospf-lab028`).
- **`lab/<lab-number>`**: One branch per lab exercise, preserving the state at each learning step.

The agent creates a feature branch before any config modification:

```
git.create_branch(repo="/home/hakara/Documents/ccna", branch="feature/vlan-10-port-security")
```

After review, merge to main:

```
git.merge(repo="/home/hakara/Documents/ccna", source="feature/vlan-10-port-security", target="main")
```

---

## 4. Observability Pipeline

Grafana and Dash0 integration for real-time and historical network metrics.

### Metrics Sources

| Source | Protocol | Data |
|---|---|---|
| Cisco IOS devices | SNMP v2c/v3 | Interface counters, CPU, memory, error rates |
| Traffic flows | Netflow/IPFIX | Per-flow byte/packet counts, top talkers |
| Device logs | Syslog (UDP 514) | Interface state changes, AAA events, ACL hits |

SNMP polling is configured to run every 60 seconds. Netflow is exported to a collector and forwarded to Grafana's data source.

### Grafana Dashboards

| Dashboard | Panels |
|---|---|
| **Interface Overview** | In/out bps, error rate, duplex/speed, interface state (up/down) |
| **Routing State** | OSPF neighbor count, BGP session state, RIP update counters |
| **Security Events** | ACL hit counts (from lab `029`), port security violations (from labs `017-019`), AAA failures |
| **Device Health** | CPU utilization %, free memory %, process table |

### Alerting Rules

| Alert | Condition | Severity |
|---|---|---|
| Link Down | Interface state = down for > 30s | Critical |
| High CPU | CPU util > 80% for > 5 min | Warning |
| Memory Low | Free memory < 10% | Warning |
| Packet Loss | Error rate > 1% on any interface | Warning |
| BGP Session Down | BGP peer state ≠ Established | Critical |
| ACL Drop Spike | ACL deny hits > 100/min (lab `029`) | Info |

### AI Agent Querying Grafana

The agent queries the Grafana MCP server to retrieve current dashboard state before reasoning about a network issue:

```
# Get current alert state
grafana.list_alerts(state="firing")

# Query a specific metric
grafana.query_datasource(
  datasource="Prometheus",
  query="rate(ifInErrors[5m])",
  time_range="last 1h"
)
```

This allows the agent to correlate a user-reported problem ("R1 seems slow") with real metric data before suggesting a cause.

---

## 5. Decision Loop

How the agent maps user intent to the right MCP tool.

### Intent Classification

The agent first classifies the user's request into one of four intents:

| Intent | Trigger Keywords | Example |
|---|---|---|
| **Diagnose** | "is reachable", "packet loss", "slow", "can't ping", "traceroute" | "Why can't PC1 reach PC3 in lab 007?" |
| **Configure** | "add", "change", "apply", "configure", "set up", "remove" | "Add a standard ACL to block 192.168.20.0/24" |
| **Monitor** | "dashboard", "metrics", "utilization", "alerts", "current state" | "Show me the current interface error rates" |
| **Document** | "explain", "how does", "what is", "RFC", "Cisco docs", "lab notes" | "Explain 802.1Q trunking for lab 006" |

### Tool Selection

```
Diagnose  → Globalping (reachability) + Filesystem (topology) + Memory (known issues)
Configure → Git (config versioning) + Filesystem (topology YAML update) + Memory (record change)
Monitor   → Grafana (dashboards/alerts) + Memory (cache metric context)
Document  → Fetch (RFCs, Cisco docs) + Filesystem (lab notes) + Memory (session context)
```

### Execution Steps

1. **Parse intent**: Classify the user's message into one of the four intents above.
2. **Load context**: Read the relevant topology YAML via Filesystem MCP; query Memory MCP for any cached state about the target devices.
3. **Execute primary tool**: Call the appropriate MCP server (Globalping for diagnose, Git for configure, Grafana for monitor, Fetch for document).
4. **Reason over output**: Parse the tool's response, identify anomalies, compare against topology expectations.
5. **Generate summary**: Write a plain-language answer. For diagnostic results, include host status, threshold breaches, and a recommended action.
6. **Persist findings**: Store new findings (e.g., "R1 Fa0/0 showing 15% packet loss as of 2025-01-15") in Memory MCP for future reference.
7. **Optional follow-up**: If the finding suggests a config change is needed, offer to create a Git branch and stage the change for review.

### Example: Full Diagnostic Loop

User: *"Check if all hosts in lab 007 are reachable."*

```
Step 1: Intent = Diagnose
Step 2: filesystem.read_file("topology/lab-007-inter-vlan.yaml")
        → targets = [192.168.10.1, 192.168.20.1, 192.168.10.10, 192.168.20.10]
        memory.search_nodes("lab-007 known issues")
        → no cached issues found
Step 3: globalping.ping(target="192.168.10.1", packets=5, locations=["EU","US"])
        globalping.ping(target="192.168.20.1", packets=5, locations=["EU","US"])
        ... (repeat for all targets)
Step 4: 192.168.10.1 → 0% loss, RTT 2ms → healthy
        192.168.20.1 → 0% loss, RTT 2ms → healthy
        192.168.10.10 → 100% loss → unreachable (possible subinterface encapsulation mismatch)
Step 5: "3 of 4 hosts healthy. 192.168.10.10 is unreachable — verify Gig0/0.10 encapsulation
         and that VLAN 10 is allowed on the trunk port (see lab 008-009 for common ROAS issues)."
Step 6: memory.create_entity("lab-007-issue-01",
          observations=["192.168.10.10 unreachable", "suspected ROAS encapsulation mismatch"])
```

This loop runs entirely within a single Kiro session with no manual tool switching.

---

## Lab File References

The following lab files from `/home/hakara/Downloads/CCNA Lab Series Course Files/` are directly referenced in this design:

- `005 - VLAN Configuration.pkt` — VLAN topology YAML schema
- `006 - Trunk Encapsulation.pkt` — trunk port configuration
- `007 - Inter-VLAN Routing (ROAS).pkt` — subinterface topology, primary diagnostic target
- `008-009 - ROAS Troubleshooting.pkt` — common encapsulation mismatch scenarios
- `010 - Local Username-Password DB.pkt` — AAA config in topology YAML
- `017-019 - Port Security.pkt` — security event alerting rules
- `022 - Telnet.pkt` — VTY line management access
- `023 - SSH.pkt` — SSH management access, DNS name resolution testing
- `024-026 - Static Routing.pkt` — routing table topology YAML, traceroute path analysis
- `027-028 - RIP.pkt` — RIP update counters in Grafana dashboard
- `029 - Standards ACLs.pkt` — ACL hit count alerting, config diff review
