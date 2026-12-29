# OSI Attacks Map — The Attacker-Side Mirror of the Troubleshooting Ladder

This file is the offensive reading of the model your whole library already uses defensively. `loftsallLayers.md` walks Layers 1→7 asking "how do I verify this layer is working?" — this file walks the same seven layers asking "what does an attacker do at this layer, with which tool, and which control stops it?" It also expands Layer 7 into the web-hacking sub-models (request lifecycle, OWASP Top 10, ATT&CK) because Layer 7 alone holds most of the modern attack surface.

---

## Authorization Boundary — Same Rule as the Kali Guides

Every technique catalogued here is standard, publicly documented training material. Practicing it is legitimate **only against systems you own or are authorized to test in writing** — your lab VMs, deliberately vulnerable targets, CTF ranges, signed engagements. Reading this file to understand detection is unrestricted; reproducing its techniques requires the scope discipline defined in `Metasploit-logial-order.md` Part 9 and `aircrack-ng-logical-order.md` Part 9.

---

## How This File Aligns With the Others

```
loftsallLayers.md            → the defensive ladder this file mirrors layer-for-layer
network_security_engineer.md → every defense cited below already lives here (sections given per layer)
kali-logical-order/*.md      → the tool-side execution of the attacks described here
cyber-roles.md               → Tier 3 pentest / Tier 5 architect seats where this map is daily currency
deepest-gaps.md              → B4/B5 (Wireshark/nmap guides) close the tool gaps this file assumes
```

| Layer | Defensive question (`loftsallLayers.md`) | Offensive question (this file) |
|---|---|---|
| 1 | Is the link up? | Can I tap or plant something on the medium? |
| 2 | Are we in the same VLAN/segment? | Can I become the man in the middle at frame level? |
| 3 | Are IP and routes correct? | Can I spoof, redirect, or exhaust reachability? |
| 4 | Are the right ports reachable? | Which services exist, and can I exhaust/sneak past them? |
| 5 | Does the session establish and hold? | Can I create, steal, or tear down sessions? |
| 6 | Is the data format/encryption right? | Can I weaken, strip, or forge the encoding? |
| 7 | Does the application answer correctly? | Can I abuse its logic, its users, or its data? |

---

# Part 1 — The Core Principle

The OSI model describes where data lives on the wire — not who is touching it. An attacker's packet crosses the identical layers your Cisco commands verify. Therefore:

1. **Every attack has a home layer.** Classify an attack by the layer whose state it abuses, and you immediately know which family of controls answers it.
2. **Every attack pairs with a detection at the same or adjacent layer.** NetFlow sees Layer 3/4 behavior, EDR sees Layer 5–7 process behavior, a WAF sees Layer 7 content. The defender's blind spots are precisely the layers nobody instruments.
3. **Attacks stack.** Real intrusions chain one weakness per layer — recon at L4, credential theft presented at L7, pivot abusing L3 routes (autoroute is literally routing abuse). Reading a kill chain as a layer-by-layer ascent is how architects design containment between the rungs.
4. **Where hacking "lives" shifts by specialty.** Network operations and network security concentrate at Layers 1–4; web hacking concentrates at Layers 5–7 on a single transport pair (TCP/TLS carrying HTTP). Same model — different center of gravity.

---

# Part 2 — Layer 1: Physical (tap the medium)

**What the attacker targets:** the medium itself — copper, fiber, or air.

| Attack | Mechanism | Tool/practice anchor | Defense (file §) |
|---|---|---|---|
| Cable/fiber tap | Passive splitter reads traffic without breaking the link | physical access discipline | `network_security_engineer.md` §2A |
| Rogue device on a port | Plugged box becomes foothold; captures segment traffic | port-security/DTP labs | §2B, `ccnp.md` hardening |
| Rogue AP / evil twin | Radio **is** Layer 1 — attacker broadcasts the trusted SSID | `airbase-ng` (`aircrack-ng-logical-order.md` §7) | §7A–7B rogue detection, 802.1X |
| Wi-Fi passive capture | Monitoring mode reads the air; no login required | `airodump-ng` (aircrack guide Part 4) | WPA3/PMF reduce harvest value |
| Signal-level DoS/deauth | Unauthenticated management frames torn from radio | `aireplay-ng --deauth` (Part 5B of that guide) | PMF/802.11w — the exact named countermeasure |

**Defender verification at this layer:** disabled unused ports, badge/camera physical controls, monitor-mode sweep of your own building for unknown BSSIDs (`show rogue ap summary` per `ccnp.md` 6A once B7 lab content exists).

---

# Part 3 — Layer 2: Data Link (become the segment's man-in-the-middle)

**What the attacker targets:** frame delivery and the trust assumptions that make it cheap (no authentication in ARP, NDP, or STP by default).

| Attack | Mechanism | Anchor | Defense |
|---|---|---|---|
| ARP spoofing/poisoning | Gratuitous ARP rewrites IP→MAC caches; traffic transits attacker | §2C of the security file (full walkthrough) | DHCP snooping + **DAI** |
| MAC flooding (CAM overflow) | Fake source MACs overflow the table; switch floods like a hub | §2D | **Port security**, violation modes |
| VLAN hopping — switch spoofing | DTP negotiation from an "access" PC yields a trunk | §2B | `switchport mode access` + `nonegotiate` |
| VLAN hopping — double tagging | Inner 802.1Q tag rides the native VLAN | §2B | unused native VLAN, tagged native |
| STP root attack | Superior BPDUs elect attacker's bridge as root | §2E | BPDU Guard, Root Guard |
| Rogue DHCP | Attacker answers DORA first, hands out attacker gateway/DNS | §2F | **DHCP snooping**, trusted ports |
| NDP spoofing / rogue RA (IPv6) | Neighbor Discovery unauthenticated — same MITM, IPv6 dialect | §12A | RA Guard, DHCPv6 Guard |
| Wireless deauth | See Layer 1 — management frames are L2 control | aircrack guide | PMF |

**Why this layer rewards your study:** every one of these attacks abuses a protocol behavior you can *predict from* `loftsallLayers.md` Part 3 (ARP resolution, VLAN trunking, STP election) — the exploit is the protocol working exactly as designed, minus authentication.

---

# Part 4 — Layer 3: Network (spoof identity and redirect paths)

| Attack | Mechanism | Anchor | Defense |
|---|---|---|---|
| IP spoofing | Forged source IP for reflection/amplification or ACL bypass | §3A | **uRPF** strict/loose |
| ICMP recon/floods | Reconnaissance (ping sweeps) and volumetric DoS | Metasploit guide Part 2 scanning | CoPP, edge rate limiting |
| Routing protocol attack | Injected/forged updates flip traffic paths | protocol-auth commands in Part 10 hardening | OSPF/EIGRP/BGP **MD5/SHA authentication**, prefix filters |
| BGP hijack / route leak | Announcing space you don't own attracts others' traffic | §3C | **RPKI**, max-prefix, MANRS filtering |
| DNS poisoning | L7-resident but network-delivered: forged answers redirect resolution | §L of `loftsallLayers.md`, §13D | DNSSEC-signed zones, resolver hygiene |
| DDoS volumetric | Botnet floods L3/L4 capacity | §3D table | upstream scrubbing, SYN protections, egress hygiene |

**Attacker-side note that pairs with your CCIE material:** pivoting (`autoroute`/SOCKS in the Metasploit guide Part 5D) is Layer-3 abuse in its purest form — the compromised host becomes a new router. The defense is architectural: segmentation and east-west controls (`ccnp.md` 1B, security file Part 2) so a foothold in one VLAN is not a route into the estate.

---

# Part 5 — Layer 4: Transport (find the doors, exhaust the queue)

| Attack | Mechanism | Anchor | Defense |
|---|---|---|---|
| Port scanning | Enumerate live services — pure L4 recon | nmap (deepest-gaps **B5** — the missing third Kali guide); `db_nmap` already used by the Metasploit guide | NetFlow one-to-many detection (§8C) |
| SYN flood | Half-open connections exhaust state tables | §3D | SYN cookies, TCP intercept, CoPP |
| Session hijacking | Predicting/stealing sequence state to ride a session | §8A logging for detection | encrypted transport (L6) removes feasibility |
| UDP amplification | Small spoofed UDP queries → large replies to victim | §3D | uRPF at edges (BCP38), rate limits |
| Egress abuse | Beacon callbacks ride *allowed* outbound ports (443) | Metasploit guide reverse-payload grammar (Part 4A) | egress allow-lists, proxy inspection (§3B/11B) |

**Read the port table from both chairs:** the same 18-port table in `loftsallLayers.md` Section I that tells you *which service to enable* tells the attacker *which door to knock on* — and tells the SOC which ports deserve per-port telemetry.

---

# Part 6 — Layer 5: Session (create, steal, or destroy sessions)

| Attack | Mechanism | Anchor | Defense |
|---|---|---|---|
| Session fixation/hijack | Forged or stolen session identifiers (cookies/tokens) let attacker impersonate the user | OWASP rows below | token rotation, secure/HttpOnly cookies, MFA |
| Auth replay | Captured credentials replayed later | Telnet-vs-SSH plaintext analysis (`loftsallLayers.md` §J/K) | encrypted protocols, nonce/timestamp auth |
| Wi-Fi association teardown | Deauth destroys the L5-equivalent association state to force re-handshake harvest | aircrack guide Part 5 | PMF (management-frame auth) |
| Idle-session abuse | Unattended VTY/RDP/browsers harvested | `exec-timeout` discipline (`loftsallLayers.md` §J) | short timeouts, automatic reauth |

**Bridging fact:** the WPA2 four-way handshake (aircrack guide §5A) is a Layer 5 exchange of key material — which is why capturing it enables the offline Layer 6/7 password audit that follows.

---

# Part 7 — Layer 6: Presentation (weaken the wrapping)

| Attack | Mechanism | Anchor | Defense |
|---|---|---|---|
| SSL stripping | Attacker downgrades the browser to plain HTTP mid-redirect | §11B/5A concepts | HSTS, TLS-everywhere |
| Certificate spoofing/mis-issuance | Forged or fraudulent certs present attacker as the site | PKI (§5B) | CA hygiene, CT log monitoring, pinning where appropriate |
| Downgrade/cipher attacks | Forcing weak TLS versions or cipher suites | §5A/5B version tables | TLS 1.2-minimum policy, disable legacy suites |
| Encoding-based smuggling | Encoded payload bypasses naive filters (the honest limits of encoder tricks) | Metasploit guide §7C | behavioral inspection over signature matching (§13C) |
| Injection-encoded variants | URL/hex/base64 wrapping of Layer 7 payloads to slip WAF rules | §11B WAF rows | normalization-aware WAF rules |

**Defender takeaway:** this layer is where "encryption" stops being a checkbox — TLS *version policy* is attack surface, and the certificate lifecycle (§5B expiry/revocation) is a standing finding-generator in every audit.

---

# Part 8 — Layer 7: Application (abuse logic, users, and data)

Layer 7 is one bucket too large to attack as a unit — the web-security world therefore splits it into three sub-models. Learn all three; they are the " OSI of web hacking":

## Section 8A — Sub-model 1: the Web Request Lifecycle (the web stack's own 6 layers)

Every web attack rides this fixed sequence; each rung names its own attack family:

```
1. DNS resolution        → hijack/poisoning answers (§L, §13D)
2. TCP connection        → the Layer 4 rows above (scan, flood, hijack)
3. TLS handshake         → the Layer 6 rows above (strip, spoof, downgrade)
4. HTTP protocol         → verb/parameter tampering, response splitting,
                           request smuggling between front-end/back-end parsers
5. Application logic     → the OWASP family immediately below (SQLi, XSS,
                           CSRF, SSRF, IDOR, auth bypass)
6. Data store            → SQL injection's payload landing in the database,
                           deserialization gadgets, credential/secret exposure
```

**Rule of attack reading:** never analyze a web finding without naming its rung — "request smuggling" is rung 4 behavior, "XSS" is rung 5, "blind SQLi exfil" spans rungs 5–6. That naming instantly selects the control: WAF rules sit at rungs 4–5, secure SDLC fixes sit at rung 5, least-privilege DB accounts at rung 6.

## Section 8B — Sub-model 2: OWASP Top 10 (Layer 7's flaw taxonomy)

| OWASP class | One-line mechanism | Lifecycle rung | Control pair (security file §) |
|---|---|---|---|
| Broken access control | Server trusts the client's object references (IDOR) | logic | server-side authz on every request (§11B) |
| Cryptographic failures | Secrets/PII shipped or stored unencrypted | TLS/data | §5A crypto standards, at-rest encryption |
| Injection (SQL/NoSQL/OS) | Untrusted input becomes executable commands | logic→data | parameterized queries; WAF as speed bump only |
| Insecure design | Missing abuse cases in the design itself | logic | threat modeling (§1C STRIDE) at design time |
| Security misconfig | Debug endpoints, default creds, verbose errors | protocol/logic | hardening checklists Part 10–11 |
| Vulnerable components | Known-CVE libraries in the stack | logic | §13A CVSS-driven patch SLAs |
| Auth failures | Credential stuffing, session mishandling | logic | MFA, rate limits, token hygiene (§6A) |
| Integrity failures | Unsigned updates/CI pipelines, deserialization | logic/data | §11B/§5B signature verification |
| Logging/monitoring failures | Attacks succeed silently | cross-cutting | §8A–8C telemetry triad |
| SSRF | Server fetches attacker-chosen internal URLs | logic | egress allow-lists from app tier, IMDS protections |

## Section 8C — Sub-model 3: MITRE ATT&CK (adversary behavior taxonomy across all layers)

The security file §13C already maps tactics→techniques→controls; read that table **through this file's lens** and each ATT&CK row gains a layer coordinate — Initial Access (L7 phishing or L4 service exploit), Persistence (L2 rogue device or L7 new account), Lateral Movement (L3 routing abuse), C2 (L4/L6 callback over allowed ports), Exfiltration (L3/L7 volume anomalies). OSI says *where*, OWASP says *what flaw*, ATT&CK says *what adversary behavior* — together the three give every finding an unambiguous address.

---

# Part 9 — Unified Quick Reference

## Attack-layer address table (memorize the shape, not the rows)

```
L1 tap/rogue-AP/deauth          → PMF, port security, physical controls
L2 ARP/VLAN/STP/DHCP/NDP abuse  → snooping+DAI, trunk hygiene, guards, RA Guard
L3 spoof/route-hijack/flood     → uRPF, protocol auth, RPKI, CoPP
L4 scan/syn-flood/hijack        → rate limits, cookies, NetFlow detection
L5 session steal/fixate/teardown→ token hygiene, encrypted transport, timeouts
L6 strip/spoof/downgrade        → TLS policy, PKI hygiene, HSTS
L7 logic/user/data abuse        → WAF + SDLC + least privilege + telemetry
```

## Tool-to-layer index (authorized lab use only)

```
airodump-ng / aireplay-ng  → L1/L2/L5 wireless practice       (aircrack guide)
aircrack-ng                → L6/L7 offline passphrase audit   (aircrack guide §6)
nmap / db_nmap             → L3/L4 recon                      (Metasploit guide §2B; full guide = gap B5)
Metasploit auxiliary       → L3/L4/L7 enumeration            (guide Part 2)
Metasploit exploit+payload → L4 delivery, L5 session, L3 pivot (guide Parts 4–5)
msfvenom                   → L4/L6 delivery artifacts         (guide Part 7)
Wireshark/tcpdump          → read every layer as evidence     (gap B4 — first file to author)
post modules / hashdump    → L5/L7 credential & loot          (guide Parts 5–6)
```

## Defender-side per-layer instrumentation floor

```
L1/L2 : switch security features ON (snooping/DAI/guards) + rogue AP review cadence
L3/L4 : NetFlow export + egress filtering + CoPP + uRPF                 (§3, §8C)
L5/L6 : encrypted-only management, TLS policy + cert expiry monitoring  (§5, §10)
L7    : WAF + DMARC + EDR + SIEM correlation mapped to ATT&CK          (§11, §13)
cross : NTP-authenticated time so every layer's evidence lines up       (§L)
```

---

## Golden Rules of the Attacks Map

> **Classify by layer before naming the tool.** "ARP spoofing," "deauth," "SSL strip," "SQLi" become tractable the moment you place them at L2, L1/L2, L6, and L7 respectively — placement selects the control family automatically.

> **The defense is a layer-ladder too.** Walk protections bottom-up exactly as you walk troubleshooting bottom-up; an unblocked lower layer makes every upper-layer control decorative.

> **Web hacking is Layer 6–7 concentration, not a different universe.** Its checklists (request lifecycle, OWASP, ATT&CK) are Layer 7's internal subdivision — you already own the transport half of every web attack from `loftsallLayers.md`.

> **Learn each pair together.** Every technique row above ends in a control column for a reason: the pentest-grade engineer and the architect-grade engineer are reading the same table from opposite sides — that pairing is the whole point of this library's structure.

> **Authorization discipline travels with the knowledge.** This map's offensive rows are lab-and-scope material under the same boundary the two Kali guides open with; its defensive rows are unrestricted, and are the ones your Tier-4/5 roles (`cyber-roles.md`) will pay you for daily.
