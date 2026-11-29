---
kind: skill
id: premortem
use when: find failure modes before starting a plan, launch, migration or cutover
mode: assess
version: 1
---
# Premortem

## Purpose
Find how a plan, release, migration or cutover fails before it starts, by assuming failure and working backwards to its causes and earliest signals.

## Method
1. Assume it has failed at its deadline or on go-live day. Describe the failure in one line as the business, operations or a regulator would.
2. List causes across: scope, dependencies, vendors and partners, people and skills, data (migration, quality, reconciliation), technology (performance, integration, environments), testing coverage, cutover and fallback, operational readiness, regulation, money, adoption.
3. Keep the causes that are plausible for this plan; drop generic disasters.
4. Rank by likelihood times damage.
5. For each top cause, the earliest observable sign and who would see it first (a test result, a defect trend, a reconciliation break, a vendor delay).
6. Name the failure nobody on the plan owns.

## Output
- **Failure:** one line
- **Causes:** five at most, ranked, each with likelihood and damage
- **Early signs:** per cause, with who sees it first
- **Unowned:** the failure no one owns

## Rules
- Plausible causes rooted in the plan, not generic disasters.
- No probabilities unless the user gives them; use high, medium, low.
- Differs from redteam: premortem imagines failure over time; redteam attacks the design now.
