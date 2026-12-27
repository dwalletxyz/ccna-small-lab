---
inclusion: auto
name: network-context
description: "Active when working on network tasks, topology, Cisco IOS config, or CCNA labs"
---

## Network Lab Topology Summary

- Lab environment: Cisco IOS routers and switches in Packet Tracer
- Lab files at `/home/hakara/Downloads/CCNA Lab Series Course Files/` (29 labs, numbered 001–029)
- Topology YAML files at `/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/topology/`
- Config exports at `/home/hakara/Documents/ccna/configs/` (committed via Git MCP)
- Diagnostic results written to `/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/workflows/.agents/`

---

## Key Concepts from Lab Files

| Lab | File | Concept |
|-----|------|---------|
| 005 | VLAN Configuration | VLAN IDs, port assignments, `vlan database` |
| 006 | Trunk Encapsulation | 802.1Q trunking between switches |
| 007 | Inter-VLAN Routing (ROAS) | Router-on-a-stick subinterfaces |
| 008-009 | ROAS Troubleshooting | Encapsulation mismatch, native VLAN issues |
| 010 | Local Username-Password DB | `username` / `secret`, `login local` |
| 013-014 | CDP | Neighbor discovery, device info |
| 017-019 | Port Security | MAC limiting, violation modes |
| 022 | Telnet | VTY line access |
| 023 | SSH | `crypto key generate rsa`, `ip ssh version 2` |
| 024-026 | Static Routing | `ip route`, default routes, floating static |
| 027-028 | RIP | `router rip`, version 2, `network` statements |
| 029 | Standard ACLs | `access-list`, permit/deny, applied with `ip access-group` |

---

## Active MCP Tools for Network Tasks

- **Globalping**: use for live ping, traceroute, MTR, DNS checks against real internet targets
- **Git MCP**: use to commit and diff Cisco IOS config exports stored under `/home/hakara/Documents/ccna/`
- **Filesystem MCP**: use to read/write topology YAML files and lab notes
- **Memory MCP**: use to persist device inventory, known issues, VLAN tables across sessions
- **Fetch MCP**: use to retrieve RFCs, Cisco documentation, and vendor command references
- **Grafana MCP**: use to query dashboards, alerts, and time-series metrics when an observability stack is running

---

## Conventions

- Topology files: YAML at `/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/topology/`
- Config exports: plain text, one file per device (e.g., `R1-running.txt`), committed via Git MCP
- Diagnostic results: written to `/home/hakara/Documents/ccna/resources/mcp-server-network/smart-network-orchestration/workflows/.agents/`
- Git branching: `lab/<number>` for lab snapshots, `feature/<name>` for proposed changes, `main` for reviewed configs
- Threshold flags: packet loss > 10% or average RTT > 100 ms triggers a warning
- VLAN naming: match the lab file convention (SALES = VLAN 10, ENGINEERING = VLAN 20 for lab 007)

---

## Common Cisco IOS Commands by Lab Topic

### VLAN (Lab 005)
```
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

### Trunking (Lab 006)
```
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport trunk allowed vlan 10,20
```

### Inter-VLAN Routing / ROAS (Lab 007)
```
R1(config)# interface gig0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
```

### SSH (Lab 023)
```
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# line vty 0 4
R1(config-line)# transport input ssh
R1(config-line)# login local
```

### Static Routing (Labs 024-026)
```
R1(config)# ip route 192.168.20.0 255.255.255.0 192.168.1.2
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

### Standard ACL (Lab 029)
```
R1(config)# access-list 10 permit 192.168.10.0 0.0.0.255
R1(config)# access-list 10 deny any log
R1(config)# interface gig0/0
R1(config-if)# ip access-group 10 in
```
