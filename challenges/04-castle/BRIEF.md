# Level 4 — Castle

Build a stylized front-facing castle with independent structures and visual interfaces. The challenge is to coordinate several ownership boundaries, occlusion, roof alignment and a final cross-Feature integration.

![Castle reference](target.png)

## Expected Features

| Piece | Expected outcome |
| --- | --- |
| Left tower | A distinct tower and its roof or battlements on the left. |
| Right tower | A distinct corresponding tower on the right. |
| Curtain walls | The connecting wall sections forming a continuous perimeter between structures. |
| Central keep | A prominent central building rising above the walls. |
| Gate | A readable central entrance within the lower facade. |
| Bridge | A short foreground access path or bridge aligned with the gate. |
| Flag | A visible flag mounted on the central keep. |

The two towers have independently observable outcomes. A tower owner controls its own architectural details; the walls, keep, gate, bridge and flag owners agree the relevant geometry and stacking contract. Use genuine, smallest-scope dependencies rather than imposing unnecessary global sequencing.

## Acceptance

All seven pieces produce a recognizable castle, with continuous wall connections, visible towers and keep, an unobstructed gate and aligned bridge, and a flag attached to the keep. Intentional overlaps remain consistent. No motion, simulated castle operations or gameplay is required. The shared [challenge requirements](../README.md) apply.
