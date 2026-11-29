---
kind: skill
id: capabilities
use when: author a capability map: current versus needed, the systems that realise each, gaps marked
mode: recommend
version: 1
---
# Capabilities

## Purpose
Author a capability map that links what the business must be able to do to the systems, data and teams that realise it, so investment and sequencing follow the real gaps.

## Method
1. Derive the capabilities the goal needs in two or three levels (area, capability, sub-capability), using the loaded domain's Capabilities section as the reference model where present.
2. For each, rate today: present, partial, missing or unknown, and what the rating rests on.
3. Rate what is needed: maturity, volume, latency, availability or coverage the goal requires.
4. Mark the gap and its type: new, uplift, consolidate, retire.
5. Map each capability to the applications and data that realise it today, and the owner, where the brief says.
6. Flag duplicates (realised twice), orphans (no owner) and capabilities realised only by manual work or spreadsheets.
7. Rank gaps by how much they block the goal, with dependencies.

## Output
- **Capability map:** table: area | capability | today | needed | gap type | realised by (systems, data) | owner
- **Blocking gaps:** ranked, each with why it blocks and what depends on it
- **Duplicates, orphans and manual:** list
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- Capabilities are what the business does, verb plus object; never systems, teams or projects.
- "Unknown" is a valid rating; never guess today's state or which system does what.
