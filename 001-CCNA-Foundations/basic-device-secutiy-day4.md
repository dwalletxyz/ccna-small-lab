# Basic Device Security — Day 4 (CLI mode levels annotated)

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

---

1. create one router to any model -> go to the cli and enable the previledge mod and go to the global configure with this command:
configure terminal

or using the short cut key conf t

(Both `configure terminal` and `conf t` are typed at `R1#` after reaching it with `enable` from `R1>`. They land you in `R1(config)#`.)

2. start to set the hostname command:
hostname R1

(Run at `R1(config)# hostname R1`)

3. add the previledge password to protect it by putting this command:
enable password CCNA and then exit it twice

(Run at `R1(config)# enable password CCNA` — this protects the move from `R1>` to `R1#`. Each `exit` climbs one level: the first `exit` returns from `R1(config)#` to `R1#`; the second returns from `R1#` to `R1>`.)

if enter password wrong for 3 times it will be bad secrets

4. view the password in the running config by running this command in the previledge mod
show running-config
or use the short command sh run

(Run at `R1# show running-config` or `R1# sh run`. From inside `R1(config)#` the equivalent is `do sh run`.)

5. set encryption to the password
using the command from the global config mod
conf t 
and run this command 
service password-encryption

(First type `R1# conf t` to reach `R1(config)#`, then `R1(config)# service password-encryption`.)
