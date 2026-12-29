1. what is the ip address for the laptoop?
172.16.0.252

2. what is the default gateway for the pc?
172.16.0.254

3. what is the subnet mask for the pc?
255.255.255.0

4. from the pc orr laptop, open a web browser and navigate to the cisco.srv open the link titled a small page. what is the message displayed on the page?
Hello world

5. which device connects to the writeless router wirelessly?
laptop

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

Here's the logic behind those rules.

## Why modes exist at all

An IOS device holds one running configuration that affects everything: interfaces, routing, who can log in, what the device is named. If every command worked everywhere, a typo could instantly change production behavior. So IOS splits command authority into levels, and the **prompt is the only reliable way to know your current authority level**. The prompt is a status display, not decoration.

## The three prompts, logically

**`R1>` — Basic (User EXEC) mode**
This is the "lobby" of the device. You got in (console, telnet, SSH), but you can only *look*: `show` a few things, `ping`, `traceroute`. You cannot change the device's behavior at all. Logically, the `>` symbol means "read-only access". The first exam-relevant habit: seeing `>` tells you immediately that any configuration command you type here will fail with `% Invalid input detected`.

**`R1#` — Administrative (Privileged EXEC) mode**
Reached with `enable` (typed at `R1>`). The `#` means "full exec authority": all `show` and `debug` commands, `copy`, `reload`, `erase`. This is still *not* a configuration mode — you can inspect everything and do destructive things like erasing the config, but you can't yet *edit* the running config line by line. Think of it as the master key to the exec side of the CLI.

**`R1(config)#` — Configuration mode**
Reached from `R1#` with `configure terminal` (typed at `R1#`). Notice the word sits in parentheses replacing the hostname context: the prompt is now telling you your commands *modify the device's config*, not just observe it. Two logical consequences:

1. Commands typed here go into the running-config immediately, line by line — there is no "save draft" step.
2. Configuration itself nests: `R1(config-if)#`, `R1(config-line)#`, `R1(config-router)#` are sub-modes. The prompt's suffix tells you *what object* your command will apply to (`interface fa0/1` → entered at `R1(config)#`, resulting in `R1(config-if)#`; `line vty 0 4` → entered at `R1(config)#`, resulting in `R1(config-line)#`; `router ospf 1` → entered at `R1(config)#`, resulting in `R1(config-router)#`). If you type `ip address <ip> <mask>` (a `R1(config-if)#` command) while the prompt says `(config)#` instead of `(config-if)#`, it fails — the command belongs to an interface object, and you're not "inside" one.

So the hierarchy is one-directional: `>` → `#` → `(config)#` → sub-modes. You move down with `enable` (from `R1>`), `configure terminal` (from `R1#`), `interface ...` (from `R1(config)#`); you move back up with `exit` (one level) or `end` / Ctrl+Z (all the way to `R1#`).

## Why the three questions work

They're a pre-flight checklist that maps exactly onto how IOS parses your input:

1. **What mode am I in?** — Read the prompt. This determines the *set* of valid commands. `% Invalid input detected` means the command doesn't exist in this mode; `% Incomplete command` means it does but you truncated it (question 3); `Ambiguous command` means your prefix matched several commands.
2. **Is this command valid in this mode?** — IOS has no global "do anything" syntax (aside from `do` for running `show` from config mode — e.g. `do show running-config` or `do show ip interface brief` typed at `R1(config)#`). If you want `interface fa0/1`, you must already be in `R1(config)#`. If you want `show ip interface brief`, you must be in `R1#` or `R1>` — or prefix it with `do` inside config mode. Checking validity *before* typing prevents you from configuring the right thing in the wrong place, which is the most common lab mistake.
3. **Does it require arguments?** — Commands are verb + object + parameters: `ip address <ip> <mask>` (a `R1(config-if)#` command) needs both, `interface` needs a name, `switchport port-security maximum` (a `R1(config-if)#` command) needs a number. Missing arguments produce `% Incomplete command` and the line is discarded — IOS never guesses.

## The security tie-in (your Day 4 notes)

The mode ladder is also the security model: passwords protect each rung (`line console 0` password, set at `R1(config-line)#`, guards entry to `R1>`; `enable secret`, set at `R1(config)#`, guards `R1>` → `R1#`), and later, privilege levels and AAA decide *which users may climb how far*. That's why the three-question habit is worth internalizing early — mode awareness is the foundation the advanced security topics are built on.

One-sentence version: **the prompt tells you your authority, the mode determines which commands exist, and every command needs its full arguments — check all three before pressing Enter.**
