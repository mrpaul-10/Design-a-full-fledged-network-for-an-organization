<div align="center">

# Apex University Network Design
**A multi-campus network with OSPF routing and centralized DHCP, DNS and web services**

**Computer Networks**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPF-orange)
![Services](https://img.shields.io/badge/Services-DHCP%20%7C%20DNS%20%7C%20Web-blue)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)

<img width="1964" height="1496" alt="network-topology png" src="https://github.com/user-attachments/assets/3a500de6-7af8-41ea-8159-35419b82eaf3" />

<!-- IMAGE LINE EKHANE PASTE KORO -->

<sub>Network topology of Apex University.</sub>

</div>

---

## Overview

This project designs and simulates a network for **Apex University** in Cisco Packet Tracer.
Each campus has wired PCs and a wireless router. A central DHCP server holds one address pool
per campus, and the university website is reachable at `www.apex.edu.bd`.

| Aspect | Detail |
|---|---|
| Campuses | 8, each with its own router and LAN |
| Networks | 19 (8 campus LANs, 10 serial WAN links, 1 server subnet) |
| Hosts | 40 (32 PCs, 8 smartphones) |
| Routing | OSPF process 1, Area 0 |
| Addressing | Class B, /16 subnets |
| Services | DHCP, DNS, Web |

---

## Table of contents

1. [Devices](#1-devices)
2. [IP addressing](#2-ip-addressing)
3. [Router configuration](#3-router-configuration)
4. [Centralized services](#4-centralized-services)
5. [Testing](#5-testing)
6. [How to run](#6-how-to-run)
7. [Limitations](#7-limitations)
8. [Repository structure](#8-repository-structure)
9. [License](#9-license)

---

## 1. Devices

- 8 routers
- Cisco 2960 switches
- 8 Linksys WRT300N wireless routers
- 32 PCs and 8 smartphones
- DHCP, DNS and Web servers
- Copper straight-through and serial DCE cables

---

## 2. IP addressing

### Campus LANs (subnet mask 255.255.0.0)

| Campus | Network | Gateway | DHCP start address |
|---|---|---|---|
| 1 | 177.10.0.0/16 | 177.10.5.1 | 177.10.5.3 |
| 2 | 177.20.0.0/16 | 177.20.10.1 | 177.20.10.3 |
| 3 | 177.30.0.0/16 | 177.30.20.1 | 177.30.20.3 |
| 4 | 177.40.0.0/16 | 177.40.40.1 | 177.40.40.3 |
| 5 | 177.50.0.0/16 | 177.50.70.1 | 177.50.70.3 |
| 6 | 177.60.0.0/16 | 177.60.75.1 | 177.60.75.3 |
| 7 | 177.70.0.0/16 | 177.70.70.1 | 177.70.70.3 |
| 8 | 177.80.0.0/16 | 177.80.90.1 | 177.80.90.3 |

### Serial WAN links

| Link | Network | First end | Second end |
|---|---|---|---|
| R1 – R8 | 180.10.0.0/16 | R1 se2/0: 180.10.10.1 | R8 se2/0: 180.10.10.2 |
| R2 – R8 | 180.20.0.0/16 | R2 se2/0: 180.20.20.1 | R8 se6/0: 180.20.20.2 |
| R3 – R5 | 180.30.0.0/16 | R3 se2/0: 180.30.30.2 | R5 se3/0: 180.30.30.1 |
| R4 – R5 | 180.40.0.0/16 | R4 se2/0: 180.40.40.2 | R5 se6/0: 180.40.40.1 |
| R5 – R8 | 180.50.0.0/16 | R5 se2/0: 180.50.50.1 | R8 se8/0: 180.50.50.2 |
| R6 – R8 | 180.60.0.0/16 | R6 se2/0: 180.60.60.1 | R8 se7/0: 180.60.60.2 |
| R7 – R8 | 180.70.0.0/16 | R7 se2/0: 180.70.70.1 | R8 se3/0: 180.70.70.2 |
| R1 – R2 | 181.1.0.0/16 | R1 se3/0: 181.1.1.2 | R2 se3/0: 181.1.1.1 |
| R6 – R7 | 181.2.0.0/16 | R6 se3/0: 181.2.2.1 | R7 se3/0: 181.2.2.2 |
| R3 – R4 | 181.3.0.0/16 | R3 se3/0: 181.3.3.2 | R4 se3/0: 181.3.3.1 |

---

## 3. Router configuration

All routers run OSPF in Area 0. Campus LAN interfaces use `ip helper-address` to forward DHCP
requests to the central server. Full configurations are in
[`router-configs.txt`](router-configs.txt).

Example (Router 1):

```text
interface fa0/0
 ip address 177.10.5.1 255.255.0.0
 ip helper-address 170.10.0.2
 no shutdown

interface se2/0
 ip address 180.10.10.1 255.255.0.0
 clock rate 64000
 no shutdown

interface se3/0
 ip address 181.1.1.2 255.255.0.0
 clock rate 64000
 no shutdown

router ospf 1
 network 177.10.0.0 0.0.255.255 area 0
 network 180.10.0.0 0.0.255.255 area 0
 network 181.1.0.0 0.0.255.255 area 0
```

---

## 4. Centralized services

The servers are on the `170.10.0.0/16` subnet, connected to Router 8 (gateway `170.10.0.1`).

| Server | IP address | Role |
|---|---|---|
| DHCP | 170.10.0.2 | One pool per campus, up to 512 users each |
| DNS | 170.10.0.3 | Resolves `www.apex.edu.bd` |
| Web | 170.10.0.4 | Hosts the university website |

---

## 5. Testing

| Test | Result |
|---|---|
| DHCP on wired and wireless hosts | Addresses assigned |
| Website by IP address | Accessible |
| Website by domain name | Accessible |
| Ping between campuses and to servers | Successful |

---

## 6. How to run

1. Open `apex-university-network.pkt` in Cisco Packet Tracer.
2. Wait for the links to come up.
3. On any PC, open **Desktop → IP Configuration** and select **DHCP**.
4. Open the **Web Browser** and visit `http://www.apex.edu.bd`.

---

## 7. Limitations

- Simulated only, not tested on physical hardware.
- /16 subnets waste many addresses; VLSM would be more efficient.
- Uses public address ranges; a real campus would normally use private addresses.
- VLANs and access control lists are not configured.
- Each service runs on a single server with no backup.
- Business systems such as admissions, results and accounts are not implemented.

---

## 8. Repository structure

```text
├── apex-university-network.pkt
├── Project_Report.pdf
├── router-configs.txt
├── LICENSE
└── README.md
```

---

## 9. License

This project is released under the [Apache License 2.0](LICENSE).
