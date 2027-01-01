# University of Apex Multi-Campus Network Design

**Course:** CSE405 – Computer Networks (Fall-2026)  
**Institution:** East West University  
**Author:** Samin Jawad (2024-3-60-544)  
**Instructor:** Dr. Anisur Rahman, Associate Professor, Dept. of CSE  

---

## Overview

This project models a full-fledged, multi-subnet enterprise network for the **University of Apex** using **Cisco Packet Tracer**. The network interconnects six campuses via redundant serial links, uses **OSPF** for dynamic routing, centralizes IP assignment through a single **DHCP server**, and hosts an internal **DNS** and **Web Server** accessible across all campuses at `http://xyz.apexbd.edu`.

## Key Features & Architecture

- **Six Campus LANs:** Each campus has a router (`Router-PT`), a `2960-24TT` switch, and 3 wired PCs.
- **Wireless Access:** Campuses 01, 03, and 05 include an Access Point and a wireless laptop, each with its own dedicated SSID to prevent cross-campus IP assignment.
- **Centralized Server Room:** A dedicated LAN segment connected to Campus 01 (`FastEthernet1/0`) housing the DHCP, DNS, and Web servers.
- **Redundant Serial Topology:** 8 point-to-point serial links connecting the 6 campus routers (64 kbps clock rate on DCE ends), strictly following the project handout.
- **Dynamic Routing:** Single-area **OSPF** (Process ID `1`, Area `0`) configured across all six routers.
- **Centralized DHCP Relay:** A single DHCP server manages six address pools; each campus router uses `ip helper-address 192.168.200.50` to forward broadcast requests across subnets.
- **Future Growth:** Class C private `/24` networks are used throughout, with DHCP pools capped at 200 hosts per campus to reserve space for static devices and expansion.

### Device & Network Summary
- **Total Networks:** 15 (6 campus LANs, 1 server LAN, 8 serial links)
- **Total Devices:** 40 (6 routers, 7 switches, 3 access points, 18 wired PCs, 3 wireless laptops, 3 servers)

---

## IP Addressing Scheme

### LAN Subnets
| LAN | Network Address | Default Gateway | DHCP Pool Range | Wired PCs | Wireless Laptops |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Campus 01** | `192.168.100.0/24` | `192.168.100.254` | `192.168.100.10 – .209` | 3 | 1 |
| **Campus 02** | `192.168.101.0/24` | `192.168.101.254` | `192.168.101.1 – .200` | 3 | 0 |
| **Campus 03** | `192.168.102.0/24` | `192.168.102.254` | `192.168.102.1 – .200` | 3 | 1 |
| **Campus 04** | `192.168.103.0/24` | `192.168.103.254` | `192.168.103.1 – .200` | 3 | 0 |
| **Campus 05** | `192.168.104.0/24` | `192.168.104.254` | `192.168.104.1 – .200` | 3 | 1 |
| **Campus 06** | `192.168.105.0/24` | `192.168.105.254` | `192.168.105.1 – .200` | 3 | 0 |
| **Server Room** | `192.168.200.0/24` | `192.168.200.254` | *Static* | 0 | 0 |

### Server Room Hosts
All servers use subnet mask `255.255.255.0` and gateway `192.168.200.254`.

| Server | IP Address | Function |
| :--- | :--- | :--- |
| **DHCP Server** | `192.168.200.50` | Dynamically assigns IP, mask, gateway, and DNS to all campuses |
| **DNS Server** | `192.168.200.100` | Resolves `A` record: `xyz.apexbd.edu` $\rightarrow$ `192.168.200.150` |
| **Web Server** | `192.168.200.150` | Hosts the University of Apex web page (HTTP) |

### Serial WAN Links (`/24`)
| Link | Network | First End | Second End | DCE End (`64000`) |
| :--- | :--- | :--- | :--- | :--- |
| **C01 – C02** | `192.168.210.0/24` | C01 `Se2/0` (`.1`) | C02 `Se2/0` (`.2`) | C01 |
| **C02 – C03** | `192.168.211.0/24` | C02 `Se3/0` (`.1`) | C03 `Se3/0` (`.2`) | C02 |
| **C02 – C05** | `192.168.212.0/24` | C02 `Se6/0` (`.1`) | C05 `Se6/0` (`.2`) | C02 |
| **C03 – C06** | `192.168.213.0/24` | C03 `Se6/0` (`.1`) | C06 `Se6/0` (`.2`) | C06 |
| **C01 – C06** | `192.168.214.0/24` | C01 `Se3/0` (`.1`) | C06 `Se3/0` (`.2`) | C01 |
| **C03 – C04** | `192.168.215.0/24` | C03 `Se2/0` (`.1`) | C04 `Se2/0` (`.2`) | C04 |
| **C04 – C05** | `192.168.216.0/24` | C04 `Se3/0` (`.1`) | C05 `Se3/0` (`.2`) | C05 |
| **C05 – C06** | `192.168.217.0/24` | C05 `Se2/0` (`.1`) | C06 `Se2/0` (`.2`) | C06 |

---

## How to Run

1. Install **Cisco Packet Tracer**.
2. Open the accompanying `.pkt` topology file.
3. Wait for the serial links and OSPF neighbor adjacencies to converge (`FULL` state).
4. Open any wired PC or wireless laptop to verify DHCP lease acquisition and browse to `http://xyz.apexbd.edu`.

---

## Verification & Testing

| Test Case | Result |
| :--- | :--- |
| `show ip ospf neighbor` on all routers | **Passed** — Expected neighbors formed (2 on C01/C04, 3 on others); all 16 entries `FULL` |
| `show ip route` on routers | **Passed** — OSPF routes learned for all remote campus LANs and server LAN |
| DHCP lease on all 6 campuses | **Passed** — Correct IP, mask, gateway, and DNS received |
| Inter-campus ICMP `ping` | **Passed** — Replies received between wired hosts across campuses |
| Ping to servers (`192.168.200.50`, `.100`, `.150`) | **Passed** — Replies from all three servers |
| Web access (`http://xyz.apexbd.edu`) | **Passed** — Page displayed on Campus 01, 02, 05, 06 PCs and wireless laptops |
| Wireless connectivity & cross-campus ping | **Passed** — Laptops 01, 03, 05 joined SSIDs via DHCP; Laptop 05 pinged `192.168.100.10` |

---

## Known Limitations

- **Single Point of Failure:** All servers connect exclusively through Router Campus 01, with no server redundancy or backup.
- **Security:** No firewalls, ACLs, VLANs, router line passwords, or Wi-Fi encryption/authentication are configured. Web traffic uses HTTP rather than HTTPS.
- **Addressing Efficiency:** Serial links use `/24` masks for simplicity instead of `/30`.
- **OSPF Optimization:** Passive interfaces are not configured on user LANs, so OSPF hello packets are broadcast to end hosts.
- **Untested Failover:** Link and router failover scenarios were not tested, and serial links run at `64 kbps`.
- **Wireless Coverage:** Wireless access points are deployed on only 3 of the 6 campuses (01, 03, and 05).