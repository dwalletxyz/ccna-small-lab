# Advanced Basic Device Security — Complete Study Guide (Logical Order)

# Recommend these rules
- R1> = Basic mode.
- R1# = Administrative mode.
- R1(config)# = Configuration mode.

## CLI Mode Levels (R1> / R1# / R1(config)#)

| Prompt | Mode name | How you enter it | Example commands |
|---|---|---|---|
| `R1>` | User EXEC (Basic) | Console / Telnet / SSH login | `ping`, `traceroute`, `show version`, `enable`, `exit` |
| `R1#` | Privileged EXEC (Administrative) | `enable` from `R1>` | `show running-config`, `show startup-config`, `show ip interface brief`, `show vlan`, `show ip route`, `copy running-config startup-config`, `erase startup-config`, `reload`, `debug`, `configure terminal` (enters config), `disable` (returns to `R1>`) |
| `R1(config)#` | Global Configuration | `configure terminal` from `R1#` | `hostname`, `enable secret`, `service password-encryption`, `banner motd`, `username ... secret`, `ip routing`, `crypto key generate rsa`, `ip ssh version 2`, `interface ...`, `line console 0`, `line vty 0 15`, `vlan 10`, `router ...`; use `exit`/`end` to leave; use `do show ...` to run show commands from here |
| `R1(config-if)#` | Interface Configuration | `interface fa0/1` from `R1(config)#` | `ip address`, `no shutdown`, `description`, `speed`, `duplex`, `switchport port-security ...` |
| `R1(config-line)#` | Line Configuration | `line console 0` / `line vty 0 15` from `R1(config)#` | `password`, `login`, `exec-timeout`, `logging synchronous`, `transport input ssh` |
| `R1(config-vlan)#` | VLAN Configuration | `vlan 10` from `R1(config)#` | `name <NAME>` |
| `R1(config-router)#` | Router Configuration | `router ospf 1` from `R1(config)#` | `network`, `router-id` |

> Navigation: `exit` goes back one level; `end` or Ctrl+Z jumps directly to `R1#`; `do show ...` runs EXEC commands from any config mode.

One important CCNA lesson:

Before typing a command, always ask yourself:
1. What mode am I currently in?
2. Is this command valid in that mode?
3. Does the command require additional arguments?

## Where This File Sits in Your Study Path

This file is the direct continuation of `basic-device-security-day4.md`. Day 4 taught you the first five moves of device security, in this order:

```
R1# configure terminal / conf t      → enter global config (typed at R1#, lands in R1(config)#)
R1(config)# hostname R1              → name the device (identity before anything else)
R1(config)# enable password CCNA     → protect privileged EXEC
R1# show running-config / sh run     → verify (and SEE the password in clear text)
R1(config)# do sh run                → same verification, run from inside R1(config)#
R1(config)# service password-encryption  → mask passwords in the config
```

Everything above stays your baseline. This file builds on it with the topics that naturally follow:

```
Day 4 (done)                      This file (next)
─────────────────────────         ─────────────────────────────────────────
enable password                    enable secret (hashed) + privilege levels
line passwords                     local username database → AAA → RBAC views
telnet/SSH basics                  SSH hardening, ACL-restricted vty, exec-timeout
service password-encryption        its caveats + what actually protects configs
port security basics               sticky MAC, violation modes, errdisable recovery
saving configs                     device hardening checklist + NTP/syslog evidence
```

Style note: this guide follows the pattern of `kali-logical-order/Metasploit-logial-order.md` and `kali-logical-order/aircrack-ng-logical-order.md` — parts in dependency order, commands in fenced blocks, comparison tables, a closing quick reference, and golden rules. **Part 9 (Logical Order) is the heart of the file**: the exact sequence in which you secure a device from scratch, with the reason each step sits where it does.

```
How this file aligns with your other guides
────────────────────────────────────────────
basic-device-security-day4.md   → the five baseline commands this file assumes
loftsallLayers.md              → L2 vs L3 intuition: port security / DAI / snooping are L2;
                                 AAA, SSH, NTP are L7 control-plane services
network_security_engineer.md  → defense-in-depth model this checklist implements
kali-logical-order/*.md        → the attacker side: why each hardening item exists
```

| Topic in this file | Layer | Prerequisite |
|---|---|---|
| Privilege levels, AAA, RBAC views | L7 (device management) | Day 4 modes and passwords |
| SSH hardening | L4/L7 | crypto keys need hostname + domain (Part 9, Step 3) |
| Port security | L2 | access vs trunk role decided first |
| DHCP snooping / DAI / BPDU Guard | L2 | DHCP snooping configured before DAI |
| NTP auth + syslog | L7 | NTP correct before trusting log timestamps |
| 802.1X concept | L2 + AAA | both the AAA part and the L2 part above |

---

# Part 1 — EXEC Modes, Privilege Levels, and Why `enable secret` Replaces `enable password`

## Section 1A — The Mode Ladder (recap, then go deeper)

```
R1>          user EXEC        → level 1: ping, show version — nothing destructive
R1> enable
R1#          privileged EXEC  → level 15: config, reload, debug — everything
R1# configure terminal
R1(config)#  global config    → still level 15, but config mode
```

Day 4 protected the jump from `>` to `#` with `enable password`. The problem you saw yourself in `show running-config` is that the password sits in the config in reversible form.

## Section 1B — Privilege Levels 0 / 1 / 15

Every IOS command is tagged with the lowest privilege level that may run it:

| Level | What it is | Example commands |
|---|---|---|
| 0 | Basic — what an unauthenticated/lowest session gets | `logout`, `enable`, `help`, `exit` |
| 1 | User EXEC — the `Router>` prompt | `ping`, `show version`, `show ip interface brief` |
| 15 | Privileged EXEC — the `Router#` prompt | `configure terminal`, `reload`, `debug`, `copy` |

Only three levels exist out of the box (0, 1, 15); everything in between (2–14) is yours to define.

## Section 1C — Custom Privilege Levels (delegate without giving away the kingdom)

The classic helpdesk case: a support user who may reset interfaces but never see or change configs.

```
R1# conf t
R1(config)# privilege exec level 5 show ip interface brief
R1(config)# privilege exec level 5 show interfaces status
R1(config)# privilege exec level 5 clear counters
R1(config)# privilege configure level 5 interface
R1(config)# enable secret level 5 Helpdesk5!Pass
```

Then the helpdesk user logs in and types `enable 5` (at `R1>`) with that secret — they land in a level-5 EXEC where exactly those commands exist and nothing else.

Rules that make the behavior predictable:
- A user at level N can run every command mapped to level N **and below**.
- Mapping a command to a lower level also drags its subcommands down with it — map narrowly (`show ip interface brief`, not `show ip`).
- The level-15 secret stays your `enable secret`; `enable secret level 5` creates a separate gate.

## Section 1D — `enable password` vs `enable secret` (the Day 4 upgrade)

```
R1# conf t
R1(config)# enable password CCNA          ! Day 4: weak, reversible
R1(config)# no enable password            ! remove it
R1(config)# enable secret Cl@ss-St0p!2    ! MD5-type hash stored instead of clear text
```

```
R1# show run | include enable
 enable secret 5 $1$mERr$hx5rVt7rPNoS4wqb/xK251.     ← hashed, not readable
```

If both are configured, the secret wins — but leaving the password set is still a finding on any audit, so remove it. `service password-encryption` from Day 4 is a Type 7 (XOR) mask: it hides passwords from shoulder-surfing in `sh run`, but it is trivially reversible with public tools ("cisco password decrypt"). It is cosmetic — treat real protection as: hashed secrets (`enable secret`, usernames below), locked config storage, and AAA.

---

# Part 2 — AAA: Authentication, Authorization, Accounting

## Section 2A — The Three A's, One Sentence Each

| A | Question it answers | Example |
|---|---|---|
| Authentication | **Who are you?** | username/password checked locally or on a server |
| Authorization | **What may you do?** | which commands, which privilege level |
| Accounting | **What did you do?** | login/logout times, commands executed, sent to a log server |

Without AAA you get authentication only (line/console passwords) and no per-user attribution — on a shared `enable` password, logs cannot say *who* changed the config. Accounting exists to fix exactly that.

## Section 2B — Local AAA with `aaa new-model`

Local AAA keeps everything on the box: usernames live in the running config, authorization and accounting are checked locally. Scale limit is obvious (per-device databases), but it is the right CCNA-level and Packet-Tracer-reachable design, and it forces the good habit of per-user credentials.

```
R1# conf t
R1(config)# aaa new-model
R1(config)# username admin15 privilege 15 secret Str0ngAdm!n
R1(config)# username helpdesk privilege 5 secret Helpdesk5!Pass
```

From this moment, line passwords (`password ... ` + `login`) stop working on lines where AAA applies — that is expected, and it is why the user database must exist **before** `aaa new-model` (Part 9, Step 2 ordering). Verify who exists:

```
R1# show run | include username
```

## Section 2C — TACACS+ vs RADIUS (the comparison to memorize)

Both are AAA *server* protocols for when local AAA stops scaling. The exam contrast:

| Attribute | TACACS+ | RADIUS |
|---|---|---|
| Transport | TCP 49 | UDP 1812/1813 |
| Encryption | Encrypts the entire body | Passwords only (RADIUS header/payload mostly visible) |
| Separation of AAA | Auth, authz, accounting are separate | Bundles authentication + authorization |
| Best at | Device administration (per-command authorization) | Network access / users of the network (802.1X, VPN) |
| Ownership history | Cisco-driven | Open standard (RFC 2865/2866) |

Memory hook: **TACACS+ = Terminal/device administration, TCP, Totally encrypted. RADIUS = Remote Access Dial-In, UDP, for network users.** That one sentence answers most exam questions on the pair.

## Section 2D — Server-Based AAA Command Shape (know the syntax, practice locally)

On real IOS with an AAA server (ISE, Cisco Secure ACS, FreeRADIUS, tac_plus), the pattern is:

```
R1# conf t
R1(config)# aaa new-model
R1(config)# tacacs server TAC-SRV
! Mode: config sub-mode entered from R1(config)#
!  address ipv4 10.0.0.100
!  key TACsharedKey
R1(config)# radius server RAD-SRV
! Mode: config sub-mode entered from R1(config)#
!  address ipv4 10.0.0.101 auth-port 1812 acct-port 1813
!  key RADsharedKey
R1(config)# aaa authentication login default group tacacs+ local
R1(config)# aaa authorization exec default group tacacs+ local if-authenticated
R1(config)# aaa accounting exec default start-stop group tacacs+
```

Note `group tacacs+ local`: the trailing `local` is the fallback method so you can still log in when the AAA server is unreachable — omitting a fallback is how devices get locked out of their own management.

> **Packet Tracer realism:** `aaa new-model` and local usernames work, but TACACS+/RADIUS server blocks and `aaa authentication ... group` options are limited or absent; there is no bundled AAA server to point at. Design and read these configs in Packet Tracer, but test server-based AAA on real IOS, GNS3/EVE-NG, or Cisco Modeling Labs.

---

# Part 3 — RBAC with Parser Views

Privilege levels gate *commands*; **views** gate *what the parser will even parse* per admin role. Role-based access control at the CLI: a view has its own secret, its own visible commands, and commands not included simply do not exist inside that view.

```
R1# conf t
R1(config)# parser view HELPDESK
! Mode: parser-view sub-mode entered from R1(config)#
!  secret HelpdeskView!Pass
!  commands exec include show ip interface brief
!  commands exec include ping
!  commands exec include traceroute
!  commands configure include interface
R1(config)# parser view NOC-MONITOR
! Mode: parser-view sub-mode entered from R1(config)#
!  secret NocView!Pass
!  commands exec include show interfaces status
!  commands exec include show ip route
```

Entering the view from privileged EXEC:

```
R1# enable view HELPDESK
Password: ...
R1# ?              ← only the commands the view granted are listed
```

A root view (`enable view` with the level-15 secret) is the door to configuring views at all. Use views when "which commands" differs per team (NOC sees status, helpdesk resets ports, admins see everything); use privilege levels when a simple ladder suffices. Views are the finer-grained tool — the RBAC answer on the exam.

> **Packet Tracer realism:** parser views exist in recent PT builds for routers but behave inconsistently across versions; verify with `enable view` on your own build, and treat full RBAC as real-IOS material.

---

# Part 4 — SSH Hardening Beyond Day 4

Day 4 ended at passwords and encryption of them; remote access is the next surface. The target state: SSHv2 only, domain-qualified key generation, vty lines restricted by protocol and by source address, and idle sessions killed.

## Section 4A — Generate the Keys (hostname and domain come first)

```
R1# conf t
R1(config)# hostname R1                        ! already done Day 4 — key files are named after it
R1(config)# ip domain-name lab.local           ! RSA keys derive their name from host + domain
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
```

Order matters: `crypto key generate rsa` refuses to run without a hostname **and** a domain name, because the key is named `R1.lab.local`. The modulus is the key size in bits — 2048 minimum; larger is slower to generate but stronger. On older syntax you may see `crypto key generate rsa general-keys modulus 2048`; both create the keypair SSH uses.

## Section 4B — The Local User and vty Lines

```
R1# conf t
R1(config)# username admin15 privilege 15 secret Str0ngAdm!n
R1(config)# line vty 0 4
R1(config-line)#  transport input ssh        ! telnet OFF — no clear-text management, ever
R1(config-line)#  login local                ! authenticate against the local username database
```

`transport input ssh` alone is the single highest-value line: it removes Telnet from the listening set. `transport input none` (also at `R1(config-line)#`) on vty lines you do not use at all.

## Section 4C — Restrict Management by Source (ACL on the vty)

Only the management workstation may even reach the vty lines:

```
R1# conf t
R1(config)# ip access-list standard MGMT-HOSTS
! Mode: named-ACL sub-mode entered from R1(config)#
!  permit host 172.16.0.252        ! the lab laptop from exam.md
!  deny any
R1(config)# line vty 0 4
R1(config-line)#  access-class MGMT-HOSTS in
```

`access-class` filters the *telnet/SSH sessions themselves* — it costs nothing in forwarding performance because it never touches the data plane.

## Section 4D — Kill Idle Sessions and Verify

```
R1# conf t
R1(config)# line vty 0 4
R1(config-line)#  exec-timeout 5 0          ! 5 minutes, 0 seconds — then the session closes
R1(config-line)#  logging synchronous        ! console messages don't split your typed commands
```

```
R1# show ip ssh               ! SSH version enabled, timeouts, retries
R1# show ssh                  ! active SSH sessions — who is on right now
R1(config)# ip ssh time-out 60              ! 60s SSH negotiation timeout
R1(config)# ip ssh authentication-retries 2
```

Failure discipline: `crypto key generate rsa` errors mean hostname/domain missing; "connection refused/timeout" from the client means `transport input`, the access-class, or reachability (Layer 3 first — the same order as `loftsallLayers.md` troubleshooting).

---

# Part 5 — Advanced Port Security

Day 4 introduced port security as a concept; production use needs sticky learning, deliberate violation modes, and recovery when a port goes error-disabled.

## Section 5A — Decide the Role First (access vs trunk)

Port security applies to **access** ports (and to trunk ports only in limited, real-IOS ways). Never configure port security on a port still in dynamic mode — set its role before anything:

```
Switch# conf t
Switch(config)# interface fa0/1
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 10
```

Then — and only then — security the port:

```
! Mode: Switch(config-if)#, continuing the interface fa0/1 context
Switch(config-if)#  switchport port-security                    ! enables the feature
Switch(config-if)#  switchport port-security maximum 2          ! max MACs allowed (default is 1)
Switch(config-if)#  switchport port-security mac-address sticky ! learn and KEEP the source MACs
Switch(config-if)#  switchport port-security violation shutdown
```

## Section 5B — Sticky MAC vs Static vs Dynamic

| Learning mode | Behavior | Where the MAC lives | Survives reboot? |
|---|---|---|---|
| Dynamic (default) | Learns source MACs up to the maximum, drops them on link-down | CAM only | No |
| Sticky | Learns MACs and converts them to **static, config-visible** entries | running config (`port-security mac-address sticky ...`) | Yes — after you save config |
| Static | You type the MAC yourself | running config | Yes — after save |

Sticky is the practical mode for access ports: plug the approved PC in, its MAC becomes part of the config, then `copy running-config startup-config` makes it permanent. Copy the sticky lines out of `sh run` as your documented MAC baseline.

## Section 5C — Violation Modes (memorize this table)

| Mode | Offending traffic | Port state | Counter | Typical use |
|---|---|---|---|---|
| `protect` | Silently dropped | Stays up | No increment | Least visibility; rarely chosen |
| `restrict` | Dropped + SNMP trap/log | Stays up | Violation counter increments | Keep the port up, keep the evidence |
| `shutdown` | Port put in **err-disabled**, traffic stops | err-disabled | Increments, then link goes down | Default; strictest access ports |

The exam-favored distinctions: only `restrict` and `shutdown` notify (trap/syslog); `protect` is silent; `shutdown` is the only mode that disables the port.

## Section 5D — Recovery from err-disabled

A `shutdown`-violated port stays down until a human (or a timer) intervenes:

```
Switch# conf t
Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300      ! auto-recover after 5 minutes
```

Manual recovery, in the right order — the sequence everyone gets wrong:

```
Switch# conf t
Switch(config)# interface fa0/1
Switch(config-if)#  shutdown
Switch(config-if)#  no shutdown                        ! clears err-disable only after a full down/up
Switch# clear port-security sticky interface fa0/1   ! (optional) purge learned sticky MACs
```

Verify before and after:

```
Switch# show port-security interface fa0/1
Switch# show port-security
Switch# show interfaces status | include err-disabled
```

> **Packet Tracer realism:** basic port security, sticky MAC, violation modes, and `show port-security` all work. `errdisable recovery` and some `maximum`/sticky variants vary by PT version — if a command is rejected there, that is PT's gap, not your syntax.

---

# Part 6 — Unused Services, Unused Interfaces, and Config Hygiene

Every listening service and every `up/up` unused port is attack surface. The hardening sweep:

## Section 6A — Turn Off What You Don't Use

```
R1# conf t
R1(config)# no ip http server                     ! legacy web UI on TCP 80 — off unless managed deliberately
R1(config)# no ip http secure-server               ! HTTPS device UI — same rule
R1(config)# no ip domain-lookup                    ! typos at the console stop broadcasting DNS queries
R1(config)# no service tcp-small-servers           ! classic echo/discard chargen services
R1(config)# no service udp-small-servers
R1(config)# no cdp run                             ! or, selectively: no cdp enable on the interface
R1(config)# no lldp run                            ! same choice for the IEEE flavor
R1(config)# no service config                      ! stop hunting for a config TFTP server at boot
R1(config)# service password-encryption           ! Day 4 line — keep it, know it's Type 7 cosmetic
```

CDP/LLDP are useful to your own troubleshooting and *leakful* to an attacker plugged into an access port (device model, IOS version, native VLAN). Practical pattern: keep `cdp run` globally, disable it on ports facing untrusted hosts with `no cdp enable` (at `Switch(config-if)#`) inside the interface.

## Section 6B — Unused Interfaces

```
Switch# conf t
Switch(config)# interface fa0/24
Switch(config-if)#  shutdown
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 999          ! parking VLAN — not just VLAN 1
Switch(config-if)#  description ### UNUSED — quarantined ###
```

Shut it down **and** move it out of VLAN 1: a mistakenly re-enabled port in VLAN 1 lands an attacker in your management subnet.

## Section 6C — Password Encryption Caveats (closing the Day 4 loop)

```
! Mode: R1(config)#
R1(config)# service password-encryption   ! Type 7 — reversible mask, useful only against shoulder surfing
```
Caveats worth stating plainly, because Day 4 presented it as "set encryption":
- It applies only to passwords that are otherwise clear text (line passwords); it does **not** re-hash `enable secret` (already Type 5).
- Type 7 reverses with public scripts — never treat it as confidentiality.
- It does not encrypt anything at runtime — traffic still needs SSH, not Telnet.
- The real controls: `username ... secret`, `enable secret`, restricted config access, AAA accounting of who reads configs.

---

# Part 7 — NTP (Authenticated) and Syslog: Security Needs a Clock

## Section 7A — Why Time Is a Security Control

Log timestamps, session accounting, and key rotation are all meaningless without a consistent clock. Two devices disagreeing by minutes make incident reconstruction impossible — that's why NTP sits in a *device security* file.

```
R1# conf t
R1(config)# ntp update-calendar                ! hardware clock follow, where supported
R1(config)# ntp server 10.0.0.50
```

Authenticated NTP (the advanced step — stop trusting whoever spoofs your NTP address):

```
R1# conf t
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 NtpSh@redKey
R1(config)# ntp trusted-key 1
R1(config)# ntp server 10.0.0.50 key 1
```

Both sides share key 1's MD5 string; an attacker spoofing the server cannot sign NTP messages with it. Verify: `show ntp status` (at `R1#`), `show ntp associations` (at `R1#`) (the `*` marks the synced peer).

## Section 7B — Syslog Basics

```
R1# conf t
R1(config)# logging host 10.0.0.60            ! the syslog server
R1(config)# logging trap informational       ! level 6 — send informational and more severe upward
R1(config)# service timestamps log datetime msec localtime
R1(config)# logging buffered 16384            ! keep a local ring buffer too
```

Severity ladder (memorize the order, highest danger to chatter):

| Level | Name | Example |
|---|---|---|
| 0 | emergencies | system unusable |
| 1 | alerts | act immediately |
| 2 | critical | hardware/OS failure |
| 3 | errors | error conditions |
| 4 | warnings | warning conditions |
| 5 | notifications | significant but normal (up/down) |
| 6 | informational | port-security traps, ACL logs (your `trap informational` line) |
| 7 | debugging | debug output |

The port-security violation traps from Part 5 and the vty login records from AAA only become evidence once syslog delivers them to a server that keeps them.

---

# Part 8 — Layer 2 Protections That Travel With Device Security

Port security guards a port against rogue hosts. The following guard the *switching infrastructure itself* — the attacks your `osi-attacks-map.md` intuition already places at Layer 2.

## Section 8A — DHCP Snooping (build this before DAI)

Rogue DHCP server = attacker hands out gateways and DNS (the `network_security_engineer.md` spoofing logic at L2). Snooping splits ports into trusted (real servers/uplinks) and untrusted (everything user-facing):

```
Switch# conf t
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10
Switch(config)# interface fa0/1
Switch(config-if)#  description ### real DHCP server ###
Switch(config-if)#  ip dhcp snooping trust
Switch(config)# interface range fa0/5 - 24
! Mode: Switch(config-if-range)# (interface-range sub-mode entered from Switch(config)#)
!  ip dhcp snooping limit rate 15     ! throttle DHCP floods on untrusted ports
```

The switch now builds a **binding table** — MAC, IP, VLAN, port, lease time — from the replies that passed through trusted ports. Every later protection (DAI, IP Source Guard) consults that table, which is why snooping precedes them all.

```
Switch# show ip dhcp snooping
Switch# show ip dhcp snooping binding
```

## Section 8B — Dynamic ARP Inspection (depends on 8A)

DAI validates ARP replies against the snooping binding table: a gratuitous ARP claiming "the gateway is at my MAC" fails the check and is dropped.

```
Switch# conf t
Switch(config)# ip arp inspection vlan 10
Switch(config)# interface fa0/1
Switch(config-if)#  ip arp inspection trust            ! uplinks/server ports only
```

For static-IP hosts (no DHCP lease, so no binding entry), add an ARP ACL:

```
Switch(config)# arp access-list STATIC-HOSTS
! Mode: ARP-ACL sub-mode entered from Switch(config)#
!  permit ip host 172.16.0.254 mac host aabb.cc00.0100
Switch(config)# ip arp inspection filter STATIC-HOSTS vlan 10
```

```
Switch# show ip arp inspection interfaces
Switch# show ip arp inspection statistics vlan 10
```

## Section 8C — STP Protections: PortFast, BPDU Guard, Root Guard

| Feature | Configured on | What it stops | Failure mode if absent |
|---|---|---|---|
| PortFast | access ports | STP listening/learning delay | long DHCP/TFTP timeouts at boot |
| BPDU Guard | PortFast ports | rogue switches sending BPDUs | attacker becomes STP root / captures traffic |
| Root Guard | ports toward *other* switches | a superior BPDU where the root must not be | remote switch hijacking root |
| Loop Guard / STP modes | as needed | unidirectional-link loops | broadcast storms |

```
Switch# conf t
Switch(config)# interface range fa0/5 - 24
! Mode: Switch(config-if-range)# (interface-range sub-mode entered from Switch(config)#)
!  spanning-tree portfast
!  spanning-tree bpduguard enable
Switch(config)# interface gi0/1
Switch(config-if)#  spanning-tree guard root
```

BPDU Guard reacts by err-disabling the port (the same recovery flow as Part 5D). Modern form worth knowing: `spanning-tree portfast bpduguard default` (at `Switch(config)#`) applies both globally to all host ports.

## Section 8D — Storm Control

Broadcast/multicast storms are Layer 2 DoS — traffic levels are the attack:

```
Switch# conf t
Switch(config)# interface fa0/5
Switch(config-if)#  storm-control broadcast level 40.00     ! 40% of link bandwidth
Switch(config-if)#  storm-control action trap                ! or shutdown — choose one
```

## Section 8E — 802.1X Port-Based Authentication (concept)

802.1X moves the "may this port pass traffic at all?" decision to an AAA server — the same TACACS+/RADIUS triad from Part 2, applied at Layer 2:

```
supplicant (PC) ──EAPoL── authenticator (switch port) ──RADIUS── authentication server (ISE)
```

Until the supplicant authenticates, the port passes only EAPOL; after success it opens normally (optionally into a per-user VLAN). Roles to name on the exam: supplicant / authenticator / authentication server; protocol EAP over LAN between the first two; RADIUS behind the switch. This is also the enterprise answer the aircrack-ng guide reached for against evil twins — the user proves identity to the network, and the network to the user.

```
Switch# conf t
Switch(config)# aaa new-model
Switch(config)# dot1x system-auth-control
Switch(config)# interface fa0/5
Switch(config-if)#  switchport mode access
Switch(config-if)#  authentication port-control auto
Switch(config-if)#  dot1x pae authenticator
```

> **Packet Tracer realism:** DHCP snooping, DAI, STP protections, and storm control are largely absent or stub-level in PT; 802.1X supplicant behavior is likewise mostly out of scope. Learn the syntax here, then build these on real switches, GNS3, or CML.

---

# Part 9 — The Logical Order: Securing a Device From Scratch

This is the section the rest of the file exists to support. Every step below sits where it does for a reason — usually because a later command fails, misbehaves, or silently loses its point if an earlier one is skipped. Follow it top to bottom on any new router or switch.

## Step 0 — Get in and establish identity

```
R1> enable
R1# configure terminal
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
```

**Why here:** hostname and domain name look cosmetic, but they are prerequisites for Step 3 (`crypto key generate rsa` names its keypair `hostname.domain`). Setting them now means you never backtrack.

## Step 1 — Physically/console lock the entry you are using

```
R1(config)# line console 0
R1(config-line)#  password Cons0le!Pass
R1(config-line)#  login
R1(config-line)#  exec-timeout 5 0
R1(config-line)#  logging synchronous
R1(config-line)#  exit                ! returns to R1(config)#
```

**Why before anything remote:** this is the door you are currently standing in. If the box locks you out later (a mistyped AAA line, a lost vty), console is the only recovery path — secure it *first*, and keep it secured for exactly that reason.

## Step 2 — Build the local user database BEFORE enabling AAA

```
R1(config)# username admin15 privilege 15 secret Str0ngAdm!n
R1(config)# username helpdesk privilege 5 secret Helpdesk5!Pass
R1(config)# enable secret Cl@ss-St0p!2
R1(config)# no enable password
R1(config)# service password-encryption
```

**Why before `aaa new-model`:** the instant AAA is on, line passwords stop authenticating and the box expects username/password pairs — which must already exist, or you have locked yourself out with no fallback. Hashed secrets (`secret`, never `password`) belong here too, replacing Day 4's clear-text `enable password` while keeping its `service password-encryption` line as the cosmetic layer.

## Step 3 — Enable AAA (local method first)

```
R1(config)# aaa new-model
```

**Why now and not later:** every management feature you configure from here (SSH logins, 802.1X) rides on AAA. Enable it after users exist (Step 2) and before remote access (Step 4). Server-based AAA (`group tacacs+ local`, Part 2D) comes later still — local must work first as the fallback.

## Step 4 — Generate crypto keys, then SSH, then open the vty lines — in that order

```
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# ip ssh time-out 60
R1(config)# ip ssh authentication-retries 2
```

**Why keys before vty config:** `transport input ssh` on a vty with no RSA keys simply refuses every session — including yours. The keypair is the enabling dependency, so it comes first; SSHv2 enforcement (`ip ssh version 2`) follows the keys, not the reverse.

## Step 5 — Restrict who may manage the device, then close idle sessions

```
R1(config)# ip access-list standard MGMT-HOSTS
! Mode: named-ACL sub-mode entered from R1(config)#
!  permit host 172.16.0.252
!  deny any
R1(config)# line vty 0 4
R1(config-line)#  transport input ssh
R1(config-line)#  login local
R1(config-line)#  access-class MGMT-HOSTS in
R1(config-line)#  exec-timeout 5 0
```

**Why after Step 4:** the sequence inside this step is itself dependency-ordered — protocol choice (`transport input ssh`), then identity (`login local` needs Step 2's database *and* Step 3's AAA), then source restriction (`access-class`), then hygiene (`exec-timeout`). Applying an access-class before you can SSH at all is how people lock themselves out of remote management.

## Step 6 — Restrict administrative reach with privilege levels / views

```
R1(config)# privilege exec level 5 show ip interface brief
R1(config)# privilege exec level 5 clear counters
R1(config)# enable secret level 5 Helpdesk5!Pass
! or, finer-grained:
R1(config)# parser view HELPDESK
! Mode: parser-view sub-mode entered from R1(config)#
!  secret HelpdeskView!Pass
!  commands exec include show ip interface brief
!  commands exec include ping
```

**Why after access control:** roles only matter once you know *who* can get in (Steps 3–5). Doing RBAC first wastes effort on permissions for doors that are still wide open.

## Step 7 — Decide interface roles, then apply port security

```
Switch(config)# interface fa0/1
Switch(config-if)#  switchport mode access
Switch(config-if)#  switchport access vlan 10
Switch(config-if)#  switchport port-security
Switch(config-if)#  switchport port-security maximum 2
Switch(config-if)#  switchport port-security mac-address sticky
Switch(config-if)#  switchport port-security violation shutdown
```

**Why role first:** port security on a port still in dynamic trunk negotiation behaves unpredictably and can secure the wrong thing. Access/trunk role is a *layer-2 identity* decision that every later L2 feature (snooping trust, DAI, BPDU Guard, PortFast) keys off — it is the L2 equivalent of Step 0's hostname.

## Step 8 — Layer 2 infrastructure protections, in snooping → DAI order

```
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10
Switch(config)# interface fa0/1
Switch(config-if)#  ip dhcp snooping trust
!
Switch(config)# ip arp inspection vlan 10
Switch(config)# interface range fa0/5 - 24
! Mode: Switch(config-if-range)# (interface-range sub-mode entered from Switch(config)#)
!  spanning-tree portfast
!  spanning-tree bpduguard enable
Switch(config)# interface gi0/1
Switch(config-if)#  spanning-tree guard root
Switch(config-if)#  storm-control broadcast level 40.00
```

**Why snooping strictly before DAI:** DAI validates ARP against the DHCP snooping binding table — enable DAI first and every DHCP-learned host's ARP fails the check, breaking connectivity for exactly the users you were protecting. This is the subtlest dependency in the whole order. PortFast/BPDU Guard/Root Guard are independent of snooping, but belong to this same "protect the switching fabric" step, after Step 7 fixed port roles.

## Step 9 — Disable unused services and quarantine unused interfaces

```
R1(config)# no ip http server
R1(config)# no ip http secure-server
R1(config)# no ip domain-lookup
R1(config)# no service tcp-small-servers
R1(config)# no service udp-small-servers
R1(config)# no service config
! selectively: no cdp enable on untrusted-facing interfaces (at Switch(config-if)#)
Switch(config)# interface fa0/24
Switch(config-if)#  shutdown
Switch(config-if)#  switchport access vlan 999
Switch(config-if)#  description ### UNUSED ###
```

**Why this late:** service and interface shutdowns are safe at any point, but they are pure attack-surface reduction — do them once the device is otherwise correctly configured, so you never hunt a self-inflicted outage ("did I break DNS resolution? did I kill the UI I was using?"). Doing hardening disables last means every troubleshooting step so far used fully functional services.

## Step 10 — Set time correctly, authenticate NTP, then send logs to syslog

```
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 NtpSh@redKey
R1(config)# ntp trusted-key 1
R1(config)# ntp server 10.0.0.50 key 1
!
R1(config)# logging host 10.0.0.60
R1(config)# logging trap informational
R1(config)# service timestamps log datetime msec localtime
```

**Why last — and why it must precede any incident review:** timestamps must be sane *before* the logs that cite them are generated; that is why NTP precedes syslog, never the reverse. Accounting, port-security traps, and login records only become useful evidence at this point — the same discipline the Metasploit guide attaches to `loot` and notes.

## Step 11 — Verify everything, then save

```
R1# show running-config
R1# show ip ssh
R1# show ssh
R1# show port-security
R1# show ip dhcp snooping binding
R1# show ntp associations
R1# show clock
R1# copy running-config startup-config
```

**Why save is last and single:** saving mid-way snapshots a half-configured device — rebooting into it reproduces exactly the dependency breaks above (vty without keys, AAA without users). Save once, at the verified end. Day 4's `show running-config` habit is exactly this step; the only addition is verifying the *security* state, not just the config text.

## Why this order matters (the two-line summary)

Every step above either (a) is a hard prerequisite for a later command (users before AAA, hostname/domain before keys, keys before vty SSH, access role before port security, snooping before DAI, clock before logs), or (b) protects the recovery path you are currently using (console first, remote last, saves at the end). Reverse any pair joined by one of those arrows and the failure is either an error message or — worse — a silent loss of the very control you thought you configured.

---

# Part 10 — Device-Hardening Checklist (Consolidated)

| # | Area | Actions | Covered in |
|---|---|---|---|
| 1 | Identity | hostname, ip domain-name set | Step 0 |
| 2 | Console | password + login, exec-timeout, logging synchronous | Step 1 |
| 3 | Passwords | enable secret (no enable password), username ... secret, service password-encryption kept as cosmetic | Part 1D / Step 2 |
| 4 | AAA | aaa new-model, local users first, server methods with `local` fallback | Part 2 |
| 5 | RBAC | custom privilege levels or parser views per role | Part 3 |
| 6 | SSH | RSA 2048 keys, ip ssh version 2, transport input ssh (Telnet off) | Part 4A–B |
| 7 | vty | login local, access-class source filter, exec-timeout | Part 4C–D |
| 8 | Port security | access role set, maximum MACs, sticky learning, deliberate violation mode | Part 5 |
| 9 | errdisable | recovery causes + interval known before you need them | Part 5D |
| 10 | Services | http server off, domain-lookup off, small-servers off, config off | Part 6A |
| 11 | Interfaces | unused ports shut down + parked in a dead VLAN, not VLAN 1 | Part 6B |
| 12 | CDP/LLDP | disabled globally or per untrusted interface | Part 6A |
| 13 | Time | NTP authenticated (key + trusted-key), clock verified | Part 7A |
| 14 | Logging | syslog host + trap informational + msec timestamps + buffered | Part 7B |
| 15 | DHCP | snooping on user VLANs, trust only server/uplink ports, rate limit | Part 8A |
| 16 | ARP | DAI on snooped VLANs, ARP ACLs for static hosts | Part 8B |
| 17 | STP | PortFast + BPDU Guard on host ports, Root Guard toward switches | Part 8C |
| 18 | L2 storms | storm-control broadcast thresholds + action | Part 8D |
| 19 | 802.1X | port-based auth conceptually mapped to AAA/RADIUS | Part 8E |
| 20 | Persistence | verify with show commands, then copy run start — once, at the end | Step 11 |

---

# Part 11 — Packet Tracer vs Real IOS (What Works Where)

| Feature | Packet Tracer | Where to practice fully |
|---|---|---|
| Modes, privilege levels, custom levels | Works | PT sufficient |
| Local AAA (`aaa new-model` + usernames) | Works | PT sufficient |
| TACACS+/RADIUS server AAA | Limited/absent | Real IOS / GNS3 / CML + ISE or FreeRADIUS |
| Parser views / RBAC | Version-dependent | Real IOS |
| SSHv2, crypto keys, transport input ssh, access-class | Works | PT sufficient |
| exec-timeout, service password-encryption | Works | PT sufficient |
| Port security + sticky + violation modes | Works (per-version quirks) | PT, then real IOS |
| errdisable recovery | Sparse | Real IOS |
| Service disables (http server, domain-lookup, small-servers) | Mostly works | PT sufficient |
| NTP / authenticated NTP | Basic NTP only | Real IOS for key-based auth |
| Syslog host + trap levels | Basic | Real IOS |
| DHCP snooping / DAI / storm control | Absent or stub-level | Real IOS / GNS3 / CML |
| STP PortFast / BPDU Guard / Root Guard | Partially works | PT for STP basics, real IOS for guards |
| 802.1X | Concept only | Real IOS + ISE |

Rule of thumb: Packet Tracer is your syntax and topology rehearsal bench; anything with an external server (AAA, RADIUS/TACACS+, 802.1X, full snooping/DAI) is a real-IOS lab topic.

---

# Part 12 — Command Quick Reference

```
-- Identity & modes --
R1(config)# hostname R1                              ! → R1(config)#
R1(config)# ip domain-name lab.local                ! → R1(config)#
R1> enable                                           ! → R1>  (enters R1#)
R1# configure terminal                               ! → R1#  (enters R1(config)#)

-- Passwords & AAA --
R1(config)# enable secret <pass>                    ! → R1(config)#
R1(config)# no enable password                      ! → R1(config)#
R1(config)# username <user> privilege <0-15> secret <pass>  ! → R1(config)#
R1(config)# service password-encryption             ! → R1(config)#
R1(config)# aaa new-model                           ! → R1(config)#
R1(config)# aaa authentication login default local  ! → R1(config)#
R1(config)# aaa authorization exec default local    ! → R1(config)#
R1(config)# aaa accounting exec default start-stop local  ! → R1(config)#

-- Privilege / RBAC --
R1(config)# privilege exec level 5 show ip interface brief  ! → R1(config)#
R1(config)# enable secret level 5 <pass>            ! → R1(config)#
R1(config)# parser view <name>                      ! → R1(config)# (enters view sub-mode)
!  secret <pass>                                    ! → parser-view sub-mode
!  commands exec include <cmd>                      ! → parser-view sub-mode

-- SSH & vty --
R1(config)# crypto key generate rsa modulus 2048    ! → R1(config)#
R1(config)# ip ssh version 2                        ! → R1(config)#
R1(config)# line vty 0 4                            ! → R1(config)# (enters R1(config-line)#)
R1(config-line)#  transport input ssh               ! → R1(config-line)#
R1(config-line)#  login local                       ! → R1(config-line)#
R1(config-line)#  access-class <ACL> in             ! → R1(config-line)#
R1(config-line)#  exec-timeout 5 0                  ! → R1(config-line)#
R1(config)# ip access-list standard <name>          ! → R1(config)# (enters ACL sub-mode)
!  permit host <mgmt-ip>                            ! → named-ACL sub-mode

-- Port security --
Switch(config)# interface fa0/1                     ! → Switch(config)# (enters Switch(config-if)#)
Switch(config-if)#  switchport mode access          ! → Switch(config-if)#
Switch(config-if)#  switchport port-security        ! → Switch(config-if)#
Switch(config-if)#  switchport port-security maximum <n>  ! → Switch(config-if)#
Switch(config-if)#  switchport port-security mac-address sticky  ! → Switch(config-if)#
Switch(config-if)#  switchport port-security violation shutdown  ! → Switch(config-if)#
Switch# show port-security                          ! → Switch#
Switch# show port-security interface fa0/1          ! → Switch#
Switch(config)# errdisable recovery cause psecure-violation  ! → Switch(config)#
Switch(config)# errdisable recovery interval 300    ! → Switch(config)#

-- Service / interface hardening --
R1(config)# no ip http server                       ! → R1(config)#
R1(config)# no ip http secure-server                ! → R1(config)#
R1(config)# no ip domain-lookup                     ! → R1(config)#
R1(config)# no service tcp-small-servers            ! → R1(config)#
R1(config)# no service udp-small-servers            ! → R1(config)#
R1(config)# no service config                       ! → R1(config)#
R1(config)# no cdp run                              ! → R1(config)# (global)
Switch(config-if)#  no cdp enable                   ! → Switch(config-if)# (per interface)

-- NTP & syslog --
R1(config)# ntp authenticate                        ! → R1(config)#
R1(config)# ntp authentication-key 1 md5 <key>     ! → R1(config)#
R1(config)# ntp trusted-key 1                       ! → R1(config)#
R1(config)# ntp server <ip> key 1                   ! → R1(config)#
R1(config)# logging host <ip>                       ! → R1(config)#
R1(config)# logging trap informational              ! → R1(config)#
R1(config)# service timestamps log datetime msec localtime  ! → R1(config)#
R1# show ntp associations                           ! → R1#

-- Layer 2 protections --
Switch(config)# ip dhcp snooping                    ! → Switch(config)#
Switch(config)# ip dhcp snooping vlan <vlan>        ! → Switch(config)#
Switch(config-if)#  ip dhcp snooping trust          ! → Switch(config-if)# (server/uplink port)
Switch(config)# ip arp inspection vlan <vlan>       ! → Switch(config)#
Switch(config-if)#  ip arp inspection trust         ! → Switch(config-if)# (server/uplink port)
Switch(config-if)#  spanning-tree portfast          ! → Switch(config-if)#
Switch(config-if)#  spanning-tree bpduguard enable  ! → Switch(config-if)#
Switch(config-if)#  spanning-tree guard root        ! → Switch(config-if)#
Switch(config-if)#  storm-control broadcast level 40.00  ! → Switch(config-if)#
Switch# show ip dhcp snooping binding               ! → Switch#

-- Verify & persist --
R1# show running-config                             ! → R1#
R1# show ip ssh                                     ! → R1#
R1# show ssh                                        ! → R1#
R1# show ip interface brief                         ! → R1#
R1# copy running-config startup-config              ! → R1#
```

---

## Golden Rules for This File

> **Order is a dependency list, not a preference.** Users before AAA, hostname/domain before keys, keys before vty SSH, access role before port security, snooping before DAI, clock before logs — each pair exists because the later command fails or silently underperforms without the earlier one.

> **Secure the door you are standing in, first.** Console before remote, remote before role-based permissions — the recovery path is always the entry you keep working while everything else tightens.

> **Hashed secrets over masked passwords, always.** `enable secret` and `username ... secret` store hashes; `service password-encryption` only masks Type 7 — keep it, trust it for nothing.

> **Every restriction you add, keep a fallback.** `group tacacs+ local`, the console line, the final single `copy run start` — the pattern of this whole file is tightening without losing the way back in.

> **Save once, at the end, after verification.** A mid-config save turns a work-in-progress into the boot state of the device — the exact half-configured failures Part 9 exists to prevent.

> **Time before logs, logs before incidents.** NTP with authentication is the quiet control that makes every other control's evidence usable.
