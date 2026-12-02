# Multi-Area OSPF + RIP Redistribution Lab

A GNS3 lab demonstrating multi-area OSPF design with special area types (Total Stub, NSSA), multiple ASBRs, RIPv2 redistribution, and selective route filtering.

## Topology

![Topology](topology.png)

## Network Overview

| Domain / Area | Routers | Type | Notes |
|---------------|---------|------|-------|
| OSPF Area 0   | R1, R2, R3, R8 | Backbone | Shared segment 10.1.1.0/24 via Switch1 |
| OSPF Area 20  | R2, R4 | Normal | Link 10.1.20.0/24, Loopbacks 20.1.x.1 |
| OSPF Area 30  | R3, R5 | **Total Stub** | Link 10.1.30.0/24, Loopbacks 30.1.x.1 |
| OSPF Area 40  | R8, R9 | **NSSA** | Link 40.0.0.0/24 |
| OSPF Area 80  | R4, R7 | Normal | Link 80.0.0.0/24, Loopbacks 80.1.x.1 |
| RIPv2 AS      | R1, R6 | External | Link 192.168.1.0/24, Loopbacks 70.1.x.1 |
| RIP AS        | R9, R10 | External | Link 60.0.0.0/24, Loopbacks 60.1.x.1 |
| ISP           | ISP, R1 | Upstream | Link 50.0.0.0/24 |

## Features Implemented

- Multi-area OSPF design (Area 0, 20, 30, 40, 80)
- **Total Stubby Area** (Area 30): blocks external and inter-area routes; only a default route is injected
- **NSSA** (Area 40): R9 acts as ASBR, injecting RIP routes as Type 7 LSAs, translated to Type 5 at the ABR (R8)
- **ASBR redistribution**
  - R1: RIPv2 <-> OSPF (+ default route toward ISP)
  - R9: RIP <-> OSPF (NSSA)
- **Route filtering**: only the following networks are allowed to be advertised/redistributed:

| Network | Source |
|---------|--------|
| 20.1.0.0/16 | Area 20 loopbacks (R4) |
| 30.1.0.0/16 | Area 30 loopbacks (R5) |
| 40.0.0.0/24 | NSSA link (R8-R9) |
| 60.1.0.0/16 | RIP AS loopbacks (R10) |
| 70.1.0.0/16 | RIPv2 AS loopbacks (R6) |
| 80.1.0.0/16 | Area 80 loopbacks (R7) |

All other prefixes are denied (prefix-list / route-map).

## IP Addressing

| Link | Subnet | Endpoints |
|------|--------|-----------|
| ISP - R1 | 50.0.0.0/24 | .2 / .1 |
| R1 - R6 | 192.168.1.0/24 | .1 / .2 |
| Area 0 (Switch1) | 10.1.1.0/24 | R1 .1, R2 .2, R3 .3, R8 .4 |
| R2 - R4 | 10.1.20.0/24 | .1 / .2 |
| R3 - R5 | 10.1.30.0/24 | .1 / .2 |
| R4 - R7 | 80.0.0.0/24 | .1 / .2 |
| R8 - R9 | 40.0.0.0/24 | .1 / .2 |
| R9 - R10 | 60.0.0.0/24 | .1 / .2 |

## Verification Commands

```
show ip ospf neighbor
show ip route
show ip route ospf
show ip ospf database
show ip ospf database nssa-external
show ip protocols
show ip prefix-list
show route-map
ping / traceroute between loopbacks
```

Expected results:

- R5 (Total Stub) sees only intra-area routes plus a default route (`O*IA 0.0.0.0/0`)
- R9 originates Type 7 LSAs in the NSSA; ABR R8 translates them to Type 5
- Only the allowed prefixes (20, 30, 40, 60, 70, 80) appear across domains

## Tools

- GNS3
- Cisco IOS routers

## Configs

Router configs are in the [`configs/`](configs/) folder (`R1.txt` ... `R10.txt`).

## Author

Your Name - DevOps / Network Engineer
