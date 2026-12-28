# IOS CLI Modes & the OSI Model — Complete Study Guide (Logical Order)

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

This file is the renamed and completed version of the old `more.md` scratch file: it keeps everything that file held (the sub-mode table, the navigation table, the mode-practice walkthrough), folds in the full logic from the former `3-level.md` note (now retired — everything it held lives in Part 1), and adds the piece that was missing — a complete **Logical Order** section that walks the 7 OSI layers bottom-up, with the commands that prove each layer working, so you can catch up end to end.

## Where This File Sits in Your Study Path

```
How this file aligns with your other notes
──────────────────────────────────────────
basic-device-security-day4.md      → the first five security commands you ran in config mode
advanced_basic_device_security.md → the deep hardening guide that follows Day 4
resources/osi-layer.md            → what CCNA expects per layer (coverage table);
                                    this file supplies the layer-by-layer ORDER and commands
kali-logical-order/*.md           → the parts-in-dependency-order style this file follows
resources/loftsallLayers.md       → ports/protocols background for layers 3–7
```

Read order that works: **this file → Day 4 → the advanced security guide**. The mode ladder below is the tool you use to type every command in the other two files, and the OSI layers are the mental map those files' topics hang on (port security = L2, routing = L3, SSH/AAA/NTP/syslog = L7 management services).

| Topic in this file | Layer it lives at | Prerequisite |
|---|---|---|
| Modes, prompts, navigation | Management plane (L7 service reached over L3–L5 transport) | none — this is the entry point |
| Encapsulation / PDUs | All layers | none |
| Layer 1 study: cabling, interface states | L1 | read after Part 1 |
| Layer 2 study: MAC, switching, VLANs | L2 | Layer 1 verified first |
| Layer 3 study: IP, subnetting, routing | L3 | Layer 2 working first |
| Layer 4 study: TCP/UDP, ports | L4 | Layer 3 reachability first |
| Layers 5–7: sessions, encryption, services | L5–L7 | L4 transport working first |
| Bottom-up troubleshooting | All | all of the above |

---

# Part 1 — The IOS Command Modes: Logic, Hierarchy, and Navigation

---

## Section 1A — Why Modes Exist at All

An IOS device holds one running configuration that affects everything: interfaces, routing, who can log in, what the device is named. If every command worked everywhere, a typo could instantly change production behavior. So IOS splits command authority into levels, and the **prompt is the only reliable way to know your current authority level**. The prompt is a status display, not decoration.

The hierarchy is one-directional:

```
R1>  ──enable──►  R1#  ──configure terminal──►  R1(config)#  ──interface/router/line──►  sub-modes
  ▲                ▲                                     │                              │
  └────disable──────┘◀────── end / Ctrl+Z ────────────────┴────────── exit (one level) ──┘
```

## Section 1B — The Three Main Modes, Logically

**Level 1 — User EXEC mode (`R1>`)** — basic mode.
This is the lobby of the device. You got in (console, Telnet, SSH), but you can only *look*: run a limited set of `show` commands, `ping`, `traceroute`. You cannot change the device's behavior at all. Logically, the `>` symbol means read-only access. The first exam-relevant habit: seeing `>` tells you immediately that any configuration command typed here fails with `% Invalid input detected`.

```
R1> show ip interface brief     ! allowed: observation
R1> configure terminal          ! fails: you lack authority
      ^ % Invalid input detected
```

**Level 2 — Privileged EXEC mode (`R1#`)** — administrative mode.
Reached with `enable`. The `#` means full EXEC authority: every `show` and `debug`, plus `copy`, `reload`, `erase`. This is still *not* a configuration mode — you can inspect everything and do destructive things like erasing the config, but you cannot yet edit the running config line by line. Think of it as the master key to the exec side of the CLI.

```
R1> enable
R1# show running-config         ! full inspection authority
R1# copy running-config startup-config
```

**Level 3 — Global Configuration mode (`R1(config)#`)** — configuration mode.
Reached from `#` with `configure terminal` (`conf t`). Notice the word sits in parentheses replacing the hostname context: the prompt now tells you your commands *modify the device's config*, not just observe it. Two logical consequences:

1. Commands typed here go into the running-config immediately, line by line — there is no "save draft" step.
2. Configuration itself nests: `R1(config-if)#`, `R1(config-line)#`, `R1(config-router)#` are sub-modes. The prompt's suffix tells you *which object* your command will apply to (`interface fa0/1`, `line vty 0 4`, `router ospf 1`). If you type `ip address ...` while the prompt says `(config)#` instead of `(config-if)#`, it fails — the command belongs to an interface object, and you are not "inside" one.

```
R1# configure terminal
R1(config)# hostname R1
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```

## Section 1C — Sub-configuration Modes (the ones CCNA actually uses)

The three main modes are the ladder; these are the rooms you enter from configuration mode. IOS has more modes than three — these are the ones to master for CCNA.

| Mode | Prompt | Command to enter | Example commands in this mode |
|---|---|---|---|
| Interface Configuration | `R1(config-if)#` | `interface g0/0` | `ip address`, `no shutdown`, `description`, `speed`, `duplex`, `switchport port-security ...` |
| Line Configuration | `R1(config-line)#` | `line console 0` | `password`, `login`, `exec-timeout`, `logging synchronous`, `transport input ssh` |
| VTY Configuration | `R1(config-line)#` | `line vty 0 4` | `password`, `login local`, `exec-timeout`, `transport input ssh`, `access-class` |
| Router Configuration | `R1(config-router)#` | `router ospf 1` | `network`, `router-id` |
| VLAN Configuration | `Switch(config-vlan)#` | `vlan 10` | `name <NAME>` |
| DHCP Pool Configuration | `R1(dhcp-config)#` | `ip dhcp pool LAN` | `network`, `default-router`, `dns-server` |
| Access-list Configuration | `R1(config-ext-nacl)#` | `ip access-list extended ACL1` | `permit tcp ...`, `permit udp ...`, `deny ip any any` |
| Subinterface Configuration | `R1(config-subif)#` | `interface g0/0.10` | `encapsulation dot1Q`, `ip address` |

*Note: available modes and exact prompts depend on the IOS device and software version.*

Reading rule for any sub-mode prompt: the part in parentheses names the **class of object** (`config-if` = an interface, `config-router` = a routing process, `config-line` = a terminal line), and the hostname stays visible so you always know *which device* you are configuring.

## Section 1D — Practice: Moving Through the Modes

**Step 1: enter privileged mode**

```cisco
R1> enable
R1#
```

**Step 2: enter global configuration**

```cisco
R1# configure terminal
R1(config)#
```

**Step 3: enter interface configuration**

```cisco
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#
```

**Step 4: enter line configuration**

```cisco
R1(config)# line console 0
R1(config-line)#
```

**Step 5: enter routing configuration**

```cisco
R1(config)# router ospf 1
R1(config-router)#
```

(Steps 3–5 each start from `R1(config)#` — press `exit` after each to return there before the next.)

## Section 1E — Moving Between Modes

| Command | What it does |
|---|---|
| `enable` | Moves up from User EXEC to Privileged EXEC |
| `disable` | Returns from Privileged EXEC to User EXEC |
| `configure terminal` | Moves from Privileged EXEC into Global Configuration |
| `exit` | Moves back one configuration level |
| `end` | Returns directly to Privileged EXEC from any depth |
| `Ctrl + Z` | Same as `end` — returns directly to Privileged EXEC |
| `do show running-config` | Runs an EXEC command from configuration mode |

The `do` prefix deserves its own sentence: `show` commands live in EXEC modes, so from inside `(config)#` or any sub-mode you must prefix them — `do show run`, `do show ip interface brief` — or the command is rejected. That prefix is Day 4's `do sh run` habit, and it exists for exactly this reason.

Two helpers that prevent mode mistakes before they happen:

```cisco
R1(config)# ?          ! lists every command valid in the CURRENT mode — mode-aware help
R1(config)# inte<Tab>  ! completes a unique prefix; ambiguity means you must type more
```

## Section 1F — The Three Pre-Flight Questions (and the Errors That Enforce Them)

The three questions are a checklist that maps exactly onto how IOS parses your input:

1. **What mode am I currently in?** — Read the prompt. This determines the *set* of valid commands.
2. **Is this command valid in this mode?** — IOS has no global "do anything" syntax (aside from `do` for running `show` from config mode). If you want `interface fa0/1`, you must already be in `(config)#`. If you want `show ip interface brief`, you must be in `#` or `>` — or prefix it with `do` inside config mode. Checking validity *before* typing prevents you from configuring the right thing in the wrong place, which is the most common lab mistake.
3. **Does the command require additional arguments?** — Commands are verb + object + parameters: `ip address <ip> <mask>` needs both, `interface` needs a name, `switchport port-security maximum` needs a number. Missing arguments produce `% Incomplete command` and the line is discarded — IOS never guesses.

Each failure mode has its own error message, and reading them precisely is faster than retyping blindly:

| Error message | What IOS is telling you | Which question you skipped | Fix |
|---|---|---|---|
| `% Invalid input detected at '^' marker` | That command does not exist in this mode (or is misspelled) | Question 1 / 2 | Look at the prompt; either change mode or correct the spelling |
| `% Incomplete command` | The command is valid here but its required arguments are missing | Question 3 | Type `?` after the partial command to see what it still wants |
| `% Ambiguous command` | Your prefix matched several commands at once | Question 3 | Type more characters — `sh?` might mean `show`, `ssh`; write enough to be unique |

Worked example, one per error:

```cisco
R1> interface g0/0
      ^ % Invalid input detected    ! right command, wrong mode: needs (config)#

R1(config-if)# ip address
% Incomplete command                 ! verb given, arguments (ip mask) missing

R1# sh ru
% Ambiguous command                  ! "ru" could be running-config or something else
R1# sh run                           ! unique spelling succeeds
```

The security tie-in: the mode ladder *is* the security model. Passwords protect each rung (`line console 0` password guards entry to `>`; `enable secret` guards `>` → `#`), and later privilege levels and AAA decide which users may climb how far — that is Parts 1–3 of `advanced_basic_device_security.md`. Mode awareness is the foundation the advanced security topics are built on.

One-sentence version: **the prompt tells you your authority, the mode determines which commands exist, and every command needs its full arguments — check all three before pressing Enter.**

---

# Part 2 — The Logical Order: From the CLI Outward Through the 7 OSI Layers

---

This is the section the rest of the file exists to support. It gives you the single ordered path for catching up on networking in Packet Tracer: first the tool (Part 1's modes), then the map (the OSI layers, bottom-up), then the security notes that already exist in this folder. Layers are studied bottom-up — Layer 1 first, Layer 7 last — because each layer physically and logically depends on the ones beneath it.

## Section 2A — Why Bottom-Up: Encapsulation and De-encapsulation

When you send a ping from PC1 to a web server, the data does not travel as one blob. It is wrapped, layer by layer, on the way out and unwrapped in reverse on the way in:

```
SENDING HOST (encapsulation, top-down)                RECEIVER (de-encapsulation, bottom-up)

L7  Application data                       "data"       read HTTP/DNS/DHCP content
L6  formatting/encryption of that data                   decode/decrypt
L5  session established                                  session matched
L4  TCP/UDP header + port numbers  →  SEGMENT           port numbers read → right application
L3  IP header (addresses)          →  PACKET            route decision already made; read addresses
L2  Ethernet header/trailer (MACs) →  FRAME             switch already forwarded it by MAC
L1  transmitted onto the wire      →  BITS              electrical/light/radio signals
```

So the PDUs you must be able to name, in both directions:

```
Bits → Frames → Packets → Segments → Data          (de-encapsulation / receiving)
Data → Segments → Packets → Frames → Bits          (encapsulation / sending)
```

Layer numbering is not trivia — it is the *dependency chain*: no frame exists without a working physical link, no packet moves without a switch forwarding its frame, no segment is delivered without IP routing the packet that carries it, and no application conversation happens without the transport connection beneath it. That is why every layer below is studied and verified before the one above it, and why troubleshooting (Part 3) runs in exactly the same direction.

Mnemonic for the layer order, bottom-up: **"Please Do Not Throw Sausage Pizza Away"**
(Physical, Data Link, Network, Transport, Session, Presentation, Application). Top-down, the classic reverse: "All People Seem To Need Data Processing."

## Section 2B — Layer Summary Table (the map before the walkthrough)

| # | Layer | What it does | Key CCNA words | Exam weight |
|---|---|---|---|---|
| 1 | Physical | Moves bits over a medium | cable, fiber, Wi-Fi radio, duplex, speed, interface up/down | Medium |
| 2 | Data Link | Moves frames between devices on one link | Ethernet, MAC, switch, VLAN, trunk 802.1Q, STP, EtherChannel, ARP | **Heavy** |
| 3 | Network | Moves packets between networks | IP, subnetting, IPv4/IPv6, default gateway, static routes, OSPF, ICMP | **Very heavy** |
| 4 | Transport | Moves segments between applications | TCP, UDP, ports, three-way handshake, flow control | Medium |
| 5 | Session | Manages conversations | SSH/Telnet sessions, NetBIOS | Light |
| 6 | Presentation | Formats and protects data | encryption, encoding, TLS/SSL basics | Light |
| 7 | Application | The services users actually use | DNS, DHCP, HTTP/HTTPS, FTP, NTP, SNMP, syslog | Medium |

(Exam weights match `resources/osi-layer.md`: Layers 2 and 3 draw the most questions, subnetting alone can be 15–20% of the exam, and Layers 5–6 are "know what they do.")

## Section 2C — Layer 1: Physical — Prove the Wire Before Anything Else

**What it does:** turns frames into signals (electrical on copper, light on fiber, radio for Wi-Fi) and back. If Layer 1 is broken, every protocol above it fails in ways that look like routing or DNS problems — which is precisely why it comes first.

**Key CCNA topics here:** copper vs fiber, cable types (straight-through vs crossover), duplex and speed mismatches, interface states, and the meaning of the two halves of `up/up`.

**How it shows up in IOS / Packet Tracer:**

```cisco
R1# show interfaces g0/0
GigabitEthernet0/0 is up, line protocol is up (connected)   ! "up/up" = Layer 1 AND Layer 2 both fine
R1# show interfaces status          ! switch form: speed, duplex, connected/notconnect/disable
R1(config)# interface g0/0
R1(config-if)# speed auto
R1(config-if)# duplex auto
R1(config-if)# no shutdown          ! "administratively down" means YOU shut it (Layer 1 by intent)
```

The state pairs to memorize:

| `show interfaces` says | Layer 1 | Layer 2 | Meaning |
|---|---|---|---|
| `up / up` | OK | OK | healthy |
| `down / down` | failed | — | cable unplugged, wrong port, dead link |
| `up / down (line protocol down)` | OK | failed | no keepalives, duplex/speed mismatch, missing `no shutdown` on the far side |
| `administratively down` | shut by config | — | interface needs `no shutdown` |

**Mnemonic for this layer's habit:** *no cable, no anything* — always confirm `up/up` before blaming a higher layer.

## Section 2D — Layer 2: Data Link — Prove the Frame Path

**What it does:** delivers frames between devices on the *same* network segment, using hardware (MAC) addresses. Switches are Layer 2 devices: they forward frames by MAC address and have no idea an IP address exists.

**Key CCNA topics here:** Ethernet frames, MAC addresses, switch MAC tables, VLANs, access vs trunk ports (802.1Q), STP, EtherChannel, ARP (the L2↔L3 bridge that resolves IP → MAC).

**How it shows up in IOS / Packet Tracer:**

```cisco
Switch# show mac address-table            ! the switch's forwarding brain: MAC → port → VLAN
Switch# show vlan brief                   ! which ports sit in which VLAN
Switch# show interfaces trunk             ! trunks carrying which VLANs with what native VLAN
Switch# show cdp neighbors                ! what Cisco device is on the other end of each link
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config)# interface g0/1
Switch(config-if)# switchport mode trunk
```

The diagnostic pair worth internalizing: `show mac address-table` proves a frame *arrived and was learned* (Layer 2), while `show ip interface brief` proves an address is configured (Layer 3). When a PC cannot ping its gateway, the MAC table tells you whether the switch ever saw that PC at all.

**Mnemonic:** *frames find faces* — Layer 2 knows MAC (machine) addresses, not locations.

## Section 2E — Layer 3: Network — Prove the Packet Path

**What it does:** moves packets between *different* networks using logical (IP) addresses, with routers making next-hop decisions. This is the heaviest exam layer — and the one your `advanced_basic_device_security.md` notes lean on for every reachability check.

**Key CCNA topics here:** IPv4 addressing, subnetting (15–20% of the exam on its own), IPv6 basics, default gateway, static and default routes, OSPF, ICMP (`ping`, `traceroute`).

**How it shows up in IOS / Packet Tracer:**

```cisco
R1# show ip interface brief       ! every interface: IP configured? up/up? — the first L3 command, always
R1# show ip route                 ! the routing table: does a path to the destination network exist?
R1# ping 192.168.2.10             ! ICMP echo — L3 reachability proof
R1# traceroute 192.168.2.10       ! which hop along the path fails
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
```

The two commands that end most lab arguments:

```
R1# show ip interface brief   ! answers: does this device even HAVE an address and a live interface?
R1# show ip route             ! answers: does it KNOW a route to where the packet is going?
```
! Both can also be run as `do show ...` from R1(config)# or any sub-mode.

Filtering also lives here: standard ACLs match source IP only, so they are Layer 3 tools (extended ACLs also read Layer 4 — see the next layer).

```cisco
R1(config)# access-list 10 permit host 192.168.1.50
R1(config)# interface g0/0
R1(config-if)# ip access-group 10 in
R1# show access-lists
```

**Mnemonic:** *IP is the postage, routing is the postal sort* — Layer 3 writes the address every router reads.

## Section 2F — Layer 4: Transport — Prove the Application-to-Application Path

**What it does:** carries segments between *applications*, not just hosts, using port numbers. TCP provides reliability (three-way handshake, acknowledgments, retransmission, flow control); UDP provides speed with no guarantees (DNS queries, DHCP, voice).

**Key CCNA topics here:** TCP vs UDP, well-known ports, the SYN / SYN-ACK / ACK handshake, flow control and windowing.

**How it shows up in IOS / Packet Tracer:**

```
Port table to memorize (also your Metasploit/loftsallLayers port background):
20/21 FTP      22 SSH        23 Telnet      25 SMTP
53 DNS         67/68 DHCP     80 HTTP       110 POP3
143 IMAP       161/162 SNMP   443 HTTPS      514 syslog
```

Extended ACLs are where Layer 4 becomes visible in IOS syntax — the protocol and port keywords are the transport layer being filtered:

```cisco
R1(config)# ip access-list extended WEB-ONLY
R1(config-ext-nacl)# permit tcp 192.168.1.0 0.0.0.255 any eq 80      ! tcp + port = Layer 4 match
R1(config-ext-nacl)# permit udp any host 192.168.1.1 eq 53           ! udp + port = DNS over UDP
R1(config-ext-nacl)# deny ip any any
R1# show access-lists                 ! match counters show whether segments are hitting the rule
R1# telnet 192.168.1.1 80             ! classic probe: can a TCP session to that port open at all?
```

Note the split carried over into filtering: standard ACLs are placed near the destination and match Layer 3 only; extended ACLs read Layers 3 *and* 4 and are placed near the source.

**Mnemonic:** *ports are doors* — Layer 4 decides which door on the host the segment enters.

## Section 2G — Layer 5: Session — Prove the Conversation Stays Open

**What it does:** establishes, manages, and tears down dialogs between applications — a *session* outlives many individual segments and must be recoverable and timeable. CCNA treats this layer as concept-only: name what it does, recognize its examples.

**Key CCNA examples:** an SSH or Telnet session with a router, NetBIOS sessions, RPC.

**How it shows up in IOS / Packet Tracer:**

```cisco
R1# show ssh                        ! which SSH sessions are open right now
R1# show users                      ! who is logged in through which line
R1(config)# line vty 0 4
R1(config-line)# exec-timeout 5 0   ! terminate an idle session — session-layer management, literally
```

When you harden vty lines with `exec-timeout`, you are making a Layer 5 decision: how long a conversation may idle before the transport carrying it is torn down.

**Mnemonic:** *sessions are the conversation, segments are the sentences.*

## Section 2H — Layer 6: Presentation — Prove the Data Is Readable and Protected

**What it does:** formats, encodes, and (where needed) encrypts/decrypts data so both ends agree on its representation: character encoding, media formats, and TLS/SSL encryption beneath HTTPS and SSH. Also concept-only depth for CCNA.

**Key CCNA examples:** TLS/SSL basics, encryption vs cleartext, common formats (JPEG, ASCII/Unicode).

**How it shows up in IOS / Packet Tracer:** as the cleartext-versus-encrypted management choice:

```cisco
R1(config)# ip ssh version 2        ! encrypted management (presentation layer doing its job)
R1(config)# line vty 0 4
R1(config-line)# transport input ssh ! Telnet removed — the same conversation, now unreadable to a sniffer
```

The contrast that makes the layer concrete: Telnet and SSH are the *same session-layer experience* (a remote CLI conversation over TCP), but Telnet sends everything in clear text while SSH encrypts at the presentation layer. Wireshark on a Telnet session shows your password; on SSH it shows ciphertext — that visible difference *is* Layer 6.

**Mnemonic:** *presentation is translation and encryption* — the data's shape, not its meaning.

## Section 2I — Layer 7: Application — Prove the Service Works End to End

**What it does:** the protocols users and services actually speak. Once Layers 1–6 are proven, this is where "the network is broken" complaints actually live — and where most of your `advanced_basic_device_security.md` services sit (NTP, syslog, HTTP UI, AAA).

**Key CCNA topics here:** DHCP, DNS, HTTP/HTTPS, FTP, NTP, SNMP, syslog.

**How it shows up in IOS / Packet Tracer:**

```cisco
R1(config)# ip dhcp pool LAN                    ! DHCP: hands L3 addresses to clients (an L7 service
R1(dhcp-config)# network 192.168.1.0 255.255.255.0   ! whose product is L3 configuration — layers cooperate)
R1(config)# ip domain-name lab.local            ! DNS context and key naming
R1(config)# ip name-server 10.0.0.53             ! who resolves names for this device
R1# show ip dhcp binding                        ! leases actually handed out
R1(config)# ntp server 10.0.0.50                ! time service — Part 7 of the advanced security guide
R1# show ntp associations
R1(config)# logging host 10.0.0.60               ! syslog — an application sending the device's story away
R1# show clock
```

In Packet Tracer, the Servers palette (DHCP, DNS, HTTP, NTP, syslog) is your Layer 7 lab bench — and every one of those services is verified with the lower-layer commands from Sections 2C–2F first: `ping` the server before blaming DNS.

**Mnemonic:** *Layer 7 is the reason the other six exist.*

## Section 2J — The Logical Order, Condensed to One Screen

```
0. Learn the CLI ladder (Part 1)          → you cannot configure any layer without modes
1. Layer 1 — cable it, power it:          R1# show interfaces → up/up; R1(config-if)# no shutdown
2. Layer 2 — switch it:                   Switch# show mac address-table, show vlan brief, show interfaces trunk
3. Layer 3 — address and route it:        R1# show ip interface brief → R1# show ip route → R1# ping
4. Layer 4 — open the right door:         ports, TCP vs UDP; R1(config)# ip access-list extended; R1(config-ext-nacl)# permit/deny
5. Layer 5 — hold the conversation:       R1# show ssh / R1# show users; R1(config-line)# exec-timeout
6. Layer 6 — make it unreadable:          R1(config)# ip ssh version 2 (SSHv2 instead of Telnet)
7. Layer 7 — run the service:             R1(config)# ip dhcp pool / dns / ntp; R1(dhcp-config)# network; R1# show clock
8. Secure the whole stack:                Day 4 → advanced_basic_device_security.md
```

---

# Part 3 — Mapping Modes and Troubleshooting to Layers

---

## Section 3A — Where the CLI Modes Sit in the Stack

The mode ladder itself is not part of the data path — it is the *management plane* you reach over the network you built:

| Mode | Relation to the layers |
|---|---|
| `R1>` / `R1#` / `R1(config)#` | Reached through a chain that spans the whole model: your keystrokes are application data (L7), encrypted by SSH (L6), inside a session (L5), carried over TCP 22 (L4), routed by IP (L3), framed by Ethernet (L2), over the wire (L1) |
| User EXEC (`>`) | Observes any layer its limited `show` commands expose — read-only |
| Privileged EXEC (`#`) | Observes and tests **every** layer: L1 (`show interfaces`), L2 (`show mac address-table`), L3 (`show ip route`, `ping`), L4 (`show access-lists`), L7 (`show ip dhcp binding`, `show ntp associations`) |
| Global config `(config)#` | Changes any layer's configuration — which layer depends on the command's object |
| Sub-modes | `(config-if)#` mostly L1–L3 (speed/duplex, switchport L2, `ip address` L3); `(config-ext-nacl)#` L3–L4; `(config-line)#` L5/L7 management; `(config-router)#` L3; `(dhcp-config)#` L7 serving L3 |

That table is also why the three pre-flight questions never stop mattering: every layer's verification and configuration commands live in different modes, so the layer you are working on decides which prompt you should be standing in.

## Section 3B — The Bottom-Up Troubleshooting Table (the classic order)

When something "doesn't work," run the model in the same direction you learned it — each row's commands answer that layer's question and only then earn the right to move up:

| Layer | Question | Primary command(s) | What failure looks like |
|---|---|---|---|
| 1 Physical | Is the link even up? | `show interfaces`, `show interfaces status` | `down/down`, `administratively down`, duplex mismatch |
| 2 Data Link | Does the switch know this host / right VLAN? | `show mac address-table`, `show vlan brief`, `show interfaces trunk`, `show cdp neighbors` | missing MAC entry, port in wrong VLAN, trunk missing the VLAN |
| 3 Network | Does the address exist and is there a route? | `show ip interface brief`, `show ip route`, `ping`, `traceroute` | no IP configured, no route / gateway, ping dies at a specific hop |
| 4 Transport | Is the port reachable / permitted? | `telnet <ip> <port>`, `show access-lists` | connection refused, ACL counters not incrementing |
| 5 Session | Is the session alive and timed correctly? | `show ssh`, `show users` | no session listed, idle session stuck open |
| 6 Presentation | Is the right protocol/encryption in play? | `ip ssh version 2`, client-side SSH vs Telnet test | Telnet connects but SSH fails (or vice versa) — key/protocol mismatch |
| 7 Application | Is the service itself working? | `show ip dhcp binding`, `show ntp associations`, `show clock`, DNS/HTTP tests from the client | service misconfigured though the path beneath it is proven |

Discipline that makes the table work: never troubleshoot a higher layer while a lower one is failing. A DHCP failure with a `down/down` interface is a Layer 1 problem wearing a Layer 7 costume; a "DNS is broken" complaint that fails at `ping` is a Layer 3 problem. Fix the lowest broken layer, then re-run from the top of the table — exactly the order used in the Metasploit and aircrack-ng guides whenever a session or capture misbehaves (reachability first, tool last).

---

# Part 4 — Catch-Up Path: Where Every Existing Note Fits

---

You already own the pieces; this is the order to (re)walk them:

```
Step 1  Part 1 of this file
        Learn the three prompts, the navigation commands, and the three questions until
        reading a prompt is automatic. Everything else you do in IOS happens inside this ladder.

Step 2  Layers 1–3 of Part 2 (this file)
        In Packet Tracer: build two PCs, one switch, one router. Verify Layer 1 (up/up),
        Layer 2 (mac address-table, VLANs), Layer 3 (ip interface brief, ip route, ping).
        These three layers carry the heaviest exam weight.

Step 3  Layers 4–7 of Part 2 (this file)
        Add port-number filtering (extended ACLs), SSH sessions, and a server running
        DHCP/DNS/HTTP/NTP. Verify each with the section's commands, bottom-up.

Step 4  basic-device-security-day4.md
        Your first security sequence, now understood as commands inside (config)# and
        verified from #: `conf t` (at `R1#`), `hostname` / `enable password` / `service password-encryption` (at `R1(config)#`), `sh run` (at `R1#`), `do sh run` (from `R1(config)#`).

Step 5  advanced_basic_device_security.md
        The full hardening order: enable secret → AAA → SSH/vty → port security →
        snooping/DAI/STP guards → NTP/syslog. Its Part 9 logical order assumes this
        file's mode fluency and layer map.

Step 6  kali-logical-order/*.md and resources/network_security_engineer.md
        The attacker-and-defender view of the same layers: L2 attacks vs port security,
        L3/L4 scanning vs ACLs, L7 service exploitation vs hardening.

Step 7  exam.md and resources/osi-layer.md
        Final review: exam weights per layer (L2/L3 heaviest, subnetting 15–20%),
        the CLI-mode quiz questions, and the OSI coverage table.
```

Every note you own maps to exactly one row of that path — nothing is orphaned, and nothing in `more.md` was lost: its tables and walkthroughs live on in Part 1, upgraded with the reasoning and the layer mapping they previously lacked.

---

# Part 5 — Command Quick Reference

```
-- Mode ladder --
enable                       ! R1>  → R1# (typed at R1>)
disable                      ! R1#  → R1> (typed at R1#)
configure terminal / conf t  ! R1#  → R1(config)# (typed at R1#)
exit                         ! one level back (typed wherever you are)
end  /  Ctrl+Z               ! any depth → R1# (typed wherever you are)
do <show-command>            ! run an EXEC command from R1(config)# or any sub-mode
?                            ! mode-aware help; also completes arguments (any mode)
<Tab>                        ! complete a unique prefix (any mode)

-- Sub-mode entry (from R1(config)#) --
interface g0/0               ! → R1(config-if)#
interface g0/0.10            ! → R1(config-subif)#
line console 0 / line vty 0 4! → R1(config-line)#
router ospf 1                ! → R1(config-router)#
vlan 10                      ! → R1(config-vlan)#
ip dhcp pool LAN             ! → R1(dhcp-config)#
ip access-list extended NAME ! → R1(config-ext-nacl)#

-- Layer verification (bottom-up) --
R1# show interfaces                    ! L1
Switch# show interfaces status         ! L1 (switch)
Switch# show mac address-table         ! L2
Switch# show vlan brief                ! L2
Switch# show interfaces trunk          ! L2
Switch# show cdp neighbors             ! L2 discovery
R1# show ip interface brief            ! L3
R1# show ip route                      ! L3
R1# ping / R1> traceroute              ! L3 (ICMP); also valid at R1>
R1# show access-lists                  ! L3/L4
R1# telnet <ip> <port>                 ! L4 probe (run at R1#)
R1# show ssh / R1# show users          ! L5
R1(config)# ip ssh version 2           ! L6 → R1(config)#
R1(config-line)# transport input ssh   ! L6 → R1(config-line)#
R1# show ip dhcp binding               ! L7
R1# show ntp associations / R1# show clock  ! L7
```

---

## Golden Rules for This File

> **Read the prompt before typing the command.** The prompt states your authority; the mode determines which commands exist; every command needs its full arguments. Check all three — that is the whole mode lesson in one habit.

> **Learn the layers in the order data depends on them.** Bits before frames, frames before packets, packets before segments, segments before sessions and services — bottom-up study mirrors encapsulation itself, so each layer you learn sits on a layer you have already proven.

> **Troubleshoot in the same bottom-up order you studied.** `show interfaces` before `show mac address-table` before `show ip route` before service checks — never debug Layer 7 while Layer 1 is down.

> **One layer, one proof command.** Bind each layer to the single command that proves it alive (`up/up`, mac table, ip route, open port, live session, working service) and you can diagnose any topology with six commands.

> **Security climbs the same ladder.** Console password guards `>`, `enable secret` guards `#`, AAA and views decide how far anyone climbs — and port security, snooping, and ACLs are Layer 2, Layer 2, and Layer 3–4 controls respectively. Mode fluency plus the OSI map is the foundation `advanced_basic_device_security.md` builds on.
