# Lab 09: IPv6 Addressing & Routing

[← Back to all labs](../README.md)

## Objective

Address a network with IPv6 (global unicast, link-local, EUI-64) and route between IPv6 subnets.

## Topology

_Topology diagram and device details are in the lab file (`09-ipv6-addressing-routing.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- IPv6 addressing: global unicast, link-local, EUI-64
- ipv6 unicast-routing on routers
- IPv6 routing between subnets
- Verification of IPv6 interfaces and the IPv6 routing table

## Key commands

```cisco
ipv6 unicast-routing
interface gi0/0
 ipv6 address <prefix>/64
 ipv6 address <prefix>::/64 eui-64
 ipv6 address fe80::1 link-local
ipv6 route <prefix>/64 <next-hop>
show ipv6 interface brief
show ipv6 route
```

## Lab files

| File | Description |
|------|-------------|
| `09-ipv6-addressing-routing.pkt` | Cisco Packet Tracer topology file |
| `09-ipv6-addressing-routing.pdf` | Step-by-step walkthrough of the lab |
