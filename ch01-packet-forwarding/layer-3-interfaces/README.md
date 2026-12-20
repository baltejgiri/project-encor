# Layer 3 interfaces

Notes: [Packet forwarding](https://baltejgiri.com/notes/encor/ch01-packet-forwarding/)

**CML lab:** import [`lab.yaml`](lab.yaml).

## Topology

![Layer 3 interfaces](design.png)

**Request (from the network team)**
- R1 is the default gateway for both user VLANs: VLAN 10 uses 10.10.10.254/24, VLAN 20 uses 10.20.20.254/24. R1 has one physical link to SW1.
- VLAN 10 is also moving to a new range: 172.16.10.254/24 must work on R1 for VLAN 10 at the same time as the old one.
- SW1 needs its own address in each user VLAN: 10.10.10.1/24 and 10.20.20.1/24.
- SW1 connects to R2 over a point-to-point routed link: SW1 172.30.0.1/30, R2 172.30.0.2/30.
- Everything must be dual stack:

| Network | Prefix | Addresses |
|---|---|---|
| VLAN 10 | 2001:db8:10::/64 | R1 ::1 (also ::ff), SW1 ::2 |
| VLAN 20 | 2001:db8:20::/64 | R1 ::1, SW1 ::2 |
| SW1-R2 | 2001:db8:30::/64 | SW1 ::1, R2 ::2 |

**Questions (prove each answer with device output)**
1. How is a switch's address in a VLAN different from the address on its port to R2?
2. Under what conditions is SW1's VLAN 20 address unusable? Make it happen, then undo it.
3. When PC1 sends a packet to R2's 172.30.0.2, which devices does it pass through, and what changes in the frame at each hop?

## Worth knowing

In CML, disconnecting a PC's link can leave the switch port up, so the VLAN 20 interface may not go down like it would on a real Catalyst.
