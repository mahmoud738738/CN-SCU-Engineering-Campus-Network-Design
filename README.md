# SCU Engineering Campus — Enterprise Network Design (ELE 251)

An enterprise multi-building campus network architecture, VLSM addressing plan, multi-layer security implementation, and **Cisco Packet Tracer 9.0.1** simulation for the **Faculty of Engineering (SCU Old Engineering, SCU New Engineering, and SCU Workshop Building)** — Course **ELE 251: Computer Networks**, supervised by **Dr. Ahmed Magdy** (Faculty of Engineering, New Ismailia National University — AIEP Third Year).

---

## Overview

This repository provides a complete, fault-tolerant campus network design engineered to support **343 active endpoints** (`123` wired workstations + `220` concurrent Wi-Fi users) alongside centralized Data Center services (`DNS`, `Active Directory`, and `Moodle LMS`):

1. **Hierarchical Collapsed-Core & OSPF Area 0 Fiber Ring:** Interconnects `MLS-OLD`, `MLS-NEW`, and `MLS-WKS` (`Catalyst 3650-24PS`) in a closed ring over `/30` routed links with tuned fast timers (`1s` Hello / `4s` Dead) for sub-4-second automatic failover.
2. **Structured VLSM & VLAN Segmentation (`10.<Building>.<VLAN>.0`):** Isolates Administration (`VLAN 10`), Faculty & Engineers (`VLAN 20`), Engineering/AI/CNC Labs (`VLAN 30`), Student Wi-Fi (`VLAN 40`), Management (`VLAN 99`), and Data Center Servers (`VLAN 100`).
3. **Defense-in-Depth Security Controls:** Enforces `ACL_RESTRICT_STUDENTS` on `interface Vlan40` (isolating Student Wi-Fi from Admin/Management subnets while permitting LMS & Internet via `NAT Overload` on `R-EDGE`), paired with Layer-2 **Sticky Port Security**, `BPDU Guard`, disabled unused ports (`VLAN 999`), and **SSHv2** management.
4. **Full Cisco Packet Tracer 9.0.1 Verification:** Implemented as a clean `46`-device, `41`-link representative topology validating OSPF convergence, cross-building Inter-VLAN routing, wireless roaming across `5` Access Points, university portal DNS/HTTP resolution (`http://lms.scu-eng.edu.eg`), ACL blocking, and live cable-cut failover.

---

## Network Topology & Architecture

![Packet Tracer Topology](figures/01_packet_tracer_topology.png)

<details>
<summary><b>View Logical, Physical Fiber Ring & Wireless RF Diagrams</b></summary>

| Logical Campus Topology | Physical Fiber Ring & Racks | Wi-Fi RF Channel Reuse Plan |
| :---: | :---: | :---: |
| ![Logical](figures/02_logical_architecture.png) | ![Physical](figures/03_physical_fiber_ring.png) | ![Wi-Fi](figures/04_wifi_rf_heatmap.png) |

</details>

---

## Campus Capacity & VLSM Summary

| Building | Subnet | Facilities | Wired PCs | Wi-Fi Users | Access Switches & APs | Total |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| **SCU Old Engineering** | `10.10.0.0/16` | 2 Comp Labs, 6 Faculty, 4 Admin, 2 Halls + 2 Rooms | `50` | `80` | `2x 2960-24TT` + `2x AP` | **130** (+2 Srv) |
| **SCU New Engineering** | `10.20.0.0/16` | 2 AI & Net Labs, 8 Faculty, 4 Admin, 3 Rooms | `52` | `100` | `2x 2960-24TT` + `2x AP` | **152** |
| **SCU Workshop Bldg** | `10.30.0.0/16` | 1 Sim & CNC Lab, 4 Eng., 2 Admin, Workshop Hall | `21` | `40` | `2x 2960-24TT` + `1x AP` | **61** |
| **Campus Total** | **`10.0.0.0/8`** | **5 Labs, 18 Faculty, 10 Admin, 7 Halls** | **`123`** | **`220`** | **`6x Switches` + `5x APs`** | **343 (+2)** |

---

## Verification & Simulation Results

| Test Case | Target / Command | Expected & Observed Outcome | Status |
| :--- | :--- | :--- | :---: |
| **OSPF Area 0 Convergence** | `MLS-OLD# show ip ospf neighbor` | All 3 core neighbors (`R-EDGE`, `MLS-NEW`, `MLS-WKS`) reach `FULL` in `4s` | **PASS** |
| **Inter-VLAN Cross-Building** | `PC-OLD-LAB1A> ping 10.20.30.11` | `4/4` replies (`0%` loss, `2 ms` avg) | **PASS** |
| **Wireless Wi-Fi Roaming** | `LAP-OLD-STU1> ping 10.20.40.15` | `4/4` replies across non-overlapping Channels `1`, `6`, `11` | **PASS** |
| **University Web & DNS** | `http://lms.scu-eng.edu.eg` | Resolved by `SRV-DC` (`10.100.0.10`) & served by `SRV-WEB` (`10.100.0.20`) | **PASS** |
| **Internet NAT Overload** | `PC-WKS-CNC1> ping 8.8.8.8` | Translated via `R-EDGE` (`209.165.200.225`) | **PASS** |
| **Student ACL Isolation** | `LAP-OLD-STU1> ping 10.10.10.11` | Blocked (`Destination host unreachable`) by `ACL_RESTRICT_STUDENTS` | **PASS** |
| **Fiber Ring Failover** | Cut `MLS-OLD <-> MLS-NEW` link | Automatic reroute via `MLS-WKS` backup path | **PASS** |

---

## Repository Structure

```text
SCU-Engineering-Campus-Network-Design/
├── simulation/
│   └── SCU_Engineering_Campus_Network.pkt              # Cisco Packet Tracer 9.0.1 file (46 devices, 41 links)
├── docs/
│   ├── SCU_Engineering_Network_Design_Proposal.pdf     # Full engineering design proposal (9 pages)
│   └── SCU_Engineering_Network_Report.pdf              # Final project technical report (9 pages)
├── presentation/
│   └── SCU_Engineering_Network_Presentation_8Members.pptx  # 11-slide animated presentation (1 slide/member)
├── figures/
│   ├── 01_packet_tracer_topology.png
│   ├── 02_logical_architecture.png
│   ├── 03_physical_fiber_ring.png
│   └── 04_wifi_rf_heatmap.png
├── .gitignore
└── README.md
```

---

## Quick Start (Cisco Packet Tracer)

1. Open `simulation/SCU_Engineering_Campus_Network.pkt` in **Cisco Packet Tracer 9.0.1+**.
2. Press **Left Alt + D** twice (or click **Fast Forward Time** twice) so all links turn green and **OSPF Area 0** converges (`4s`).
3. CLI Credentials (if inspecting switches/routers):
   - **Enable Secret:** `ScuAdmin@2026`
   - **SSH / Local User:** `admin` / `ScuNet@2026`

---

## Project Team (8 Members)

| # | Student Name | Assigned Role / Contribution |
| :---: | :--- | :--- |
| 1 | **Hossam Amr Mahmoud** | Requirements & Topology Design |
| 2 | **Ibrahim Sherif Ibrahim** | VLSM IP Addressing & VLAN Plan |
| 3 | **Mohamed Selim Helal** | Hardware Selection & BoM Costing |
| 4 | **Ibrahim Husain Ibrahim** | Wireless RF Design & Coverage |
| 5 | **Mahmoud Khaled Elsayed Nabawy** | Network Security & ACL Policies |
| 6 | **Ahmed Yasser Ahmed Mohamed** | OSPF & High Availability Engineering |
| 7 | **Abdelrhman Ehab Soliman** | Cisco Packet Tracer Implementation |
| 8 | **Youssef Mohamed Sayed Mahmoud** | Testing, Verification & Documentation |
