# Enterprise Campus Network Design

A secure, redundant, dual-stack (IPv4/IPv6) campus network for a university with four departments, built and tested in **Cisco Packet Tracer**. It follows the three-tier hierarchical model (core, distribution, access) and is protected at the Internet edge by a **Cisco ASA 5506-X** firewall with a DMZ.

![Topology](images/topology.png)

## Features

| Area | Implementation |
| --- | --- |
| Segmentation | One VLAN per department (Administration, Finance, Engineering, Student Services), plus management (VLAN 99) and server (VLAN 100) VLANs, 802.1Q trunks with allowed-VLAN lists |
| Layer 2 resilience | Rapid PVST+, with each VLAN's root bridge on its HSRP active switch; 2-link LACP EtherChannel on every access uplink and between each distribution pair |
| Gateway redundancy | HSRP on every VLAN, with active roles alternating between the two distribution switches |
| Routing | Routed core; single-area OSPFv2 (IPv4) and OSPFv3 (IPv6); passive user-facing SVIs; Layer 3 EtherChannel between the cores; default route originated by the edge router |
| IPv6 | Dual stack on every link and VLAN; hosts get addresses by SLAAC |
| Services | Central DHCP server (one pool per VLAN, relayed with `ip helper-address`), DNS, web and FTP servers |
| Departmental ACLs | Extended ACLs on the gateways: Engineering and Student Services cannot start connections to Finance; Student Services cannot reach Administration or the FTP server |
| Device hardening | Enable secret, password encryption, banners, SSH v2 only, standard ACL limiting SSH to the management VLANs, unused ports shut down |
| Firewall and DMZ | ASA 5506-X with inside / DMZ / outside zones, PAT for campus users, static NAT for the public web server, zone ACLs; the DMZ cannot start connections into the campus |

## Devices

| Layer | Devices | Model |
| --- | --- | --- |
| Internet (simulated) | ISP, Internet server | ISR 4331, Server-PT |
| Firewall | ASA-FW | ASA 5506-X |
| Edge | R-EDGE | ISR 4331 |
| Core | Core-1, Core-2 | Catalyst 3650-24PS |
| Distribution | Dist-A1, Dist-A2 (Block A), Dist-B1, Dist-B2 (Block B) | Catalyst 3650-24PS |
| Access | ACC-ADM, ACC-FIN, ACC-ENG, ACC-STU | Catalyst 2960-24TT |
| Server block | DC-MLS; DHCP, DNS and FTP servers | Catalyst 3650-24PS, Server-PT |
| DMZ | Web server | Server-PT |

## Addressing

| VLAN | Name | IPv4 | IPv6 | Gateway (HSRP virtual IP) |
| --- | --- | --- | --- | --- |
| 10 | Administration | 10.1.10.0/24 | 2001:DB8:ACAD:10::/64 | 10.1.10.1 |
| 20 | Finance | 10.1.20.0/24 | 2001:DB8:ACAD:20::/64 | 10.1.20.1 |
| 30 | Engineering | 10.2.30.0/24 | 2001:DB8:ACAD:30::/64 | 10.2.30.1 |
| 40 | Student Services | 10.2.40.0/24 | 2001:DB8:ACAD:40::/64 | 10.2.40.1 |
| 99 | Management (Block A / B) | 10.1.99.0/24, 10.2.99.0/24 | 2001:DB8:ACAD:99::/64, :199::/64 | 10.1.99.1, 10.2.99.1 |
| 100 | Servers | 10.100.100.0/24 | 2001:DB8:ACAD:100::/64 | 10.100.100.1 |
| – | DMZ (ASA) | 10.200.200.0/24 | – | 10.200.200.1 |

- Point-to-point routed links: /30s from 10.255.0.0/24, /64s from 2001:DB8:ACAD:FF00::/56
- Firewall to R-EDGE: 10.255.1.0/30
- Public side: 203.0.113.0/29 (ASA outside 203.0.113.1, ISP 203.0.113.2, web server 203.0.113.3)
- Servers: DHCP 10.100.100.10, DNS 10.100.100.11, FTP 10.100.100.13, Web 10.200.200.10

## Repository contents

| Path | Contents |
| --- | --- |
| [`packet-tracer/campus-network.pkt`](packet-tracer/campus-network.pkt) | The complete Packet Tracer file |
| [`configs/`](configs/) | Running configuration of every network device |
| [`images/`](images/) | Topology diagram and verification screenshots |

## Running it

1. Open `packet-tracer/campus-network.pkt` in Cisco Packet Tracer (built with version 9.0).
2. Lab credentials on every device: username `cisco`, password `cisco` (console, enable and SSH).
3. SSH is accepted only from the management VLAN. Use the **IT admin** laptop (10.1.99.50), e.g. `ssh -l cisco 10.1.99.2`.

## Verification

| Test | Result |
| --- | --- |
| EtherChannel bundles (`show etherchannel summary`) | All port-channels up (SU), members bundled (P) |
| HSRP (`show standby brief`) | One active and one standby switch per VLAN |
| OSPF (`show ip ospf neighbor`) | FULL adjacencies between all Layer 3 devices |
| DHCP and SLAAC | PCs receive IPv4 and IPv6 addresses automatically |
| Inter-VLAN and Internet connectivity | Pings succeed between VLANs and to the Internet server through PAT |
| Web access | `http://web.campus.local` from inside; `http://203.0.113.3` from the Internet (static NAT) |
| Departmental ACLs | Student Services → Finance blocked, as designed |
| Firewall | Internet → campus and DMZ → campus blocked, as designed |
| Management | SSH works from the IT laptop and is refused from department PCs |
| Link failure | Shutting one EtherChannel member causes no packet loss |

<p>
<img src="images/etherchannel.png" width="49%">
<img src="images/ospf-neighbors.png" width="49%">
</p>
<p>
<img src="images/hsrp.png" width="49%">
<img src="images/asa-xlate.png" width="49%">
</p>
<p>
<img src="images/pc-dhcp-slaac.png" width="49%">
<img src="images/acl-blocked.png" width="49%">
</p>
<p>
<img src="images/static-nat-web.png" width="49%">
<img src="images/ssh-management.png" width="49%">
</p>

The full implementation in Packet Tracer:

![Packet Tracer topology](images/packet-tracer-topology.png)

## Challenges

- **EtherChannel bundles would not form.** Member ports were suspended with *"vlan mask is different"* because the port-channel interfaces allowed all VLANs while the members allowed only some. Fixed by bundling the bare ports first and applying trunk settings only on the port-channel interfaces.
- **ASA 5505 licence limit.** The 5505 base licence restricts the third zone, which dropped the DMZ server's replies to campus users and cannot be changed in Packet Tracer. Replaced with an ASA 5506-X.
- **Packet Tracer ASA limitations.** Port-based static NAT is not supported, so the web server was given its own public address on a /29; some return traffic needed explicit ACL permits.
- **OSPF reconvergence in Packet Tracer.** After a core switch failure, the simulator sometimes does not recalculate an equal-cost route until the OSPF process is cleared; real devices reconverge automatically.

## Limitations

- The firewall path is IPv4 only, so campus hosts have no IPv6 Internet access.
- Departmental ACLs filter IPv4 only.
- The server switch, the firewall and the edge router are single devices.
- Simple shared lab passwords; production would use unique credentials and centralized AAA.

## Team

Built as a group project for COE 444 (Network Design) at King Fahd University of Petroleum & Minerals by **Hussein Hardan**, **Abdulrahman Alhendawi** and **Talal Alshammari**.
