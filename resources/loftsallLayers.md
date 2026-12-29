# Logical Order for Troubleshooting — All 7 OSI Layers (Complete Guide)

When something doesn't work on a network, you always troubleshoot **bottom-up** — starting at the physical layer and working your way up. Never skip a layer. A problem at Layer 1 will look like a problem at Layer 3 if you jump ahead.

---

## OSI Layer Map (Quick Reference)

| Layer | Name | What it handles | Example protocols/tools |
|---|---|---|---|
| 7 | Application | User-facing services | HTTP, FTP, DNS, DHCP, Telnet, SSH |
| 6 | Presentation | Data format, encryption, compression | SSL/TLS, JPEG, ASCII, encryption |
| 5 | Session | Opening, maintaining, closing sessions | NetBIOS, RPC, SQL sessions |
| 4 | Transport | End-to-end delivery, ports, reliability | TCP, UDP |
| 3 | Network | IP addressing and routing | IP, ICMP, routing protocols |
| 2 | Data Link | Frames, MAC addresses, VLANs | Ethernet, ARP, 802.1Q |
| 1 | Physical | Cables, signals, hardware | Copper, fiber, Wi-Fi, hubs |

---

## Step 1 — Layer 1: Physical (Is anything even connected?)

**The question:** Is there a physical link? Are the cables plugged in? Is the interface powered on?

**What to check:**
- In Packet Tracer: look at the connections between devices. A **green dot** = link is up. A **red dot** = no link (cable missing, wrong cable type, or interface is shut down).
- On a real device or in Packet Tracer CLI:

```
Router# show ip interface brief
```

Look at the **Status** and **Protocol** columns:

| Status | Protocol | Meaning |
|---|---|---|
| up | up | ✅ Interface is fully working |
| up | down | Layer 1 OK, Layer 2 problem (encapsulation mismatch) |
| down | down | ❌ No physical link — cable issue or other end is off |
| administratively down | down | ❌ Interface was manually shut down with `shutdown` command |

**Common causes:**
- Wrong cable type (use a crossover cable between two PCs, straight-through between PC and switch)
- Cable not fully inserted
- Interface left in `shutdown` state (default on routers in Packet Tracer)
- NIC or port hardware failure

**How to fix:**
```
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
```

**Do not move to Step 2 until Status and Protocol are both `up/up`.**

---

## Step 2 — Layer 2: Data Link (Are devices talking on the same segment?)

**The question:** Can devices communicate at the frame level? Are they on the same VLAN? Is the ARP table populated?

Layer 2 is responsible for delivering frames between devices on the **same network segment** using MAC addresses.

**What to check:**

Check the ARP table — if a device knows the MAC address of its neighbor, Layer 2 is working:
```
Router# show arp
```

On a PC in Packet Tracer:
```
arp -a
```

Check VLAN assignments on a switch:
```
Switch# show vlan brief
Switch# show interfaces trunk
Switch# show mac address-table
```

**What to look for:**
- Both devices must be in the **same VLAN** to communicate directly without a router.
- If the ARP table is empty after a ping attempt, Layer 2 is broken.
- Trunk ports between switches must be carrying the correct VLANs.
- The MAC address table on the switch should show which port each MAC address belongs to.

**How to fix a VLAN mismatch:**
```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

**How to verify a trunk port is passing the right VLANs:**
```
Switch# show interfaces trunk
```
Check that your VLAN appears under "VLANs allowed and active in management domain."

---

## Step 3 — Layer 3: Network (Does the device have correct IP settings?)

**The question:** Is the IP address, subnet mask, and default gateway configured correctly?

Layer 3 handles logical addressing (IP) and routing between different networks.

**What to check:**

On a Packet Tracer PC:
```
ipconfig
ipconfig /all
```

On a Linux machine:
```
ip addr show
```

On a Cisco router interface:
```
Router# show ip interface brief
Router# show running-config
```

**What to look for:**
- IP address is in the correct subnet for that network segment.
- Subnet mask matches all other devices on the same segment.
- Default gateway points to the **router interface** on that same subnet — not to another PC, not to a different subnet.

**Example of a correct setup:**
```
PC IP:           192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1   ← must be the router's interface IP on this subnet
```

**Common mistakes:**
- Gateway set to `0.0.0.0` (not configured)
- Gateway set to a different subnet (e.g., `10.0.0.1` when PC is on `192.168.1.x`)
- Two PCs on the same switch but different subnets — they won't communicate without a router
- Subnet mask too narrow (e.g., `/30` when you need `/24`) — devices appear to be on different networks

**Do not move to Step 4 until IP, mask, and gateway are all verified correct.**

---

## Step 4 — Layer 3 Continued: Routing (Can packets reach the destination network?)

**The question:** Does the router know how to forward packets to the destination network?

Even if IP settings are correct on end devices, the routers in between must have routes to every network.

**What to check:**
```
Router# show ip route
```

**What to look for:**
- There must be a route entry for every destination network.
- Route codes: `C` = directly connected, `S` = static, `R` = RIP, `O` = OSPF, `D` = EIGRP, `*` = candidate default route.
- If there's no matching route, the router drops the packet and may send back "Destination host unreachable."

**How to add a static route:**
```
Router(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.2
```
This says: "To reach network 192.168.2.0/24, forward packets to next-hop 192.168.1.2."

**Default route (for all traffic with no specific match — internet):**
```
Router(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**Check routing works both ways** — the return path must also exist. A ping sends a packet *and* expects a reply. If the destination has no route back to the source, the ping will fail even though the outbound path works.

---

## Step 5 — Reachability: Can you actually ping? (ICMP Test)

**The question:** Now that physical, data link, IP, and routing are confirmed — does traffic actually flow end to end?

ICMP ping is your most basic connectivity test. Run these in order — each one tests one more layer of the network.

**Test order from a PC:**

1. **Ping loopback** (confirms your own network stack is functioning):
   ```
   ping 127.0.0.1
   ```

2. **Ping your own IP** (confirms your NIC and interface are up):
   ```
   ping 192.168.1.10
   ```

3. **Ping your default gateway** (confirms Layer 1 + 2 + 3 are all working on your local segment):
   ```
   ping 192.168.1.1
   ```

4. **Ping a remote host by IP** (confirms routing between networks is working):
   ```
   ping 192.168.2.20
   ```

5. **Ping a domain name** (confirms DNS — save this for Step 9):
   ```
   ping google.com
   ```

**Reading ping output:**
- `!` = reply received ✅
- `.` = request timed out — no reply came back
- `U` = destination unreachable — a router explicitly said it has no route

**If step 3 (gateway ping) fails:** your problem is local — Layer 1, 2, or 3 on your segment.
**If step 3 works but step 4 fails:** your problem is routing — a router in the path is missing a route.

---

## Step 6 — Path: Where exactly does it break? (tracert / traceroute)

**The question:** Ping fails to the destination — but at which hop does it stop?

traceroute sends packets with increasing TTL values, forcing each router along the path to reveal itself.

**From a Packet Tracer PC:**
```
tracert 192.168.2.20
```

**From a Linux terminal or Cisco router:**
```
traceroute 192.168.2.20
```

**How to read the output:**
```
1   192.168.1.1    1ms     ← hop 1: your default gateway
2   10.0.0.2       2ms     ← hop 2: next router
3   *   *   *              ← hop 3: no response — problem is here or beyond
4   192.168.2.20   3ms     ← destination reached
```

- Each numbered line is one **router hop** along the path.
- `*` means that device did not respond — the breakdown is at or just after that hop.
- Go to the last responding router and run `show ip route` to see where its routing table ends.

---

## Step 7 — Layer 4: Transport (Are the right ports open and is TCP/UDP working?)

**The question:** IP connectivity works (ping succeeds) but a specific application or service still can't connect?

Layer 4 handles **port numbers** and delivery reliability. TCP is connection-oriented (requires a handshake). UDP is connectionless (fire and forget). If the wrong port is blocked or a service isn't listening, the application fails even though the network is fine.

**What to check:**

Test if a specific TCP port is reachable (Telnet is a port tester, not just a remote access tool):
```
telnet 192.168.1.10 80      ← tests if port 80 (HTTP) is open on that host
telnet 192.168.1.10 443     ← tests HTTPS
telnet 192.168.1.10 22      ← tests SSH
```

- If you get a blank screen or garbled text → port is **open**, service is responding.
- If you get "Connection refused" → port is **closed**, service is not running.
- If it just hangs and times out → port is **filtered**, likely blocked by an ACL or firewall.

**Check for Access Control Lists (ACLs) blocking traffic on the router:**
```
Router# show access-lists
Router# show ip interface gigabitEthernet 0/0
```
Look for `inbound access list` or `outbound access list` — an ACL might be blocking the port.

**Common Layer 4 issues in Packet Tracer labs:**
- ACL blocking a specific port (e.g., blocking HTTP but allowing ping — which is why ping works but the web page doesn't)
- Service not running on the server (HTTP, FTP, DNS services must be manually enabled on server devices in Packet Tracer)
- Wrong port number configured on a service

**Common port numbers to know:**

| Port | Protocol | Service |
|---|---|---|
| 20, 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 (email receiving) |
| 443 | TCP | HTTPS |

---

## Step 8 — Layer 5: Session (Is the session being established and maintained?)

**The question:** Connection is attempted but drops immediately, or authentication fails, or the session never fully opens?

Layer 5 manages the **opening, maintaining, and closing** of communication sessions between two devices. In practice, Layer 5 issues are most visible when using protocols like Telnet, SSH, FTP, or any service that requires a login.

**What to check:**

Try opening a Telnet or SSH session:
```
PC> telnet 192.168.1.1
```

Or from a router:
```
Router# telnet 192.168.1.2
Router# ssh -l admin 192.168.1.2
```

**Common Layer 5 issues and fixes:**

| Symptom | Likely cause | Fix |
|---|---|---|
| "Password required but not set" | VTY lines have no password | Set a VTY password |
| Connection opens then immediately closes | Login configured but no password set | Set password or use `no login` |
| SSH refused, only Telnet works | SSH not configured on device | Configure SSH (see below) |
| Session drops after short idle time | exec-timeout is too short | Adjust or disable exec-timeout |

**Configure VTY (remote access) passwords:**
```
Router(config)# line vty 0 4
Router(config-line)# password cisco
Router(config-line)# login
Router(config-line)# exec-timeout 10 0    ← disconnect after 10 minutes idle
```

**Configure SSH (more secure than Telnet):**
```
Router(config)# hostname R1
Router(config)# ip domain-name lab.local
Router(config)# crypto key generate rsa modulus 1024
Router(config)# username admin secret cisco
Router(config)# line vty 0 4
Router(config-line)# transport input ssh
Router(config-line)# login local
```

**Verify SSH is set up:**
```
Router# show ip ssh
Router# show ssh
```

---

## Step 9 — Layer 6: Presentation (Is the data format, encoding, or encryption correct?)

**The question:** Connection is established but data looks garbled, unreadable, or the application rejects it?

Layer 6 handles **data formatting, encoding, compression, and encryption**. In Packet Tracer this layer rarely causes problems in basic labs, but it matters in real networks and in understanding why things like HTTPS work differently from HTTP.

**What it covers:**
- **Encryption:** HTTPS uses TLS (Transport Layer Security) to encrypt HTTP traffic. If the certificate is invalid or the encryption version is mismatched, the browser rejects the connection even though the network path is fine.
- **Encoding:** ASCII vs. Unicode text formats. A device expecting ASCII receiving Unicode data may display garbage characters.
- **Compression:** Some protocols compress data before sending. A mismatch in compression settings causes garbled output.

**In Packet Tracer context:**
- If you configure an HTTP server and can reach it via HTTP but not HTTPS, it's a Layer 6/7 issue — the server may not have SSL enabled.
- Telnet sends data as **plain text** (no encryption — Layer 6 has nothing to protect). SSH encrypts the session. This is why SSH is preferred over Telnet in real networks.

**What to check in Packet Tracer:**
- On a server device: go to **Services tab** → check if HTTPS is enabled separately from HTTP.
- Verify the client is using the correct protocol (HTTP vs HTTPS, FTP vs SFTP).
- For SSL/TLS issues in real networks: check certificate validity dates and cipher suite compatibility.

**Key reminder:** In Packet Tracer labs you will rarely troubleshoot Layer 6 directly — but you need to know it exists and what it's responsible for. The CCNA exam expects you to know all 7 layers and their functions.

---

## Step 10 — Layer 7: Application (Does the application and DNS work?)

**The question:** Everything below works — but the application still fails, or domain names don't resolve?

Layer 7 is the layer users directly interact with. HTTP, DNS, FTP, DHCP, Telnet, SSH — these all live here.

**DNS troubleshooting:**

From a Packet Tracer PC:
```
nslookup google.com
```

From a Linux terminal:
```
nslookup google.com
dig google.com
```

**What to look for:**
- `nslookup` should return an IP address for the name.
- If it returns a timeout or "server can't find" error, DNS is broken.

**What to verify:**
- The PC has a DNS server IP configured (`ipconfig /all` in Packet Tracer shows the DNS server field).
- The DNS server is reachable — ping it directly by IP.
- In Packet Tracer: click the server device → **Services tab** → **DNS** — the service must be **On** and the correct hostname-to-IP records must be added.

**Quick test to isolate DNS from routing:**
```
ping 8.8.8.8          ← if this succeeds but...
ping google.com       ← ...this fails → pure DNS problem, not a routing problem
```

**Other Layer 7 service checks in Packet Tracer:**

| Service | Where to enable it | Test command |
|---|---|---|
| HTTP/HTTPS | Server → Services → HTTP | Open browser on PC, type the IP |
| FTP | Server → Services → FTP | `ftp 192.168.1.100` from PC CLI |
| DHCP | Server → Services → DHCP | Set PC to DHCP, check it gets an IP |
| DNS | Server → Services → DNS | `nslookup hostname` from PC CLI |
| Telnet/SSH | Router → line vty config | `telnet 192.168.1.1` from PC CLI |

---

## Full Troubleshooting Checklist — All 7 Layers

```
[ ] Layer 1 — Physical
      Cables connected? Correct cable type?
      Interface status up/up?
      → show ip interface brief

[ ] Layer 2 — Data Link
      Same VLAN on both sides?
      ARP table populated after ping attempt?
      Trunk ports passing the correct VLANs?
      → show vlan brief | show arp | arp -a | show interfaces trunk

[ ] Layer 3 — Network (IP config)
      IP address correct for the subnet?
      Subnet mask matches other devices on segment?
      Default gateway = router interface on same subnet?
      → ipconfig | ip addr | show running-config

[ ] Layer 3 — Routing
      Router has a route to the destination network?
      Return path also exists?
      → show ip route

[ ] Ping sequence
      ping 127.0.0.1         (loopback — own stack)
      ping <own IP>          (own interface)
      ping <default gateway> (local segment)
      ping <remote host IP>  (routing end-to-end)

[ ] Path (if ping fails)
      At which hop does tracert / traceroute stop?
      → tracert (PC) | traceroute (Linux/router)

[ ] Layer 4 — Transport
      Correct port open on destination?
      ACL blocking the port?
      Service actually running on the server?
      → telnet <IP> <port> | show access-lists

[ ] Layer 5 — Session
      VTY password set? Login configured?
      SSH enabled if Telnet is blocked?
      Session not dropping from exec-timeout?
      → show ip ssh | show line vty 0 4

[ ] Layer 6 — Presentation
      Correct protocol (HTTP vs HTTPS)?
      SSL/TLS enabled on server if HTTPS required?
      Encoding or encryption mismatch?
      → Server Services tab (Packet Tracer)

[ ] Layer 7 — Application
      DNS server IP configured on PC?
      DNS service running on server with correct records?
      Application service (HTTP, FTP, DHCP) enabled on server?
      → nslookup | dig | Server Services tab
```

---

## The Golden Rules

> **If it works by IP but not by name → DNS problem (Layer 7).**

> **If ping works but the application still fails → check ports, ACLs, and services (Layer 4 and 7).**

> **If the session opens but drops or refuses login → check VTY passwords and SSH config (Layer 5).**

> **If nothing works → start at Layer 1 and work up. Never skip.**

A problem at any lower layer will always appear as a failure at every layer above it.

---

# Part 2 — Layer 3 Deep Dive: Subnetting, IPv4 vs IPv6, and Routing Protocols

---

## Section A — Subnetting and CIDR Notation

### What is subnetting?

A network is a group of devices that share the same IP range. Subnetting is the act of **dividing one large network into smaller networks** (subnets). This controls broadcast traffic, improves security, and makes routing more efficient.

Every IPv4 address is 32 bits, written as 4 octets:
```
192  .  168  .   1  .  10
11000000.10101000.00000001.00001010
```

The **subnet mask** tells you which part of the address is the **network** and which part is the **host**:
```
255.255.255.0  =  11111111.11111111.11111111.00000000
                  ←---- network part ----→  ←hosts→
```

---

### CIDR Notation (Classless Inter-Domain Routing)

Instead of writing the full subnet mask, CIDR uses a **prefix length** — the number of `1` bits in the mask written after a `/`:

| CIDR | Subnet Mask | # of Hosts |
|---|---|---|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

> **Formula:** Usable hosts = 2^(host bits) − 2
> The −2 removes the **network address** (all host bits = 0) and the **broadcast address** (all host bits = 1).

---

### How to calculate a subnet — step by step

**Example:** Given `192.168.1.0/26` — find the network address, broadcast, host range, and number of hosts.

**Step 1 — Find the host bits:**
`/26` means 26 network bits → `32 − 26 = 6` host bits

**Step 2 — Find the number of hosts:**
`2^6 − 2 = 62` usable hosts

**Step 3 — Find the block size:**
`256 − 192 = 64` (192 is the last octet of the mask `255.255.255.192`)

**Step 4 — List the subnets in blocks of 64:**
```
Subnet 1:  192.168.1.0   → hosts: .1 – .62   → broadcast: .63
Subnet 2:  192.168.1.64  → hosts: .65 – .126  → broadcast: .127
Subnet 3:  192.168.1.128 → hosts: .129 – .190 → broadcast: .191
Subnet 4:  192.168.1.192 → hosts: .193 – .254 → broadcast: .255
```

**Step 5 — Identify which subnet your IP belongs to:**
If a device has IP `192.168.1.100/26` → it's in **Subnet 2** (192.168.1.64)
- Network address: `192.168.1.64`
- Broadcast: `192.168.1.127`
- Valid hosts: `192.168.1.65` to `192.168.1.126`

---

### Private IP address ranges (RFC 1918)

These ranges are reserved for internal networks — they are never routed on the public internet:

| Range | CIDR | Common use |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Large enterprise networks |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Medium networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home and small office networks |

---

### Special addresses

| Address | Purpose |
|---|---|
| `127.0.0.1` | Loopback — always refers to yourself |
| `0.0.0.0` | Unassigned / wildcard (also used in default routes) |
| `255.255.255.255` | Limited broadcast — sent to all devices on local segment |
| `169.254.x.x` | APIPA — automatically assigned when DHCP fails |

---

## Section B — IPv4 vs IPv6

### Why IPv6 exists

IPv4 uses 32-bit addresses → maximum of **~4.3 billion** unique addresses. The internet ran out of unallocated IPv4 addresses in 2011. IPv6 was designed to replace IPv4 with a vastly larger address space.

---

### Address format comparison

**IPv4:**
```
192.168.1.10
```
- 32 bits total
- Written as 4 decimal octets separated by dots
- Example subnet: `192.168.1.0/24`

**IPv6:**
```
2001:0db8:acad:0001:0000:0000:0000:0001
```
- 128 bits total
- Written as 8 groups of 4 hex digits separated by colons
- Can be shortened by removing leading zeros and collapsing consecutive all-zero groups with `::`

**IPv6 shortening rules:**
```
Full:      2001:0db8:0000:0000:0000:0000:0000:0001
Step 1:    2001:db8:0:0:0:0:0:1        ← remove leading zeros
Step 2:    2001:db8::1                  ← collapse consecutive zeros with ::
```
> `::` can only be used **once** in an address.

---

### IPv6 address types

| Type | Starts with | Purpose |
|---|---|---|
| Global Unicast | `2000::/3` | Public routable IPv6 (like a public IPv4) |
| Link-Local | `FE80::/10` | Auto-configured, only works on local segment — never routed |
| Loopback | `::1` | Same as `127.0.0.1` in IPv4 |
| Multicast | `FF00::/8` | One-to-many (replaces IPv4 broadcast) |
| Unique Local | `FC00::/7` | Private IPv6 (like RFC 1918 in IPv4) |

---

### Key differences between IPv4 and IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Address format | Decimal (dotted) | Hexadecimal (colon-separated) |
| Total addresses | ~4.3 billion | 340 undecillion (3.4 × 10^38) |
| Subnet notation | `192.168.1.0/24` | `2001:db8::/32` |
| Broadcast | Yes | No — replaced by multicast |
| ARP | Yes (uses ARP) | No — replaced by NDP (Neighbor Discovery Protocol) |
| Auto-configuration | DHCP only | SLAAC (Stateless Address Autoconfiguration) built in |
| Header size | 20 bytes (variable) | 40 bytes (fixed — simpler for routers) |
| NAT required? | Usually yes (private addresses) | No — enough addresses for everything to be public |
| Loopback address | `127.0.0.1` | `::1` |

---

### Configuring IPv6 on a Cisco router (Packet Tracer)

```
Router(config)# ipv6 unicast-routing                     ← enable IPv6 routing globally

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ipv6 address 2001:db8:acad:1::1/64   ← assign IPv6 address
Router(config-if)# no shutdown
```

**Verify:**
```
Router# show ipv6 interface brief
Router# show ipv6 route
```

**On a Packet Tracer PC:**
- Go to Desktop → IP Configuration → set IPv6 address manually or choose Auto Config (SLAAC)
- Test: `ping 2001:db8:acad:1::1`

---

### Link-Local address — what it is and why it matters

Every IPv6-enabled interface automatically generates a **Link-Local address** starting with `FE80::` even if you haven't manually assigned an IPv6 address. It's used for:
- Communication between devices on the same segment
- IPv6 routing protocol neighbor relationships (OSPFv3, EIGRPv6)
- Default gateway address (routers advertise their link-local as the gateway)

```
Router# show ipv6 interface gigabitEthernet 0/0
```
Look for the `FE80::` address in the output.

---

## Section C — Routing Protocols

### What routing protocols do

A router needs to know about every network it isn't directly connected to. You can add this knowledge manually (static routes) or let routers **learn from each other automatically** using a routing protocol.

---

### Static Routes (manual — no protocol needed)

You tell the router exactly where to send traffic. Best for small networks or specific paths.

**Basic static route:**
```
Router(config)# ip route 192.168.2.0 255.255.255.0 192.168.1.2
```
- `192.168.2.0 255.255.255.0` = destination network
- `192.168.1.2` = next-hop IP (the next router's interface)

**Default route (send everything unknown here — typically toward the internet):**
```
Router(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**IPv6 static route:**
```
Router(config)# ipv6 route 2001:db8:acad:2::/64 2001:db8:acad:1::2
```

**Verify:**
```
Router# show ip route static
Router# show ip route
```
Look for `S` (static) entries in the routing table.

**When to use:** Small labs, specific traffic engineering, when you want full manual control.
**Downside:** Doesn't adapt to failures — if a link goes down, the static route still points to it.

---

### RIP — Routing Information Protocol (distance-vector, old)

RIP is the simplest dynamic routing protocol. Routers share their entire routing table with neighbors every 30 seconds. It measures distance in **hops** (how many routers to cross). Maximum 15 hops — anything beyond 15 is considered unreachable.

**Configure RIP v2:**
```
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.1.0
Router(config-router)# network 192.168.2.0
```
> `network` tells RIP which of your directly connected networks to advertise to neighbors.
> `no auto-summary` prevents RIP from summarizing to classful boundaries (important for subnetting).

**Verify:**
```
Router# show ip route rip
Router# show ip protocols
Router# debug ip rip               ← see RIP updates in real time (use carefully)
```
Look for `R` entries in the routing table.

**When to use:** Very small networks, old labs, learning purposes only. Not used in modern production networks.

---

### OSPF — Open Shortest Path First (link-state, modern)

OSPF is the most common interior routing protocol in enterprise networks. Routers share **link-state information** (the state of every interface and its cost) and each router independently calculates the best path using Dijkstra's algorithm. No hop limit. Converges faster than RIP.

**Key concepts:**
- **Router ID:** A unique identifier for each OSPF router (highest loopback IP, or manually set)
- **Area:** OSPF uses areas to organize routers. All basic labs use **Area 0** (the backbone)
- **Cost:** Based on interface bandwidth — faster links = lower cost = preferred path
- **Neighbor:** Two OSPF routers that have formed an adjacency and exchange routing info

**Configure OSPF (single area):**
```
Router(config)# router ospf 1                            ← 1 is the process ID (local only)
Router(config-router)# router-id 1.1.1.1                ← optional but recommended
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
Router(config-router)# network 192.168.2.0 0.0.0.255 area 0
```
> The second address (`0.0.0.255`) is a **wildcard mask** — the inverse of the subnet mask.
> `255.255.255.0` subnet mask → `0.0.0.255` wildcard mask.

**Verify:**
```
Router# show ip ospf neighbor          ← see all OSPF neighbors and their state
Router# show ip ospf interface         ← see OSPF settings on each interface
Router# show ip route ospf             ← see routes learned via OSPF
Router# show ip protocols              ← confirm OSPF is running and which networks
```
Look for `O` entries in the routing table. `O IA` = inter-area routes.

**OSPF neighbor states to know:**
| State | Meaning |
|---|---|
| `FULL` | ✅ Fully adjacent — routing info is exchanged |
| `2WAY` | Seen each other, but not fully adjacent (normal for DR/BDR) |
| `INIT` | Hello received but neighbor hasn't seen our Hello yet |
| `DOWN` | No Hellos received — neighbor is unreachable |

**When to use:** Enterprise networks, any network larger than a few routers, CCNA labs.

---

### EIGRP — Enhanced Interior Gateway Routing Protocol (hybrid, Cisco)

EIGRP is a Cisco-proprietary protocol (now partially open). It's faster converging than OSPF in some scenarios and uses a composite metric based on bandwidth and delay. Uses the **DUAL algorithm** to guarantee loop-free paths.

**Configure EIGRP:**
```
Router(config)# router eigrp 100                        ← 100 is the Autonomous System number
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.1.0 0.0.0.255
Router(config-router)# network 192.168.2.0 0.0.0.255
```
> Both routers must use the **same AS number** to form a neighbor relationship.

**Verify:**
```
Router# show ip eigrp neighbors        ← see EIGRP neighbors
Router# show ip eigrp topology         ← see the full EIGRP topology table
Router# show ip route eigrp            ← see routes learned via EIGRP
```
Look for `D` entries in the routing table.

---

### Routing Protocol Comparison

| Feature | Static | RIP | OSPF | EIGRP |
|---|---|---|---|---|
| Type | Manual | Distance-vector | Link-state | Hybrid |
| Metric | None | Hop count | Cost (bandwidth) | Bandwidth + Delay |
| Max hops | Unlimited | 15 | Unlimited | Unlimited |
| Convergence speed | Instant | Slow (30s updates) | Fast | Very fast |
| Scales to large networks | No | No | Yes | Yes |
| Open standard? | N/A | Yes | Yes | Partially (Cisco) |
| Route table code | `S` | `R` | `O` | `D` |
| CCNA exam weight | Medium | Low | **High** | Medium |

---

### Full Routing Commands Quick Reference

```
-- Static Routes --
ip route <network> <mask> <next-hop>           ← IPv4 static route
ip route 0.0.0.0 0.0.0.0 <next-hop>           ← default route
ipv6 route <prefix>/<len> <next-hop>           ← IPv6 static route
show ip route                                   ← view full routing table
show ip route static                            ← view only static routes

-- RIP --
router rip
version 2
no auto-summary
network <directly-connected-network>
show ip route rip
show ip protocols

-- OSPF --
router ospf <process-id>
router-id <x.x.x.x>
network <network> <wildcard> area <number>
show ip ospf neighbor
show ip ospf interface
show ip route ospf
show ip protocols

-- EIGRP --
router eigrp <AS-number>
no auto-summary
network <network> <wildcard>
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp

-- IPv6 Routing --
ipv6 unicast-routing                           ← must enable this first
ipv6 address <address>/<prefix> on interface
show ipv6 interface brief
show ipv6 route
```

---

# Part 3 — Layer 2 Deep Dive: Ethernet, MAC, VLANs, STP, EtherChannel, ARP

---

## Section D — Ethernet and MAC Addresses

### What is Ethernet?

Ethernet is the most common Layer 2 technology for wired networks. It defines how devices on the same local network segment format and transmit data as **frames**. A frame is the Layer 2 unit of data — it wraps the IP packet with source and destination MAC addresses so the switch knows where to deliver it.

**Ethernet frame structure (simplified):**
```
| Destination MAC | Source MAC | Type/Length | Data (IP packet) | FCS |
```
- **Destination MAC** — where the frame is going on this segment
- **Source MAC** — who sent it
- **Type** — what's inside (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6)
- **FCS** — Frame Check Sequence, used to detect errors (corrupted frames are dropped)

---

### What is a MAC Address?

A MAC (Media Access Control) address is a **hardware address** burned into every network interface card (NIC) at manufacture. It is 48 bits (6 bytes) written in hexadecimal:

```
00:1A:2B:3C:4D:5E
```

- First 3 bytes (`00:1A:2B`) = **OUI (Organizationally Unique Identifier)** — identifies the manufacturer
- Last 3 bytes (`3C:4D:5E`) = **Device identifier** — unique to that specific NIC

MAC addresses operate only within a single network segment. When a packet crosses a router to a different network, the MAC addresses change at every hop — but the IP addresses stay the same end to end.

**View MAC address on a Packet Tracer PC:**
```
ipconfig /all       ← shows Physical Address (MAC)
```

**View MAC address table on a switch:**
```
Switch# show mac address-table
Switch# show mac address-table dynamic        ← only learned (dynamic) entries
Switch# clear mac address-table dynamic       ← clear the table (entries re-learn on next traffic)
```

**Check MAC on a router interface:**
```
Router# show interfaces gigabitEthernet 0/0   ← look for "Hardware is..." line showing MAC
```

---

## Section E — VLANs (Virtual Local Area Networks)

### What is a VLAN?

A VLAN logically divides one physical switch into **multiple separate networks**. Devices in different VLANs cannot communicate with each other without going through a router — even if they're plugged into the same physical switch.

**Why use VLANs:**
- **Security** — keep different departments separated (HR, Finance, IT)
- **Performance** — reduce broadcast domain size (broadcasts only go to devices in the same VLAN)
- **Flexibility** — group devices by function, not physical location

**Without VLANs:** Every device on the switch is in the same broadcast domain. One broadcast reaches everyone.

**With VLANs:** Each VLAN is its own broadcast domain. Broadcasts stay within the VLAN.

---

### Access ports vs Trunk ports

| Port type | Carries | Used between |
|---|---|---|
| **Access port** | One VLAN only | Switch and end device (PC, printer) |
| **Trunk port** | Multiple VLANs | Switch and switch, or switch and router |

**Configure an access port:**
```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

**Configure a trunk port:**
```
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30    ← only allow specific VLANs
Switch(config-if)# switchport trunk native vlan 1            ← native VLAN (untagged traffic)
```

**Create a VLAN:**
```
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config)# vlan 20
Switch(config-vlan)# name IT
```

**Verify:**
```
Switch# show vlan brief                  ← list all VLANs and which ports are in each
Switch# show interfaces trunk            ← show trunk ports and allowed VLANs
Switch# show interfaces fastEthernet 0/1 switchport   ← full detail on one port
```

---

### Inter-VLAN Routing (Router-on-a-Stick)

Devices in different VLANs need a router to communicate. **Router-on-a-Stick** uses one physical router interface split into **subinterfaces** — one per VLAN.

```
Router(config)# interface gigabitEthernet 0/0.10          ← subinterface for VLAN 10
Router(config-subif)# encapsulation dot1Q 10              ← tag frames with VLAN 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0

Router(config)# interface gigabitEthernet 0/0.20          ← subinterface for VLAN 20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0

Router(config)# interface gigabitEthernet 0/0             ← bring the physical interface up
Router(config-if)# no shutdown
```

The switch port connecting to this router must be a **trunk port**.

**Verify:**
```
Router# show ip route                    ← should show both VLAN subnets as directly connected
Router# show interfaces gigabitEthernet 0/0.10
```

---

## Section F — ARP (Address Resolution Protocol)

### What ARP does

ARP solves a specific problem: you know the **IP address** of the device you want to reach, but you need its **MAC address** to actually deliver the frame on the local segment.

**The process:**
1. PC-A wants to send a packet to `192.168.1.20` but doesn't know its MAC.
2. PC-A broadcasts an ARP Request: *"Who has 192.168.1.20? Tell 192.168.1.10."*
3. The device with IP `192.168.1.20` replies with an ARP Reply: *"I am 192.168.1.20, my MAC is AA:BB:CC:DD:EE:FF."*
4. PC-A stores this in its **ARP cache** and uses that MAC for all future frames to that IP.

ARP only works **within the same subnet**. If the destination is on a different network, ARP resolves the MAC of the **default gateway**, not the final destination.

**View ARP cache:**
```
PC> arp -a                       ← Packet Tracer PC
Router# show arp                 ← Cisco router
Switch# show arp                 ← some switches also have ARP tables
```

**Clear ARP cache on a router:**
```
Router# clear arp-cache
```

**ARP table output example:**
```
Protocol  Address       Age  Hardware Addr    Type   Interface
Internet  192.168.1.1   -    0001.42AB.CD11   ARPA   GigabitEthernet0/0
Internet  192.168.1.10  5    00D0.FFBC.1234   ARPA   GigabitEthernet0/0
```
- Age `-` = this router's own interface
- Age `5` = learned 5 minutes ago

---

### Gratuitous ARP and ARP in IPv6

- **Gratuitous ARP:** A device sends an ARP announcement for its own IP when it comes online — used to update other devices' caches and detect IP conflicts.
- **IPv6 replaces ARP** with **NDP (Neighbor Discovery Protocol)**, which uses ICMPv6 messages instead of broadcasts. The IPv6 equivalent of `show arp` is:
```
Router# show ipv6 neighbors
```

---

## Section G — STP (Spanning Tree Protocol)

### Why STP exists

In a redundant switched network, you connect multiple switches together for reliability. But multiple paths between switches create **switching loops** — frames loop endlessly, consuming all bandwidth and crashing the network within seconds.

**Without STP:** Loop → broadcast storm → network meltdown.
**With STP:** One path is active, redundant paths are blocked. If the active path fails, a blocked path is unblocked automatically.

---

### How STP works

STP (IEEE 802.1D) elects one **Root Bridge** — the switch that becomes the center of the loop-free tree. All other switches calculate their shortest path to the Root Bridge and block any ports that would create a loop.

**STP port states:**
| State | Duration | What happens |
|---|---|---|
| **Blocking** | 20 sec | Receives BPDUs only, no data forwarded |
| **Listening** | 15 sec | Participates in root election, no data forwarded |
| **Learning** | 15 sec | Builds MAC table, no data forwarded |
| **Forwarding** | Indefinite | ✅ Normal operation — data passes through |
| **Disabled** | — | Port is shut down |

> Total convergence time for classic STP: up to **50 seconds** after a topology change.

**STP port roles:**
| Role | Description |
|---|---|
| **Root Port** | Best path toward the Root Bridge (one per non-root switch) |
| **Designated Port** | Best port on a segment to reach the Root Bridge (one per segment) |
| **Blocking Port** | A redundant port that is blocked to prevent loops |

---

### Root Bridge election

The switch with the **lowest Bridge ID** becomes the Root Bridge.
Bridge ID = **Priority (default 32768) + VLAN ID + MAC address**

To make a specific switch the Root Bridge, lower its priority:
```
Switch(config)# spanning-tree vlan 1 priority 4096       ← lower = more likely to be root
Switch(config)# spanning-tree vlan 1 root primary        ← shortcut: sets priority automatically
Switch(config)# spanning-tree vlan 1 root secondary      ← sets as backup root
```

**Verify STP:**
```
Switch# show spanning-tree                               ← full STP info for all VLANs
Switch# show spanning-tree vlan 10                       ← STP for a specific VLAN
Switch# show spanning-tree summary                       ← quick overview
```

Look for:
- Which switch is Root Bridge (`This bridge is the root` in the output)
- Which ports are **FWD** (forwarding) vs **BLK** (blocking)

---

### RSTP — Rapid Spanning Tree Protocol (802.1w)

RSTP is the modern replacement for classic STP. Same concept, but converges in **seconds** instead of 50 seconds. Packet Tracer uses PVST+ (Per-VLAN Spanning Tree) by default, which runs a separate STP instance per VLAN.

```
Switch(config)# spanning-tree mode rapid-pvst           ← enable RSTP
```

**RSTP port roles** (two new ones added to STP roles):
- **Alternate port** — backup to the Root Port (takes over immediately if Root Port fails)
- **Backup port** — backup to the Designated Port on the same segment

---

### PortFast and BPDU Guard

On ports connected directly to end devices (PCs, printers), STP's 30-second wait before forwarding is unnecessary and causes slow login times.

**PortFast** skips Listening and Learning states — the port goes straight to Forwarding:
```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# spanning-tree portfast                ← only use on access ports to end devices
```

**BPDU Guard** shuts down a PortFast port immediately if it receives a BPDU (which would mean a switch was plugged in — a potential loop):
```
Switch(config-if)# spanning-tree bpduguard enable
```

**Globally enable PortFast and BPDU Guard on all access ports:**
```
Switch(config)# spanning-tree portfast default
Switch(config)# spanning-tree portfast bpduguard default
```

---

## Section H — EtherChannel (Link Aggregation)

### What EtherChannel does

EtherChannel bundles **2 to 8 physical links** between two switches into one **logical link**. Benefits:
- **More bandwidth** — traffic is load-balanced across all links
- **Redundancy** — if one physical link fails, the others keep the channel up
- **STP sees it as one link** — no blocked ports on the bundle

Without EtherChannel, if you connect two switches with two cables, STP blocks one of them entirely — wasting half your bandwidth.

---

### EtherChannel negotiation protocols

| Protocol | Type | Description |
|---|---|---|
| **PAgP** | Cisco proprietary | Port Aggregation Protocol |
| **LACP** | Open standard (IEEE 802.3ad) | Link Aggregation Control Protocol — preferred |
| **Static (on)** | No negotiation | Forces the channel up without a protocol |

---

### Configure EtherChannel with LACP

Both switches must be configured — do the same on each side:

```
Switch(config)# interface range fastEthernet 0/1 - 2       ← select the ports to bundle
Switch(config-if-range)# channel-group 1 mode active        ← LACP active mode
Switch(config-if-range)# exit

Switch(config)# interface port-channel 1                    ← configure the logical interface
Switch(config-if)# switchport mode trunk                    ← set it as trunk if between switches
```

**LACP modes:**
- `active` — sends LACP packets, initiates negotiation
- `passive` — waits for LACP packets, responds but doesn't initiate
- At least one side must be `active` for LACP to work

**Configure with PAgP:**
```
Switch(config)# interface range fastEthernet 0/1 - 2
Switch(config-if-range)# channel-group 1 mode desirable     ← PAgP desirable (active)
```

**Configure static (no protocol):**
```
Switch(config-if-range)# channel-group 1 mode on            ← forces channel up, no negotiation
```
> Static (`on`) requires both sides set to `on` — mixing `on` with `active`/`passive` will fail.

---

### Verify EtherChannel

```
Switch# show etherchannel summary                           ← quick overview of all channels
Switch# show etherchannel 1 detail                          ← full detail on channel 1
Switch# show interfaces port-channel 1                      ← status of the logical interface
Switch# show spanning-tree                                  ← confirm STP sees it as one link
```

**Reading `show etherchannel summary` output:**
```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+------------------
1      Po1(SU)       LACP        Fa0/1(P) Fa0/2(P)
```
- `SU` = Layer 2, in use
- `P` = port is bundled in the channel ✅
- `D` = port is down — investigate the physical link

---

## Layer 2 Full Commands Quick Reference

```
-- MAC Address --
show mac address-table                     ← full MAC table on switch
show mac address-table dynamic             ← only dynamically learned entries
clear mac address-table dynamic            ← clear and re-learn
ipconfig /all                              ← show MAC on Packet Tracer PC

-- VLANs --
vlan <id>                                  ← create a VLAN
name <name>                                ← give it a name
show vlan brief                            ← list VLANs and port assignments
switchport mode access                     ← set port to access mode
switchport access vlan <id>                ← assign access port to VLAN
switchport mode trunk                      ← set port to trunk mode
switchport trunk allowed vlan <id,id>      ← restrict which VLANs the trunk carries
show interfaces trunk                      ← verify trunk ports

-- Inter-VLAN Routing --
interface gig0/0.<vlan-id>                 ← create subinterface
encapsulation dot1Q <vlan-id>              ← tag with VLAN
ip address <IP> <mask>                     ← assign gateway IP for that VLAN

-- ARP --
show arp                                   ← router ARP table
arp -a                                     ← PC ARP table
clear arp-cache                            ← clear router ARP table
show ipv6 neighbors                        ← IPv6 equivalent of ARP table

-- STP --
show spanning-tree                         ← full STP info
show spanning-tree vlan <id>               ← STP for one VLAN
show spanning-tree summary                 ← quick overview
spanning-tree vlan <id> root primary       ← force this switch to be root
spanning-tree vlan <id> priority <value>   ← manually set bridge priority
spanning-tree portfast                     ← skip STP states on access port
spanning-tree bpduguard enable             ← shut port if BPDU received
spanning-tree mode rapid-pvst              ← enable RSTP

-- EtherChannel --
interface range fa0/1 - 2                  ← select multiple ports
channel-group <id> mode active             ← LACP active
channel-group <id> mode passive            ← LACP passive
channel-group <id> mode desirable          ← PAgP desirable
channel-group <id> mode on                 ← static, no protocol
interface port-channel <id>                ← configure the logical channel
show etherchannel summary                  ← overview of all channels
show etherchannel <id> detail              ← full detail on one channel
show interfaces port-channel <id>          ← logical interface status
```

---

# Part 4 — Layers 4, 5, 6, 7 Deep Dive

---

## Section I — Layer 4: TCP vs UDP, Three-Way Handshake, Port Numbers, Flow Control

### TCP vs UDP

Both TCP and UDP are **Layer 4 transport protocols**. They both use port numbers to identify which application the data belongs to. The key difference is reliability.

| Feature | TCP | UDP |
|---|---|---|
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented (must establish connection first) | Connectionless (just sends, no setup) |
| Reliability | Guaranteed delivery — lost packets are retransmitted | No guarantee — lost packets are gone |
| Order | Data arrives in order | Data may arrive out of order |
| Error checking | Yes — acknowledgements confirm receipt | Minimal — checksum only |
| Speed | Slower (overhead from handshake and ACKs) | Faster (no overhead) |
| Flow control | Yes | No |
| Use cases | Web (HTTP/HTTPS), email, file transfer, SSH | Streaming, VoIP, DNS queries, DHCP, gaming |

**Simple rule:**
- Use **TCP** when every byte must arrive correctly (web pages, file downloads, remote access).
- Use **UDP** when speed matters more than perfection (video calls, live streams, online games).

---

### The TCP Three-Way Handshake

Before TCP sends any data, it establishes a connection using a **three-way handshake**. This confirms both sides are ready and synchronizes sequence numbers.

```
Client                          Server
  |                               |
  |  ---- SYN ----------------→  |   Step 1: Client says "I want to connect"
  |                               |            (SYN = synchronize)
  |  ←----------- SYN-ACK -----  |   Step 2: Server says "OK, I'm ready too"
  |                               |            (SYN-ACK = synchronize + acknowledge)
  |  ---- ACK ----------------→  |   Step 3: Client says "Got it, let's go"
  |                               |            (ACK = acknowledge)
  |                               |
  |  ===== DATA FLOWS ==========  |   Connection is now established
```

**What each flag means:**
- **SYN** — Synchronize. Used to initiate a connection and share the starting sequence number.
- **ACK** — Acknowledge. Confirms receipt of data or the SYN.
- **FIN** — Finish. Used to gracefully close a connection.
- **RST** — Reset. Immediately terminates a connection (used when something is wrong).

**TCP connection teardown (four-way):**
```
Client        →  FIN  →        Server     (Client: "I'm done sending")
Client        ←  ACK  ←        Server     (Server: "Got it")
Client        ←  FIN  ←        Server     (Server: "I'm done sending too")
Client        →  ACK  →        Server     (Client: "Got it — connection closed")
```

**In Packet Tracer Simulation Mode** you can watch the SYN, SYN-ACK, ACK packets travel between devices when you open a web page or Telnet session.

---

### Port Numbers

Port numbers identify which **application or service** on a device should receive the data. Think of an IP address as a building's street address, and a port number as the specific apartment number inside.

**Port ranges:**
| Range | Name | Description |
|---|---|---|
| 0 – 1023 | Well-known ports | Reserved for standard services |
| 1024 – 49151 | Registered ports | Used by applications (registered with IANA) |
| 49152 – 65535 | Dynamic/Ephemeral ports | Randomly assigned to clients for outgoing connections |

**Complete well-known port table (CCNA exam relevant):**

| Port | Protocol | Service | Layer 7 Protocol |
|---|---|---|---|
| 20 | TCP | FTP Data | FTP |
| 21 | TCP | FTP Control | FTP |
| 22 | TCP | Secure Shell | SSH |
| 23 | TCP | Telnet | Telnet |
| 25 | TCP | Email sending | SMTP |
| 53 | TCP/UDP | Domain Name System | DNS |
| 67 | UDP | DHCP Server | DHCP |
| 68 | UDP | DHCP Client | DHCP |
| 69 | UDP | Trivial File Transfer | TFTP |
| 80 | TCP | Web (unencrypted) | HTTP |
| 110 | TCP | Email receiving | POP3 |
| 123 | UDP | Time synchronization | NTP |
| 143 | TCP | Email receiving (newer) | IMAP |
| 161 | UDP | Network monitoring (queries) | SNMP |
| 162 | UDP | Network monitoring (traps) | SNMP |
| 443 | TCP | Web (encrypted) | HTTPS |
| 514 | UDP | System logging | Syslog |
| 989/990 | TCP | FTP over TLS | FTPS |

---

### Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver with more data than it can process.

**TCP Window Size:**
Every TCP receiver advertises a **window size** — the amount of data it can accept before needing an acknowledgement. If the receiver's buffer fills up, it shrinks the window size to slow the sender down.

```
Sender                          Receiver
  |                               |
  |  → Data segment 1 ─────────→ |
  |  → Data segment 2 ─────────→ |   Receiver buffer filling up
  |  → Data segment 3 ─────────→ |
  |  ←── ACK + Window=0 ────────  |   Receiver says: "STOP — buffer full"
  |  (sender pauses)              |
  |  ←── ACK + Window=8192 ─────  |   Receiver says: "OK, I'm ready again"
  |  → Data segment 4 ─────────→ |   Sender resumes
```

**TCP Sliding Window:** Instead of waiting for an ACK after every single segment, TCP sends multiple segments up to the window size, then waits for a cumulative ACK. This keeps the pipeline full and maximizes throughput.

**UDP has no flow control** — if the receiver can't keep up, data is simply dropped. The application layer must handle retries if needed (e.g., video codecs just skip the lost frame and continue).

---

## Section J — Layer 5: Session — SSH, Telnet, NetBIOS

### What Layer 5 manages

Layer 5 is responsible for **establishing, maintaining, synchronizing, and terminating sessions** between two applications. A session is a persistent logical connection — it tracks which conversation is which so data from multiple applications doesn't get mixed up.

**Key responsibilities:**
- Starting a session (login, authentication)
- Keeping the session alive (keepalives, timeouts)
- Re-synchronizing a session if interrupted (checkpointing)
- Ending a session cleanly (logout, teardown)

---

### Telnet

Telnet (port 23) opens a remote command-line session to a router, switch, or server. Everything sent over Telnet — including passwords — is **plain text**. Anyone capturing traffic on the network can read it.

**Use in Packet Tracer labs:**
```
PC> telnet 192.168.1.1          ← connect to router at that IP
```
You will be prompted for the VTY password. Once logged in you are at the router's CLI remotely.

**Configure Telnet on a router:**
```
Router(config)# line vty 0 4
Router(config-line)# password cisco
Router(config-line)# login
Router(config-line)# transport input telnet     ← allow Telnet (default)
```

**Why Telnet is not used in real networks:** Password and all commands travel unencrypted. SSH replaced it.

---

### SSH (Secure Shell)

SSH (port 22) does everything Telnet does but **encrypts the entire session** using public-key cryptography. The session negotiation (Layer 5) establishes the encrypted tunnel before any data or passwords travel.

**Full SSH configuration on a Cisco router:**
```
Router(config)# hostname R1                          ← hostname required
Router(config)# ip domain-name lab.local             ← domain name required for key generation
Router(config)# crypto key generate rsa modulus 2048 ← generate RSA key pair
Router(config)# ip ssh version 2                     ← enforce SSH v2 (more secure than v1)
Router(config)# username admin privilege 15 secret cisco123   ← local user account
Router(config)# line vty 0 4
Router(config-line)# transport input ssh             ← block Telnet, allow SSH only
Router(config-line)# login local                     ← use local username database
Router(config-line)# exec-timeout 5 0               ← disconnect after 5 min idle
```

**Connect via SSH:**
```
PC> ssh -l admin 192.168.1.1    ← connect with username "admin"
```

**Verify SSH:**
```
Router# show ip ssh              ← SSH version, authentication timeout, retries
Router# show ssh                 ← active SSH sessions
```

**SSH versions:**
- **SSH v1** — older, has known vulnerabilities. Avoid.
- **SSH v2** — current standard. Always use `ip ssh version 2`.

---

### NetBIOS

NetBIOS (Network Basic Input/Output System) is an older Layer 5 protocol used by Windows for:
- **Name resolution** — resolving Windows computer names to IP addresses (before DNS was common)
- **Session management** — establishing sessions between Windows file/print sharing services
- **Datagram service** — sending messages to groups of computers

**Ports:**
- Port 137 (UDP) — NetBIOS Name Service
- Port 138 (UDP) — NetBIOS Datagram Service
- Port 139 (TCP) — NetBIOS Session Service

**In modern networks:** NetBIOS is largely replaced by DNS for name resolution and SMB (Server Message Block) over TCP/IP for file sharing. You won't configure NetBIOS in Packet Tracer labs, but you need to know what it is for the CCNA exam.

**Key fact for the exam:** NetBIOS names are limited to 15 characters. NetBIOS broadcasts do not cross routers — they are confined to the local subnet.

---

### RPC (Remote Procedure Call)

RPC is another Layer 5 protocol that allows a program on one computer to execute a procedure (function) on another computer as if it were local. Used by services like NFS (Network File System) and Windows file sharing. Not configured in Packet Tracer but appears in CCNA theory.

---

## Section K — Layer 6: Presentation — Encryption, Encoding, SSL/TLS

### What Layer 6 does

Layer 6 is responsible for making sure data sent by one application can be **read by the receiving application**. It handles three things:

1. **Translation / Encoding** — converting data between formats (e.g., ASCII to EBCDIC, UTF-8 to UTF-16)
2. **Compression** — reducing data size before transmission to save bandwidth
3. **Encryption / Decryption** — scrambling data so only the intended recipient can read it

---

### Encoding

Encoding is converting data into a format suitable for transmission.

| Encoding | What it is | Used for |
|---|---|---|
| ASCII | 7-bit character encoding (128 characters) | English text, Telnet sessions |
| UTF-8 | Variable-width Unicode (1–4 bytes per character) | Internationalized text, web pages |
| Base64 | Binary data encoded as text characters | Email attachments, JWT tokens |
| JPEG / PNG / MPEG | Image and video compression formats | Media files |

When two systems use incompatible encoding, text appears as garbled characters. Layer 6 is responsible for translating between them.

---

### Encryption — SSL and TLS

**SSL (Secure Sockets Layer)** was the original encryption protocol for securing web traffic. It has known vulnerabilities and is now **deprecated**.

**TLS (Transport Layer Security)** is the modern replacement. When you see HTTPS in a browser, TLS is what's doing the encrypting — even though people still call it "SSL" colloquially.

**TLS versions:**
| Version | Status |
|---|---|
| SSL 2.0 / 3.0 | ❌ Deprecated — do not use |
| TLS 1.0 / 1.1 | ❌ Deprecated — vulnerable |
| TLS 1.2 | ✅ Widely supported, still acceptable |
| TLS 1.3 | ✅ Current standard — fastest and most secure |

**How TLS works (simplified):**
```
Client                          Server
  |  → ClientHello (TLS version, ciphers supported) →  |
  |  ← ServerHello (chosen cipher, certificate) ←      |
  |  ← Server Certificate (public key) ←               |
  |  Client verifies certificate with a trusted CA      |
  |  → Client generates session key, encrypts with      |
  |    server's public key, sends it →                  |
  |  Both sides now have the same session key           |
  |  ===== All further data is encrypted =====          |
```

**Symmetric vs Asymmetric encryption:**
- **Asymmetric** (RSA, Diffie-Hellman) — used during the TLS handshake to safely exchange a session key. Slow but secure for key exchange.
- **Symmetric** (AES) — used for the actual data encryption once the session key is shared. Fast.

**In Packet Tracer:**
- HTTP uses port 80, no encryption — data is readable in Simulation Mode
- HTTPS uses port 443, TLS encrypted — data is not readable
- Enable HTTPS on a server: **Server → Services → HTTP → enable HTTPS**

---

### Certificates and Certificate Authorities (CA)

A TLS certificate proves a server is who it claims to be. It contains:
- The server's domain name
- The server's public key
- Digital signature from a **Certificate Authority (CA)** — a trusted third party

**Certificate errors you'll see in real life (and what they mean):**

| Error | Cause |
|---|---|
| "Certificate expired" | The cert's validity date has passed |
| "Certificate not trusted" | Signed by an unknown CA (or self-signed) |
| "Certificate name mismatch" | Cert is for a different domain than you're visiting |
| "Connection not private" | Browser can't verify the cert — treats as untrusted |

---

## Section L — Layer 7: Application — DNS, DHCP, HTTP/HTTPS, FTP, NTP, SNMP, Syslog

### What Layer 7 does

Layer 7 is the layer closest to the user. It defines the **protocols and rules** that applications use to communicate over a network. It doesn't refer to the application itself (like Chrome or Outlook) — it refers to the network protocol those applications use.

---

### DNS — Domain Name System (Port 53, TCP/UDP)

DNS translates human-readable domain names into IP addresses. Without DNS, you'd have to memorize IPs for every website.

**DNS resolution process:**
```
1. You type google.com in browser
2. PC checks its local DNS cache — not found
3. PC asks its configured DNS server (e.g., 8.8.8.8): "What is google.com?"
4. DNS server checks its cache — if found, returns IP
5. If not cached: DNS server queries root servers → TLD servers (.com) → authoritative server
6. Returns IP address (e.g., 142.250.80.46) to your PC
7. PC connects to 142.250.80.46 — browser loads the page
```

**DNS record types:**
| Record | Purpose | Example |
|---|---|---|
| **A** | Maps hostname to IPv4 address | `google.com → 142.250.80.46` |
| **AAAA** | Maps hostname to IPv6 address | `google.com → 2607:f8b0::200e` |
| **CNAME** | Alias — points one name to another | `www.google.com → google.com` |
| **MX** | Mail server for a domain | `google.com → smtp.google.com` |
| **PTR** | Reverse lookup — IP to hostname | `142.250.80.46 → google.com` |
| **NS** | Name server for a domain | Which DNS server is authoritative |

**Configure DNS on a Packet Tracer server:**
- Server → Services → DNS → turn On
- Add A records: hostname = `server1`, address = `192.168.1.100`

**Configure DNS server on a PC:**
- Desktop → IP Configuration → DNS Server field

**Test:**
```
PC> nslookup server1          ← resolves name to IP
PC> nslookup 192.168.1.100    ← reverse lookup (IP to name)
```

---

### DHCP — Dynamic Host Configuration Protocol (Port 67/68, UDP)

DHCP automatically assigns IP address, subnet mask, default gateway, and DNS server to devices — so you don't have to configure each device manually.

**DHCP process (DORA):**
```
Client                          DHCP Server
  |  → DISCOVER (broadcast) →  |   "Is there a DHCP server out there?"
  |  ← OFFER ←                 |   "Yes — here's an IP offer: 192.168.1.50"
  |  → REQUEST (broadcast) →   |   "I'll take 192.168.1.50 please"
  |  ← ACK ←                   |   "Confirmed — it's yours for the lease time"
```

**Configure DHCP on a Cisco router:**
```
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10   ← reserve these for static
Router(config)# ip dhcp pool LAN
Router(dhcp-config)# network 192.168.1.0 255.255.255.0              ← subnet to serve
Router(dhcp-config)# default-router 192.168.1.1                     ← gateway to give clients
Router(dhcp-config)# dns-server 8.8.8.8                             ← DNS to give clients
Router(dhcp-config)# lease 7                                         ← lease for 7 days
```

**Verify:**
```
Router# show ip dhcp binding           ← see which IPs were assigned to which MAC
Router# show ip dhcp pool              ← pool stats (total, available, leased)
Router# show ip dhcp conflict          ← IPs that caused conflicts
```

**On a PC in Packet Tracer:** Desktop → IP Configuration → select DHCP. The PC broadcasts a DISCOVER and receives its settings automatically.

---

### HTTP and HTTPS — Web Protocols (Port 80 / 443, TCP)

**HTTP (HyperText Transfer Protocol):** The protocol web browsers use to request and receive web pages. Plain text — readable by anyone on the network.

**HTTPS:** HTTP wrapped in TLS encryption. The content is encrypted and cannot be read in transit.

**HTTP methods (how browsers communicate requests):**
| Method | Purpose |
|---|---|
| **GET** | Request a resource (load a web page) |
| **POST** | Send data to the server (submit a form) |
| **PUT** | Upload/replace a resource |
| **DELETE** | Remove a resource |

**HTTP response codes:**
| Code | Meaning |
|---|---|
| 200 | OK — request succeeded |
| 301/302 | Redirect — resource moved |
| 404 | Not Found |
| 403 | Forbidden — no permission |
| 500 | Internal Server Error |

**In Packet Tracer:**
- Server → Services → HTTP → turn On (and HTTPS separately)
- PC → Desktop → Web Browser → type the server's IP

---

### FTP — File Transfer Protocol (Port 20/21, TCP)

FTP transfers files between a client and a server. Port 21 carries **control commands** (login, navigate directories). Port 20 carries **data** (actual file content).

**FTP modes:**
- **Active mode:** Server initiates the data connection back to the client. Can fail through firewalls/NAT.
- **Passive mode:** Client initiates both connections. Works better through firewalls. Modern default.

**FTP in Packet Tracer:**
```
PC> ftp 192.168.1.100           ← connect to FTP server
Username: cisco
Password: cisco
ftp> dir                        ← list files
ftp> get filename.txt           ← download a file
ftp> put myfile.txt             ← upload a file
ftp> quit                       ← disconnect
```

Configure on server: Server → Services → FTP → turn On, set username/password.

**TFTP (Trivial FTP, port 69, UDP):** A stripped-down version of FTP with no authentication. Used for transferring IOS images and config files between Cisco devices.
```
Router# copy tftp running-config      ← load config from TFTP server
Router# copy running-config tftp      ← save config to TFTP server
```

---

### NTP — Network Time Protocol (Port 123, UDP)

NTP synchronizes the clocks of all devices on a network to a common time source. Accurate time is critical for:
- Log correlation (matching events across devices requires matching timestamps)
- Security certificates (TLS certs expire at specific times — wrong clock = cert rejected)
- Routing protocol authentication timestamps
- Syslog entries being in the right order

**NTP hierarchy (stratum levels):**
- **Stratum 0** — atomic clock, GPS clock (the reference source — not on the network)
- **Stratum 1** — server directly connected to Stratum 0 (highly accurate)
- **Stratum 2** — syncs from Stratum 1 (what most enterprise devices use)
- **Stratum 15** — maximum allowed; Stratum 16 = unsynchronized

**Configure NTP on a Cisco router:**
```
Router(config)# ntp server 216.239.35.0          ← sync to this NTP server
Router(config)# ntp update-calendar              ← sync hardware clock too
```

**Configure a router AS an NTP server for local devices:**
```
Router(config)# ntp master 3                     ← act as stratum 3 NTP server
```

**Verify:**
```
Router# show ntp status               ← sync status, stratum level, reference
Router# show ntp associations         ← which NTP servers this device is using
Router# show clock detail             ← current time and clock source
```

---

### SNMP — Simple Network Management Protocol (Port 161/162, UDP)

SNMP is used to **monitor and manage network devices** (routers, switches, servers) from a central management system called an **NMS (Network Management System)**.

**Components:**
- **NMS (Manager)** — the monitoring server (e.g., SolarWinds, PRTG, Nagios)
- **Agent** — software running on each managed device (router/switch)
- **MIB (Management Information Base)** — a database of variables the agent can report (CPU, interface status, error counts, etc.)

**How it works:**
- The NMS **polls** agents on port 161: "What is your CPU utilization right now?"
- Agents respond with the value.
- Agents can also send unsolicited **Traps** to the NMS on port 162: "Alert — interface went down!"

**SNMP versions:**
| Version | Security | Use |
|---|---|---|
| SNMPv1 | Community strings (plain text) | Old, insecure — avoid |
| SNMPv2c | Community strings (plain text) | Still common, slightly improved |
| SNMPv3 | Username + authentication + encryption | ✅ Secure — use in production |

**Configure SNMPv2c on a router:**
```
Router(config)# snmp-server community public RO       ← read-only community string
Router(config)# snmp-server community private RW      ← read-write community string
Router(config)# snmp-server host 192.168.1.200 traps public   ← send traps to NMS
Router(config)# snmp-server enable traps              ← enable trap generation
```

**Verify:**
```
Router# show snmp                    ← SNMP stats, community strings, trap hosts
Router# show snmp community          ← configured community strings
```

---

### Syslog — System Logging (Port 514, UDP)

Syslog sends log messages from network devices to a **central log server**. Every event on a router or switch — interface going down, login failure, config change — generates a syslog message.

**Syslog severity levels (0 is most critical, 7 is debug):**

| Level | Name | Meaning |
|---|---|---|
| 0 | Emergencies | System unusable |
| 1 | Alerts | Immediate action needed |
| 2 | Critical | Critical conditions |
| 3 | Errors | Error conditions |
| 4 | Warnings | Warning conditions |
| 5 | Notifications | Normal but significant events |
| 6 | Informational | General information messages |
| 7 | Debugging | Detailed debug output |

> **Memory trick:** "Every Awful Cisco Engineer Will Need Daily Inspiration" (Emergency, Alert, Critical, Error, Warning, Notification, Debug, Informational)

**Configure syslog on a Cisco router:**
```
Router(config)# logging 192.168.1.200              ← send logs to syslog server at this IP
Router(config)# logging trap warnings              ← only send level 4 (warnings) and above
Router(config)# logging buffered 16384             ← store logs locally in buffer (16KB)
Router(config)# service timestamps log datetime    ← add timestamps to log messages
```

**View logs on the router itself:**
```
Router# show logging                               ← display the local log buffer
```

**In Packet Tracer:**
- Server → Services → Syslog → turn On
- Configure the router to point to that server's IP
- Logs appear in the server's Syslog tab in real time

---

## Layers 4–7 Full Commands Quick Reference

```
-- Layer 4: TCP/UDP --
telnet <IP> <port>                   ← test if a TCP port is open
show access-lists                    ← check for ACLs blocking ports

-- Layer 5: Session --
line vty 0 4                         ← enter VTY config
  password <pass>                    ← set Telnet password
  login                              ← require password
  transport input ssh                ← allow SSH only
  login local                        ← use local user database
  exec-timeout <min> <sec>           ← idle session timeout
hostname <name>                      ← required for SSH
ip domain-name <domain>              ← required for SSH key generation
crypto key generate rsa modulus 2048 ← generate SSH keys
ip ssh version 2                     ← enforce SSHv2
username <name> privilege 15 secret <pass>  ← local user account
show ip ssh                          ← SSH config and status
show ssh                             ← active SSH sessions

-- Layer 6: Presentation --
(configured via Server GUI in Packet Tracer — Services → HTTP → enable HTTPS)

-- Layer 7: DNS --
nslookup <name>                      ← resolve name to IP (PC/Linux)
dig <name>                           ← detailed DNS query (Linux)
ping <name>                          ← tests DNS + connectivity together

-- Layer 7: DHCP --
ip dhcp excluded-address <start> <end>
ip dhcp pool <name>
  network <network> <mask>
  default-router <IP>
  dns-server <IP>
  lease <days>
show ip dhcp binding                 ← assigned IPs and MACs
show ip dhcp pool                    ← pool statistics
show ip dhcp conflict                ← conflict log

-- Layer 7: FTP/TFTP --
ftp <IP>                             ← open FTP session from PC
copy tftp running-config             ← load config from TFTP
copy running-config tftp             ← save config to TFTP

-- Layer 7: NTP --
ntp server <IP>                      ← sync to NTP server
ntp master <stratum>                 ← act as NTP server
show ntp status                      ← sync status and stratum
show ntp associations                ← NTP peers
show clock detail                    ← current time and source

-- Layer 7: SNMP --
snmp-server community <string> RO    ← read-only community
snmp-server community <string> RW    ← read-write community
snmp-server host <IP> traps <string> ← send traps to NMS
snmp-server enable traps             ← enable all traps
show snmp                            ← SNMP statistics

-- Layer 7: Syslog --
logging <server-IP>                  ← send logs to syslog server
logging trap <level>                 ← minimum severity to send
logging buffered <size>              ← local log buffer size
service timestamps log datetime      ← add timestamps to messages
show logging                         ← view local log buffer
```
