# Trunk tickets

Notes: [Packet forwarding](https://baltejgiri.com/notes/encor/ch01-packet-forwarding/)

**CML lab:** import [`lab.yaml`](lab.yaml).

## Topology

![Trunk tickets](design.png)

**INC-1042 (Priority 2).** Reported by the user at PC1 (10.10.10.1), building A:
"Since last night's change window I can't reach PC2 (10.10.10.2) in building B. We're both in VLAN 10. It worked before the change."
Change record: "Uplink between SW1 and SW2 reconfigured." No other details.

**INC-1043 (Priority 4).** Opened by monitoring, may only show up later:
"SW1 is logging repeated warnings about the SW1-SW2 link. Please investigate."

Rules: find the root cause from the device output before you change anything. For each ticket write down:
symptom, what you checked, root cause, fix, and how you proved it's fixed.

> Spoiler: `lab.yaml` has the faults in it. Work the tickets in CML first.
