# Vendor Comparison — Cisco, Huawei, Juniper, and the Rest of the Ladder Landscape

Cisco is not the network world — it is one (dominant) dialect of it. This file maps the whole vendor landscape in the same logical order as the rest of the library: portability principle first, then each major vendor's OS and command style, then full CLI translation tables, then every vendor's certification ladder mapped onto the tier system from `cyber-roles.md`, then regional market reality and how to choose a second vendor.

---

## How This File Aligns With the Others

```
loftsallLayers.md → ccnp.md → ccie-expert.md   → ALL Cisco-flavored, but every protocol inside them
                                                  (VLANs, STP, OSPF, BGP, NAT, QoS, multicast) is a
                                                  public standard — portable to every vendor below
network_security_engineer.md / cyber-roles.md    → the tier ladder this file maps vendor certs onto
deepest-gaps.md                                  → the content gaps that hurt in ANY vendor's interview
vendor-comparison.md                              → this file — the same knowledge, every dialect
```

| Vendor | What your existing files give you there |
|---|---|
| Cisco | The entire library, directly |
| Huawei / H3C / Juniper / Nokia / Arista / Aruba | Every concept, protocol behavior, and troubleshooting method — only the command verbs change (the translation tables below close that gap) |

---

# Part 1 — The Portability Principle (read this before any table)

**Protocols are portable. Verbs are not.**

Everything the library teaches about how networks *behave* is standards-based:

| Concept you learned | Governing standard | True on Cisco, Huawei, Juniper, H3C, Nokia, Arista alike |
|---|---|---|
| Ethernet frames, MAC learning | IEEE 802.3 | ✅ identical behavior |
| VLANs and trunks | IEEE 802.1Q | ✅ same tag format, same native-VLAN semantics |
| STP / RSTP | IEEE 802.1D / 802.1w | ✅ same BPDU logic, same root election math |
| Link aggregation | IEEE 802.3ad / LACP | ✅ same LACPDU negotiation |
| IPv4/IPv6, subnetting | IETF RFCs | ✅ identical — masks don't care about the logo |
| OSPF, BGP, IS-IS | RFC 2328 / 4271 / ISO 10589 | ✅ same LSAs, same path selection |
| NAT/PAT, QoS DiffServ, IPsec/TLS | RFCs | ✅ same semantics, different CLI spelling |

What changes per vendor: **the CLI shell, the config model (imperative vs hierarchical/commit), and the certification ladder name.** That is why your Cisco foundation transfers everywhere — and why every translation table below is short.

**The second axis — config philosophy, worth more than vocabulary:**

| Philosophy | Vendors | Feel |
|---|---|---|
| Imperative line-CLI (edit running state, save explicitly) | Cisco IOS/IOS-XE, Huawei VRP, H3C Comware, Arista EOS | Commands apply immediately; `save`/`copy run start` persists |
| Hierarchical + commit/rollback | Juniper Junos, Nokia SR OS MD-CLI | Build a candidate config with `set` statements, `commit` atomically, `rollback` on failure |
| GUI/declaration-first (modern management) | Cisco Meraki/DNA Center, Huawei iMaster NCE, Arista CloudVision, Juniper Mist/Apstra | Intent pushed from a controller; CLI becomes the exception path (`ccnp.md` Part 7 / SD-WAN sections already teach this model) |

Learning one imperative CLI plus one commit-model CLI (IOS + Junos is the classic pair) makes you effectively trilingual across the industry.

---

# Part 2 — Vendor-by-Vendor: OS, Command Style, and Ladder

---

## Section 2A — Cisco (your baseline)

- **OS:** IOS / IOS-XE / IOS-XR / NX-OS (DC) — imperative CLI
- **Reading line:** `show` · `configure terminal` · `no` to remove · `copy run start` to persist
- **Ladder:** **CCNA → CCNP → CCIE** per track (Enterprise, Security, Service Provider, Data Center)
- **Your files:** the whole library; apex tiers map to `ccie-expert.md`
- Everything below is expressed as a delta from this baseline.

---

## Section 2B — Huawei (the closest full mirror)

- **OS:** VRP (Versatile Routing Platform) — imperative CLI, view hierarchy instead of IOS mode names
- **Ladder (verified):** Huawei's professional program is three tiers — **HCIA (Associate/engineer) → HCIP (Professional/senior engineer) → HCIE (Expert)**, with HCIE including hands-on lab assessment ([Huawei program overview](https://e.huawei.com/en/ict-insights/global/ict_insights/ict32-talent-ecosystem/talent-value/certificate-trip), [learning/certification portal](https://e.huawei.com/eu/solutions/services/learning-and-certification)). Networking track: **HCIA-Datacom → HCIP-Datacom → HCIE-Datacom**; sibling tracks in Security, Cloud, Storage, AI ([track summary](https://www.examsvce.com/Huawei.html)).
- **Dialect rules that convert almost everything:**
  - `show` → **`display`**
  - `no <x>` → **`undo <x>`**
  - `configure terminal` → **`system-view`** (config views nest by protocol; `quit` steps back like `exit`)
  - `hostname` → **`sysname`**; save = **`save`** (VRP prompts to overwrite, asks for a filename — closer to `copy run start` + TFTP naming in one)
  - `?` help and Tab completion work the same way you already practice
- **Interface naming:** `GigabitEthernet0/0/0` (three-number slot style) vs Cisco's `GigabitEthernet0/0`
- **Lab platform:** Huawei eNSP simulator is the Packet Tracer equivalent — same teaching role for Datacom tracks.

---

## Section 2C — Juniper (the biggest conceptual jump — and the most valuable second CLI)

- **OS:** Junos — hierarchical candidate-config model with commit/rollback, running on FreeBSD
- **Ladder (verified):** four tiers per track — **JNCIA (Associate) → JNCIS (Specialist) → JNCIP (Professional) → JNCIE (Expert)** — where Associate/Specialist/Professional are written exams and **JNCIE is a hands-on lab**; tracks include Enterprise Routing & Switching, Service Provider, Security, Data Center, Cloud, Automation & DevOps, Design, and Mist AI ([Juniper tracks overview](https://www.juniper.net/us/en/training/certification/tracks.html), [tier/track breakdown](https://passitexams.com/articles/juniper-certification-path/)).
- **Concept deltas from IOS you must internalize:**
  - Two shells: **operational mode** (`show …`) vs **configuration mode** (`configure`, then `set/edit/up/top`, finished with `commit`)
  - Config is a **tree**, not a file — `show | display set` renders the tree as the `set` statements that would build it
  - **`commit`** applies atomically; **`rollback N`** restores prior state — no `copy start run` rescue folklore needed
  - Candidate edits don't take effect until committed — the closest habit from your library is Ansible check-mode discipline (`ccnp.md` Part 7)
- **Why learn it:** the commit/rollback model is also the mental model of Nokia MD-CLI, of intent-based controllers, and of every IaC tool in `ccie-expert.md` Part 6 — Junos is the cheapest way to buy that intuition.

---

## Section 2D — H3C (Huawei's sibling)

- **OS:** Comware — imperative CLI in the same family as VRP (`display`, `undo`, `system-view`), so Huawei↔H3C conversion is near-free
- **Ladder:** **H3CNE (Associate) → H3CSE (Senior/Professional) → H3CIE (Expert)** — again lab-capped at expert level
- **Where it counts:** dominant alongside Huawei in mainland China enterprise/carrier estates, present across parts of APAC and the Middle East.

---

## Section 2E — Nokia (service-provider core specialist)

- **OS:** SR OS with two faces — **classic CLI** and the modern **MD-CLI** (hierarchical, commit-model cousin of Junos); SR Linux for data-center fabric
- **Ladder:** **NRS I → NRS II → SRA** (Service Routing Architect) for IP routing depth, plus cloud and SR Linux tracks
- **Where it counts:** core/backbone routers of major service providers — the world where your `ccie-expert.md` MPLS/SR content meets slightly different verbs.

---

## Section 2F — Arista (data center EOS)

- **OS:** EOS — Linux-based with an IOS-like CLI, a real **bash shell**, and eAPI/json interfaces
- **Ladder:** ACE program climbing associate → professional → expert level (plus cloud-focused variants)
- **Why it's friendly:** of all second CLIs, EOS is the smallest delta from IOS for the parts you already know — and the Linux shell rewards the Linux commands you keep practicing in Kali.

---

## Section 2G — Aruba / HPE (campus + wireless strength)

- **OS:** AOS-CX — modern imperative CLI close to IOS in feel
- **Ladder:** associate → professional → expert mobility/design credentials, with design-expert paths at the top
- **Why it matters to you:** Aruba is the strongest counterweight to Cisco in **campus wireless** — the `ccnp.md` Part 6 and RF-design content (deepest-gaps B6/B7) applies directly to its equipment.

---

## Section 2H — Security-stack vendors (for the cyber track from `cyber-roles.md`)

| Vendor | OS | Ladder shape |
|---|---|---|
| Fortinet | FortiOS | **NSE 4 → 5 → 6 → 7 → NSE 8** — NSE 8 is the dual-exam (written + practical board) architect capstone |
| Palo Alto Networks | PAN-OS | PCNSA/PCNSE-class associate→professional ladder, plus cloud/prisma specializations |
| Check Point | Gaia | CCSA/CCSE-class tiers per security domain |

These pair with the CCIE-Security/GIAC rows of `cyber-roles.md` Part 4 rather than replacing them: appliance depth is a Tier-3/4 specialization on either apex track.

---

# Part 3 — CLI Translation Tables (the phrasebook)

Use these like a traveler's phrasebook: think the concept (from `loftsallLayers.md`), speak the local verb.

## Section 3A — Navigation and persistence

| Task | Cisco IOS | Huawei VRP / H3C | Juniper Junos | Nokia MD-CLI |
|---|---|---|---|---|
| Enter config | `configure terminal` | `system-view` | `configure` (then `set …`) | `configure private` / `edit-config` |
| Exit one level | `exit` | `quit` | `up` (config) / `exit` | `up` / `back` |
| Leave config fully | `end` | `return` | `commit and-quit` / `rollback` | `commit` |
| Save persistent | `copy run start` | `save` | `commit` (state persists by design) | `commit` |
| View running config | `show run` | `display current-configuration` | `show configuration` (candidate) / `show configuration committed` | `admin display-config` |
| View startup config | `show start` | `display saved-configuration` | `show configuration` (Junos keeps committed history — `rollback ?` lists) | candidate/committed views |
| Abort bad edits | `no …` per line | `undo …` per line | `rollback N` restores whole state | `discard` |
| Hostname | `hostname R1` | `sysname R1` | `set system host-name R1` | `config system name "R1"` |

## Section 3B — Inspection (the daily verbs)

| Task | Cisco | Huawei/H3C | Junos | Nokia SR OS |
|---|---|---|---|---|
| Interfaces summary | `show ip interface brief` | `display ip interface brief` | `show interfaces terse` | `show port` / `show router interface` |
| Interface detail | `show interfaces Gi0/0` | `display interface GigabitEthernet0/0/0` | `show interfaces ge-0/0/0 extensive` | `show port 1/1/1 detail` |
| Routing table | `show ip route` | `display ip routing-table` | `show route` | `show router route-table` |
| OSPF neighbors | `show ip ospf neighbor` | `display ospf peer` | `show ospf neighbor` | `show router ospf neighbor` |
| BGP summary | `show bgp summary` | `display bgp peer` | `show bgp summary` | `show router bgp summary` |
| LLDP neighbors | `show lldp neighbors` | `display lldp neighbor` | `show lldp neighbors` | `show system neighbor` (class-dependent) |
| ARP table | `show arp` | `display arp` | `show arp` | `show router arp` |
| MAC table (switch) | `show mac address-table` | `display mac-address` | (ELS) `show ethernet-switching table` | `show fdb` style per product |
| Spanning tree | `show spanning-tree` | `display stp brief` | `show spanning-tree bridge` | product-specific |

**Pattern to memorize instead of rows:** Cisco `show X` ≈ Huawei `display X` ≈ Junos `show X` (operational mode) ≈ Nokia `show <router/system> X` — and every vendor's version of your Part-1 troubleshooting order (`loftsallLayers.md`) is run with these verbs in the same sequence.

## Section 3C — Representative configuration (one worked micro-example per dialect)

Goal everywhere: interface up with an IPv4 address.

```
-- Cisco IOS --
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown

-- Huawei VRP / H3C Comware --
system-view
interface GigabitEthernet0/0/0
 ip address 192.168.1.1 24        ← mask may be prefix-length form
 undo shutdown
quit
save

-- Juniper Junos --
configure
set interfaces ge-0/0/0 unit 0 family inet address 192.168.1.1/24
set interfaces ge-0/0/0 description LAN-GATEWAY
commit

-- Arista EOS --
interface Ethernet1
 ip address 192.168.1.1/24
 no shutdown
```
Notice what is invariant: the address, the mask intent, the "bring the port up" step — exactly the Layer-1/3 checklist you already run. Notice what differs: hierarchical `set … unit 0` (Junos interface units ≈ Cisco subinterfaces), prefix-length masks accepted natively, and commit-only persistence.

---

# Part 4 — Certification Ladder Cross-Map (one table to rule them all)

Aligned to the tier names used in `cyber-roles.md` Parts 1–2:

| Tier concept | Cisco | Huawei | H3C | Juniper | Nokia | Cyber track (`cyber-roles.md`) |
|---|---|---|---|---|---|---|
| Entry (Tier 1) | CCNA | HCIA | H3CNE | JNCIA | — (NRS I sits at Tier 2 level) | Security+ |
| Professional (Tier 2–3) | CCNP | HCIP | H3CSE | JNCIS / JNCIP | NRS I / NRS II | CySA+ / GCIH |
| Expert, lab-capped (Tier 3–4) | CCIE | HCIE | H3CIE | **JNCIE** | SRA | CCIE Security / GWEB-class |
| Architect/leadership (Tier 5) | CCIE + experience / Design tracks | HCIE + architect roles | — | JNCIE + Design/DevOps tracks | SRA | CISSP → CISO (organizational apex) |

Reading the table: **pick your tier first (cyber-roles.md), then pick the vendor column for the market you want — the rung names differ, the heights match.** Verified anchors for the two biggest non-Cisco programs: Huawei's three-level HCIA/HCIP/HCIE structure ([source](https://e.huawei.com/en/ict-insights/global/ict_insights/ict32-talent-ecosystem/talent-value/certificate-trip)) and Juniper's four-level JNCIA/JNCIS/JNCIP/JNCIE structure with lab-exam expert tier ([Juniper tracks](https://www.juniper.net/us/en/training/certification/tracks.html), [tier breakdown](https://passitexams.com/articles/juniper-certification-path/)).

---

# Part 5 — Regional Market Reality (where each dialect is spoken)

| Vendor | Strongholds |
|---|---|
| Cisco | Americas, Western Europe, global enterprise default; still the lingua franca of job postings |
| Huawei | Mainland China dominant; strong carrier/enterprise presence across Africa, Middle East, parts of SE Asia and Latin America; constrained in US/EU procurement |
| H3C | China enterprise (alongside Huawei), plus pockets of APAC/Middle East |
| Juniper | US/EU service-provider cores, data centers, financial-sector backbones |
| Nokia | Global service-provider core/backbone estates (the MPLS/SR world of `ccie-expert.md`) |
| Arista | Data-center leaf/spine estates (cloud, hyperscaler-adjacent, finance DCs) |
| Aruba/HPE | Campus + wireless where Cisco isn't the incumbent |
| Fortinet / PAN / Check Point | The security stack — global, and mapped to the cyber track instead |

**Career use of this table:** if your target region is China-heavy, Huawei/H3C Datacom ladders convert your Cisco knowledge at minimal cost; if service-provider core is the goal, Juniper or Nokia becomes the second column to add; if data center, Arista; if security appliance depth, Fortinet/Palo Alto rows of `cyber-roles.md`.

---

# Part 6 — Adding a Second Vendor Without Restarting Your Study

Do it as deltas, not as a second curriculum:

```
1. Keep Cisco as the reference dialect (the entire library already is).
2. Learn the dialect rules of the second CLI (Part 3A/3B rows — days, not months):
     show/display · no/undo · run-start/save · config-terminal/system-view
     …or, for Junos/Nokia MD-CLI, the commit/rollback model itself.
3. Re-run your existing lab sequence in the second vendor's simulator:
     Packet Tracer/GNS3 (Cisco)  ↔  eNSP (Huawei)  ↔  vSRX/vMX + vQFX (Juniper)
     using the same topologies as the lab catalog — the .pkt exercises translate concept-for-concept.
4. Re-take your own Part-1 troubleshooting order in the new CLI:
     link state → ARP/VLAN → IP config → routing table → ping ladder → traceroute.
     If you can walk that order in two dialects, interviews in either market are yours.
5. Map certs by tier, not by name (Part 4 table): CCNA-holder → sit HCIA/JNCIA-level material,
   CCNP-holder → HCIP/JNCIS material, CCIE-track → HCIE/JNCIE lab preparation.
```

**Which second vendor, decided:**

| If you want… | Add this second column | Why |
|---|---|---|
| Maximum job-market width per hour of study | Huawei (HCIA/HCIP-Datacom) | near-1:1 ladder mirror, smallest concept delta (`display/undo/sysname`) |
| The strongest architectural training side effect | Juniper (JNCIA→JNCIS-ENT) | commit/rollback model doubles as controller/IaC intuition (`ccie-expert.md` Part 6) |
| Service-provider core roles | Nokia NRS track / Juniper SP track | the MPLS/SR chapters of `ccie-expert.md` in the dialect those estates speak |
| Data-center roles | Arista ACE | smallest CLI delta plus the Linux/bash payoff from your Kali work |
| Security-track depth (`cyber-roles.md` Tier 4 cyber column) | Fortinet NSE ladder | appliance-native depth beside the CCNP-Security track |

---

# Part 7 — Golden Rules of Vendor Knowledge

> **Standards outlive vendors.** VLANs, OSPF, BGP, NAT, QoS behave the same everywhere by RFC/IEEE — invest in concepts (`loftsallLayers.md` and upward) before investing in verbs.

> **Translate verbs, not understanding.** `show→display`, `no→undo`, `run-start→save` converts most of Huawei/H3C on sight; commit/rollback is the one genuinely new model (Junos/MD-CLI), and it pays for itself in automation intuition.

> **Read ladders by tier, not by acronym.** CCNA/HCIA/JNCIA/Security+ are the same height; CCIE/HCIE/JNCIE/SRA are the same lab-capped apex — place yourself once on `cyber-roles.md`, then pick columns per market.

> **One imperative CLI plus one commit CLI makes you trilingual.** IOS plus Junos covers the imperative and hierarchical worlds and every controller GUI descends from one of the two.

> **Region picks the column.** Let Part 5 — not vendor fandom — decide your second ladder, and let the deepest-gaps remediation keep the Cisco column exam-tight before you spend hours duplicating it elsewhere.
