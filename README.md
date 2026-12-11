# Secure Corporate Network Design for a Small Company

A defence-in-depth network for a fictional small company, **SecureCorp Ltd.**, built and tested in Cisco Packet Tracer. The design protects a headquarters LAN and a branch office with layered controls: VLAN segmentation and ACLs, access-layer (Layer 2) security, hardened device management, a Cisco ASA firewall with a DMZ, NAT/PAT at the edge, and a site-to-site IPsec VPN between the two sites.

Course project for **Cybersecurity Essentials**, WSIiZ Rzeszów.

![Network topology](images/topology-diagram.png)

## Repository contents

| Path | Contents |
|------|----------|
| [`report/`](report/) | Full project report (PDF and Word) |
| [`packet-tracer/SecureCorp_Network_Malak_Alizada.pkt`](packet-tracer/) | Packet Tracer file with the complete working network |
| [`configs/`](configs/) | CLI configuration for every network device |
| [`images/`](images/) | Topology diagram and 24 verification screenshots |
| [`docs/`](docs/) | Step-by-step build guide (in Azerbaijani) |

## Topology overview

- **R-HQ** (Cisco 2911): HQ edge router, NAT/PAT and IPsec VPN endpoint
- **ASA-FW** (ASA 5506-X): stateful firewall with `outside` (0), `dmz` (50) and `inside` (100) zones
- **DSW1** (Catalyst 3560): core multilayer switch, inter-VLAN routing, DHCP, ACLs
- **ASW1 / ASW2** (Catalyst 2960): access switches for end users
- **DMZ**: public web and DNS server (`www.securecorp.local`)
- **Branch office**: R-BR router and S-BR switch, connected to HQ over the VPN
- **ISP**: simulated Internet with a test host

## Security features

- **VLAN segmentation**: separate VLANs for Administration, Sales, Guests, Servers and Management, plus a parking VLAN for unused ports and a dedicated native VLAN
- **Inter-VLAN ACLs**: Sales cannot reach Administration, guests are isolated from all internal networks and only get Internet and the public website
- **Port security**: sticky MAC addresses, maximum 1 per port, shutdown on violation
- **DHCP snooping**: only trusted uplinks may answer DHCP, blocking rogue DHCP servers
- **BPDU guard and PortFast** on access ports; unused ports shut down and moved to the parking VLAN
- **Management hardening**: SSH v2 only (Telnet disabled), local users with secrets, VTY access restricted to the Admin VLAN, login brute-force blocking, timeouts, banners
- **ASA firewall with DMZ**: security levels, `OUTSIDE-IN` ACL, inspection of HTTP and DNS, DMZ cannot initiate connections to the inside
- **NAT/PAT**: PAT for internal users, static NAT publishing the DMZ web server, VPN traffic exempt from NAT
- **Site-to-site IPsec VPN**: IKE phase 1 with AES-256 / SHA / DH group 5, ESP AES-256 with SHA-HMAC between HQ and the branch
- **Logging and time**: central syslog and NTP server

## Addressing summary

| Network | VLAN / link | Subnet | Gateway |
|---------|-------------|--------|---------|
| Administration | VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| Sales | VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| Guest | VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |
| Servers | VLAN 40 | 192.168.40.0/24 | 192.168.40.1 |
| Management | VLAN 99 | 192.168.99.0/24 | 192.168.99.1 |
| DSW1 to ASA inside | routed link | 10.0.1.0/30 | 10.0.1.1 |
| ASA outside to R-HQ | routed link | 10.0.0.0/30 | 10.0.0.1 |
| DMZ | ASA dmz | 172.16.1.0/24 | 172.16.1.1 |
| HQ WAN | R-HQ to ISP | 209.165.200.224/29 | 209.165.200.225 |
| Branch LAN | R-BR | 192.168.100.0/24 | 192.168.100.1 |
| Branch WAN | R-BR to ISP | 198.51.100.0/30 | 198.51.100.1 |
| Internet test network | ISP | 203.0.113.0/24 | 203.0.113.1 |

The public web server (172.16.1.10) is published as **209.165.200.227** through static NAT.

## Test results

All **17 verification tests passed**. Permitted traffic works and forbidden traffic is blocked:

| # | Test | Result |
|---|------|--------|
| T1 | Sales PC gets an address from DHCP | Passed |
| T2 | Admin reaches the file server | Passed |
| T3 | Admin pings a Sales PC | Passed |
| T4 | Sales to Admin blocked by ACL | Passed (blocked) |
| T5 | Sales reaches the file server | Passed |
| T6 | SSH/Telnet from Sales to DSW1 refused | Passed (refused) |
| T7 | SSH from the Admin VLAN to devices | Passed |
| T8 | Guest to internal networks blocked | Passed (blocked) |
| T9 | Guest opens the company website by name | Passed |
| T10 | Guest reaches the Internet via PAT | Passed |
| T11 | Internet user opens the public website via static NAT | Passed |
| T12 | SSH from the Internet to R-HQ refused | Passed (refused) |
| T13 | DMZ server cannot reach the inside | Passed (blocked) |
| T14 | Branch reaches the file server through the VPN | Passed |
| T15 | Branch to Admin VLAN blocked by the ASA | Passed (blocked) |
| T16 | Branch reaches the Internet via local NAT | Passed |
| T17 | Rogue PC puts the access port into err-disabled | Passed |

Screenshots for each test are in [`images/screenshots/`](images/screenshots/), and the full test table is in the report.

## Tools

- Cisco Packet Tracer 9.0.1

## Note on credentials

The passwords, secrets and VPN pre-shared key in `configs/` and in the `.pkt` file are **lab-only values** created for this simulation. They are not used on any real device and must never be reused in production.

## Author

**Malak Alizada**
Computer Science, WSIiZ (University of Information Technology and Management in Rzeszów)
