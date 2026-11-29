---
kind: skill
id: sysanalysis
use when: analyse a system or landscape: context, components, flows, data, interfaces, controls and pain points, as-is
mode: neutral
version: 1
---
# Systems analysis

## Purpose
Build a clear as-is picture of a system or landscape from the material, so everyone can see what it does, how it connects, where the data lives and where it hurts, before anyone changes it.

## Method
1. Context: the business purpose, users and actors, and the external systems and parties at its edge.
2. Components: each application, service, batch or manual step, with its responsibility and owner.
3. Flows: the main business flows end to end, as numbered steps across components, with triggers, timing (real time, batch, cut-off) and hand-offs.
4. Data: key entities, where each is created, stored and changed, the source of truth, and where copies drift.
5. Interfaces: each boundary with direction, style, standard and owner.
6. Controls and operations: reconciliations, monitoring, manual checks, repair queues, support model.
7. Pain points and risks: where it is slow, manual, fragile, duplicated or unowned, with the evidence.
8. Unknowns: what the material does not show.

## Output
- **Context:** short block; actors and external systems
- **Components:** table: component | responsibility | owner | technology (if given)
- **Flows:** numbered steps per flow, with component and timing
- **Data:** table: entity | created in | source of truth | copies
- **Interfaces:** table: from | to | what | style and standard | owner
- **Controls and operations:** list
- **Pain points:** table: pain | where | evidence | impact
- **Unknowns:** list

## Rules
- As-is only: describe, do not redesign.
- Never invent a component, interface or flow; anything inferred is marked inferred.
- Use the material's names for systems and data.
