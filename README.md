# ENCOR labs

Cisco Modeling Labs (CML) files for CCNP ENCOR 350-401. The folders match my [study notes](https://baltejgiri.com/notes/encor/), one per chapter.

## Chapter 1: Packet forwarding

[Notes](https://baltejgiri.com/notes/encor/ch01-packet-forwarding/)

| Lab | What you do |
|---|---|
| [VLANs and 802.1Q trunks](ch01-packet-forwarding/vlans-and-trunks/) | Two switches, one trunk, two user VLANs. |
| [Trunk tickets](ch01-packet-forwarding/trunk-tickets/) | The same network after a bad change window. Two tickets to solve. |
| [Layer 3 interfaces](ch01-packet-forwarding/layer-3-interfaces/) | Subinterfaces, SVIs and a routed port, with IPv4 and IPv6. |
| [CEF forwarding](ch01-packet-forwarding/cef-forwarding/) | Static routing over three routers, then follow a packet through CEF. |

## Chapter 2: Spanning Tree Protocol

[Notes](https://baltejgiri.com/notes/encor/ch02-spanning-tree/)

| Lab | What you do |
|---|---|
| [Root bridge election](ch02-spanning-tree/root-bridge/) | Three switches in a triangle. Find out who wins and why. |
| [Port roles and parallel links](ch02-spanning-tree/port-roles/) | Two links between the same switches. See which one blocks. |
| [Building the tree](ch02-spanning-tree/building-the-tree/) | Five switches. Predict every port before you check it. |
| [Link failures](ch02-spanning-tree/link-failures/) | Time what each failure costs with classic STP. |
| [RSTP](ch02-spanning-tree/rstp/) | The same failures again with Rapid PVST+. |

## Chapter 3: STP tuning and protection

[Notes](https://baltejgiri.com/notes/encor/ch03-stp-tuning/)

| Lab | What you do |
|---|---|
| [Root bridge placement](ch03-stp-tuning/root-placement/) | Choose the root and backup, then see what a rogue switch does. |
| [Root guard and BPDU guard](ch03-stp-tuning/root-guard-and-bpdu-guard/) | Protect the root and the user ports. |
| [Spanning tree best practice](ch03-stp-tuning/best-practice/) | A full building with roots per VLAN and every protection turned on. |

## Chapter 4: Multiple Spanning Tree

[Notes](https://baltejgiri.com/notes/encor/ch04-mst/)

| Lab | What you do |
|---|---|
| [MST basics](ch04-mst/mst-basics/) | Move five switches from PVST+ to one MST region. |
| [MST tuning](ch04-mst/mst-tuning/) | Cost and port priority per instance, plus a ticket. |
| [MST region boundary](ch04-mst/region-boundary/) | Put a Rapid PVST+ switch next to an MST region. |

## Chapter 5: VLAN trunks and EtherChannel

[Notes](https://baltejgiri.com/notes/encor/ch05-etherchannel/)

| Lab | What you do |
|---|---|
| [Collapsed core uplinks](ch05-etherchannel/collapsed-core/) | Trunks, DTP, and LACP, PAgP and static bundles from factory settings. |
| [VTP, DTP and EtherChannel tickets](ch05-etherchannel/vtp-dtp-etherchannel-tickets/) | Two tickets on a three-switch network. |
| [Two-tier campus](ch05-etherchannel/two-tier-campus/) | A small campus from Cisco's design guide, then break it. |

## How to use a lab

1. Open a lab folder and read the sheet.
2. Import its `lab.yaml` into CML and start it.
3. Work the tasks. They say what the network should do, not which commands to type.

The labs use the IOSv, IOSv L2 and Alpine Linux images. They are for learning, not for production.

Based on the *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide*, 2nd edition (Cisco Press). The book is not included.
