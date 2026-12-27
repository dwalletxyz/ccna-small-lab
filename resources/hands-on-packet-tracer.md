# Hands-On Packet Tracer — Complete CCNA Lab Guide

> 76 labs covering every CCNA exam domain. Each lab includes topology overview,
> step-by-step IOS commands, verification steps, real-world use cases,
> troubleshooting tips, and exam hints.
>
> Lab files: `/home/hakara/Downloads/CCNA Lab Series Course Files/`

---

## Table of Contents

### Router Security & Basic Config
- [Lab 001 — Basic Router Security Configuration 1](#lab-001--basic-router-security-configuration-1)
- [Lab 002 — Basic Router Security Configuration 2](#lab-002--basic-router-security-configuration-2)
- [Lab 003 — Basic Router Security Configuration 3](#lab-003--basic-router-security-configuration-3)
- [Lab 010 — Local Username-Password Database](#lab-010--local-username-password-database)
- [Lab 011 — Message of the Day and Login Banners](#lab-011--message-of-the-day-and-login-banners)
- [Lab 015 — System Configuration Dialog](#lab-015--system-configuration-dialog)
- [Lab 016 — Loopback Interface Configuration](#lab-016--loopback-interface-configuration)
- [Lab 041 — Password Recovery, Configuration Backup, IOS Upgrade](#lab-041--password-recovery-configuration-backup-ios-upgrade)

### VLANs & Switching
- [Lab 005 — VLAN Configuration](#lab-005--vlan-configuration)
- [Lab 006 — VLAN Configuration Trunk Encapsulation](#lab-006--vlan-configuration-trunk-encapsulation)
- [Lab 012 — Naming VLANs](#lab-012--naming-vlans)
- [Lab 045 — DTP](#lab-045--dtp)
- [Lab 046 — VTP](#lab-046--vtp)
- [Lab 047 — VTP Troubleshooting](#lab-047--vtp-troubleshooting)
- [Lab 048 — STP](#lab-048--stp)
- [Lab 049 — STP Election](#lab-049--stp-election)
- [Lab 050 — EtherChannel](#lab-050--etherchannel)
- [Lab 051 — EtherChannel Troubleshooting](#lab-051--etherchannel-troubleshooting)
- [Lab 052 — Inter-VLAN Routing (SVI, ROAS)](#lab-052--inter-vlan-routing-svi-roas)
- [Lab 053 — Inter-VLAN Routing Troubleshooting](#lab-053--inter-vlan-routing-troubleshooting)

### Inter-VLAN Routing
- [Lab 007 — Inter-VLAN Routing (ROAS)](#lab-007--inter-vlan-routing-roas)
- [Lab 008 — Inter-VLAN Routing (ROAS) Troubleshooting 1](#lab-008--inter-vlan-routing-roas-troubleshooting-1)
- [Lab 009 — Inter-VLAN Routing (ROAS) Troubleshooting 2](#lab-009--inter-vlan-routing-roas-troubleshooting-2)

### Remote Access
- [Lab 022 — Telnet](#lab-022--telnet)
- [Lab 023 — SSH](#lab-023--ssh)

### Port Security
- [Lab 017 — Port Security (Part 1)](#lab-017--port-security-part-1)
- [Lab 018 — Port Security (Part 2)](#lab-018--port-security-part-2)
- [Lab 019 — Port Security (Part 3)](#lab-019--port-security-part-3)

### CDP & LLDP
- [Lab 013 — CDP Part 1](#lab-013--cdp-part-1)
- [Lab 014 — CDP Part 2](#lab-014--cdp-part-2)
- [Lab 034 — LLDP](#lab-034--lldp)

### Routing
- [Lab 024 — Static Routing (Part 1)](#lab-024--static-routing-part-1)
- [Lab 025 — Static Routing (Part 2)](#lab-025--static-routing-part-2)
- [Lab 026 — Static Routing (Part 3)](#lab-026--static-routing-part-3)
- [Lab 027 — RIP (Part 1)](#lab-027--rip-part-1)
- [Lab 028 — RIP (Part 2)](#lab-028--rip-part-2)
- [Lab 054 — OSPF (Part 1, Single Area)](#lab-054--ospf-part-1-single-area)
- [Lab 055 — OSPF (Part 2, Multi-Area)](#lab-055--ospf-part-2-multi-area)
- [Lab 056 — OSPF Troubleshooting](#lab-056--ospf-troubleshooting)
- [Lab 057 — OSPFv3 for IPv6](#lab-057--ospfv3-for-ipv6)
- [Lab 058 — EIGRP](#lab-058--eigrp)
- [Lab 059 — EIGRP Troubleshooting](#lab-059--eigrp-troubleshooting)
- [Lab 060 — EIGRP for IPv6](#lab-060--eigrp-for-ipv6)

### ACLs
- [Lab 029 — Standard ACLs (ACLs Part 1)](#lab-029--standard-acls-acls-part-1)
- [Lab 030 — Extended ACLs (ACLs Part 2)](#lab-030--extended-acls-acls-part-2)
- [Lab 031 — Named ACLs (ACLs Part 3)](#lab-031--named-acls-acls-part-3)
- [Lab 071 — IPv4 and IPv6 ACLs](#lab-071--ipv4-and-ipv6-acls)
- [Lab 072 — ACL Troubleshooting](#lab-072--acl-troubleshooting)

### Network Services
- [Lab 032 — NTP (Part 1)](#lab-032--ntp-part-1)
- [Lab 033 — NTP (Part 2)](#lab-033--ntp-part-2)
- [Lab 035 — DHCP](#lab-035--dhcp)
- [Lab 036 — DNS](#lab-036--dns)
- [Lab 040 — Syslog](#lab-040--syslog)
- [Lab 042 — IPv6](#lab-042--ipv6)

### NAT
- [Lab 037 — Static NAT](#lab-037--static-nat)
- [Lab 038 — Dynamic NAT](#lab-038--dynamic-nat)
- [Lab 039 — PAT](#lab-039--pat)

### WAN & Tunneling
- [Lab 004 — Basic Serial Connection Configuration](#lab-004--basic-serial-connection-configuration)
- [Lab 061 — PPP with PAP and CHAP](#lab-061--ppp-with-pap-and-chap)
- [Lab 062 — PPP Troubleshooting](#lab-062--ppp-troubleshooting)
- [Lab 063 — MultiLink PPP](#lab-063--multilink-ppp)
- [Lab 064 — PPPoE](#lab-064--pppoe)
- [Lab 065 — GRE](#lab-065--gre)
- [Lab 066 — GRE Troubleshooting](#lab-066--gre-troubleshooting)

### BGP
- [Lab 067 — BGP](#lab-067--bgp)
- [Lab 068 — BGP Troubleshooting](#lab-068--bgp-troubleshooting)

### High Availability
- [Lab 069 — HSRP](#lab-069--hsrp)
- [Lab 070 — HSRP Troubleshooting](#lab-070--hsrp-troubleshooting)
- [Lab 074 — IP SLA](#lab-074--ip-sla)

### Monitoring & Management
- [Lab 040 — Syslog](#lab-040--syslog)
- [Lab 073 — SPAN](#lab-073--span)
- [Lab 074 — IP SLA](#lab-074--ip-sla)

### Review Labs
- [Lab 020 — Review Configuration Lab 1](#lab-020--review-configuration-lab-1)
- [Lab 021 — Review Troubleshooting Lab 1](#lab-021--review-troubleshooting-lab-1)
- [Lab 043 — Review Configuration Lab 2](#lab-043--review-configuration-lab-2)
- [Lab 044 — Review Troubleshooting Lab 2](#lab-044--review-troubleshooting-lab-2)
- [Lab 075 — Review Configuration Lab 3](#lab-075--review-configuration-lab-3)
- [Lab 076 — Review Troubleshooting Lab 3](#lab-076--review-troubleshooting-lab-3)

---
