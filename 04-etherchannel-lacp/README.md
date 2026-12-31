# Lab 04: EtherChannel (LACP)

[← Back to all labs](../README.md)

## Objective

Bundle parallel switch links into a single logical link with LACP for more bandwidth and link redundancy.

## Topology

_Topology diagram and device details are in the lab file (`04-etherchannel-lacp.pkt`). Add a screenshot here once exported: `topology.png`._

## Skills covered

- LACP channel groups (active mode)
- Port-channel interface configuration
- Running a trunk across the EtherChannel
- Load-balancing hash and verification

## Key commands

```cisco
interface range gi0/1-2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
port-channel load-balance src-dst-mac
show etherchannel summary
show etherchannel port-channel
show interfaces port-channel 1
```

## Lab files

| File | Description |
|------|-------------|
| `04-etherchannel-lacp.pkt` | Cisco Packet Tracer topology file |
| `04-etherchannel-lacp.pdf` | Step-by-step walkthrough of the lab |
