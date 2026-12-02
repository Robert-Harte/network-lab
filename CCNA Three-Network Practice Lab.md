
# CCNA Three-Network Practice Lab

A practice lab modelled on Jeremy's IT Mega Lab, but with **three** internal networks instead of two: **Office A**, **Office B** and a **Data Centre** that holds the internal servers. It is built for Packet Tracer (or GNS3/CML with equivalent images). It covers VLANs, EtherChannel, HSRP, RSTP, OSPF, DHCP, DNS, NTP, SNMP, Syslog, FTP, SSH, NAT, ACLs, Layer-2 security, IPv6 and wireless.

Differences from the Mega Lab:

- The third network is a **Data Centre** with three servers, behind its own router (**R2**) using **router-on-a-stick**.
- **DHCP is served from R2** in the Data Centre, so Office A and B must relay across the routed core.
- **DNS, Web/FTP and Syslog/NTP-log servers** are spread across three servers rather than one.
- There is a single **ISP router** with two links to R1, plus a simulated public web server.
- The wireless section uses a Packet Tracer wireless LAN controller (**WLC1**) and a lightweight access point (**AP-B1**) in Office B, as in the Mega Lab.

---

## Topology diagram

```mermaid
graph TD
    EXTWEB["EXT-WEB<br/>203.0.113.10"]
    ISP["ISP router<br/>Lo0 / G0/0: 203.0.113.1"]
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
        WLC["WLC1<br/>10.2.99.7"]
        AP["AP-B1<br/>DHCP, VLAN 99"]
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
        ASWB2 --- WLC
        AP -.-|"Wi-Fi"| LAP
    end

    subgraph DC ["Data Centre - 10.3.x.x"]
        R2["R2 - DC router<br/>DHCP server<br/>Lo0 10.255.0.31"]
        SWC1["SW-C1"]
        SRV1["SRV1<br/>DNS<br/>10.3.30.10"]
        SRV2["SRV2<br/>Web + FTP<br/>10.3.30.20"]
        SRV3["SRV3<br/>Syslog<br/>10.3.30.30"]
        R2 ---|"trunk (VLANs 30, 99)"| SWC1
        SWC1 --- SRV1
        SWC1 --- SRV2
        SWC1 --- SRV3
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

Thick lines (`===`) are EtherChannels. Links labelled "Fibre" use fibre cable in Packet Tracer (only the two ISP-to-R1 links); everything else is copper. Each Distribution switch connects to **both** core switches; each Access switch connects to **both** Distribution switches in its office.

---

## Devices

| Device | Role | Suggested model |
|---|---|---|
| ISP | Simulated Internet router | Cisco 2911 (IOS 15.1(4)M4) |
| EXT-WEB | Public web server | Server-PT |
| R1 | Edge router (NAT, default routes, NTP master) | Cisco 2911 (IOS 15.1(4)M4) |
| CSW1, CSW2 | Core Layer-3 switches | 3650-24PS |
| DSW-A1, DSW-A2, DSW-B1, DSW-B2 | Distribution Layer-3 switches | 3650-24PS |
| ASW-A1, ASW-A2, ASW-B1, ASW-B2 | Access switches | 2960-24TT |
| R2 | Data Centre router, DHCP server | Cisco 2911 (IOS 15.1(4)M4) |
| SW-C1 | Data Centre Layer-2 switch | 2960-24TT |
| SRV1 / SRV2 / SRV3 | DNS / Web+FTP / Syslog servers | Server-PT |
| PC-A1, PC-A2, PC-B1, PC-B2 | Wired PCs | PC-PT |
| Phone-A1, Phone-B1 | IP phones (each PC plugs into its phone's PC port, and the phone plugs into the switch) | 7960 |
| WLC1 | Office B wireless LAN controller | WLC-PT |
| AP-B1 | Office B lightweight access point | LAP-PT |
| Laptop-B1 | Wireless client | Laptop-PT |

## Cabling

**Fibre links:** only the two ISP-to-R1 links use **fibre** (the orange cable in Packet Tracer). Every other link is copper. The core switches use copper ports throughout (G1/0/1 to R1, G1/0/2 to R2, G1/0/3-6 to the distribution switches).

**Routers:** the ISP, R1 and R2 are all **Cisco 2911** routers (IOS 15.1(4)M4). Each has three built-in copper ports (`G0/0` - `G0/2`). The ISP has fibre ports `G0/0/0` and `G0/1/0`, and R1 has the same two fibre ports, `G0/0/0` and `G0/1/0`, from fibre modules you add; R2 uses copper only. The 2911's IOS 15.1 should support interface-mode OSPF, LLDP and SSHv2, but not type 9 hashing; the IOS upgrade in Part 6, step 8 adds it.

**Interface names used in this lab:**

| Router | Fibre | Copper |
|---|---|---|
| ISP | G0/0/0 and G0/1/0 (to R1 link 1 and 2) | G0/0 (to EXT-WEB); G0/1 and G0/2 spare |
| R1 | G0/0/0 and G0/1/0 (to ISP link 1 and 2) | G0/0 and G0/1 (to CSW1 and CSW2); G0/2 spare |
| R2 | none | G0/0 and G0/1 (to CSW1 and CSW2); G0/2 (to SW-C1, router-on-a-stick) |

R1 uses two fibre ports and two copper ports; R2 uses three copper ports; the ISP uses two fibre ports and one copper port. If a port type isn't available, use copper for that link; the rest of the lab is unaffected.

| From | To | Notes |
|---|---|---|
| ISP G0/0/0 | R1 G0/0/0 | Internet link 1 (primary), **fibre** |
| ISP G0/1/0 | R1 G0/1/0 | Internet link 2 (backup), **fibre** |
| ISP G0/0 | EXT-WEB | Public web server, copper |
| R1 G0/0 | CSW1 G1/0/1 | Routed, copper |
| R1 G0/1 | CSW2 G1/0/1 | Routed, copper |
| CSW1 G1/0/2 | R2 G0/0 | Routed, copper |
| CSW2 G1/0/2 | R2 G0/1 | Routed, copper |
| CSW1 G1/0/23-24 | CSW2 G1/0/23-24 | Layer-3 EtherChannel (exactly 2 ports, no other CSW1-CSW2 links), copper |
| CSW1 G1/0/3 | DSW-A1 G1/0/5 | Routed, copper |
| CSW1 G1/0/4 | DSW-A2 G1/0/5 | Routed, copper |
| CSW1 G1/0/5 | DSW-B1 G1/0/5 | Routed, copper |
| CSW1 G1/0/6 | DSW-B2 G1/0/5 | Routed, copper |
| CSW2 G1/0/3 | DSW-A1 G1/0/6 | Routed, copper |
| CSW2 G1/0/4 | DSW-A2 G1/0/6 | Routed, copper |
| CSW2 G1/0/5 | DSW-B1 G1/0/6 | Routed, copper |
| CSW2 G1/0/6 | DSW-B2 G1/0/6 | Routed, copper |
| DSW-A1 G1/0/1-2 | DSW-A2 G1/0/1-2 | Layer-2 EtherChannel |
| DSW-A1 G1/0/3 | ASW-A1 G0/1 | Trunk |
| DSW-A1 G1/0/4 | ASW-A2 G0/1 | Trunk |
| DSW-A2 G1/0/3 | ASW-A1 G0/2 | Trunk |
| DSW-A2 G1/0/4 | ASW-A2 G0/2 | Trunk |
| ASW-A1 F0/1 | Phone-A1 (switch port) | Access VLAN 10 plus voice VLAN 20 |
| Phone-A1 (PC port) | PC-A1 | The PC connects through the phone, so both share ASW-A1 F0/1 |
| DSW-B1 G1/0/1-2 | DSW-B2 G1/0/1-2 | Layer-2 EtherChannel |
| DSW-B1 G1/0/3 | ASW-B1 G0/1 | Trunk |
| DSW-B1 G1/0/4 | ASW-B2 G0/1 | Trunk |
| DSW-B2 G1/0/3 | ASW-B1 G0/2 | Trunk |
| DSW-B2 G1/0/4 | ASW-B2 G0/2 | Trunk |
| ASW-B1 F0/1 | Phone-B1 (switch port) | Access VLAN 10 plus voice VLAN 20 |
| Phone-B1 (PC port) | PC-B1 | The PC connects through the phone, so both share ASW-B1 F0/1 |
| ASW-A2 F0/1 | PC-A2 | Access, VLAN 10 |
| ASW-B2 F0/1 | PC-B2 | Access, VLAN 10 |
| ASW-B2 F0/2 | AP-B1 | Access, VLAN 99 (management); client traffic is tunnelled to WLC1 |
| ASW-B2 F0/3 | WLC1 | Trunk, VLANs 40 and 99, management VLAN 99 untagged |
| R2 G0/2 | SW-C1 G0/1 | Trunk (router-on-a-stick, VLANs 30 and 99) |
| SW-C1 F0/1 | SRV1 | Access, VLAN 30 |
| SW-C1 F0/2 | SRV2 | Access, VLAN 30 |
| SW-C1 F0/3 | SRV3 | Access, VLAN 30 |

---

## Addressing plan

### Infrastructure (point-to-point /30s, all in 10.10.0.0/24)

| Subnet | Side 1 | Side 2 |
|---|---|---|
| 10.10.0.0/30 | R1 G0/0 = .1 | CSW1 G1/0/1 = .2 |
| 10.10.0.4/30 | R1 G0/1 = .5 | CSW2 G1/0/1 = .6 |
| 10.10.0.8/30 | CSW1 Po1 = .9 | CSW2 Po1 = .10 |
| 10.10.0.12/30 | CSW1 G1/0/3 = .13 | DSW-A1 G1/0/5 = .14 |
| 10.10.0.16/30 | CSW1 G1/0/4 = .17 | DSW-A2 G1/0/5 = .18 |
| 10.10.0.20/30 | CSW1 G1/0/5 = .21 | DSW-B1 G1/0/5 = .22 |
| 10.10.0.24/30 | CSW1 G1/0/6 = .25 | DSW-B2 G1/0/5 = .26 |
| 10.10.0.28/30 | CSW2 G1/0/3 = .29 | DSW-A1 G1/0/6 = .30 |
| 10.10.0.32/30 | CSW2 G1/0/4 = .33 | DSW-A2 G1/0/6 = .34 |
| 10.10.0.36/30 | CSW2 G1/0/5 = .37 | DSW-B1 G1/0/6 = .38 |
| 10.10.0.40/30 | CSW2 G1/0/6 = .41 | DSW-B2 G1/0/6 = .42 |
| 10.10.0.44/30 | CSW1 G1/0/2 = .45 | R2 G0/0 = .46 |
| 10.10.0.48/30 | CSW2 G1/0/2 = .49 | R2 G0/1 = .50 |

### Loopback0 (/32, used as OSPF router ID and management address)

| Device | Loopback0 |
|---|---|
| R1 | 10.255.0.1 |
| CSW1 | 10.255.0.2 |
| CSW2 | 10.255.0.3 |
| DSW-A1 | 10.255.0.11 |
| DSW-A2 | 10.255.0.12 |
| DSW-B1 | 10.255.0.21 |
| DSW-B2 | 10.255.0.22 |
| R2 | 10.255.0.31 |

### Internet side (documentation ranges stand in for public addresses)

| Item                      | Address                                      |
| ------------------------- | -------------------------------------------- |
| ISP link 1 (primary)      | 198.51.100.0/30: ISP .1, R1 G0/0/0 .2        |
| ISP link 2 (backup)       | 198.51.100.4/30: ISP .5, R1 G0/1/0 .6        |
| Company public block      | 198.51.100.16/28 (routed to R1 by the ISP)   |
| PAT pool                  | 198.51.100.16 - 198.51.100.23 (/29)          |
| Static NAT for SRV2       | 198.51.100.30                                |
| Public web server segment | 203.0.113.0/24: ISP G0/0 = .1, EXT-WEB = .10 |

### VLANs and subnets

| Network | VLAN | Name | Subnet | VIP / gateway | .2 | .3 |
|---|---|---|---|---|---|---|
| Office A | 10 | PCs | 10.1.10.0/24 | 10.1.10.1 | DSW-A1 | DSW-A2 |
| Office A | 20 | Phones | 10.1.20.0/24 | 10.1.20.1 | DSW-A1 | DSW-A2 |
| Office A | 99 | Management | 10.1.99.0/24 | 10.1.99.1 | DSW-A1 | DSW-A2 |
| Office B | 10 | PCs | 10.2.10.0/24 | 10.2.10.1 | DSW-B1 | DSW-B2 |
| Office B | 20 | Phones | 10.2.20.0/24 | 10.2.20.1 | DSW-B1 | DSW-B2 |
| Office B | 40 | Wi-Fi | 10.2.40.0/24 | 10.2.40.1 | DSW-B1 | DSW-B2 |
| Office B | 99 | Management | 10.2.99.0/24 | 10.2.99.1 | DSW-B1 | DSW-B2 |
| Data Centre | 30 | Servers | 10.3.30.0/24 | 10.3.30.1 (R2 G0/2.30) | n/a | n/a |
| Data Centre | 99 | Management | 10.3.99.0/24 | 10.3.99.1 (R2 G0/2.99) | n/a | n/a |

Native VLAN on every trunk: **1000** (unused).

### Static addresses

| Device | Address | Gateway |
|---|---|---|
| ASW-A1 / ASW-A2 (VLAN 99) | 10.1.99.11 / 10.1.99.12 /24 | 10.1.99.1 |
| ASW-B1 / ASW-B2 (VLAN 99) | 10.2.99.11 / 10.2.99.12 /24 | 10.2.99.1 |
| SW-C1 (VLAN 99) | 10.3.99.11 /24 | 10.3.99.1 |
| WLC1 management interface (VLAN 99) | 10.2.99.7 /24 | 10.2.99.1 (DNS 10.3.30.10) |
| AP-B1 (VLAN 99) | DHCP from R2 (pool B-Mgmt, first address 10.2.99.21 /24) | 10.2.99.1 |
| WLC1 Wi-Fi dynamic interface (VLAN 40) | 10.2.40.4 /24 | 10.2.40.1 |
| SRV1 (DNS) | 10.3.30.10 /24 | 10.3.30.1 |
| SRV2 (Web + FTP) | 10.3.30.20 /24 | 10.3.30.1 |
| SRV3 (Syslog) | 10.3.30.30 /24 | 10.3.30.1 |
| EXT-WEB | 203.0.113.10 /24 | 203.0.113.1 |

---

## Part 0 - Pre-configure the ISP and the public web server (provided for you)

This is the "outside world". These settings are already in the Base file; they are listed here for reference.

| Item | Setting |
|---|---|
| Hostname | ISP |
| G0/0/0 (fibre, to R1 link 1) | 198.51.100.1/30 and 2001:db8:a::1/64, enabled |
| G0/1/0 (fibre, to R1 link 2) | 198.51.100.5/30 and 2001:db8:b::1/64, enabled |
| G0/0 (copper, to EXT-WEB) | 203.0.113.1/24 and 2001:db8:100::1/64, enabled |
| Static route 1 | 198.51.100.16/28 via 198.51.100.2 (R1 link 1), default administrative distance |
| Static route 2 | 198.51.100.16/28 via 198.51.100.6 (R1 link 2), administrative distance 10 (floating backup) |
| IPv6 routing | Enabled |
| IPv6 static route 1 | 2001:db8:11::/64 via 2001:db8:a::2 (R1 link 1), administrative distance 1 (default) |
| IPv6 static route 2 | 2001:db8:12::/64 via 2001:db8:a::2 (R1 link 1), administrative distance 1 (default) |
| IPv6 floating routes | The same two prefixes via 2001:db8:b::2 (R1 link 2), administrative distance 10 |

The commands to configure the ISP:

```
enable
configure terminal
hostname ISP
no ip domain-lookup
ipv6 unicast-routing

interface GigabitEthernet0/0/0
 description To R1 link 1 (primary)
 ip address 198.51.100.1 255.255.255.252
 ipv6 address 2001:db8:a::1/64
 no shutdown

interface GigabitEthernet0/1/0
 description To R1 link 2 (backup)
 ip address 198.51.100.5 255.255.255.252
 ipv6 address 2001:db8:b::1/64
 no shutdown

interface GigabitEthernet0/0
 description To EXT-WEB
 ip address 203.0.113.1 255.255.255.0
 ipv6 address 2001:db8:100::1/64
 no shutdown

! IPv4: the company public block is reached through R1 (link 1 primary, link 2 floating backup)
ip route 198.51.100.16 255.255.255.240 198.51.100.2
ip route 198.51.100.16 255.255.255.240 198.51.100.6 10

! IPv6: the prefixes on R1's core-facing links (link 1 primary, link 2 floating backup)
ipv6 route 2001:db8:11::/64 2001:db8:a::2
ipv6 route 2001:db8:12::/64 2001:db8:a::2
ipv6 route 2001:db8:11::/64 2001:db8:b::2 10
ipv6 route 2001:db8:12::/64 2001:db8:b::2 10

end
write memory
```

On EXT-WEB: IP 203.0.113.10/24, gateway 203.0.113.1, IPv6 2001:db8:100::10/64 with gateway 2001:db8:100::1, HTTP service on.

---

## Part 1 - Initial setup

**1.** Configure the appropriate hostname on every router and switch.
**2.** Configure the enable secret **ccnalab**. Use type 9 hashing if available; otherwise type 5. (Type 9 only becomes available after the IOS upgrade in Part 6, step 8, so use type 5 now. Optionally re-create the secrets with type 9 afterwards.)
**3.** Configure the user account **admin** with secret **cisco123**. Use type 9 hashing if available; otherwise type 5.
**4.** Configure the console line to require login with a local user account. Set a 15-minute inactivity timeout and enable synchronous logging.
**5.** Configure the login banner "Authorised access only" on every device.
**6.** Encrypt all plain-text passwords in the configuration.

---

## Part 2 - VLANs, Layer-2 EtherChannel and trunking

**1.** In Office A, configure a Layer-2 EtherChannel named **Po1** between DSW-A1 and DSW-A2 using a **Cisco-proprietary** protocol. Both switches should actively try to form it.

**2.** In Office B, configure a Layer-2 EtherChannel **Po1** between DSW-B1 and DSW-B2 using an **open-standard** protocol. Both switches should actively try to form it.


**3.** Configure all Access-to-Distribution links (and the Distribution EtherChannels) as trunks:

> **a.** Explicitly disable DTP on all trunk ports.
> **b.** Set the native VLAN to 1000.
> **c.** Office A: allow only VLANs 10, 20 and 99.
> **d.** Office B: allow only VLANs 10, 20, 40 and 99.

**4.** Configure the Data Centre trunk on SW-C1's port to R2 (the router side is configured in Part 3, step 5): trunk mode, allowed VLANs 30 and 99, native VLAN 1000, DTP disabled (no negotiation).

**5.** Configure DSW-A1 and DSW-B1 as **VTPv2 servers** and DSW-A2 and DSW-B2 as VTP clients. Configure all Access switches as VTP clients. Use a **different VTP domain per office** (Office A: **LabCorp-A**, Office B: **LabCorp-B**) and a VTP password of **vtpsecret**. Verify that every switch in each office joins its domain.

**6.** Create and name the VLANs on the VTP server in each office:

> **a.** Office A: 10 PCs, 20 Phones, 99 Management.
> **b.** Office B: 10 PCs, 20 Phones, 40 Wi-Fi, 99 Management.
> **c.** Data Centre (VTP mode off or transparent; create manually): 30 Servers, 99 Management.

**7.** Configure each Access switch's access ports:

> **a.** Manually configure access mode and explicitly disable DTP.
> **b.** PCs in VLAN 10, AP-B1 in VLAN 99, SRV1, SRV2 and SRV3 in VLAN 30. (AP-B1 does not use FlexConnect, so the Wi-Fi VLAN is not needed on its port.)
> **c.** On ASW-A1 F0/1 and ASW-B1 F0/1 the PC connects through the IP phone, so one port carries both: configure the access VLAN as 10 and the **voice VLAN** as 20. The PC's traffic is untagged in VLAN 10; the phone's traffic is tagged in VLAN 20.

**8.** Configure ASW-B2's connection to WLC1 (F0/3):

> **a.** It must carry the Wi-Fi (40) and Management (99) VLANs.
> **b.** The Management VLAN must be untagged (native).
> **c.** Disable DTP.

**9.** Administratively shut down all unused ports on all Access, Distribution and Data Centre switches.

---

## Part 3 - IP addressing, Layer-3 EtherChannel, router-on-a-stick, HSRP

**1.** Configure and enable R1's interfaces:

> **a.** G0/0/0 = 198.51.100.2/30, G0/1/0 = 198.51.100.6/30.
> **b.** G0/0 and G0/1 per the infrastructure table.
> **c.** Loopback0 = 10.255.0.1/32.

**2.** Enable IP routing on all Core and Distribution switches.

**3.** Create a **Layer-3 EtherChannel** (Po1) between CSW1 and CSW2 on G1/0/23-24 using a Cisco-proprietary protocol, with addresses 10.10.0.9/30 and 10.10.0.10/30. Both switches should actively try to form it. Use **only** these two ports between CSW1 and CSW2; no other links connect them.

**4.** Configure all routed point-to-point interfaces and Loopback0 on CSW1, CSW2, DSW-A1, DSW-A2, DSW-B1, DSW-B2 and R2 according to the tables above. On CSW1 and CSW2, administratively disable **every** interface that is not in use: all ports except G1/0/1 (R1), G1/0/2 (R2), G1/0/3-6 (distribution switches), G1/0/23-24 (Po1) and the loopback. Check the interface status summary to confirm.

**5.** Configure R2's Data Centre sub-interfaces (**router-on-a-stick**) on G0/2:

> **a.** G0/2.30: VLAN 30, 10.3.30.1/24.
> **b.** G0/2.99: VLAN 99, 10.3.99.1/24.
> **c.** G0/2.1000: native VLAN 1000 (no IP address).
> **d.** The physical G0/2 must be enabled but carry no IP address.

**6.** Configure the management SVI (VLAN 99) and default gateway on all Access switches and on SW-C1, per the static address table.

**7.** Configure SRV1, SRV2 and SRV3 with the static addresses above.

**8.** Configure **HSRPv2** in Office A:

| Group | VLAN | VIP | Active (priority 105, preempt) | Standby |
|---|---|---|---|---|
| 1 | 99 | 10.1.99.1 | DSW-A1 | DSW-A2 |
| 2 | 10 | 10.1.10.1 | DSW-A1 | DSW-A2 |
| 3 | 20 | 10.1.20.1 | DSW-A2 | DSW-A1 |

**9.** Configure **HSRPv2** in Office B:

| Group | VLAN | VIP | Active (priority 105, preempt) | Standby |
|---|---|---|---|---|
| 1 | 99 | 10.2.99.1 | DSW-B1 | DSW-B2 |
| 2 | 10 | 10.2.10.1 | DSW-B1 | DSW-B2 |
| 3 | 20 | 10.2.20.1 | DSW-B2 | DSW-B1 |
| 4 | 40 | 10.2.40.1 | DSW-B2 | DSW-B1 |

Use .2 for the "1" switch and .3 for the "2" switch in each SVI. The Active router's priority is 105 (5 above default) and it must have preemption enabled.

---

## Part 4 - Rapid Spanning Tree Protocol

**1.** Configure **Rapid PVST+** on all Access, Distribution and Data Centre switches.

> **a.** Make each VLAN's root bridge match the HSRP Active router, using the lowest possible priority.
> **b.** Give the HSRP standby switch the next priority increment (4096).
> **c.** In the Data Centre, make **SW-C1** the root bridge for VLANs 30 and 99, using the root-bridge macro option (primary) rather than setting the priority by hand.

**2.** Enable **PortFast** and **BPDU Guard** in interface config mode on all ports connected to end hosts (PCs, phones, AP-B1, WLC1 and servers).


---

## Part 5 - Static and dynamic routing

**1.** Configure **OSPFv2** on R1 (LAN-facing interfaces), R2 (core-facing and loopback only), and all Core and Distribution switches.

> **a.** Process ID 1, Area 0.
> **b.** Set each device's router ID manually to its Loopback0 address.
> **c.** On switches, use the OSPF network statement with the exact IP address of each interface (wildcard 0.0.0.0).
> **d.** On R1 and R2, enable OSPF in **interface** config mode.
> **e.** Loopbacks must be advertised and passive.
> **f.** All Distribution-switch SVIs must be advertised and passive.
> **g.** R2's G0/2.30 (Servers) and G0/2.99 must be advertised and passive.
> **h.** Configure all physical point-to-point links between OSPF neighbours as network type **point-to-point**. The CSW1/CSW2 Layer-3 EtherChannel keeps the default type.

**2.** Configure R1's static default routes for IPv4:

> **a.** Primary: **recursive** route via 198.51.100.1.
> **b.** Backup: **recursive floating** route via 198.51.100.5, with an administrative distance of **5** (no exit interface).
> **c.** R1 must act as an OSPF **ASBR** and advertise a default route to the rest of the domain.

**3.** Confirm that every router and Layer-3 switch has an OSPF-learned default route, and that all internal subnets are in each routing table. Check the OSPF routes in each routing table and the OSPF neighbour table to verify.

---

## Part 6 - Network services: DHCP, DNS, NTP, SNMP, Syslog, FTP, SSH, NAT

**1.** Configure **R2 as the DHCP server** for both offices. Exclude the first ten addresses in every pool (.1 - .10). In the B-Mgmt pool exclude the first twenty (.1 - .20), because the Access switches (.11, .12) and WLC1 (.7) use static addresses.

| Pool | Subnet | Default gateway | DNS | Domain |
|---|---|---|---|---|
| A-PC | 10.1.10.0/24 | 10.1.10.1 | 10.3.30.10 | corp.lab |
| A-Phone | 10.1.20.0/24 | 10.1.20.1 | 10.3.30.10 | corp.lab |
| B-PC | 10.2.10.0/24 | 10.2.10.1 | 10.3.30.10 | corp.lab |
| B-Phone | 10.2.20.0/24 | 10.2.20.1 | 10.3.30.10 | corp.lab |
| B-WiFi | 10.2.40.0/24 | 10.2.40.1 | 10.3.30.10 | corp.lab |
| B-Mgmt | 10.2.99.0/24 | 10.2.99.1 | 10.3.30.10 | corp.lab |

On the **B-Mgmt** pool, also set the **WLC address** to **10.2.99.7** (WLC1) using **DHCP option 43**, so AP-B1 can find its controller. AP-B1 will lease the first free address, 10.2.99.21.

**2.** Configure DHCP relay (helper address 10.255.0.31) on the PC, Phone and Wi-Fi SVIs of every Distribution switch, and on the Office B **Management** SVI (VLAN 99) of DSW-B1 and DSW-B2, so AP-B1 can lease an address.

**3.** Configure these DNS records on **SRV1**:

> **a.** `web.corp.lab` = 10.3.30.20
> **b.** `ftp.corp.lab` = 10.3.30.20
> **c.** `syslog.corp.lab` = 10.3.30.30
> **d.** `www.example.com` = 203.0.113.10
> **e.** `example.com` = 203.0.113.10

**4.** Configure all routers and switches to use domain name **corp.lab** and SRV1 as the DNS server.

**5.** Configure **NTP**:

> **a.** R1 is an NTP master at stratum 5 (there is no real external source in the lab).
> **b.** All other routers and switches use R1's Loopback0 as their NTP server.
> **c.** Authenticate with key **1** and password **ntpkey**.
> **d.** NTP can take a long time to sync. Configure it, then continue.

**6.** Configure SNMP community string **LABREAD** (read-only) on all routers and switches.

**7.** Configure Syslog on all routers and switches:

> **a.** Send messages of all severity levels to SRV3.
> **b.** Enable the logging buffer with 16384 bytes.
> **c.** Include timestamps (date and time, to the millisecond).

**8.** Configure **FTP** to back up the configuration and to upgrade the routers' IOS:

> **a.** On SRV2, create the FTP user **cisco** with password **cisco** and write permission.
> **b.** On R1 and R2, set the default FTP credentials `cisco` / `cisco`.
> **c.** Copy R1's running configuration to SRV2 using FTP, then copy SRV2's saved file back to R1's flash as a second file.
> **d.** Upgrade **R1** and **R2** (both 2911s) to a newer IOS:
> > **i.** Use FTP to copy the file **c2900-universalk9-mz.SPA.155-3.M4a.bin** from SRV2 to the router's flash. (Packet Tracer's server already includes this image in its FTP file list.)
> > **ii.** Tell the router to boot from the new image, save the configuration, and reload.
> > **iii.** After the reload, confirm the router is running IOS 15.5(3)M4a, then delete the old image from flash.
> **e.** Optional: now that the routers run 15.5, re-create the enable secret and the admin user using type 9 hashing.

**9.** Configure **SSH** on all routers and switches:

> **a.** Use a 2048-bit RSA key.
> **b.** Allow SSHv2 only.
> **c.** Create standard ACL **1** permitting only the Office A PCs subnet. Apply it to all VTY lines.
> **d.** Allow only SSH on the VTY lines and require a local user login.
> **e.** Enable synchronous logging and a 10-minute exec timeout on the VTY lines.

**10.** Configure **static NAT** on R1 so Internet hosts can reach SRV2 (web) at **198.51.100.30**.

**11.** Configure **pool-based dynamic PAT** on R1 for the Office A PCs and Phones, Office B PCs and Phones, and Office B Wi-Fi subnets:

> **a.** Use standard ACL **2** with these ranges in this order: 10.1.10.0/24, 10.1.20.0/24, 10.2.10.0/24, 10.2.20.0/24, 10.2.40.0/24.
> **b.** Create a pool named **POOL1**: 198.51.100.16 - 198.51.100.23, netmask 255.255.255.248.
> **c.** Map ACL 2 to POOL1 with overload.
> **d.** Mark the inside and outside interfaces correctly (inside: R1 G0/0 and G0/1; outside: G0/0/0 and G0/1/0).

**12.** Test **Internet link failover**: shut down R1 G0/0/0 and confirm that traffic uses G0/1/0. Re-enable G0/0/0 afterwards.

> If the OSPF default route disappears in Packet Tracer, remove and re-add the OSPF default-route origination setting. Real IOS handles this with its `always` option.

**13.** Disable CDP globally and enable LLDP on all devices. Then disable LLDP transmit on all end-host ports, **except** the phone-facing ports (ASW-A1 F0/1 and ASW-B1 F0/1). In Packet Tracer the phone learns its voice VLAN through CDP, so if the phone does not get a VLAN 20 address, leave CDP enabled on those two ports.

---

## Part 7 - Security: ACLs and Layer-2 features

**1.** Configure extended ACL **OfficeA-PC_to_OfficeB-PC**:

> **a.** Permit ICMP from the Office A PCs subnet to the Office B PCs subnet.
> **b.** Deny all other traffic between those two subnets (in that direction).
> **c.** Permit everything else.
> **d.** Apply it where best practice says an extended ACL should go (close to the source).

**2.** Configure extended ACL **Phones_to_Servers** and apply it **inbound** on the Phone SVIs of all four Distribution switches:

> **a.** Permit DHCP requests (UDP destination port 67) so phones can still get addresses through the relay.
> **b.** Permit UDP port 53 from the phone subnets to SRV1 (10.3.30.10) only.
> **c.** Deny all other traffic from the phone subnets to the Servers subnet (10.3.30.0/24).
> **d.** Permit all other traffic.

**3.** Configure **Port Security** on all end-host ports of Access switches **except** the AP-B1 and WLC1 ports:

> **a.** Allow the minimum number of MAC addresses: 1 on ASW-A2 F0/1 and ASW-B2 F0/1, and 2 on ASW-A1 F0/1 and ASW-B1 F0/1 (the phone and the PC behind it).
> **b.** Use a violation mode that drops offending frames, keeps the port up and sends notifications.
> **c.** Learn addresses with sticky MACs and save them to the running configuration.
> **d.** Think about why the AP-B1 and WLC1 ports should be treated differently. Leave port security off on them, or set an appropriate maximum.

**4.** Configure Port Security on SW-C1 server ports: maximum 1, shutdown violation mode, sticky.

**5.** Configure **DHCP Snooping** on all Office A and B Access switches:

> **a.** Enable it for all active VLANs.
> **b.** Trust the uplinks to the Distribution switches.
> **c.** Disable Option 82 insertion.
> **d.** Rate-limit untrusted ports to 15 pps.

**6.** Configure **Dynamic ARP Inspection** on all Office A and B Access switches:

> **a.** Enable it for all active VLANs.
> **b.** Trust the uplinks.
> **c.** Enable all optional validation checks (src-mac, dst-mac, ip).

---

## Part 8 - IPv6

**1.** Enable IPv6 routing on R1, CSW1 and CSW2, and configure:

> **a.** R1 G0/0/0: 2001:db8:a::2/64 (ISP side: 2001:db8:a::1).
> **b.** R1 G0/1/0: 2001:db8:b::2/64 (ISP side: 2001:db8:b::1).
> **c.** R1 G0/0 and CSW1 G1/0/1: prefix 2001:db8:11::/64 using EUI-64.
> **d.** R1 G0/1 and CSW2 G1/0/1: prefix 2001:db8:12::/64 using EUI-64.
> **e.** CSW1 Po1 and CSW2 Po1: enable IPv6 **without** assigning a global address (use the link-local-only method).

**2.** Configure two IPv6 default static routes on R1:

> **a.** Primary: recursive route via 2001:db8:a::1.
> **b.** Backup: recursive floating route via 2001:db8:b::1, administrative distance 5.

**3.** The ISP's IPv6 interfaces and routes are already set up (see Part 0). Confirm R1 can ping 2001:db8:a::1 and 2001:db8:b::1.

---

## Part 9 - Wireless

**1.** On **WLC1** itself (Config tab, management interface), set a static address:

> **a.** IPv4 address: **10.2.99.7**
> **b.** Subnet mask: **255.255.255.0**
> **c.** Default gateway: **10.2.99.1** (the HSRP VIP)
> **d.** DNS server: **10.3.30.10** (SRV1)

**2.** Open the GUI of **WLC1** (`https://10.2.99.7`) from one of the PCs.

> **a.** Username: **admin**
> **b.** Password: **adminPW12** (the Packet Tracer WLC default; change it if yours differs).

**3.** Configure a **dynamic interface** for the Wi-Fi WLAN (10.2.40.0/24):

> **a.** Name: **Wi-Fi**, VLAN: **40**, port number: **1**.
> **b.** IP address: **10.2.40.4**, subnet mask **255.255.255.0**.
> **c.** Gateway: **10.2.40.1** (the HSRP VIP).
> **d.** DHCP server: **10.255.0.31** (R2).

**4.** Configure and enable the following WLAN:

> **a.** Profile name and SSID: **CorpWiFi**, ID **1**, status **Enabled**.
> **b.** Security: **WPA2** with **AES**, pre-shared key **labwifi123**.
> **c.** Interface: **Wi-Fi**.

**5.** Configure **AP-B1** (LAP-PT) to obtain its address by **DHCP**, then confirm it joins WLC1:

> **a.** Set the AP's IP configuration to **DHCP**. It leases an address from the B-Mgmt pool (expected 10.2.99.21/24, gateway 10.2.99.1, DNS 10.3.30.10) and learns the WLC address 10.2.99.7 from the pool.
> **b.** If the AP does not find the controller, enter the controller address 10.2.99.7 on the AP manually.
> **c.** In the WLC GUI, confirm that AP-B1 has registered.

**6.** Configure Laptop-B1 to join CorpWiFi and obtain an address by DHCP.

> _Packet Tracer limitation (as in the Mega Lab): wireless clients may not be able to lease an address from the Wi-Fi DHCP pool through the relay. If so, give the laptop a static address in 10.2.40.0/24 (for example 10.2.40.50, gateway 10.2.40.1, DNS 10.3.30.10)._

**7.** Confirm that the laptop is in the Wi-Fi subnet (10.2.40.0/24), that its gateway is the HSRP VIP 10.2.40.1, and that it can browse to the internal and the external web servers.

---

## Part 10 - Testing and verification checklist

Work through these from top to bottom. If a test fails, use the troubleshooting hint rather than reconfiguring from scratch.

### A. Layer 2

| # | Test | Expected result |
|---|---|---|
| 1 | Check the EtherChannel summary on DSW-A1 and DSW-B1 | Po1 is **SU**, ports are **P** (bundled). A uses PAgP, B uses LACP |
| 2 | Check the trunk status on every Access switch | Both uplinks trunking, native VLAN 1000, only the allowed VLANs forwarding |
| 3 | Check the VTP status on every Office switch | Correct domain, same revision number as the server |
| 4 | Check the spanning-tree root for VLAN 10 on DSW-A1 and DSW-A2 | DSW-A1 is root for VLAN 10; DSW-A2 for VLAN 20 |
| 5 | Check the spanning-tree summary on SW-C1 | Mode Rapid-PVST, SW-C1 is root for VLANs 30 and 99 |

### B. Layer 3 and routing

| # | Test | Expected result |
|---|---|---|
| 6 | Check the HSRP status on the DSW pairs | Correct Active/Standby per VLAN as in the HSRP tables |
| 7 | Check the OSPF neighbour table on CSW1 | Neighbours: R1, CSW2, R2, all four DSWs (FULL) |
| 8 | Check the routing table on DSW-A1 | OSPF routes to 10.2.x.x, 10.3.x.x, loopbacks, and an OSPF external default route |
| 9 | Check the routing table on R1 | Static default via 198.51.100.1 (AD 1) only; backup is hidden |
| 10 | `ping 10.255.0.31` from DSW-B2 | Success: R2's loopback is reachable from every device |

### C. Host connectivity

| # | Test | Expected result |
|---|---|---|
| 11 | PCs and phones in A and B set to DHCP | Each gets an address in its own subnet, gateway = HSRP VIP, DNS = 10.3.30.10 |
| 12 | `ping 10.1.10.1` from PC-A1 (own gateway) | Success |
| 13 | `ping PC-A2` from PC-A1 (same VLAN, different switch) | Success |
| 14 | `ping 10.2.10.x` (PC-B1) from PC-A1 | **Success** (ICMP is allowed by the ACL) |
| 15 | Browse `http://10.2.10.x` or use Telnet/SSH from PC-A1 to PC-B1 | **Fails** (ACL blocks everything except ICMP) |
| 16 | `ping 10.3.30.20` (SRV2) from PC-A1 and PC-B1 | Success: cross-network access to the Data Centre |
| 17 | `ping 10.3.30.20` from Phone-A1 | **Fails** (PHONES_TO_SERVERS ACL) |

### D. Services

| # | Test | Expected result |
|---|---|---|
| 18 | On PC-A1 browse `http://web.corp.lab` | SRV2's web page loads: **DNS on another network works** |
| 19 | `nslookup www.example.com` from PC-B1 (or `ping www.example.com`) | Resolves to 203.0.113.10 via SRV1 |
| 20 | `ping syslog.corp.lab` from an Access switch | Resolves via SRV1 to 10.3.30.30 and replies |
| 21 | Check the DHCP bindings on R2 | Leases for both offices' PCs, phones and the laptop, plus AP-B1 (10.2.99.21) |
| 22 | Check the NTP associations on DSW-A1 | R1's loopback is the server, status "synced" (may take several minutes) |
| 23 | Check the Syslog service on SRV3 after shutting/enabling a port | Messages from the switch appear |
| 24 | Copy R1's running configuration to the FTP server | The file appears on SRV2's FTP directory |
| 25 | From PC-A1, SSH to CSW1 (10.255.0.2) as user `admin` | Success. The same command from PC-B1 is **refused** by ACL 1 |
| 26 | `snmpget` or the MIB browser on a PC using community LABREAD | Read succeeds; write fails |

### E. Internet access and NAT

| # | Test | Expected result |
|---|---|---|
| 27 | From PC-A1: `ping 203.0.113.10` | Success |
| 28 | From PC-B1: browse to `http://www.example.com` | EXT-WEB page loads: **PC accesses an external website using DNS** |
| 29 | Check the NAT translation table on R1 | Inside local 10.x addresses mapped to 198.51.100.16-23 |
| 30 | From EXT-WEB (or a PC on the public segment): browse to `http://198.51.100.30` | SRV2's page loads via static NAT |
| 31 | Check the NAT statistics on R1 | Hits increase as you test; inside and outside interfaces are correct |
| 32 | From a Wi-Fi laptop browse to `http://www.example.com` | Success |

### F. Wireless

| # | Test | Expected result |
|---|---|---|
| 33 | AP-B1 is registered on WLC1 (WLC GUI), and Laptop-B1 connects to CorpWiFi | Associates with WPA2-PSK, gets 10.2.40.x from R2 via relay |
| 34 | `ping 10.3.30.10` from Laptop-B1 | Success |

### G. Layer-2 security

| # | Test | Expected result |
|---|---|---|
| 35 | Check the port-security status of F0/1 on ASW-A1 | Two sticky MACs learned (phone and PC), violation count 0 |
| 36 | Connect an extra device to ASW-A2 F0/1 (or a third device behind the phone on ASW-A1), then check the port-security status | Violation counter increments; port stays up (restrict) |
| 37 | Check the DHCP snooping binding table on ASW-A1 | Entries for the PC and the phone |
| 38 | Plug a rogue DHCP server (PC-PT with a DHCP service) into an access port | It cannot hand out leases (untrusted port) |
| 39 | Check the ARP inspection statistics on ASW-B1 | Forwarded and dropped counts increase when you spoof an ARP |

### H. Failure and redundancy tests

| # | Test | Expected result |
|---|---|---|
| 40 | Continuous ping PC-A1 to 203.0.113.10, then shut R1 G0/0/0 | A few packets lost, then traffic recovers via link 2. the routing table on R1 shows the backup default (AD 5) |
| 41 | Re-enable R1 G0/0/0 | Traffic returns to the primary path |
| 42 | Continuous ping PC-A1 to SRV2, then shut down CSW1 | A short interruption, then success through CSW2 (OSPF re-converges) |
| 43 | Shut down DSW-A1 | the HSRP status on DSW-A2 shows it Active for all groups; PC-A1 keeps its Internet access |
| 44 | Bring DSW-A1 back | It pre-empts and becomes Active for VLANs 10 and 99 again |
| 45 | Unplug one link of DSW-B1's Po1 | The EtherChannel stays up with one port; no outage |
| 46 | Shut down R2 G0/2 | All Data Centre servers become unreachable, so DNS fails and SW-C1 loses its management path. DHCP still works because it runs on R2. Note how you would remove this single point of failure |

### I. IPv6

| # | Test | Expected result |
|---|---|---|
| 47 | `ping 2001:db8:a::1` from R1 | Success |
| 48 | `ping 2001:db8:11::<CSW1 EUI-64 address>` from R1 | Success |
| 49 | Check the IPv6 static routes on R1 | Primary default via 2001:db8:a::1, backup with AD 5 not installed |

---

## Stretch goals (optional)

- Put R2 in **OSPF Area 10** and make the CSW switches the ABRs; summarise the Data Centre prefixes.
- Add a second Data Centre switch (SW-C2) with an EtherChannel to SW-C1 and a second link to R2, then use a Layer-3 pair running HSRP so the Data Centre has no single point of failure.
- Add a second LWAP in Office B (for example on ASW-B1) and confirm both register with WLC1.
- Configure **SSH** access from a jump host in the Data Centre by changing ACL 1 to a named ACL.
- Add a **DMZ VLAN 32** for SRV2 and move the static NAT to point there; write an ACL to protect the other servers.
- Replace OSPF on the Data Centre with **EIGRP** and redistribute it.
