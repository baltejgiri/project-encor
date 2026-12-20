# RSTP

Notes: [Spanning Tree Protocol](https://baltejgiri.com/notes/encor/ch02-spanning-tree/)

**CML lab:** import [`lab.yaml`](lab.yaml). Same five switches as [building the tree](../building-the-tree/).

## The job

The [link failures](../link-failures/) lab measured about 30 seconds for a direct failure and 50 for an indirect one. Move the same five switches to
Rapid PVST+ and measure the same failures again.

## Topology

![RSTP](design.png)

| Switch | System MAC |
|---|---|
| SW1 | 5254.0011.0011 |
| SW2 | 5254.0013.0013 |
| SW3 | 5254.0012.0012 |
| SW4 | 5254.0015.0015 |
| SW5 | 5254.0014.0014 |

## Notes

- Priorities, costs and timers stay at their defaults.
- In CML, shutting one end of a link leaves the far end up. It just stops hearing BPDUs.
- Restore each failure and let the tree settle before the next.
- Predict first, then check.

---

## WO-2001 · What does Rapid PVST+ save?

1. **Migrate:** all five switches to Rapid PVST+.
   - Where does the switch confirm the protocol?
2. **Compare:** did the root, root ports or blocked ports change?
   - RSTP has a discarding state. What do SW2's and SW4's non-forwarding ports show?
3. **Direct failure:** take SW2's root port down on SW2. Time how long until SW2 forwards toward the root. Restore.
   - Compare with [link failures](../link-failures/), failure B. Which part of RSTP made the difference?
4. **Indirect failure:** shut SW1's port toward SW2, on SW1 only. Time it again. Restore.
   - Compare with [link failures](../link-failures/), failure C and the 6 second RSTP timer.
5. **A classic neighbor:** move SW5 back to classic PVST+ and time its root port. Then move it back to Rapid PVST+.
   - What does SW3 show on its port toward SW5? Why?
