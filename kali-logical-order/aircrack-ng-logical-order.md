# Aircrack-ng — Complete Study Guide (Logical Order)

## Authorization Boundary — Read This First

Aircrack-ng is a professional Wi-Fi security-auditing suite. Auditing wireless is legitimate and valuable — **when the target is yours or is in a signed scope**. Radio does not respect walls or property lines, so the legal line is drawn purely by authorization:

```
✅ Your own router/AP at home (testing your own passphrase strength)
✅ An AP you administer, or a written, signed wireless audit scope
✅ Isolated lab APs you own, configured deliberately weak for practice
❌ Neighbors', cafés', employers', or any network without written permission
❌ Capturing handshakes or deauthing clients of networks you don't own
```

Everything below is standard, publicly documented training material, practiced against an **AP you control**. The guide closes by mapping every technique to the wireless defenses already covered in your `ccnp.md` and `network_security_engineer.md` files.

---

## How This File Aligns With the Other Guides

```
loftsallLayers.md     → Wi-Fi lives at Layer 1 (radio) and Layer 2 (frames, MAC addresses)
                        the frame/encapsulation intuition from Part 3 applies to 802.11 directly

ccnp.md Part 6        → WLAN architecture (autonomous vs WLC), 802.11 standards table,
                        WEP/WPA/WPA2/WPA3 progression — the "why it's breakable" background

network_security_engineer.md
  Section 7           → wireless threats this file teaches you to reproduce safely:
                        evil twin, deauthentication, weak passphrase, rogue APs — and
                        the PMF / WPA3 / rogue-detection defenses that answer each one
  Section 2B          → the same spoofing logic, moved from ARP to 802.11 management frames

kali-logical-order/    → Metasploit-logial-order.md established the pattern: authorization
                        first, evidence discipline, attacker-action → blue-team-detection mapping
```

| Aircrack-ng stage | OSI focus | Prerequisite section |
|---|---|---|
| Monitor mode / channel hopping | L1 (RF, channels) | `ccnp.md` 6B channel table |
| Frame capture and reading airodump output | L2 (BSSID, frames, beacons) | `loftsallLayers.md` Part 3 (MAC/frame logic) |
| Handshake capture | L2/L7 (EAPOL 4-way exchange) | `loftsallLayers.md` Section I (TCP handshake analogy) |
| Offline dictionary attack | Cryptography (PBKDF2) | `network_security_engineer.md` Section 5A |
| Defensive recommendations | All of Part 7 | `ccnp.md` Section 6C |

---

# Part 1 — Wireless Fundamentals You Must Own First

---

## Section 1A — Where Wi-Fi Sits in Your Existing Mental Model

802.11 is Ethernet over radio. The mapping from what you already know:

| Ethernet concept (`loftsallLayers.md` Part 3) | 802.11 equivalent |
|---|---|
| NIC / MAC address | Wireless radio + MAC (same 48-bit format) |
| Switch forwarding by MAC table | AP forwarding to associated clients |
| Frames with src/dst MAC | 802.11 frames with three address fields (adds BSSID/AP) |
| Collision domain / duplex | Shared radio medium, CSMA/CA (collision *avoidance*) |
| Cable = the medium | Channel = the medium |

**Channels (`ccnp.md` Section 6B, applied here):**
- 2.4 GHz: only channels **1, 6, 11** are non-overlapping — an auditor checks channel congestion with exactly this table
- 5 GHz: many non-overlapping channels (36, 40, 44, 48, …)
- You must be **on the target's channel** to capture its traffic — same logic as matching `show interfaces trunk` VLANs before blaming a trunk

---

## Section 1B — The Frames an Auditor Reads

| Frame type | Purpose | Auditing relevance |
|---|---|---|
| Beacon | AP broadcasts its existence (SSID, channel, encryption suites) | How `airodump-ng` discovers and lists APs |
| Probe request/response | Client hunts for known SSIDs | Reveals hidden SSIDs and client history |
| Association/authentication | Client joins the AP | The state a deauth forcibly tears down |
| Data frames | Carries traffic (like Ethernet payload frames) | Capture volume; EAPOL lives here |
| EAPOL (4-way handshake) | Key exchange when a client joins WPA2 | **The artifact an audit needs to test passphrase strength** |

**Encryption timeline you must be fluent in (`ccnp.md` 6C):**
```
WEP   — RC4 with flawed IV usage      → broken years ago (Part 6)
WPA   — TKIP stopgap                   → deprecated
WPA2  — AES-CCMP, PSK or 802.1X        → passphrase is the weak link when PSK
WPA3  — SAE replaces PSK               → resists offline dictionary attacks entirely
```

---

# Part 2 — The Suite: What Each Tool Does

---

Aircrack-ng is not one program but a workflow of cooperating tools, exactly like Metasploit is a framework of module types:

| Tool | Role | Metasploit analogy |
|---|---|---|
| `airmon-ng` | Puts the wireless adapter into monitor mode | Turning on the DB/workspace |
| `airodump-ng` | Captures and displays wireless traffic | `db_nmap` — discovery that records evidence |
| `aireplay-ng` | Injects frames (deauth, fake auth, replay) | auxiliary modules that generate traffic |
| `aircrack-ng` | Offline passphrase cracking of captured handshakes | post-processing of captured evidence |
| `packetforge-ng` | Crafts raw frames for WEP-era tests | msfvenom's hand-crafted sibling |
| `airolib-ng` | Pre-computes PMK tables for large audits | wordlist/credential store |
| `airbase-ng` | Creates soft APs (evil-twin practice) | rogue device — **own-lab only** |

The audit pipeline, in one line:
```
airmon-ng (enable listening) → airodump-ng (discover + capture) → aireplay-ng (generate the handshake event) → aircrack-ng (test the passphrase offline)
```

---

# Part 3 — Lab Setup: Build Your Own Audit Range

---

## Section 3A — Hardware Requirement

Built-in laptop Wi-Fi cards almost never support both **monitor mode** and **frame injection**. Classic supported chipsets: Atheros `ath9k`, Ralink `rt2800usb`, Realtek `rtl8812au` (driver install needed).

**Verify before anything else — this is your `show ip interface brief` moment:**
```
iw list | grep -A 5 "Supported interface modes"
        # want: monitor listed
iw list | grep -i "bands\|frequencies"        # confirm 2.4 + 5 GHz coverage
iwconfig / ip link                            # note your interface name (e.g. wlan0)
```

---

## Section 3B — The Practice Range

```
Your own lab AP          ← deliberately set a weak passphrase for dictionary testing
   ↑
Kali with supported adapter
   ↑
Optional: second client device (phone/laptop) you also own, to associate/disassociate
```
Set the AP to **WPA2-PSK with a passphrase from your wordlist** for the capture exercise, then repeat with a strong random passphrase to *watch the audit fail* — the failure is the lesson.

---

# Part 4 — Discovery: Monitor Mode and Reading the Air

---

## Section 4A — Enable Monitor Mode

```
sudo airmon-ng check kill        # stop NetworkManager/wpa_supplicant from fighting for the card
sudo airmon-ng start wlan0       # creates monitor interface, typically wlan0mon
iwconfig                         # confirm "Mode: Monitor"
```

Cleanup afterward (always restore — lab discipline from the Metasploit guide):
```
sudo airmon-ng stop wlan0mon
sudo systemctl start NetworkManager
```

---

## Section 4B — Read the Air with airodump-ng

```
sudo airodump-ng wlan0mon
```
Learn every column — this output is the wireless equivalent of `show mac address-table`:

| Column | Meaning | Audit use |
|---|---|---|
| BSSID | AP's MAC | the target identifier you copy into every later command |
| PWR | Signal strength | proximity/quality of your capture position |
| Beacons / Data | frame counts | busy AP; data matters for capture |
| CH / MB / ENC / CIPHER / AUTH | channel, rate, encryption suite | pick WPA2 CCMP PSK targets; note channel |
| ESSID | Network name | confirm it's **your** lab SSID before proceeding |
| STATION (lower pane) | Associated client MACs | which client you'll ask to re-associate |

Lock onto one target AP and write evidence to disk:
```
sudo airodump-ng wlan0mon \
        --band a                         # or -c <channel> to match the target
sudo airodump-ng -c 6 --bssid <YOUR-AP-MAC> \
        -w lab-capture wlan0mon          # -w writes .cap files with timestamped names
```
The `.cap` file is your evidence artifact — treat it like Metasploit `loot`.

---

# Part 5 — Handshake Capture on Your Own Network

---

## Section 5A — What You Are Actually Doing

To audit a WPA2-PSK passphrase, you need the four EAPOL messages exchanged **when a client joins**. There is nothing to "find later" — the handshake only exists at association time, so an audit either waits for a client to (re)join or politely forces one to rejoin. On your own lab network, you choose the second:

```
WPA2 4-way handshake (mirrors the TCP three-way handshake intuition):
  AP → client : nonce (ANonce)          }  these four EAPOL frames are what
  client → AP : nonce + MIC (SNonce)    }  airodump flags as "WPA handshake: <BSSID>"
  AP → client : encrypted key material }
  client → AP : ACK                     }
```

---

## Section 5B — The Capture Workflow (your AP, your client)

```
# 1. Terminal A — capture locked to your AP, writing evidence
sudo airodump-ng -c 6 --bssid <YOUR-AP-MAC> -w lab-capture wlan0mon

# 2. Terminal B — deauthenticate YOUR OWN client to trigger a rejoin
sudo aireplay-ng --deauth 1 -a <YOUR-AP-MAC> -c <YOUR-CLIENT-MAC> wlan0mon

# 3. Watch Terminal A for the success indicator:
#    "WPA handshake: <YOUR-AP-MAC>"      ← capture complete; stop both tools
```

**Why this works — and why PMF ends it:** the deauth is an *unauthenticated* management frame, so anyone can spoof it (same spoofing logic as ARP poisoning — `network_security_engineer.md` Section 2C). WPA3's Protected Management Frames authenticate management frames, which is why the defense table in Part 8 lists PMF directly against this step.

**Failures read like troubleshooting routing** — check, in order: monitor mode still active (`iwconfig`), correct channel (`-c` matches AP), correct BSSID, adapter within range (PWR column), driver supports injection (`aireplay-ng --test wlan0mon`).

---

# Part 6 — Offline Passphrase Audit with aircrack-ng

---

## Section 6A — The Cracking Step

```
aircrack-ng -w /usr/share/wordlists/rockyou.txt lab-capture-01.cap
```
- `-w` — wordlist (Kali ships candidates under `/usr/share/wordlists/`; larger curated lists exist for serious audits)
- Successful output prints the recovered passphrase in clear text, plus the master key (PMK)
- On failure the honest result is "passphrase not found in wordlist" — meaning the passphrase survived that dictionary, which is a **pass** for the network owner

Multi-capture and PMK reuse tooling for larger audits:
```
aircrack-ng -w list1.txt,list2.txt *.cap     # comma-separated lists, all captures
airolib-ng precomputed-db --import passwd candidates.txt    # precompute stage for big jobs
```

---

## Section 6B — Why Wordlists Work: Key Derivation

This is the cryptographic heart, worth understanding rather than copying:

```
passphrase + SSID → PBKDF2-HMAC-SHA1, 4096 iterations → PMK (pairwise master key)
```
- The passphrase is stretched with a deliberately slow key-derivation function, and it is salted with the **SSID** — so two networks with the same passphrase produce different PMKs (precomputed tables must be per-SSID)
- 4096 iterations make each guess expensive; audits therefore rely on **candidate quality**, not brute force — a long random passphrase is computationally out of reach
- WPA3 replaces this PSK dance with **SAE** (Simultaneous Authentication of Equals): no offline verifiable secret is ever broadcast, so dictionary attacks against captured handshakes stop working entirely — the single most important defensive line in Part 8

**Reporting rule:** for an authorized audit, "recovered passphrase: correcthorsebattery" is a *finding with evidence*; "not recovered" is also a finding — record both outcomes per `network_security_engineer.md` Section 8A logging discipline.

---

# Part 7 — Legacy Protocols You Must Recognize (and Retire)

## WEP — a Cryptographic History Lesson

WEP reuses the RC4 stream cipher with too-short initialization vectors. IV collisions leak key material passively; large captures (aircrack needs roughly tens of thousands of IVs) recover the static WEP key outright. No modern network should present `ENC WEP` in an airodump scan — if your audit sees it, that IS the finding, and the remediation is "replace the AP configuration," full stop.

## WPS PIN — Brute-Forceable by Design

WPS's 8-digit PIN splits into independently checkable halves (`reaver`/`bully` tool family target this on supported routers). Defense is one line: **disable WPS** — both `network_security_engineer.md` Section 7A and every hardening standard say the same.

## Open Networks and Evil Twins

`airbase-ng` and hostapd can impersonate an SSID (evil-twin practice — `network_security_engineer.md` Section 7A). Client-side cautions (certificate warnings, portal URLs) are the detection story there; enterprise networks answer with 802.1X so users authenticate the network, not vice versa.

---

# Part 8 — The Defensive Map (Both Sides of the Same Coin)

Every audit technique has a concrete countermeasure, most of which you already own in your other files:

| Auditing technique (this file) | Defense | Where it's covered |
|---|---|---|
| Beacon/probe enumeration | Don't leak more than needed; hide-SSID adds ~nothing (probes still leak) — rely on real controls | `ccnp.md` 6A |
| Weak PSK dictionary recovery | Long random passphrase (16+ chars) or **WPA3-SAE**; enterprise = WPA2/3-Enterprise (802.1X) | `ccnp.md` 6C |
| Deauth-forced handshake capture | **PMF / 802.11w required**; WPA3 mandates it | `network_security_engineer.md` 7B |
| Deauth as a DoS | Same PMF; detect deauth storms via WLC monitoring | `network_security_engineer.md` 7A |
| Evil twin / rogue AP | WLC rogue classification + containment; 802.1X mutual auth | `ccnp.md` 6A, `security file` 7B |
| WPS PIN brute force | Disable WPS on every AP | `security file` 7A |
| WEP anything | Replace with AES/WPA2 minimum; WEP = automatic critical finding | `ccnp.md` 6C |
| Client capture/credential exposure | Segment guest SSIDs from corporate VLANs; per-user credentials via ISE | `ccnp.md` 6A, `security file` 6B |
| Audit evidence handling | Scope + cleanup + reporting discipline | Metasploit guide Parts 8–9 |

**WLAN hardening checklist distilled from everything above:**
```
[ ] WPA3 where supported; WPA2-AES minimum otherwise; WEP/WPA-TKIP = replace now
[ ] PSK ≥ 16 random chars — or move to WPA2/3-Enterprise (802.1X + RADIUS/ISE)
[ ] PMF required (802.11w) to kill deauth DoS and forced-handshake capture
[ ] WPS disabled on every AP, verified not just assumed
[ ] Guest SSID segmented into its own VLAN (Part 2 VLANs) — treat it as DMZ (`security file` 4B)
[ ] WLC rogue AP detection enabled; review rogue alerts weekly
[ ] Wireless included in the Part 10 hardening checklist and in NetFlow/SIEM scope
```

---

# Part 9 — Command Quick Reference

```
-- Preconditions --
iw list                      # chipset modes/bands — verify monitor support
airmon-ng check kill         # free the card from NetworkManager
airmon-ng start wlan0        # create wlan0mon (monitor mode)
iwconfig                    # confirm Mode: Monitor

-- Discovery --
airodump-ng wlan0mon                          # survey: APs + clients
airodump-ng -c <ch> --bssid <AP> -w <name> wlan0mon   # locked capture to .cap

-- Traffic generation (your own network/client only) --
aireplay-ng --test wlan0mon                   # injection capability test
aireplay-ng --deauth <n> -a <AP> -c <CLIENT> wlan0mon   # force client rejoin

-- Offline analysis --
aircrack-ng -w <wordlist> <capture.cap>       # passphrase audit
aircrack-ng -w l1.txt,l2.txt *.cap             # multi-list, multi-capture
airolib-ng <db> --import passwd <file>         # PMK precompute stage

-- Cleanup / restore --
airmon-ng stop wlan0mon
systemctl start NetworkManager
```

---

## Golden Rules for This Suite

> **Audit only what you own or what's in signed scope.** Radio reaches farther than authorization — that fact is the reason this rule leads the file.

> **Verify the adapter before blaming the tools.** Monitor mode + injection support (`iw list`, `aireplay-ng --test`) is the wireless equivalent of `up/up` on an interface.

> **Lock the capture to your target before writing evidence.** Channel, BSSID, `-w` capture file — an unlocked capture is noise, and evidence you can't attribute is a finding you can't report.

> **Report failures too.** "Passphrase not recovered" and "no weak suites found" are positive audit outcomes — record them with the same discipline as recoveries.

> **Every attack you rehearse has a defense you can deploy.** Deauth ends at PMF; dictionary attacks end at WPA3-SAE or long passphrases; evil twins end at 802.1X and rogue detection. Learn each pair together — that pairing is the whole value of this guide in your existing study path.
