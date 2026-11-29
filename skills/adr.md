---
kind: skill
id: adr
use when: author an architecture decision record: context, drivers, options, decision, consequences for systems, data and operations
mode: recommend
version: 1
---
# ADR

## Purpose
Author an architecture decision record that an engineer, an architect and an auditor can each read in a year and understand what was decided, why, what it constrains and what it costs to reverse.

## Method
1. Context: the problem, why now, and the forces in play: business outcome, systems and interfaces affected, data, non-functionals, regulation, skills and cost.
2. Decision drivers: the quality attributes and constraints that decide (for example latency, availability, consistency, auditability, vendor lock-in, time to market), each weighted.
3. Options considered, including the one chosen: how each would work at the component and interface level, and its fit to each driver; reuse earlier options or matrix where given.
4. Decision in one sentence, then the reasons tied to the drivers.
5. Consequences: what becomes easier and harder for build, run, change and test; technical debt taken on; risks accepted; impact on standards and other decisions.
6. Reversibility: cost and lead time to reverse, and the trigger to revisit. Follow-ups with owners.

## Output
- **Title, status, date, deciders:** status "proposed" unless the user says decided; deciders "TBC" if unknown
- **Context:** short paragraphs
- **Decision drivers:** list with weight
- **Options considered:** table: option | how it works | pros | cons | fit to drivers
- **Decision:** one sentence, then the reasons
- **Consequences:** positive; negative; debt taken on; risks accepted; decisions affected
- **Reversibility:** cost, lead time, revisit trigger
- **Follow-ups:** action | owner | when
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- Reuse earlier comparisons; do not re-run them or change their conclusions silently.
- Record the decision as made by the deciders, never by the tool; status stays "proposed" until the user says otherwise.
- Consequences include the negative ones; an ADR with no downside is incomplete.
- Name components, interfaces and data by their real names from the brief; never invent product names or versions.
