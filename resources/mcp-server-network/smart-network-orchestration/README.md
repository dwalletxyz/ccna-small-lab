# Smart Network Orchestration

An AI-driven network operations platform that wires Model Context Protocol (MCP) servers directly into CCNA lab workflows. The agent reasons over live topology data, runs real diagnostics, versions Cisco IOS configs, and pulls vendor documentation — all through a unified set of MCP tool calls configured in a single `mcp.json` file.

---

## What "Smart Network Orchestration" Means Here

Traditional network management requires jumping between CLI sessions, monitoring dashboards, documentation tabs, and version-control tools. This project collapses that into one conversational loop:

1. The AI agent receives a network task (diagnose a host, explain a lab topology, review a config change).
2. It selects the right MCP server for the job.
3. It executes the tool call, reasons over the output, and returns a human-readable answer.
4. It persists findings to memory so the next session picks up where the last one left off.

The "smart" part is the decision loop — the agent knows which tool handles which task and chains them together without manual intervention.

---

## Architecture

The system is organized into three layers:

```
┌─────────────────────────────────────────────────────────────┐
│                    CONTROL PLANE                             │
│  AI Agent (Kiro) — natural-language reasoning + MCP calls   │
└──────────────────────────┬──────────────────────────────────┘
                           │  MCP protocol
┌──────────────────────────▼──────────────────────────────────┐
│                  ORCHESTRATION LAYER                         │
│  Workflow engine (network-diagnostics.workflow.json)         │
│  MCP Servers: Globalping · Grafana · Filesystem · Git ·      │
│               Memory · Fetch                                 │
└──────────┬────────────────────┬───────────────────┬─────────┘
           │                    │                   │
┌──────────▼──────┐  ┌──────────▼─────┐  ┌─────────▼────────┐
│   DATA PLANE    │  │  METRIC STORES │  │  TOPOLOGY FILES  │
│  Cisco IOS      │  │  Grafana/Dash0 │  │  YAML + .pkt     │
│  routers/       │  │  SNMP/Netflow  │  │  under /ccna/    │
│  switches in PT │  │  syslog        │  │  resources/      │
└─────────────────┘  └────────────────┘  └──────────────────┘
```

### Control Plane
The AI agent (Kiro) interprets user intent, selects MCP tools, executes them, and synthesizes results. It maintains a mental model of the network by reading topology YAML files and querying the Memory MCP server.

### Orchestration Layer
MCP servers handle the actual work. Each server maps to a specific network function:

| MCP Server | Network Function |
|---|---|
| **Globalping** | Reachability testing: ping, traceroute, MTR, DNS lookup via global probe network |
| **Grafana** | Observability: query dashboards, alerts, metric time-series |
| **Filesystem** | Topology YAML files, Packet Tracer lab configs under `/home/hakara/Documents/ccna/` |
| **Git** | IOS config versioning — commit exports, diff changes, branch for proposed configs |
| **Memory** | Persistent network state: device inventory, VLAN tables, known issues across sessions |
| **Fetch** | RFC retrieval, Cisco documentation, vendor API responses |

### Data Plane
Physical (or simulated) devices, metric stores, and topology files. In this environment that means Cisco IOS routers and switches running in Packet Tracer, metric data from Grafana/Dash0, and YAML topology files stored locally.

---

## MCP Server → Network Function Mapping

### Globalping
- **Tool**: `mcp-server-globalping`
- **Use cases**: Is host X reachable? What is the path to `8.8.8.8`? Are DNS responses consistent across regions?
- **Example prompt**: *"Run a traceroute from 5 global probes to 192.168.1.1 and summarize the path latency."*

### Grafana
- **Tool**: `mcp-grafana`
- **Use cases**: Current interface utilization, BGP/OSPF state panels, active alerts, historical bandwidth trends.
- **Example prompt**: *"Show me the last 1 hour of interface errors on the core switch dashboard."*

### Filesystem
- **Tool**: `mcp-server-filesystem`
- **Use cases**: Read topology YAML files, write diagnostic notes, inspect Packet Tracer lab configs.
- **Example prompt**: *"Read the topology file for Lab 007 and list all subinterfaces."*

### Git
- **Tool**: `mcp-server-git`
- **Use cases**: Commit a Cisco IOS config export with a timestamped message, diff the last two versions, review change history.
- **Example prompt**: *"Show me what changed in R1's running-config since yesterday's commit."*

### Memory
- **Tool**: `mcp-server-memory`
- **Use cases**: Store the active topology model between sessions, track known issues, persist VLAN tables and device inventory.
- **Example prompt**: *"Remember that SW1 has a port security violation on Fa0/5."*

### Fetch
- **Tool**: `mcp-server-fetch`
- **Use cases**: Pull RFC 2328 (OSPF), Cisco IOS command references, vendor API documentation.
- **Example prompt**: *"Fetch the Cisco documentation for `ip ssh version 2` and summarize the prerequisites."*

---

## Quick Start

### 1. Copy `mcp.json` into Kiro settings

```bash
cp mcp.json ~/.kiro/settings/mcp.json
```

Or merge the `mcpServers` block into your existing `~/.kiro/settings/mcp.json`.

### 2. Set your Grafana credentials

Edit `~/.kiro/settings/mcp.json` and replace the placeholder values:

```json
"GRAFANA_URL": "http://localhost:3000",
"GRAFANA_API_KEY": "<your-grafana-api-key>"
```

If you don't have a Grafana instance, remove the `grafana` block — the other servers work without it.

### 3. Install `uvx` if not present

All servers use `uvx` (from [uv](https://github.com/astral-sh/uv)) to run Python-based MCP packages without manual installation:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 4. Reload Kiro

Restart Kiro (or run **Reload MCP Servers** from the command palette). The six network MCP servers will appear in the tool panel.

### 5. Try a first diagnostic

Open a Kiro chat session and type:

```
Ping 8.8.8.8 from 3 global probes and show me the round-trip times.
```

Kiro will invoke the Globalping MCP server and return structured results.

---

## Project Files

| File | Purpose |
|---|---|
| `README.md` | This file — architecture overview and quick start |
| `network-mcp-catalog.md` | Categorized listing of network-relevant MCP servers extracted from the awesome-mcp-servers list |
| `mcp.json` | Kiro MCP configuration — drop into `~/.kiro/settings/` |
| `orchestration-design.md` | Technical design: topology awareness, diagnostics, config tracking, observability, decision loop |
| `workflows/network-diagnostics.workflow.json` | Kiro workflow definition for automated network health checks |
| `steering/network-context.md` | Kiro steering file — auto-activates network context for CCNA/topology tasks |
| `topology/` | YAML topology files for each lab environment |

---

## Lab Environment

This project is built around 29 CCNA labs located at:

```
/home/hakara/Downloads/CCNA Lab Series Course Files/
```

Labs cover VLAN configuration, inter-VLAN routing, SSH, port security, static routing, RIP, and standard ACLs. The steering file (`steering/network-context.md`) maps lab filenames to the specific networking concepts they demonstrate, so the agent can reason about lab topology without opening Packet Tracer.
