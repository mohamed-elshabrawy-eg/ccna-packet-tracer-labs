# Lab 07: DHCP & DHCP Relay

[← Back to all labs](../README.md)

## Objective

Serve addresses from a central DHCP server and relay DHCP requests to it from a subnet that has no local server.

## Topology

_Topology diagram and device details are in the lab file (`07-dhcp-relay.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- DHCP pool configuration on the server
- ip helper-address on the router interface
- Lease and binding verification on both sides
- Troubleshooting clients that fail to get an address

## Key commands

```cisco
ip dhcp pool <pool-name>
 network <network> <mask>
 default-router <gateway>
 dns-server <dns-server>
interface gi0/1
 ip helper-address <dhcp-server-ip>
show ip dhcp binding
show ip dhcp pool
show ip dhcp server statistics
```

## Lab files

| File | Description |
|------|-------------|
| `07-dhcp-relay.pkt` | Cisco Packet Tracer topology file |
| `07-dhcp-relay.pdf` | Step-by-step walkthrough of the lab |
