# Basic Device Security — Day 4 (expanded)

> **Series:** Cisco Packet Tracer Lab Series — Day 4 of the sequential study path
>
> **Prerequisite:** `ios-cli-modes-and-osi-logical-order.md` — the mode ladder, three-question
> checklist, and OSI layer map that every command in this file lives inside.
>
> **Continuation:** `advanced_basic_device_security.md` — privilege levels, AAA, parser views,
> SSH hardening, port security, DHCP snooping/DAI, STP guards, NTP/syslog, and the full
> 11-step hardening checklist. Everything in this file is the assumed baseline there.

---

## Recommend these rules

- `R1>` = Basic mode (User EXEC)
- `R1#` = Administrative mode (Privileged EXEC)
- `R1(config)#` = Configuration mode (Global Config)

One important CCNA lesson:

Before typing a command, always ask yourself:

1. What mode am I currently in?
2. Is this command valid in that mode?
3. Does the command require additional arguments?

---

## Overview — What Device Security Means at Day 4

A freshly added router or switch in Packet Tracer has no hostname, no passwords, and allows
anyone who reaches a console or vty port to reach full Privileged EXEC. Device security means
closing those doors in a logical order: identity first, then each access path, then verification,
then persistence.

Day 4 sits at a specific point in the series. By this session you can navigate the CLI mode
ladder (covered in `ios-cli-modes-and-osi-logical-order.md`), which is the prerequisite for
every command below — `service password-encryption` only makes sense if you already know that
the running config is what `show running-config` displays, and `show running-config` only runs
at `R1#`. Day 4 delivers the five-move baseline sequence that `advanced_basic_device_security.md`
names as its starting point and builds everything above it on.

**Scope of this file (Day 4 / basic level):**
- Setting a hostname for device identity
- Protecting Privileged EXEC: `enable password` vs `enable secret`
- Console line password
- VTY (remote access) line passwords and switching from Telnet to SSH
- Local user accounts (`username ... secret`) and `login local`
- MOTD and login banners
- SSH setup (generating RSA keys, enforcing SSHv2)
- Disabling Telnet on vty lines
- `service password-encryption` and its limitations
- Shutting down unused interfaces
- Verifying and saving the configuration

**Out of scope here — covered in `advanced_basic_device_security.md`:**
Privilege levels 2–14, AAA (`aaa new-model`), parser views, SSH hardening with vty
access-class ACLs, sticky-MAC port security, DHCP snooping, DAI, STP guards, NTP
authentication, and syslog.

---

## Where Day 4 Sits in the Study Path

```
ios-cli-modes-and-osi-logical-order.md   → mode ladder, OSI layers, troubleshooting order
  ↓
basic-device-security-day4.md   ← YOU ARE HERE
  ↓
advanced_basic_device_security.md        → full hardening guide (builds on this file)
  ↓
resources/network_security_engineer.md  → defense-in-depth model
kali-logical-order/*.md                 → attacker perspective on these same controls
```

---

## Part 1 — Hostname: Identity Before Anything Else

### Purpose and rationale

The hostname is the name that appears in every CLI prompt (`R1>`, `R1#`, `R1(config)#`). It
serves two purposes beyond aesthetics: it distinguishes devices from one another in multi-device
labs, and — critically — it is a hard prerequisite for RSA key generation (Part 7). The key
pair IOS generates for SSH is named `hostname.domain`; without a hostname set, `crypto key
generate rsa` will refuse to run or produce a meaningless default. Set it first, before any
other command.

### Command reference

```
R1> enable
R1# configure terminal
R1(config)# hostname R1          ! renames the device; prompt changes immediately to R1(config)#
```

> **Mode:** `R1(config)#` — Global Configuration. `hostname` is a global config command.
> No arguments beyond the name are required.

### Verification

```
R1# show running-config | include hostname
hostname R1
```

After entering the command the prompt itself changes — that is the live confirmation.

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Typing `hostname` at `R1>` | `% Invalid input detected` | Enter `enable` first, then `configure terminal` |
| Hostname with a space | IOS rejects — spaces are not allowed in hostnames | Use hyphens: `hostname Branch-R1` |
| Forgetting to set hostname before SSH | `crypto key generate rsa` creates a key with a default name or refuses | Set hostname and `ip domain-name` before generating keys |

### Packet Tracer note

Packet Tracer applies the hostname change immediately and correctly. The behavior matches real IOS.

---

## Part 2 — Enable Password vs Enable Secret

### Purpose and rationale

The `enable` command moves a user from User EXEC (`R1>`) to Privileged EXEC (`R1#`). Without a
password on this transition, anyone who reaches a console cable or an unsecured vty line gains
full administrative access immediately.

`enable password` and `enable secret` both protect that transition, but they differ critically
in how they store the credential:

| | `enable password` | `enable secret` |
|---|---|---|
| Storage in running-config | **Clear text** until `service password-encryption` runs | **MD5 hash** (`$1$...`) — always |
| Reversibility | Type 7 XOR mask — trivially decoded with public tools | Hash is not reversible |
| When both are configured | Secret wins; password is ignored | — |
| CCNA exam recommendation | Use `enable secret`; the advanced doc drops `enable password` entirely | — |

For Day 4, you will use `enable password` because it is what the lab introduced and because
seeing the clear-text output in `show running-config` is the lesson — it motivates both
`service password-encryption` (Part 6) and the upgrade to `enable secret` covered in
`advanced_basic_device_security.md` Part 1D.

### Command reference

```
R1(config)# enable password CCNA    ! sets a clear-text password on the > → # transition
                                    ! CCNA is the password; passwords are case-sensitive
```

```
R1(config)# enable secret Cl@ss!    ! hashed alternative — use this in production
                                    ! if both are set, secret wins; password is ignored
```

> **Mode:** `R1(config)#` — Global Configuration.
> The word `CCNA` (or any string after `enable password`) is the password itself.

### Verification

```
R1# show running-config | include enable
enable password CCNA          ← clear text: this is what motivates Part 6
! or, with enable secret:
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqb/xK251.    ← hashed, not readable
```

### Expected IOS behavior when the wrong password is entered

After three consecutive wrong `enable` password attempts, IOS responds:

```
% Bad secrets
```

This is the "bad secrets" message noted in the original lab. It is not an account lockout — the
user is returned to User EXEC and may try again. Account-lockout policies belong to the AAA
content in `advanced_basic_device_security.md` Part 2.

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| `enable password` typed at `R1>` | `% Invalid input detected` | Must be in `R1(config)#` |
| Forgetting the password string | `% Incomplete command` | Provide the password argument |
| Leaving both `enable password` and `enable secret` configured | Harmless but confusing; password is dead weight on the config | `no enable password` to remove it |

### Packet Tracer note

Packet Tracer enforces the enable password correctly and displays the `% Bad secrets` message after three failures. `enable secret` hashing behavior also matches real IOS in PT.

---

## Part 3 — Console Line Password

### Purpose and rationale

The console line (`line console 0`) is the physical port on the device — the cable you plug into
the router's `CON` socket. Without a console password, the first character typed after a
physical connection immediately lands at `R1>` with no authentication at all. Securing the
console is securing the physical entry point; it is typically the first line you harden because
it is the recovery path you will use if something goes wrong with remote access.

### Command reference

```
R1(config)# line console 0          ! enter line configuration for the console
R1(config-line)# password Cons0le   ! set the password users must enter on this line
R1(config-line)# login              ! REQUIRED: tells IOS to actually prompt for the password
                                    ! without 'login', the password line is configured but never asked
R1(config-line)# exec-timeout 5 0   ! disconnect an idle console session after 5 minutes, 0 seconds
R1(config-line)# logging synchronous ! prevent system log messages from splitting your typed commands
R1(config-line)# exit               ! return to R1(config)#
```

> **Mode:** `R1(config-line)#` — entered with `line console 0` from Global Config.
> `login` has no arguments; `password` takes the password string.

### Verification

```
R1# show running-config | section line console
line console 0
 password Cons0le
 login
 exec-timeout 5 0
 logging synchronous
```

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Configuring `password` without `login` | Console accepts any input with no prompt — the password does nothing | Add `login` to the console line |
| `exec-timeout 0 0` | Session never times out — a physical attacker who walks away leaves a live session | Use a reasonable timeout: `exec-timeout 5 0` |
| Typing `line console 0` from `R1>` | `% Invalid input detected` | Must be in `R1(config)#` first |

### Packet Tracer note

Console password and `login` behavior work correctly in Packet Tracer. `logging synchronous` is
accepted but has limited effect in PT's terminal emulator; on real IOS it prevents log messages
from inserting mid-command.

---

## Part 4 — VTY Line Passwords (Telnet/SSH Remote Access)

### Purpose and rationale

VTY (Virtual Terminal) lines are the remote-access entry points — the lines used by Telnet and
SSH sessions. `line vty 0 4` covers lines 0 through 4, meaning up to 5 simultaneous remote
sessions. Without a vty password (and `login`), Telnet or SSH connections are either refused or
accepted with no authentication, depending on the IOS version.

The security goal at Day 4 level is to require a password on remote access. Switching from
Telnet to SSH (Part 7) and from a shared vty password to individual user accounts (Part 5) are
the natural next moves, but the vty password is the minimum baseline.

### Command reference

```
R1(config)# line vty 0 4             ! enter line config for vty lines 0–4
R1(config-line)# password VtyP@ss    ! shared vty password
R1(config-line)# login               ! prompt for the password on each session
R1(config-line)# exec-timeout 5 0    ! kill idle sessions after 5 min
R1(config-line)# exit
```

### Telnet vs SSH comparison table

| Attribute | Telnet | SSH |
|---|---|---|
| TCP port | 23 | 22 |
| Traffic encryption | None — credentials and all data in clear text | Encrypted (SSL/TLS-layer equivalent) |
| Visible to a network sniffer | Yes — including the password | No — ciphertext only |
| Protocol | Old (RFC 854, 1983) | Modern (SSHv2 — RFC 4251–4254) |
| Use in production | Never | Only acceptable remote management protocol |
| IOS command to allow only SSH | — | `transport input ssh` (Part 7) |

### Console vs VTY vs AUX comparison table

| Line | Physical or virtual | Typical use | CCNA notes |
|---|---|---|---|
| `line console 0` | Physical (CON port) | Local lab access; recovery path | Secure first; `login` required |
| `line vty 0 4` | Virtual (Telnet/SSH) | Remote management | Use `login local` + SSH; disable Telnet |
| `line aux 0` | Physical (AUX port, modem dial-in) | Legacy out-of-band access | Disable with `no exec` if unused |

### Verification

```
R1# show running-config | section line vty
line vty 0 4
 password VtyP@ss
 login
 exec-timeout 5 0
```

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Configuring the vty password without `login` | Remote sessions connect with no password prompt | Add `login` |
| Only configuring `line vty 0` and not `0 4` | Additional vty lines 1–4 remain unprotected | Always configure the full range `0 4` |
| Leaving Telnet enabled after adding SSH | Telnet still accessible on port 23 | Add `transport input ssh` to vty lines (Part 7) |

### Packet Tracer note

Telnet and SSH over vty lines both work in Packet Tracer. `transport input ssh` is enforced
correctly — Telnet attempts on that line are refused.

---

## Part 5 — Local User Accounts and `login local`

### Purpose and rationale

A shared vty line password authenticates *the connection*, not *the person*. If five
administrators all use the same vty password, there is no way to identify which one made a
configuration change. Local user accounts (`username ... secret`) give each person their own
credential and assign a privilege level to it, enabling per-user identity in logs.

`login local` replaces `login` on a line and tells IOS to authenticate against the local
username database instead of the line password. Once `login local` is in place, the line
password on that line is ignored.

### Command reference

```
R1(config)# username admin secret Str0ngP@ss   ! create a local user, privilege defaults to 1
R1(config)# username admin privilege 15 secret Str0ngP@ss  ! with explicit privilege 15 (full admin)

R1(config)# line vty 0 4
R1(config-line)# login local                   ! authenticate against the local user database
R1(config-line)# transport input ssh           ! SSH-only (see Part 7 for key generation)
R1(config-line)# exec-timeout 5 0
R1(config-line)# exit
```

> **`username ... password` vs `username ... secret`:**
> Always use `secret` — it stores an MD5 hash. `password` stores clear text (or Type 7 with
> `service password-encryption`). This matches the same reasoning as `enable secret` over
> `enable password`.

### Verification

```
R1# show running-config | include username
username admin privilege 15 secret 5 $1$...

R1# show users          ! see who is currently logged in through which line
```

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Typing `login local` before creating any `username` | SSH/Telnet sessions get "Login invalid" with no way in | Always create at least one username before `login local` |
| Using `username ... password` instead of `secret` | Credential stored in weak/reversible form | Reissue with `username admin secret <pass>` and `no username admin password` |
| Setting privilege level incorrectly | User can connect but cannot `enable` or run config commands | Set `privilege 15` for full administrative users |

### Packet Tracer note

`username ... secret` and `login local` work correctly in Packet Tracer. If you use `aaa new-model` (covered in `advanced_basic_device_security.md`), the behavior changes — that is out of scope here.

---

## Part 6 — MOTD and Login Banners

### Purpose and rationale

Banners serve a legal purpose as well as a practical one. A Message-of-the-Day (MOTD) banner
displayed before login is the standard "authorized users only" notice that courts require before
unauthorized-access prosecution is possible in many jurisdictions. A login banner displayed
after the username/password prompt but before the session opens gives a second layer of notice.
Never use a banner that says "Welcome" — that phrasing has been argued in court to imply
consent.

### Banner types

| Banner type | When displayed | IOS command |
|---|---|---|
| MOTD | Before the login prompt — first thing every user sees | `banner motd #...#` |
| Login | After MOTD, before login prompt appears | `banner login #...#` |
| EXEC | After successful login, before the command prompt | `banner exec #...#` |

### Command reference

```
R1(config)# banner motd #
Authorized access only. Unauthorized access is prohibited
and subject to prosecution. Disconnect now if you are not
an authorized user.
#
```

> The `#` character is the delimiter — it marks where the banner text begins and ends. Any
> character not found in your banner text may be used as the delimiter. The banner runs until
> IOS sees the delimiter character on a line by itself.

```
R1(config)# banner login #
This system is monitored. All sessions are logged.
#
```

### Verification

```
R1# show running-config | section banner
banner motd ^C
Authorized access only. Unauthorized access is prohibited
and subject to prosecution. Disconnect now if you are not
an authorized user.
^C
```

> `show running-config` replaces your chosen delimiter with `^C` in its output — this is
> normal. The banner is stored and displayed correctly regardless.

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Using `#` as delimiter in a banner that also contains `#` in the text | IOS treats the first `#` in the body as the closing delimiter; truncates the banner | Choose a delimiter character not in the text, e.g. `%` or `@` |
| "Welcome" wording in the banner | Legal risk in unauthorized-access cases | Use "Authorized access only" language |
| Banner wider than 80 columns | Displays wrapped on narrow terminals | Keep lines to 79 characters or fewer |

### Packet Tracer note

MOTD banners display correctly in Packet Tracer console and vty sessions. Login and EXEC banners may not display in all PT versions — test with an actual console/SSH session in your topology.

---

## Part 7 — SSH Setup: Keys, Version, and Disabling Telnet

### Purpose and rationale

Telnet sends every byte — including usernames, passwords, and all configuration commands — in
clear text across the wire. Any host on the same network with Wireshark can capture your
password in under ten seconds. SSH encrypts the entire session. Switching from Telnet to SSH is
the single highest-impact security change at Day 4 level.

The dependency order for SSH is strict:

```
1. hostname must be set          → key is named after the device
2. ip domain-name must be set    → key full name = hostname.domain
3. crypto key generate rsa       → creates the keypair SSH uses to encrypt sessions
4. ip ssh version 2              → enforce SSHv2 only (SSHv1 has known weaknesses)
5. username ... secret           → local account SSH can authenticate against (Part 5)
6. line vty: transport input ssh → remove Telnet from the listening set
7. line vty: login local         → authenticate SSH sessions against the user database
```

Skip step 1 or 2 and step 3 fails. Skip step 3 and step 4 has no key to enforce. Skip step 5
and step 7 has no database to authenticate against. This dependency chain is why the logical
order section (Part 10) exists.

### Command reference

**Step 1–2: set hostname and domain name**

```
R1(config)# hostname R1                      ! already done in Part 1
R1(config)# ip domain-name lab.local         ! the domain half of the RSA key name
```

**Step 3: generate RSA keys**

```
R1(config)# crypto key generate rsa modulus 2048
The name for the keys will be: R1.lab.local
% Generating 2048 bit RSA keys, keys will be non-exportable...
[OK] (elapsed time was 3 seconds)
```

> `modulus 2048` specifies a 2048-bit key. CCNA labs often use 1024 for speed, but 2048 is the
> recommended minimum for any real device. Smaller moduli generate faster in PT.

**Step 4: enforce SSHv2**

```
R1(config)# ip ssh version 2
```

> SSHv2 is a separate, more secure protocol from SSHv1. Without this command, IOS may negotiate
> down to SSHv1 when a client requests it.

**Step 5–7: vty lines (builds on Part 4 and Part 5)**

```
R1(config)# line vty 0 4
R1(config-line)# transport input ssh          ! Telnet off; only SSH sessions allowed
R1(config-line)# login local                  ! authenticate against local user database
R1(config-line)# exec-timeout 5 0             ! kill idle sessions
R1(config-line)# exit
```

### Verification

```
R1# show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3

R1# show ssh
%No SSHv2 server connections running.           ! no active sessions — that is fine
```

```
R1# show running-config | section line vty
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh
```

```
! From a connected PC in Packet Tracer: attempt Telnet — should be refused
PC> telnet 192.168.1.1
% Connection refused by remote host   ← correct behavior with 'transport input ssh'
```

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| `crypto key generate rsa` before `ip domain-name` | `% Please define a domain-name first` | Set `ip domain-name` before the key command |
| `ip ssh version 2` before the key is generated | Accepted but no functional SSH until a key exists | Generate the key, then set the version |
| Typing `transport input ssh` before creating a username | SSH negotiates but authentication always fails | Create a `username ... secret` and use `login local` |
| Small modulus (512 bits) | SSH client may refuse: "no matching key exchange method" | Use at least `modulus 1024`; prefer `2048` |

### Packet Tracer note

Packet Tracer supports `crypto key generate rsa`, `ip ssh version 2`, and `transport input ssh`
for routers and multilayer switches. SSH from a PC or Laptop in PT requires the PC's terminal
to be configured as an SSH client. Standard PT switches (layer 2) do not support RSA key
generation unless they are multilayer switches.

---

## Part 8 — `service password-encryption` and Its Limitations

### Purpose and rationale

After running `show running-config`, clear-text passwords like the console and vty line
passwords are visible to anyone who can read the config. `service password-encryption` applies
a reversible encoding (called Type 7, based on a simple XOR cipher) to those passwords so they
do not appear in clear text in the config file or on the screen.

**The limitation you must understand:** Type 7 encoding is not encryption in any meaningful
security sense. The algorithm is public and there are online tools and Cisco IOS itself that can
decode a Type 7 string in under a second. It protects against casual shoulder-surfing — not
against anyone who obtains a copy of the config.

This matters because Day 4 teaches it as "set encryption." It is better described as "hide the
plaintext passwords from casual viewing." `enable secret` and `username ... secret` store proper
hashed credentials and are not affected by `service password-encryption` — they are already
protected.

### Command reference

```
R1(config)# service password-encryption    ! apply Type 7 encoding to clear-text passwords in config
```

> This command applies retroactively to all existing clear-text passwords in the config and to
> any that are added afterward.

### What it does and does not change

| Password type | Before `service password-encryption` | After `service password-encryption` |
|---|---|---|
| `enable password CCNA` | `enable password CCNA` | `enable password 7 0822455D0A16` |
| Console / vty `password` | `password Cons0le` | `password 7 1511021F0725` |
| `enable secret` | `enable secret 5 $1$mERr$...` (already hashed) | No change — already protected |
| `username ... secret` | `username admin secret 5 $1$...` (already hashed) | No change — already protected |

### Verification

```
R1# show running-config | include password
enable password 7 0822455D0A16     ← Type 7 — looks encoded but is reversible
 password 7 1511021F0725           ← vty or console line password, encoded
```

```
R1# show running-config | include secret
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqb/xK251.    ← proper hash; unaffected
```

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Treating Type 7 as real encryption and not upgrading to `enable secret` | Config confidentiality relies on a reversible cipher | Upgrade to `enable secret` and `username ... secret` |
| Forgetting to run `service password-encryption` | Passwords visible in clear text in `show run` and config backups | Run it after all passwords are set |
| Thinking it protects against SSH/Telnet sniffing | Has no effect on traffic — it only masks the config file | Use SSH (Part 7) for session security |

### Packet Tracer note

`service password-encryption` and the resulting Type 7 output behave identically in Packet Tracer and real IOS.

---

## Part 9 — Shutting Down Unused Interfaces

### Purpose and rationale

Every interface left in the `up/up` state is a potential entry point: a physical port that
nobody is using can be patched to by an unauthorized person, joining them to the network
silently. Shutting unused interfaces removes that exposure with one command and costs nothing in
functionality for ports that are genuinely idle.

For port security, DHCP snooping, and other Layer 2 controls, the access/trunk role of an
interface and its administrative state matter — that is covered in `advanced_basic_device_security.md`
Part 5 and Part 8.

### Command reference

```
R1(config)# interface gigabitEthernet 0/1    ! enter interface configuration
R1(config-if)# shutdown                      ! administratively disable the interface
R1(config-if)# description UNUSED           ! document that it is intentionally down
R1(config-if)# exit
```

**Shutting a range of switch ports simultaneously:**

```
Switch(config)# interface range fa0/5 - 24  ! apply the same commands to ports 5–24
Switch(config-if-range)# shutdown
Switch(config-if-range)# description UNUSED
Switch(config-if-range)# exit
```

### Verification

```
R1# show ip interface brief
Interface           IP-Address  OK? Method Status              Protocol
GigabitEthernet0/0  192.168.1.1 YES manual up                  up
GigabitEthernet0/1  unassigned  YES unset  administratively down down
```

An `administratively down` status confirms the shutdown was applied. The state `down / down`
without "administratively" means the interface is physically disconnected, not explicitly shut —
know the difference.

### Common mistakes

| Mistake | Error / symptom | Fix |
|---|---|---|
| Shutting the interface you are using | Loses connectivity immediately | Confirm the correct interface name before `shutdown` |
| Confusing `down/down` with `administratively down` | Misdiagnosis in troubleshooting | Read `show interfaces` carefully: "administratively down" = `shutdown` applied |

### Packet Tracer note

`shutdown` and `no shutdown` on interfaces work correctly in Packet Tracer. `show ip interface brief` shows the `administratively down` state correctly.

---

## Part 10 — Logical Order: Securing a Fresh Device from Console to Saved Config

The sequence below is in dependency order. Each step sits where it does for a specific reason —
typically because a later command either fails or silently loses its security value if an
earlier step was skipped. Follow it top-to-bottom on any new router or switch.

---

### Step 0 — Set identity first

```
R1> enable
R1# configure terminal
R1(config)# hostname R1                ! renames the device; required for RSA key naming
R1(config)# ip domain-name lab.local   ! required for RSA key naming
```

**Why first:** hostname and domain name are prerequisites for `crypto key generate rsa` in
Step 4. Setting them here means you never need to come back; without them, SSH setup will fail
at Step 4 with an IOS error.

---

### Step 1 — Secure the console line before anything remote

```
R1(config)# line console 0
R1(config-line)# password Cons0le!
R1(config-line)# login
R1(config-line)# exec-timeout 5 0
R1(config-line)# logging synchronous
R1(config-line)# exit
```

**Why before remote access:** the console is the access path you are currently using and the
only recovery path if something goes wrong later (a misconfigured AAA line, a lost vty
password). Secure it first so it remains a reliable way back in.

---

### Step 2 — Configure the MOTD banner

```
R1(config)# banner motd #
Authorized access only. Unauthorized access is prohibited.
Disconnect if you are not an authorized user.
#
```

**Why here:** the banner must exist before any user reaches a login prompt. Place it before the
vty lines are configured so it is in place when remote access opens.

---

### Step 3 — Protect Privileged EXEC

```
R1(config)# enable password CCNA      ! Day 4 baseline — protects the > → # transition
! or, more securely:
R1(config)# enable secret Cl@ss!      ! hashed; replaces enable password
```

**Why before local users:** the enable secret/password protects the administrative gate
independently of which user is logged in. It must exist before any session can be used to
configure the device further.

---

### Step 4 — Build the local user database and generate SSH keys

```
R1(config)# username admin privilege 15 secret Str0ngP@ss   ! hashed local account

R1(config)# crypto key generate rsa modulus 2048             ! requires Step 0: hostname + domain
R1(config)# ip ssh version 2                                  ! enforce SSHv2
```

**Why users before keys and vty lines:** `login local` on the vty lines (Step 5) needs the
user database to exist before it is applied. Generating keys without users already defined
means the vty will accept SSH sessions that then fail authentication — a confusing state.

**Why keys before vty SSH config:** `transport input ssh` on vty lines with no RSA keys
configured will refuse all sessions including yours. Generate the keys first.

---

### Step 5 — Configure vty lines for SSH-only access

```
R1(config)# line vty 0 4
R1(config-line)# transport input ssh    ! Telnet disabled; SSH only
R1(config-line)# login local            ! authenticate against the local user database (Step 4)
R1(config-line)# exec-timeout 5 0       ! kill idle sessions
R1(config-line)# exit
```

**Why SSH-only now:** once the keys are generated and users exist, there is no reason to leave
Telnet enabled. `transport input ssh` is the highest-value single command on the vty lines.

---

### Step 6 — Apply `service password-encryption`

```
R1(config)# service password-encryption   ! Type 7 encoding for remaining clear-text passwords
```

**Why after all passwords are configured:** `service password-encryption` encodes passwords
retroactively and going forward. Apply it after all line passwords are set so a single command
covers all of them. Know its limitation (Type 7 is reversible) — the real protection is
`enable secret` and `username ... secret`, both already in place.

---

### Step 7 — Shut down unused interfaces

```
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# shutdown
R1(config-if)# description UNUSED
R1(config-if)# exit

! On a switch — shut a range:
Switch(config)# interface range fa0/5 - 24
Switch(config-if-range)# shutdown
Switch(config-if-range)# description UNUSED
Switch(config-if-range)# exit
```

**Why late:** interface shutdowns are safe at any point but are pure attack-surface reduction.
Do them after the device is otherwise correctly configured so you are not accidentally shutting
the interface you are actively using.

---

### Step 8 — Verify the entire configuration

```
R1# show running-config               ! full config — confirm all steps above are present
R1# show ip ssh                       ! SSH version and status
R1# show ssh                          ! active SSH sessions
R1# show ip interface brief           ! interface states; confirm unused ports are 'administratively down'

! From inside global config, use the do prefix:
R1(config)# do show running-config
R1(config)# do show ip interface brief
```

**Why verify before saving:** saving a misconfigured device makes the wrong configuration the
boot state. Verify every section of `show running-config` against the steps above before the
final save.

---

### Step 9 — Save the configuration

```
R1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```

**Why last and once:** saving mid-way through the sequence creates a half-configured device that
reboots into a broken or partially secured state. One save, at the verified end, is the correct
discipline. This is the step that makes all the work above survive a reload.

---

## Part 11 — Day 4 Command Quick Reference

| Command | Mode | Purpose |
|---|---|---|
| `hostname R1` | `R1(config)#` | Set device identity |
| `ip domain-name lab.local` | `R1(config)#` | Required for RSA key generation |
| `enable password CCNA` | `R1(config)#` | Protect the `>` → `#` transition (clear-text) |
| `enable secret Cl@ss!` | `R1(config)#` | Same protection, hashed — preferred |
| `no enable password` | `R1(config)#` | Remove the weak password once secret is set |
| `line console 0` | `R1(config)#` | Enter console line configuration |
| `password <pass>` | `R1(config-line)#` | Set the line password |
| `login` | `R1(config-line)#` | Activate password prompting on the line |
| `exec-timeout 5 0` | `R1(config-line)#` | Disconnect idle sessions after 5 min |
| `logging synchronous` | `R1(config-line)#` | Prevent log output from disrupting input |
| `line vty 0 4` | `R1(config)#` | Enter vty (remote access) line configuration |
| `transport input ssh` | `R1(config-line)#` | Allow only SSH; disable Telnet |
| `transport input telnet ssh` | `R1(config-line)#` | Allow both (not recommended) |
| `transport input none` | `R1(config-line)#` | Block all remote access |
| `login local` | `R1(config-line)#` | Authenticate against the local user database |
| `username admin privilege 15 secret <pass>` | `R1(config)#` | Create a local user account |
| `banner motd #...#` | `R1(config)#` | Display text before the login prompt |
| `banner login #...#` | `R1(config)#` | Display text at the login prompt |
| `crypto key generate rsa modulus 2048` | `R1(config)#` | Generate RSA keypair for SSH |
| `ip ssh version 2` | `R1(config)#` | Enforce SSHv2 only |
| `service password-encryption` | `R1(config)#` | Apply Type 7 encoding to clear-text passwords |
| `interface g0/1` | `R1(config)#` | Enter interface configuration |
| `shutdown` | `R1(config-if)#` | Administratively disable an interface |
| `no shutdown` | `R1(config-if)#` | Re-enable a shut interface |
| `description UNUSED` | `R1(config-if)#` | Document the interface's purpose |
| `show running-config` | `R1#` | Display the full current configuration |
| `show ip ssh` | `R1#` | SSH version and configuration summary |
| `show ssh` | `R1#` | Currently active SSH sessions |
| `show ip interface brief` | `R1#` | Interface state and IP address summary |
| `show users` | `R1#` | Currently logged-in users per line |
| `copy running-config startup-config` | `R1#` | Save configuration to NVRAM |
| `do show running-config` | `R1(config)#` | Run an EXEC command from config mode |

---

## Golden Rules for Day 4

> **Hostname and domain name before crypto keys.** `crypto key generate rsa` needs both to
> name the keypair. Miss either one and SSH setup fails at the key generation step.

> **User accounts before `login local`.** `login local` on a line with no users in the
> database locks you out of that line immediately. Create the account first, then flip the line.

> **Keys before `transport input ssh`.** Applying SSH-only on the vty lines before RSA keys
> exist refuses all sessions, including yours.

> **`login` is not optional on a line.** Setting a `password` without `login` does nothing —
> IOS will not prompt for it. Both are required.

> **`enable secret` beats `enable password`.** The secret stores an MD5 hash; the password
> stores Type 7 or clear text. If only one, use `enable secret`. If both are set, `enable password`
> is dead weight — remove it with `no enable password`.

> **`service password-encryption` is cosmetic protection, not encryption.** Type 7 is a
> public, reversible cipher. Use it, but do not rely on it for config confidentiality.

> **Verify before you save.** `show running-config` shows the whole device state. Read it
> against this logical order before `copy running-config startup-config`.

> **Save once, at the end.** An early save turns a half-configured device into its boot state.
> One final save after verification is the correct pattern.
