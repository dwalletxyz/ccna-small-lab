# Deepest Gaps Analysis — Full Study Library Audit

**Scope:** every markdown study artifact under `/home/hakara/Documents/ccna/resources/` and `/home/hakara/Documents/ccna/kali-logical-order/`, plus the lab catalog referencing `/home/hakara/Downloads/CCNA Lab Series Course Files/`.
**Method:** full-content reads of each guide as built, plus verification greps across the whole workspace for suspected-missing topics (CDP/LLDP, NAT, IS-IS, Wireshark/pcap, RF power math, LISP/DNA Center, Terraform/gNMI, rommon/password recovery, serial WAN encapsulations, GNS3/EVE-NG). Every gap below cites where content exists (if anywhere) — nothing is asserted from memory alone.

---

## Part A — Library Inventory and Structural Health

| File | Role | Status |
|---|---|---|
| `learning more on how to use packat tracer from cisco.md` | NetAcad course links + core command tables | ✅ healthy |
| `osi-layer.md` | Career/CCNA-explainer Q&A (study-plan tables, cert ladder) | ⚠️ overlaps `network_security_engineer.md` Part 14 and `cybervsNetworCyber.md` Part 4 — same cert-ladder material now lives in three places |
| `loftsallLayers.md` | CCNA core: OSI troubleshooting + L2/L3/L4–7 deep dives (Parts 1–4) | ✅ healthy, largest file |
| `ccna.md` | **byte-for-byte duplicate of `loftsallLayers.md`** (same title, same content) | ❌ redundancy |
| `ccnp.md` | CCNP deep dives (Parts 1–7) | ✅ healthy |
| `ccie-expert.md` | CCIE infrastructure mastery (Parts 1–8) | ✅ healthy |
| `network_security_engineer.md` | Security track, incl. Parts 11–14 (endpoint/cloud/SOC/career) | ✅ healthy |
| `cybervsNetworCyber.md` | Role comparison | ✅ healthy |
| `hands-on-packet-tracer.md` | Index of all 76 labs (TOC only) | ⚠️ index exists, but full lab writeups live only in temp files (see A2) |
| `.tmp-labs-020-039.md` | Full writeups for labs 020–039 (+ earlier-range content) | ⚠️ valuable, unstable name — treated as scratch by tooling |
| `.tmp-labs-060-076.md` | Full writeups for labs 060–076 incl. WAN/PPP capstone and fault drills | ⚠️ same |
| `mcp-server-network/…` | Side project: network-orchestration MCP design + catalogs | ⚠️ disconnected from the study path (see A5) |
| `github-mcp-server/github-mcp-server/…` | Vendored third-party Go repo incl. `.git`, `node_modules` scale noise | ❌ not study content inside `resources/` (see A6) |
| `kali-logical-order/Metasploit-logial-order.md` | Offensive workflow guide (authorization-first) | ✅ healthy |
| `kali-logical-order/aircrack-ng-logical-order.md` | Wireless audit guide (own-AP scope) | ✅ healthy |

### A1 — Duplication: `ccna.md` vs `loftsallLayers.md`
`ccna.md` carries the identical title and body of the troubleshooting guide. Two consequences: edits land in one copy and silently miss the other, and grep results double-count every topic. **Action:** delete one (keep `loftsallLayers.md`, the name every other guide cross-references — `network_security_engineer.md`, `cybervsNetworCyber.md`, both Kali guides all cite it), or make `ccna.md` a one-line pointer.

### A2 — High-value content trapped in `.tmp-*` files
The NAT labs (static, dynamic pool, PAT overload, full verification/troubleshooting tables), the CDP/LLDP lab, the entire serial-WAN sequence (PPP encapsulation, PAP/CHAP authentication with hostname/username pairing, PPP Multilink, PPPoE Dialer), the SPAN/RSPAN lab, DHCP relay (`ip helper-address`) and the 10-fault troubleshooting capstone — all verified present — live **only** in files whose names mark them as deletable scratch. Nothing in the permanent guides links to them. **Action:** rename to `labs-020-039.md` / `labs-060-076.md` and link them from `hands-on-packet-tracer.md`.

### A3 — Missing lab writeup ranges
Index promises 76 labs; writeups exist only for 020–039 and 060–076. **Labs 001–019 and 040–059 have no writeup anywhere in the workspace** — including Lab 041 (password recovery / config backup / IOS upgrade), Lab 045 (DTP), 046–047 (VTP), 048–049 (STP election), 050–051 (EtherChannel), 052–053 (inter-VLAN SVI/ROAS troubleshooting). Those `.pkt` files exist in Downloads, so the gap is documentation, not source material. **Action:** generate the two missing writeup batches in the same lab format.

### A4 — Naming and cross-reference hygiene
Filenames contain typos that every future cross-reference must reproduce (`packat`, `loftsall`, `logial` ×2). No master index exists. **Action:** optional rename pass (keeping redirects/notes at old names), plus a top-level `study-plan.md` index (see E1).

### A5 — Orphaned orchestration project
`resources/mcp-server-network/smart-network-orchestration/` contains real design effort (branch strategy `lab/<number>`, dashboard metrics aligned to lab topics 017–019/024–026/029, a steering file mapping lab IDs). Nothing in the study guides mentions it; nothing in it points back at the guides. **Action:** either fold its lab-ID mapping into the study plan as the "automation practicum," or move it out of `resources/` to keep study material clean.

### A6 — Vendored repository inside study resources
`resources/github-mcp-server/github-mcp-server/` is a full third-party repository (own `.git`, workflows, `pkg/`, UI lockfiles). It pollutes every topic grep (the IS-IS query returned Go code hits like `IsIssueField`, and base64 icon blobs matched unrelated patterns) and will keep degrading every future audit like this one. **Action:** relocate outside `resources/` or exclude from the study workspace.

---

## Part B — Verified Content Gaps by Domain

Severity: **P0** = exam-critical or referenced-but-absent · **P1** = important depth gap · **P2** = completeness.

| # | Topic | Evidence from audit | Where it belongs | Sev |
|---|---|---|---|---|
| B1 | **NAT/PAT as a core networking topic** | Present only in `.tmp-labs-*` and `network_security_engineer.md` §12C (as a security boundary). Absent from `loftsallLayers.md` and `ccnp.md` — yet NAT/PAT is a heavily weighted CCNA domain | New "Section C2" in `loftsallLayers.md` Part 2 (static/dynamic/PAT, inside/outside/local/global vocabulary, verification) cross-linking security §12C | P0 |
| B2 | **CDP and LLDP** | Only in `.tmp-labs-020-039.md` (full lab exists: timers 30/120 vs 60/180, LLDP-MED, per-interface tx/rx) and a one-line mention in the Packet-Tracer command table. No permanent guide covers them | New "Discovery & management protocols" subsection beside syslog/NTP/SNMP in `loftsallLayers.md` §L | P0 |
| B3 | **WAN technologies: serial, HDLC vs PPP, PAP/CHAP, PPP Multilink, PPPoE/Dialer** | Full lab-grade content exists only in `.tmp-labs-060-076.md` (DCE clock rate, CHAP username=peer-hostname pairing, MLP group rules, Dialer config). Permanent guides cover DMVPN/MPLS but never layer-1/2 WAN basics | New Part in `ccnp.md` (or promotion of the tmp content) — "WAN encap & branch access" | P0 |
| B4 | **Wireshark / tcpdump packet analysis** | Only name-drops (`osi-layer.md` tools table, `cybervsNetworCyber.md` skills matrix, `ccie-expert.md` SPAN/EPC plumbing). No guide teaches capture/display filters, follow-stream, expert info, or reading a handshake capture — despite both Kali guides assuming pcap literacy | New `kali-logical-order/wireshark-logical-order.md` (filters, streams, protocol dissection tied to OSI layers of `loftsallLayers.md`) | P0 |
| B5 | **nmap / service enumeration as its own guide** | Both Kali guides lean on scanning (`db_nmap`) but no standalone nmap guide exists (flagged as the natural third file when the series began) | New `kali-logical-order/nmap-logical-order.md` (scan types, timing, NSE, output formats → feeding Metasploit DB) | P1 |
| B6 | **Wireless RF fundamentals: dBm/dBi/EIRP, FSPL, antenna gain/types, channel width, roaming** | Grep for `dBm|dBi|EIRP` matched nothing in any study guide. `ccnp.md` Part 6 covers architecture/standards/security but zero RF math or design | Extend `ccnp.md` Part 6 with an RF-design section | P1 |
| B7 | **WLC configuration walkthrough (CAPWAP join, WLAN→VLAN mapping, flexconnect basics)** | `ccnp.md` 6A describes architecture conceptually; `ccie-expert.md` has VXLAN but no campus WLC config path; security file references WLC commands (`show rogue ap summary`) never taught anywhere | Extend `ccnp.md` Part 6 | P1 |
| B8 | **IS-IS** | Only two passing mentions (`ccie-expert.md` underlay examples). No L1/L2, TLV, metric, or config content anywhere — expected depth for CCIE-adjacent study | New section in `ccie-expert.md` Part 2 (IS-IS vs OSPF, levels, config, SR integration) | P1 |
| B9 | **SD-Access / DNA Center / LISP campus fabric** | Grep matched only a passing VXLAN sentence and one DNA API snippet in `ccnp.md`. No fabric/endpoint-ID/locator/control-plane content | Extend `ccnp.md` automation part or `ccie-expert.md` (LISP+EID/locator, SGT/TrustSec ties into security file) | P1 |
| B10 | **Terraform and gNMI in the automation stack** | Grep: gNMI one bullet in `ccie-expert.md`; Terraform only inside the MCP catalog. Guides cover Ansible/NETCONF/RESTCONF/pyATS but not the two fastest-growing pieces | Extend `ccie-expert.md` Part 6 (gNMI dial-out/in, Terraform provider workflow) | P2 |
| B11 | **IOS lifecycle: boot sequence, rommon/config-register, password recovery, image install/upgrade, licensing** | Exists only as a lab-index entry (Lab 041) whose writeup batch (040–059) is missing entirely (A3). Permanent guides jump from `copy run start` to TFTP backup with no boot/rommon content | New section in `loftsallLayers.md` Part 1 (device lifecycle beside config-save content) once Lab 041 writeup is restored | P0 (as exam domain) |
| B12 | **IPv6 multicast (MLD, PIM6, embedded-RP)** | `ccnp.md`/`ccie-expert.md` multicast parts are IPv4-only (PIM/IGMP/MSDP — thorough); the IPv6 half of multicast is absent | Extend `ccie-expert.md` Part 5 | P2 |
| B13 | **GETVPN / advanced VPN beyond site-to-site, DMVPN, FlexVPN** | Security file covers IPsec site-to-site deeply and `ccie-expert.md` covers FlexVPN; group-encrypted transport (GETVPN) and remote-access scalability patterns are missing | Extend `network_security_engineer.md` Part 5 | P2 |
| B14 | **QoS on wireless + trust boundaries between WLC/AP/wired** | `ccnp.md` Part 4 covers MQC on routers; no wireless QoS (WMM→DSCP mapping, CAPWAP QoS profiles) anywhere | Extend `ccnp.md` Part 6 | P2 |
| B15 | **Git/version-control fundamentals for network engineers** | Automation guides push config and scripts with zero version-control discipline; the orchestration project (A5) already assumes branch-per-lab workflows | Short section in `ccnp.md` Part 7 or the study plan | P2 |
| B16 | **Ansible deepening: vault, roles, check-mode, error handling** | Current Ansible content is one inventory + one playbook. Telemetry/pyATS go deep; Ansible stays at hello-world depth | Extend `ccnp.md` Part 7 / `ccie-expert.md` Part 6 | P2 |
| B17 | **Containers/Kubernetes networking & security; OT/IoT/ICS** | Security file Part 11D covers cloud VM/IAM posture; container networking (CNI, network policy) and OT segmentation appear nowhere | Extend `network_security_engineer.md` Parts 11–12 (clearly scoped as breadth topics) | P2 |
| B18 | **Digital forensics (disk/memory) beyond the IR outline** | `cybervsNetworCyber.md` lists system forensics as a cyber-role ✅ skill; no file teaches any of it (memory order of volatility, imaging, chain of custody) | Extend `network_security_engineer.md` Part 8 | P2 |

---

## Part C — Alignment Gaps Between Existing Files

| Gap | Detail | Fix |
|---|---|---|
| C1 | Career material triplicated | `osi-layer.md` cert-ladder/study tables ↔ `network_security_engineer.md` §14 ↔ `cybervsNetworCyber.md` Part 4 | Make §14 authoritative; reduce `osi-layer.md` to its unique content (or fold it into the study-plan index) |
| C2 | Kali guides cite a future nmap guide implicitly | Both offensive guides route discovery through `db_nmap`/`aireplay` with no underlying scanning-primer file to anchor them | Author `nmap-logical-order.md` (B5) — it is the missing third leg of the Kali series |
| C3 | Packet-Tracer lab catalog ↔ theory guides never cross-link | `hands-on-packet-tracer.md` indexes labs by exam domain; guides reference "labs 024–026" style IDs only inside the orphaned MCP project | Add per-section "matching labs" pointers (e.g., VLAN section → Labs 005–009; STP section → 048–049) in the study-plan index |
| C4 | The 040–059 content hole breaks the catalog's own promise | TOC lists DTP/VTP/STP/EtherChannel/inter-VLAN labs whose writeups don't exist (A3), while theory for those exact topics exists in `loftsallLayers.md` Part 3 | Generate writeups batch, then wire C3 links |
| C5 | Security file's wireless sections assume WLC commands never taught | `show rogue ap summary`, PMF toggles, and rogue containment are referenced as verification steps with no prerequisite walkthrough (B7) | Land B7 before treating those sections as self-contained |

---

## Part D — What Is Already Complete (verified, no action)

Recorded so the next audit doesn't re-litigate: OSI troubleshooting + all-layer command maps; subnetting/CIDR/IPv4-IPv6; static/RIP/OSPF/EIGRP/BGP incl. communities, regex, confederations, RPKI; MPLS/L3VPN/VRF/SR-MPLS/TI-LFA/SRv6; STP family incl. MST/RSTP/guards; EtherChannel incl. load-balance; FHRP trio; QoS incl. HQoS/WRED; multicast IPv4 incl. SSM/Bidir/MSDP/mVPN; MACsec/VXLAN; AAA/802.1X/NAC/ZBF/ASA/CoPP/uRPF/FlexVPN/PKI/DMARC; endpoint/web/email/cloud; SOC/ATT&CK/IR/compliance; both authorization-first Kali guides; the role-comparison file.

---

## Part E — Prioritized Remediation Plan

**P0 — do first (exam-critical or referenced-but-missing)**
1. Resolve the `ccna.md` duplicate (A1).
2. Stabilize lab content: rename both `.tmp-labs-*` files, link them from the catalog (A2).
3. Author missing lab writeups 001–019 and 040–059 (A3) — restores B11 content with it.
4. Add NAT/PAT section to `loftsallLayers.md` Part 2 (B1).
5. Add CDP/LLDP to the management-protocols section (B2).
6. Add WAN-encapsulation part to `ccnp.md` (B3).
7. Author `kali-logical-order/wireshark-logical-order.md` (B4).

**P1 — next depth pass**
8. `nmap-logical-order.md` (B5) — completes the Kali series triangle.
9. RF math + WLC walkthrough extension of `ccnp.md` Part 6 (B6, B7) — also unblocks C5.
10. IS-IS section in `ccie-expert.md` (B8).
11. SD-Access/LISP/TrustSec fabric section (B9).

**P2 — completeness sweeps**
12. Terraform/gNMI extension (B10); IPv6 multicast (B12); GETVPN (B13); wireless QoS (B14); Git + Ansible deepening (B15/B16); containers/OT breadth + forensics depth (B17/B18).

**Housekeeping in the same pass**
13. Move `github-mcp-server/` out of `resources/` (A6) — every grep in future audits will otherwise drown in Go code and lockfile noise.
14. Decide the home of `mcp-server-network/`: fold into the study plan as the automation practicum, or relocate (A5).
15. Create `resources/study-plan.md` as the single index: reading order (loftsallLayers → ccnp → ccie-expert → security → role comparison → Kali series), lab-range mapping per topic (C3/C4), cert ladder pointer (C1), and the remediation checklist from this file as live checkboxes.

**Re-verification after remediation** — rerun exactly these greps and expect permanent-guide hits (not `.tmp` hits): `CDP|LLDP`, `ip nat inside source`, `encapsulation ppp|clock rate`, `dBm|EIRP`, `IS-IS`, `LISP|SD-Access`, `Terraform|gNMI`, `rommon|boot system|config-register`, `Wireshark|display filter` — and confirm `ccna.md` either no longer duplicates the troubleshooting guide or exists only as a pointer.
