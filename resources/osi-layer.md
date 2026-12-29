## What is CCNA?

**CCNA = Cisco Certified Network Associate**

It's an entry-level networking certification made by Cisco. It proves you understand how networks are built, configured, and troubleshot. It's one of the most recognized certifications in IT — employers worldwide look for it when hiring network engineers, sysadmins, and IT support roles.

The exam code is **200-301**. One exam, covering everything from IP addressing to security basics to automation.

---

## What else do you need besides Packet Tracer?

**To study and pass CCNA:**

| What | Why you need it |
|---|---|
| **Cisco NetAcad account** (free) | Official courses, labs, and practice exams at netacad.com |
| **Packet Tracer** (free with NetAcad) | Simulate networks without real hardware |
| **A study book** | "CCNA 200-301 Official Cert Guide" by Wendell Odom is the standard |
| **Subnetting practice** | A huge part of the exam — sites like subnettingpractice.com help |
| **CLI practice** | Typing commands until they're muscle memory |
| **GNS3 or EVE-NG** (optional) | More advanced simulators if you want real IOS images beyond Packet Tracer |

**To work as a network engineer after CCNA:**

| What | Why |
|---|---|
| **Real hardware experience** | Cisco switches/routers — even old used ones from eBay are good practice |
| **Linux basics** | Most servers run Linux; `ip`, `ping`, `traceroute`, `ssh` are daily tools |
| **Wireshark** | Packet capture tool — lets you see actual network traffic at every OSI layer |
| **Basic security knowledge** | Firewalls, ACLs, VPNs — covered lightly in CCNA, deeply in CCNP/Security |
| **Python basics** (optional but growing) | Network automation is now part of CCNA 200-301 |

---

## Does CCNA cover all 7 OSI layers?

**Yes — all 7 layers are in the CCNA syllabus**, but not equally. Here's how much attention each layer gets:

| Layer | Coverage in CCNA | What you study |
|---|---|---|
| **1 — Physical** | Medium | Cable types, copper vs fiber, Wi-Fi standards, interface states |
| **2 — Data Link** | **Heavy** | Ethernet, MAC addresses, VLANs, STP, EtherChannel, ARP |
| **3 — Network** | **Very heavy** | IP addressing, subnetting, IPv4, IPv6, routing protocols (OSPF, static routes) |
| **4 — Transport** | Medium | TCP vs UDP, port numbers, three-way handshake, flow control |
| **5 — Session** | Light | Concept only — SSH sessions, Telnet sessions, NetBIOS |
| **6 — Presentation** | Light | Concept only — encryption, encoding, SSL/TLS basics |
| **7 — Application** | Medium | DNS, DHCP, HTTP/HTTPS, FTP, NTP, SNMP, Syslog |

**Layers 2 and 3 get the most exam questions.** Subnetting alone can be 15–20% of the exam. Layers 5 and 6 are mostly "know what they do" — you won't get deep CLI questions about them.

---

**Short version:** CCNA is your foundation for everything networking. The 7 OSI layers are the framework the entire certification is built on — every topic maps back to one of those layers.