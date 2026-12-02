# CCNA Three-Network Practice Lab

A Packet Tracer network for practising CCNA configuration skills. It models a small company with **three internal networks**: **Office A**, **Office B** and a **Data Centre** holding the internal servers. It is connected to a simulated Internet through two ISP links.

The lab is based on Jeremy's IT Lab "Mega Lab" ([YouTube playlist](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ)), adapted to three networks instead of two, with the servers in their own network.

The full task list, addressing tables, cabling table and test checklist are in [`CCNA Three-Network Practice Lab.md`](CCNA%20Three-Network%20Practice%20Lab.md).

## What it covers

VLANs, trunking, EtherChannel (PAgP, LACP, Layer 2 and Layer 3), VTP, Rapid PVST+, HSRPv2, router-on-a-stick, OSPF, static and floating routes, DHCP (with relay), DNS, NTP, SNMP, Syslog, FTP, SSH, static NAT and PAT, extended ACLs, port security, DHCP snooping, DAI, IPv6 and a basic wireless setup.

## Topology

```mermaid
graph TD
    EXTWEB["EXT-WEB<br/>203.0.113.10"]
    ISP["ISP router<br/>Lo0 / G2/0: 203.0.113.1"]
    R1["R1 - Edge router<br/>Lo0 10.255.0.1"]
    CSW1["CSW1 - Core L3<br/>Lo0 10.255.0.2"]
    CSW2["CSW2 - Core L3<br/>Lo0 10.255.0.3"]

    EXTWEB --- ISP
    ISP ---|"Fibre - Link 1 198.51.100.0/30 (primary)"| R1
    ISP ---|"Fibre - Link 2 198.51.100.4/30 (backup)"| R1
    R1 --- CSW1
    R1 --- CSW2
    CSW1 === CSW2

    subgraph OFFA ["Office A - 10.1.x.x"]
        DSWA1["DSW-A1<br/>Lo0 10.255.0.11"]
        DSWA2["DSW-A2<br/>Lo0 10.255.0.12"]
        ASWA1["ASW-A1"]
        ASWA2["ASW-A2"]
        PCA1["PC-A1"]
        PHA1["Phone-A1"]
        PCA2["PC-A2"]
        DSWA1 === DSWA2
        DSWA1 --- ASWA1
        DSWA1 --- ASWA2
        DSWA2 --- ASWA1
        DSWA2 --- ASWA2
        ASWA1 --- PHA1
        PHA1 --- PCA1
        ASWA2 --- PCA2
    end

    subgraph OFFB ["Office B - 10.2.x.x"]
        DSWB1["DSW-B1<br/>Lo0 10.255.0.21"]
        DSWB2["DSW-B2<br/>Lo0 10.255.0.22"]
        ASWB1["ASW-B1"]
        ASWB2["ASW-B2"]
        PCB1["PC-B1"]
        PHB1["Phone-B1"]
        PCB2["PC-B2"]
        AP["AP-B1"]
        LAP["Laptop-B1 (wireless)"]
        DSWB1 === DSWB2
        DSWB1 --- ASWB1
        DSWB1 --- ASWB2
        DSWB2 --- ASWB1
        DSWB2 --- ASWB2
        ASWB1 --- PHB1
        PHB1 --- PCB1
        ASWB2 --- PCB2
        ASWB2 --- AP
        AP -.-|"Wi-Fi"| LAP
    end

    subgraph DC ["Data Centre - 10.3.x.x"]
        R2["R2 - DC router<br/>DHCP server<br/>Lo0 10.255.0.31"]
        SWC1["SW-C1"]
        SWC2["SW-C2"]
        SRV1["SRV1<br/>DNS<br/>10.3.30.10"]
        SRV2["SRV2<br/>Web + FTP<br/>10.3.30.20"]
        SRV3["SRV3<br/>Syslog<br/>10.3.31.30"]
        R2 ---|"trunk (VLANs 30, 99)"| SWC1
        R2 ---|"trunk (VLAN 31)"| SWC2
        SWC1 === SWC2
        SWC1 --- SRV1
        SWC1 --- SRV2
        SWC2 --- SRV3
    end

    CSW1 --- DSWA1
    CSW1 --- DSWA2
    CSW1 --- DSWB1
    CSW1 --- DSWB2
    CSW2 --- DSWA1
    CSW2 --- DSWA2
    CSW2 --- DSWB1
    CSW2 --- DSWB2
    CSW1 --- R2
    CSW2 --- R2
```

- **Office A** and **Office B:** two Distribution switches (HSRP, Layer-3) and two Access switches each.
- **Data Centre:** router **R2** (DHCP server and router-on-a-stick) with two Layer-2 switches and three servers.
- **Core:** two Layer-3 switches, **CSW1** and **CSW2**, connected by a 2-port Layer-3 EtherChannel.
- **Edge:** router **R1** with two fibre links to the **ISP** router (primary and backup) and NAT to the Internet.

## Contents

| File / folder | Purpose |
|---------------|---------|
| `CCNA Three-Network Practice Lab.md` | The lab: tasks (Parts 0-9), cabling, IP addressing, diagram and test checklist (Part 10) |
| `CCNA Three-Network Practice Lab - Base.pkt` | Packet Tracer file with the devices and cabling |
| `configs/` | Saved device configurations, one file per device (filled in as the lab progresses) |

## Lab environment

- **Simulator:** Packet Tracer (version: _add yours_).
- **Routers:** ISP, R1 and R2 are PT-Empty routers with gigabit modules added. The ISP and R1 each use two fibre ports for the Internet links; every other link is copper. See the interface table in the lab file.
- **Core and Distribution switches:** 3650-24PS (Layer 3).
- **Access and Data Centre switches:** 2960-24TT (Layer 2).
- **Endpoints:** PCs, 7960 IP phones (each PC connects through its phone), Server-PT servers, an AccessPoint-PT and a wireless laptop.

## Naming conventions

| Device | Name | Role |
|--------|------|------|
| ISP router | `ISP` | Simulated Internet |
| Edge router | `R1` | NAT, default routes, NTP master |
| Data Centre router | `R2` | DHCP server, router-on-a-stick |
| Core switches | `CSW1`, `CSW2` | Layer-3 core |
| Distribution switches | `DSW-A1`, `DSW-A2`, `DSW-B1`, `DSW-B2` | Layer-3 distribution, HSRP (letter = office, number = pair member) |
| Access switches | `ASW-A1`, `ASW-A2`, `ASW-B1`, `ASW-B2` | Layer-2 access |
| Data Centre switches | `SW-C1`, `SW-C2` | Layer-2 switches for the servers |
| Servers | `SRV1` (DNS), `SRV2` (web and FTP), `SRV3` (Syslog), `EXT-WEB` (public web) | |
| End devices | `PC-A1`, `PC-A2`, `PC-B1`, `PC-B2`, `Phone-A1`, `Phone-B1`, `AP-B1`, `Laptop-B1` | |

Loopback0 on each router and Layer-3 switch (`10.255.0.x`) is used as the OSPF router ID and management address.

## Credentials (lab use only)

These are deliberately simple and exist only inside the simulator. Never reuse them on real equipment.

| Item | Value |
|------|-------|
| Enable secret | `ccnalab` |
| Local user | `admin` / `cisco123` |
| VTP domains and password | `LabCorp-A`, `LabCorp-B` / `vtpsecret` |
| NTP authentication | key `1`, password `ntpkey` |
| SNMP read-only community | `LABREAD` |
| FTP user (SRV2 and R1) | `cisco` / `cisco` |
| Wi-Fi | SSID `CorpWiFi`, WPA2-PSK `labwifi123` |

## How to use

1. Open the `.pkt` file in Packet Tracer.
2. Work through the lab file from Part 0 onwards.
3. Save each device's running-config into `configs/`, named after the device (for example `R1.txt` or `DSW-A1.txt`).
4. When you reach Part 10, run through the test checklist.
5. Update the cabling or addressing tables in the lab file whenever the topology changes.

## Progress

- [x] Part 0: ISP and public web server
- [x] Part 1: Initial setup
- [x] Part 2: VLANs, EtherChannel and trunking
- [x] Part 3: IP addressing, Layer-3 EtherChannel, router-on-a-stick, HSRP
- [x] Part 4: Rapid Spanning Tree Protocol
- [x] Part 5: Static and dynamic routing
- [x] Part 6: Network services (DHCP, DNS, NTP, SNMP, Syslog, FTP, SSH, NAT)
- [x] Part 7: Security (ACLs and Layer-2 features)
- [x] Part 8: IPv6
- [ ] Part 9: Wireless
- [ ] Part 10: Testing and verification

## Notes

- On the initial setup stage, I have only added passwords and accounts to the two routers: R1 and R2. The switches will have them added at the end to save time!

