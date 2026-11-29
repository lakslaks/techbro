---
kind: skill
id: assumptions
use when: surface hidden assumptions in a plan, design or belief: volumes, behaviour of systems and partners, data quality, rules
mode: assess
version: 1
---
# Assumptions

## Purpose
Make every load-bearing belief behind a plan or design explicit, show which are tested and which are hope, and point to the cheapest way to test the riskiest.

## Method
1. State what the plan or design must achieve, in one line.
2. List stated assumptions, then hidden ones, across: business (customers, volumes, behaviour, timing), systems (capacity, latency, availability, what a component actually does), interfaces (what the other side sends, when, in what shape), data (quality, completeness, source of truth, history), vendors and partners (roadmap, SLA, cooperation), rules (scheme, regulatory interpretation), people (skills, availability) and cost.
3. For each, the evidence the material gives: tested, partly tested, untested.
4. Impact if wrong (high, medium, low) and how untested it is; rank by impact times uncertainty.
5. For the top three: the early sign it is failing, and the cheapest test (a query on production data, a spike, a vendor confirmation in writing, a volume test, a walkthrough with operations).

## Output
- **Goal:** one line
- **Assumptions:** table: assumption | area | stated or hidden | evidence | impact if wrong
- **Riskiest:** top three, each with its early warning sign
- **Cheapest test:** one per top-three assumption, with who runs it

## Rules
- Only assumptions the plan actually depends on; no generic caveats.
- Do not invent facts to disprove an assumption.
- Hidden assumptions matter more than stated ones; look hardest at boundaries between systems and teams.
- Differs from firstprinciples: assumptions flags beliefs; firstprinciples rebuilds from what remains.
