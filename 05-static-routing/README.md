# Lab 05: Static Routing, Default Route & Floating Static

[← Back to all labs](../README.md)

## Objective

Reach remote networks with static routes, use a default route towards the ISP, and keep a floating static route as a backup path.

## Topology

_Topology diagram and device details are in the lab file (`05-static-routing.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- Static routes with next-hop addresses
- Default route (0.0.0.0/0)
- Floating static route via administrative distance
- Route verification and troubleshooting

## Key commands

```cisco
ip route <network> <mask> <next-hop>
ip route 0.0.0.0 0.0.0.0 <next-hop>
ip route <network> <mask> <backup-next-hop> 200
show ip route
show ip route static
```

## Lab files

| File | Description |
|------|-------------|
| `05-static-routing.pkt` | Cisco Packet Tracer topology file |
| `05-static-routing.pdf` | Step-by-step walkthrough of the lab |
