# Cyber-Network Professional Roles — The Full Ladder in Logical Order

This file answers one question completely: **what is the fully professional cyber-network career landscape, and what is its highest level?** It widens the two-role comparison in `cybervsNetworCyber.md` into the full role ladder — entry to apex — and stays aligned with the study library you have already built.

---

## How This File Aligns With the Others

```
osi-layer.md / study-plan tables      → entry-level orientation (what certs, what tools)
loftsallLayers.md                     → foundation every tier-1/2 role in this file assumes
ccnp.md / ccie-expert.md              → the network track's mid and apex depth
network_security_engineer.md          → full role profile of the ladder's pivot role (Tier 4)
                                     Part 14 of that file = the ladder slice for that one role
cybervsNetworCyber.md                 → the Tier-4 fork compared head-to-head
kali-logical-order/*.md               → Tier-4/5 offensive fluency used by pentest/red-team roles
deepest-gaps.md                       → the remediation plan that keeps this ladder's
                                         curriculum complete (NAT, WAN, CDP/LLDP, Wireshark…)
cyber-roles.md                        → this file — the whole ladder, in logical order
```

---

# Part 1 — The Shape of the Profession

The cyber-network profession is a pyramid with **two apexes and one hybrid summit**:

```
                         ┌──────────────────────────────┐
                         │      HYBRID SUMMIT           │
                         │  Zero-Trust Architect · IR   │
                         │  Director · CISO (technical) │
                         └──────────────┬───────────────┘
                    ┌───────────────────┴───────────────────┐
              NETWORK APEX                                CYBER APEX
   Network/Enterprise Architect · CCIE          Security Architect · CCIE Security
   (infrastructure mastery)                     (defense-in-depth mastery)
                    └───────────────────┬───────────────────┘
                     TIER 4 — Engineer fork:
        Network Security Engineer  ⇄  Cybersecurity Engineer
                (`cybervsNetworCyber.md` splits exactly here)
                     TIER 3 — Senior operator/analyst years
                     TIER 2 — Administrator / Analyst years
                     TIER 1 — Entry: support desk · NOC · SOC Tier 1
```

**"Highest level" answered precisely:**
- Highest **technical infrastructure** level → Network/Enterprise Architect (CCIE Enterprise/Security class mastery: MPLS, Segment Routing, fabric, telemetry — the whole of `ccie-expert.md`)
- Highest **technical defense** level → Security Architect (owns the security architecture: segmentation strategy, Zero Trust, detection engineering standards — the synthesis of `network_security_engineer.md` Parts 1–13)
- Highest **organizational** level → CISO / VP Security (owns risk, budget, compliance posture, and the security organization — Part 9's compliance world run as a leadership function)
- The rarest profile — and the one your library is deliberately building — is the **hybrid**: architect-level in both planes, able to design the fabric *and* the controls that run on it.

---

# Part 2 — The Role Catalog, Tier by Tier (logical bottom-up order)

Each entry: mission → daily work → core skills → cert alignment → which of your files maps → next role up.

---

## TIER 1 — Entry (0–2 years): getting hands on real systems

### 2.1 IT Support / Helpdesk Technician
- **Mission:** keep users working; first triage of every technical problem in the company
- **Daily:** account unlocks, endpoint imaging, printer/VPN/clientside faults, ticket hygiene
- **Core skills:** Windows/Linux basics, Active Directory user ops, TCP/IP fundamentals (`loftsallLayers.md` Steps 1–5 daily), customer handling
- **Certs:** CompTIA A+, then Network+
- **Your files:** `osi-layer.md` orientation tables; `loftsallLayers.md` Part 1 as the troubleshooting bible
- **Next:** NOC Technician or SOC Analyst Tier 1

### 2.2 NOC Technician (Network Operations Center)
- **Mission:** watch the network; keep availability SLAs; escalate what breaks
- **Daily:** alarm triage (interface down, BGP flap, latency), first-line change execution, maintenance windows, runbook following
- **Core skills:** reading `show` output fluently, ping/traceroute discipline, syslog/NMS tools, escalation writing
- **Certs:** CCNA
- **Your files:** every troubleshooting step of `loftsallLayers.md`; `.tmp-labs` fault drills (capstone 10-fault lab = a NOC shift in miniature)
- **Next:** Network Administrator, or SOC Tier 1 to fork toward security

### 2.3 SOC Analyst Tier 1
- **Mission:** alert triage — decide real vs noise, escalate the real
- **Daily:** SIEM queue work, phishing triage (`network_security_engineer.md` §13D), credential-stuffing detection, ticket escalation to Tier 2
- **Core skills:** log reading (syslog/Windows/proxy — §8A), basic pcap reading, ATT&CK vocabulary (§13C), calm under queue pressure
- **Certs:** Security+; then CySA+ as the bridge to Tier 2
- **Your files:** `network_security_engineer.md` Parts 8 and 13; `kali-logical-order` guides as "know the attacker side" reading
- **Next:** Tier 2 analyst, or NOC→Network Administrator on the network fork

---

## TIER 2 — Operator/Administrator years (2–4 years): owning systems day-to-day

### 2.4 Network Administrator
- **Mission:** run the LAN/WAN day to day — configs, changes, capacity
- **Daily:** switch/router changes, VLAN and ACL work, wireless SSID policy, backup/restore (`loftsallLayers.md` §L), patch-cycle coordination with server teams
- **Core skills:** full IOS fluency, VLAN/STP/EtherChannel operation (Part 3), NAT/PAT operation (deepest-gaps P0 item B1 — close it), WAN links (B3), config hygiene (`copy run start`, TFTP)
- **Certs:** CCNA → CCNP Enterprise (ENCOR while in role)
- **Your files:** `loftsallLayers.md` end-to-end; lab catalog + writeups; `ccnp.md` Parts 1–3 as stretch reading
- **Next:** Network Engineer

### 2.5 System Administrator (the cyber-side peer)
- **Mission:** own servers/endpoints — the surface cybersecurity engineers later defend
- **Daily:** patching pipelines, GPO/hardening (`network_security_engineer.md` Part 11A checklist), identity admin (AD), backup verification
- **Core skills:** Windows Server/Linux internals, PKI basics (§5B), scripting beginnings
- **Certs:** Microsoft/Linux platform certs; Security+ for vocabulary
- **Your files:** security file Parts 10–11 (endpoint/cloud hardening) as the standard to administer toward
- **Next:** Cybersecurity Engineer track, or SOC Tier 2

### 2.6 SOC Analyst Tier 2 / Threat Hunter (security fork of this tier)
- **Mission:** investigate confirmed incidents deeply; proactively hunt what alerting missed
- **Daily:** cross-log investigations (EDR+proxy+DNS), hunt hypotheses (`§13C` loop), detection tuning with engineering
- **Core skills:** log correlation at depth, NetFlow/packet analysis (B4 — the Wireshark gap), attacker TTP fluency, Python basics
- **Certs:** CySA+ / GCIH
- **Your files:** security file Parts 8 and 13; both Kali guides for adversary fluency
- **Next:** Detection Engineer, Incident Responder, or pentest pivot

---

## TIER 3 — Senior operator years (4–7 years): designing solutions, not just applying them

### 2.7 Network Engineer (professional infrastructure role)
- **Mission:** design and improve the network — not merely operate it
- **Daily:** FHRP deployments, routing protocol design (OSPF areas/BGP policy), QoS rollout, SD-WAN templates, automation first scripts
- **Core skills:** everything in `ccnp.md` as working knowledge: FHRP, multi-area OSPF, BGP, redistribution, MQC QoS, WLAN architecture, Ansible/REST basics
- **Certs:** CCNP Enterprise complete
- **Your files:** `ccnp.md` wholesale; `ccie-expert.md` Part 8 methodology for design-grade troubleshooting
- **Next:** Tier-4 fork — Network Security Engineer or Cybersecurity Engineer; or continue toward Network Architect

### 2.8 Detection Engineer / SOC Engineering
- **Mission:** build the detections that Tier 1/2 operate
- **Daily:** SIEM rule authoring mapped to ATT&CK, telemetry pipeline work (MDT from `ccie-expert.md` §6A), log-source onboarding, false-positive budget management
- **Core skills:** query languages (SPL/KQL-class), YANG/telemetry literacy, Python for detection prototyping
- **Certs:** GCIH/GCFA toward GREM-class depth
- **Your files:** `ccie-expert.md` Part 6 (telemetry) + security file §§8B–8C, 13C
- **Next:** Security Architect track or IR leadership

### 2.9 Penetration Tester / Red Teamer (offensive senior role)
- **Mission:** validate controls by attacking them — under written scope always
- **Daily:** scoped engagements following the five-phase lifecycle (`§13B`), exploit research, report writing, debriefing defenders
- **Core skills:** network+application attack depth, Metasploit/msfvenom mastery (`Metasploit-logial-order.md`), wireless audits (`aircrack-ng-logical-order.md`), lateral-movement tradecraft with the restraint of scope
- **Certs:** OSCP (the gate), then CRTO/OSWE for specialization
- **Your files:** both Kali guides as the core curriculum; nmap guide (deepest-gaps B5) to complete the triangle
- **Next:** Red Team Lead, or flip to defensive architect (offense informs the best architects)

---

## TIER 4 — The Engineer fork (the pivot of this whole ladder)

### 2.10 Network Security Engineer — the anchor role of your library
Full profile: `network_security_engineer.md` Parts 1–14. Segmentation, edge hardening, VPN fabric, NAC/ISE, wireless security, detection plumbing, packet truth during IR.
- **Certs:** CCNP Security after CCNP Enterprise; CCIE Security as the apex credential
- **Next:** Security Architect (defense plane) or Network Architect (infrastructure plane)

### 2.11 Cybersecurity Engineer — the systems-side peer
Full comparison: `cybervsNetworCyber.md`. Endpoint/EDR engineering, WAF/email/cloud security, PKI/IAM operation, vulnerability management pipeline, IR execution.
- **Certs:** CySA+/GCIH depth; cloud security specialty; OSCP as offensive fluency
- **Next:** Cloud Security Architect, Security Architect, or Detection/IR leadership

### 2.12 Adjacent Tier-4 specialists worth knowing
| Role | One-line mission | Your file anchor |
|---|---|---|
| Cloud Security Engineer | own the shared-responsibility "you" half | security file §11D |
| IAM Engineer | identities, entitlements, MFA everywhere | §§6A–6C |
| Incident Responder / Forensic Analyst | contain, eradicate, recover, evidence | §8D + B18 gap |
| GRC/Compliance Analyst | prove the control set to auditors | Part 9 |

---

## TIER 5 — Architect & Apex (7+ years): the highest levels

### 2.13 Network / Enterprise Architect (infrastructure apex)
- **Mission:** own the target-state network — fabric, routing domains, telemetry, automation strategy
- **Daily:** design documents, technology selection, standards boards, capacity/roadmap planning, mentoring Tier 3–4
- **Core skills:** `ccie-expert.md` as practiced design vocabulary — MPLS/SR/SRv6, VXLAN fabrics, TI-LFA, telemetry, SD-WAN policy; IS-IS and SD-Access depth are the remaining gaps (deepest-gaps B8/B9)
- **Certs:** CCIE Enterprise Infrastructure — the field's highest infrastructure credential
- **Next/parallel:** Zero-Trust Architect (hybrid summit) or engineering leadership

### 2.14 Security Architect (defense apex)
- **Mission:** own the enterprise security architecture — every layer of Part 1's defense-in-depth as a coherent, funded design
- **Daily:** Zero Trust roadmaps, segmentation strategy (VLAN/PVLAN/firewall tiers from security file Parts 2–4 as design units), detection strategy with SOC engineering, control-mapping to frameworks (Part 9), architecture review boards
- **Core skills:** synthesis across all your files — this role is `network_security_engineer.md` + `ccnp.md`/`ccie-expert.md` security sections + the attack fluency of the Kali guides, held together by risk judgment
- **Certs:** CCIE Security; CISSP as the architecture-recognized credential (its eight domains map almost 1:1 onto your library's parts)
- **Next:** CISO track or Distinguished/principal engineer track

### 2.15 Security Manager → CISO (organizational apex)
- **Mission:** own security as a business function — risk, budget, people, regulator posture
- **Daily:** risk register ownership, program funding, board reporting, breach-response leadership (the §8D process at corporate scale), vendor/insurer negotiations
- **Core skills:** everything above at judgment level rather than keyboard level — plus governance, communication, and crisis leadership
- **Certs:** CISSP → CISM class; technical depth is what separates a credible CISO from a policy-only one (your library is exactly that differentiator)
- **Highest level in the profession:** this seat, ideally reached through architect depth — the "technical CISO" profile the hybrid summit describes

---

# Part 3 — The Two Apexes and the Hybrid, Summarized

| Question | Answer |
|---|---|
| Highest technical *networking* level? | Network/Enterprise Architect — CCIE Enterprise Infrastructure (`ccie-expert.md` = its curriculum) |
| Highest technical *defense* level? | Security Architect — CCIE Security + CISSP (`network_security_engineer.md` + cyber-half of the library = its curriculum) |
| Highest *organizational* level? | CISO — owns risk and the security organization (Part 9 + leadership years) |
| The rarest/highest-impact profile? | The hybrid: architect-grade in both planes — designs fabric and controls together (Zero Trust Architect / IR Director) |

**Where your library deliberately points:** the hybrid summit. The reading order `loftsallLayers.md → ccnp.md → ccie-expert.md → network_security_engineer.md → kali series → role comparisons` is precisely the base-camp route to Tier 5 with both planes intact.

---

# Part 4 — Certification Ladder Mapped to Tiers

| Tier | Network track | Cyber track | Shared/hybrid |
|---|---|---|---|
| 1 | Network+ · CCNA | Security+ | A+ as on-ramp |
| 2 | CCNP Enterprise (in progress) | CySA+ · GCIH | — |
| 3 | CCNP complete + lab depth | GCFA · OSCP | scripting (Python/Ansible) |
| 4 | CCNP Security | Cloud security specialty · OSCP | — |
| 5 | CCIE Enterprise Infrastructure | CCIE Security · GWEB/GREM-class | CISSP (architecture/leadership) → CISM for the CISO seat |

---

# Part 5 — Progression Logic (how moves actually happen)

```
Horizontal moves (sideways, build breadth):
  NOC ⇄ SOC Tier 1        network-side entry ⇄ security-side entry
  NetAdmin ⇄ SysAdmin     infrastructure ⇄ systems (Tier 2 fork feeding Tier 4)
  NetSecEng ⇄ CyberEng    the Tier-4 fork you already mapped in cybervsNetworCyber.md

Vertical moves (up a tier, add design ownership):
  every Tier N role → its Tier N+1 counterpart in the same column

Apex convergence (both planes → one summit):
  Network Architect ┐
                   ├──→ Zero-Trust Architect / IR Director / CISO(technical)
  Security Architect┘
```

**Rules of progression this library encodes:**
1. **Packet truth before policy.** Every upward move is faster when grounded in `loftsallLayers.md`-level fundamentals — architects who cannot read a pcap or a routing table design on faith.
2. **Own the fault before the design.** Tier 3 arrives when you troubleshoot by methodology (`ccie-expert.md` Part 8), not by luck.
3. **Learn the attack to earn the defense.** Tier 4–5 security credibility comes from adversary fluency under authorization discipline (both Kali guides) — the same pairing `deepest-gaps.md` keeps verifying.
4. **Close the gaps you can demonstrate.** The P0 items (NAT, WAN, CDP/LLDP, Wireshark guide, missing lab writeups) are not bookkeeping — they are Tier-2/3 interview content; each closed item is a competency you can prove on request.
5. **Choose your apex deliberately at Tier 4.** The fork mapped in `cybervsNetworCyber.md` is the last point where one curriculum serves both apexes cheaply; after it, specialize — or commit to the hybrid summit knowingly.

---

# Part 6 — Golden Rules of the Ladder

> **Tiers are about ownership, not years.** You move up when you own outcomes (an SLA, a detection pipeline, a segmentation standard), not when a calendar says so.

> **The Tier-4 fork is the real decision.** Everything before it is shared currency; everything after it is chosen depth — revisit `cybervsNetworCyber.md` exactly at that fork.

> **Both apexes are "the highest level" — of different things.** CCIE-class infrastructure mastery and architect-class defense mastery are peers; the hybrid summit stands above both by combining them.

> **The CISO seat is reachable from either apex — and defended best from both.**

> **Your library is already the ladder.** Each file in `resources/` and `kali-logical-order/` is a rung: treat `deepest-gaps.md` as the maintenance schedule that keeps every rung solid before you put career weight on it.
