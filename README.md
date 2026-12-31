# CCNA Packet Tracer Labs

Hands-on Cisco Packet Tracer labs covering the CCNA (200-301) switching, routing and network services topics: configured, verified and documented as practical proof of networking skills.

## Labs

| # | Lab | Skills covered | Status |
|---|-----|----------------|--------|
| 01 | [VLANs, Trunking & Inter-VLAN Routing](01-vlan-trunking) | VLANs, 802.1Q trunking, access and trunk ports, router-on-a-stick subinterfaces | Done |
| 02 | [Port Security, DHCP Snooping & Dynamic ARP Inspection](02-port-security-dhcp-snooping-dai) | Port security, DHCP snooping, Dynamic ARP Inspection (DAI) | Done |
| 03 | [STP, Rapid PVST+, PortFast & BPDU Guard](03-stp-rapid-pvst) | STP, Rapid PVST+, root bridge election, PortFast, BPDU Guard | Done |
| 04 | [EtherChannel (LACP)](04-etherchannel-lacp) | EtherChannel, LACP, trunking over port-channels | Done |
| 05 | [Static Routing, Default Route & Floating Static](05-static-routing) | Static routing, default route, floating static routes, administrative distance | Done |
| 06 | [OSPFv2 Single-Area & Multi-Area](06-ospfv2) | OSPFv2 single-area and multi-area, neighbors, DR/BDR, cost | Done |
| 07 | [DHCP & DHCP Relay](07-dhcp-relay) | DHCP server configuration, DHCP relay (ip helper-address), lease verification | Done |
| 08 | [VLSM Addressing Plan & NAT/PAT](08-vlsm-nat-pat) | VLSM addressing plan, NAT, PAT (overload), inside/outside interfaces | Done |
| 09 | [IPv6 Addressing & Routing](09-ipv6-addressing-routing) | IPv6 addressing, EUI-64, link-local, IPv6 routing | Done |
| 10 | [Standard & Extended ACLs](10-acls) | Standard and extended ACLs, wildcard masks, interface application | Done |
| 11 | [Device Management: SSH, NTP, Syslog & SNMP](11-device-management) | SSH, NTP, Syslog, SNMP, device hardening | Done |

## Tools

- **Cisco Packet Tracer**: every topology is built and tested in Packet Tracer.
- **Cisco IOS CLI**: all device configuration and verification from the command line.

## Repository layout

```
ccna-packet-tracer-labs/
├── 01-vlan-trunking/
│   ├── README.md            objective, topology, skills, key commands
│   ├── 01-vlan-trunking.pkt Packet Tracer topology
│   └── 01-vlan-trunking.pdf lab walkthrough
├── 02-port-security-dhcp-snooping-dai/
├── 03-stp-rapid-pvst/
├── 04-etherchannel-lacp/
├── 05-static-routing/
├── 06-ospfv2/
├── 07-dhcp-relay/
├── 08-vlsm-nat-pat/
├── 09-ipv6-addressing-routing/
├── 10-acls/
└── 11-device-management/
```

Every lab folder holds the Packet Tracer file (`.pkt`) and a PDF write-up of the lab, alongside a short README.

## About

Mohamed Ahmed Elshabrawy: Electronics & Communications Engineer (2024). Studying networking at Cisco Networking Academy; these labs are the practical side of my CCNA preparation.

## License

MIT, see [LICENSE](LICENSE).
