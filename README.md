# AusCore Logistics — Enterprise Network Project

> Multi-site enterprise network design and simulation built in Cisco Packet Tracer for AusCore Logistics Pty Ltd, a fictional Australian logistics company.

![Project Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue)
![Phases](https://img.shields.io/badge/Phases-14-orange)

---

## Project Overview

This project simulates a production-grade enterprise network including:
- Hub-and-spoke WAN topology across 4 Australian cities
- OSPF multi-area dynamic routing
- VLAN segmentation with HSRP gateway redundancy
- DHCP, DNS, Active Directory integration
- ACL security policies
- Layer 2 hardening (Port Security, DHCP Snooping, DAI)
- NAT/PAT for internet access
- 802.1X port authentication with RADIUS

**Built by:** Raminderjeet Dhillon
**Tool:** Cisco Packet Tracer 8.x
**OS:** Linux Mint

---

## Network Architecture

### Sites

| Site | Role | Network | Router ID |
|---|---|---|---|
| Perth | HQ — Hub | 10.1.0.0/16 | 1.1.1.1 |
| Melbourne | Branch | 10.2.0.0/16 | 2.2.2.2 |
| Sydney | Branch | 10.3.0.0/16 | 3.3.3.3 |
| Brisbane | Branch | 10.4.0.0/16 | 4.4.4.4 |

### WAN Topology

- Hub-and-spoke with Perth HQ as central hub
- Serial WAN links with /30 subnets
- Perth → Melbourne: 172.16.0.0/30
- Perth → Sydney: 172.16.0.4/30
- Perth → Brisbane: 172.16.0.8/30

### Per-Site Infrastructure

- 1x Edge Router (Cisco 2911)
- 2x Layer 3 Core Switches (Cisco 3560) — HSRP redundant pair
- 6x Access Switches (Cisco 2960) — one per department
- 12x End-user PCs (2 per department)
- 3–6x Servers (DC, DHCP, File, SIEM, RADIUS)

---

## VLAN Design

| VLAN | Name | Subnet | Trust Level |
|---|---|---|---|
| 10 | IT | 10.X.10.0/24 | High |
| 20 | HR | 10.X.20.0/24 | High |
| 30 | Finance | 10.X.30.0/24 | Very High |
| 40 | Sales | 10.X.40.0/24 | Medium |
| 50 | Operations | 10.X.50.0/24 | Medium |
| 60 | Management | 10.X.60.0/24 | Very High |
| 70 | Voice | 10.X.70.0/24 | Medium |
| 80 | Guest | 10.X.80.0/24 | Untrusted |
| 90 | Net-Mgmt | 10.X.90.0/24 | Very High |
| 100 | Servers | 10.X.100.0/24 | High |

*X = site octet: Perth=1, Melbourne=2, Sydney=3, Brisbane=4*

---

## IP Addressing Scheme

Structured pattern: **10.SITE.VLAN.HOST**

Examples:
- `10.1.30.55` → Perth, Finance VLAN, host .55
- `10.4.10.22` → Brisbane, IT VLAN, host .22
- `.1` → HSRP Virtual IP (gateway)
- `.2` → Core SW1 SVI
- `.3` → Core SW2 SVI
- `.50–.254` → DHCP range (end devices)

---

## Server Infrastructure

### Perth HQ Servers

| Server | IP | Role |
|---|---|---|
| DC1 | 10.1.100.10 | Primary Domain Controller + Primary DNS |
| DC2 | 10.1.100.11 | Secondary DC + Secondary DNS |
| DHCP-PERTH | 10.1.100.12 | DHCP Server |
| FILE-PERTH | 10.1.100.13 | File Server + Email + FTP |
| SIEM-PERTH | 10.1.100.14 | SIEM / Syslog Server |
| RADIUS-PERTH | 10.1.100.15 | RADIUS / 802.1X Server |
| WEB-INTRANET | 10.1.100.20 | Internal Web Server |

### Branch Servers (per site)

| Server | Melbourne | Brisbane | Sydney |
|---|---|---|---|
| RODC | 10.2.100.10 | 10.4.100.10 | 10.3.100.10 |
| DHCP | 10.2.100.11 | 10.4.100.11 | 10.3.100.11 |
| File | 10.2.100.12 | 10.4.100.12 | 10.3.100.12 |

---

## Active Directory Structure

> **Note:** AD DS is documented here as a production design. Cisco Packet Tracer does not support full Windows Server AD DS. This represents the implementation that would be deployed on Windows Server 2019/2022 in a real environment.

### Domain
- **Domain Name:** auscore.local
- **Functional Level:** Windows Server 2016+

### OU Structure

```
auscore.local
├── OU=Perth
│   ├── OU=IT
│   ├── OU=HR
│   ├── OU=Finance
│   ├── OU=Sales
│   ├── OU=Operations
│   └── OU=Management
├── OU=Melbourne (same 6 child OUs)
├── OU=Brisbane  (same 6 child OUs)
└── OU=Sydney    (same 6 child OUs)
```

### Security Groups

24 Global Security Groups — one per department per site:

| Site | Groups |
|---|---|
| Perth | Perth-IT, Perth-HR, Perth-Finance, Perth-Sales, Perth-Operations, Perth-Management |
| Melbourne | Mel-IT, Mel-HR, Mel-Finance, Mel-Sales, Mel-Operations, Mel-Management |
| Brisbane | Bne-IT, Bne-HR, Bne-Finance, Bne-Sales, Bne-Operations, Bne-Management |
| Sydney | Syd-IT, Syd-HR, Syd-Finance, Syd-Sales, Syd-Operations, Syd-Management |

### GPOs

| GPO | Scope | Key Settings |
|---|---|---|
| Password-Policy | Domain-wide | 12 char min, complexity, 90 day expiry |
| Desktop-Lockdown | Finance + HR | Disable USB, restrict Control Panel |
| Software-Deployment | IT OU | Push admin tools |
| Screensaver-Lock | All users | Lock after 10 min idle |
| Drive-Mapping | All users | H: home drive, S: shared dept drive |
| Audit-Policy | DCs | Auth logging, object access |

---

## Security Implementation

### ACL Policies (Phase 9)

| Policy | Rule |
|---|---|
| FINANCE-PROTECT | Only IT and Management VLANs can reach Finance |
| GUEST-RESTRICT | Guest VLAN blocked from all internal networks |
| MGMT-PROTECT | Only IT VLAN can SSH/HTTPS to Management |

### Layer 2 Hardening (Phase 10)

| Feature | Protection Against |
|---|---|
| Port Security (max 2 MACs, sticky, shutdown) | MAC flooding attacks |
| BPDU Guard | Rogue switch insertion |
| DHCP Snooping | Rogue DHCP servers |
| Dynamic ARP Inspection | ARP spoofing / MITM |
| Native VLAN 999 (unused) | VLAN hopping attacks |

### 802.1X with RADIUS (Phase 11)

- AAA configured on core switches
- RADIUS server at 10.1.100.15
- Port authentication before network access granted

> **Note:** Full `dot1x port-control auto` per-port enforcement requires real Cisco Catalyst hardware running IOS 15.x+. Packet Tracer has limited dot1x port-level command support.

---

## Routing Configuration

### OSPF Multi-Area

| Area | Networks | Role |
|---|---|---|
| Area 0 | 172.16.0.0/30, /30, /30 | WAN Backbone |
| Area 1 | 10.1.0.0/16 | Perth |
| Area 2 | 10.2.0.0/16 | Melbourne |
| Area 3 | 10.3.0.0/16 | Sydney |
| Area 4 | 10.4.0.0/16 | Brisbane |

### HSRP Redundancy

- CORE-SW1: Priority 110 (Active)
- CORE-SW2: Priority 90 (Standby)
- Virtual IPs: 10.X.VLAN.1 per VLAN
- Preempt enabled on all groups

---

## NAT/PAT Configuration (Phase 13)

- PAT configured on ROUTER-PERTH Gig0/2
- Public IP: 203.0.113.1
- All internal 10.0.0.0/8 traffic translated via overload
- Default route propagated via OSPF to all sites

---

## Packet Tracer Limitations vs Production

The following features are documented as production designs but have simulator limitations:

| Feature | Packet Tracer Limitation | Production Implementation |
|---|---|---|
| Active Directory DS | Server-PT doesn't support real AD DS | Windows Server 2019/2022 with AD DS role |
| 802.1X per-port | `dot1x port-control auto` not supported | Cisco Catalyst 2960-X/3560-X with IOS 15.x+ |
| IPSec VPN | `crypto isakmp` not supported on 2911 in PT | GNS3/EVE-NG or real hardware |
| MX DNS Records | DNS service doesn't support MX type | Windows DNS Server / BIND |
| GPO / Kerberos | Not available in Server-PT | Windows Server with AD DS + Group Policy |

---

## Project Phases

| Phase | Description | Status |
|---|---|---|
| 1 | Physical topology — 4 sites, 36+ devices, cabling | ✅ Complete |
| 2 | Device hardening — SSH v2, encrypted passwords, banners | ✅ Complete |
| 3 | WAN IPs, OSPF multi-area routing, loopbacks | ✅ Complete |
| 4 | VLANs, trunking, SVIs, HSRP redundancy | ✅ Complete |
| 5 | DHCP scopes, ip helper-address relay, lease times | ✅ Complete |
| 6 | Static IPs on servers, access switch configs | ✅ Complete |
| 7 | DNS server, A records, hostname resolution | ✅ Complete |
| 8 | HTTP web server, email server, FTP service | ✅ Complete |
| 9 | ACL security policies — Finance, Guest, Management | ✅ Complete |
| 10 | Layer 2 hardening — Port Security, DHCP Snooping, DAI | ✅ Complete |
| 11 | 802.1X RADIUS authentication | ✅ Complete |
| 12 | IPSec VPN | ⚠️ PT Limitation |
| 13 | NAT/PAT internet access | ✅ Complete |
| 14 | Final verification suite | ✅ Complete |

---

## Screenshots

| # | Screenshot | Description |
|---|---|---|
| 01 | 01-topology/01-full-topology.png | Full 4-site topology |
| 02 | 02-ospf-routing/02-ospf-neighbors-perth.png | OSPF neighbors FULL state |
| 03 | 02-ospf-routing/03-ospf-route-table-perth.png | Complete OSPF route table |
| 04 | 03-vlans-hsrp/04-vlan-brief-perth.png | All VLANs created |
| 05 | 03-vlans-hsrp/05-hsrp-active-perth.png | HSRP Active/Standby |
| 06 | 04-dhcp/06-dhcp-pool-perth.png | DHCP pools configured |
| 07 | 04-dhcp/07-dhcp-pc-ip-perth.png | PC receiving IP via DHCP |
| 08 | 05-dns/08-dns-records-dc1.png | DNS records on DC1 |
| 09 | 05-dns/09-nslookup-test.png | DNS resolution working |
| 10 | 06-acls/10-acl-list-perth.png | ACL policies applied |
| 11 | 06-acls/11-acl-finance-blocked.png | Finance ACL blocking Sales |
| 12 | 06-acls/12-acl-it-allowed.png | IT allowed to Finance |
| 13 | 07-layer2-security/13-port-security.png | Port security active |
| 14 | 07-layer2-security/14-dhcp-snooping.png | DHCP snooping enabled |
| 15 | 08-nat/15-nat-config.png | NAT statistics |
| 16 | 08-nat/16-nat-interfaces.png | NAT inside/outside interfaces |
| 17 | 09-final-tests/17-cross-site-ping-perth-mel.png | Cross-site ping working |

---

## Skills Demonstrated

- **Routing & Switching:** OSPF multi-area, HSRP, Rapid PVST+, VLANs, 802.1Q trunking, inter-VLAN routing
- **WAN:** Hub-and-spoke design, point-to-point /30 links, OSPF redistribution of static routes
- **Network Services:** DHCP with relay, DNS hierarchical resolution, HTTP, FTP, Email
- **Directory Services:** AD DS design, RODC, OU hierarchy, GPO policy, Kerberos auth flow
- **Security:** ACLs, VLAN segmentation, native VLAN hardening, SSH v2, DHCP Snooping, DAI, Port Security, 802.1X/RADIUS, NAT/PAT
- **Troubleshooting:** OSPF black holes, HSRP convergence, default route propagation, VLAN mismatch resolution
- **Documentation:** IP scheme design, network diagrams, runbooks, GitHub portfolio

---

## How to Open the Simulation

1. Install **Cisco Packet Tracer 8.x** or higher
2. Clone this repository:
```bash
git clone git@github.com:Raminder14/AusCore-Enterprise-Network.git
```
3. Open `AusCore-Enterprise-Network.pkt` in Packet Tracer
4. Click any device → CLI tab to inspect configurations

---

## Author

**Raminderjeet Dhillon**
SysAdmin & Ethical Hacking Student

[![GitHub](https://img.shields.io/badge/GitHub-Raminder14-black?logo=github)](https://github.com/Raminder14)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Raminderjeet%20Dhillon-blue?logo=linkedin)](https://linkedin.com/in/raminderjeet-dhillon-220445136)

---

## License

This project is for educational and portfolio demonstration purposes.
