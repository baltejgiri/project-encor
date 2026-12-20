# VLANs and 802.1Q trunks

Notes: [Packet forwarding](https://baltejgiri.com/notes/encor/ch01-packet-forwarding/)

**CML lab:** import [`lab.yaml`](lab.yaml).

## Topology

![VLANs and 802.1Q trunks](design.png)

**Request (from the network team)**
- PC1 (on SW1) and PC2 (on SW2) are both in VLAN 10. They must be able to reach each other.
- VLAN 20 must also be carried between SW1 and SW2 for future users (PC3 is the first one).
- The link between SW1 and SW2 is the only path between the buildings.

**Questions (prove each answer with device output)**
1. What does a VLAN 10 frame look like on the SW1-SW2 link, compared with on PC1's link? Which fields changed?
2. How do the switches decide where to send a frame for a MAC address they haven't learned yet?
3. What happens to traffic that has no VLAN tag on the SW1-SW2 link? Which VLAN does it belong to, and what if the two ends disagree?
4. How long does a switch remember a MAC address, and how can you watch that happen?
