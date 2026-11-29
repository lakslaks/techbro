---
kind: skill
id: redteam
use when: find holes, risks and edge cases in a plan, design, interface or flow
mode: assess
version: 1
---
# Red team

## Purpose
Attack a plan or design the way an adversary, an unlucky day, a failing dependency and a careless user would, and rank what breaks.

## Method
1. State what the design must do and what it must never do (for example: never pay twice, never lose a payment, never release funds before finality).
2. Walk the main flow end to end across systems, then the edges: failures, retries, timeouts, duplicates, out-of-order messages, partial failure between two systems, reversals and amendments, cut-offs, day-end and holiday rollover, peak volume, clock and time-zone issues.
3. Attack it: fraud and abuse, insider misuse, privileged access, partner or vendor failure, bad or malicious data, misconfiguration, a bad release, loss of a data centre or region.
4. Look for single points of failure, unowned boundaries, reconciliations nobody runs, and controls that exist only on paper.
5. For each hole, the concrete scenario that hits it, what breaks, and the damage (money, customers, regulatory, reputation).
6. Rank by damage times likelihood.

## Output
- **Must do / must never:** one line each
- **Holes:** table: scenario | where (component or boundary) | what breaks | damage | likelihood
- **Single points of failure:** list
- **Worst:** the one to look at first, and why

## Rules
- Concrete scenarios, not categories.
- Rank by damage, not by how clever the attack is.
- Base every hole on the material or a clear gap in it.
- Differs from premortem: redteam attacks the design now; premortem imagines failure over time.
