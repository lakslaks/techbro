---
kind: skill
id: roadmap
use when: author a roadmap of transition states from current to target: systems, data migration, cutover and what has to be true at each stage
mode: recommend
version: 1
---
# Roadmap

## Purpose
Author a path from current to target state where every stage is a state the business and its systems can run in, with migration, cutover and decommissioning made explicit.

## Method
1. Current and target state; take them from earlier steps (design, capabilities) where given.
2. Cut the path into three to six transition states, each stable and runnable, never half a migration.
3. For each stage:
   - what changes: capabilities, applications, interfaces, data, process, organisation
   - data migration and reconciliation needed, and the source of truth during the stage
   - interim arrangements: dual running, bridges, temporary interfaces, manual workarounds, and their risk
   - entry conditions (decisions, funding, dependencies, readiness) and exit criteria (measurable)
   - cutover approach (big bang, phased, parallel run) and the fallback
   - value delivered and what is switched off
4. Dependencies between stages and outside the programme (vendors, schemes, other programmes).
5. Points of no return and the decisions needed before each.

## Output
- **From and to:** short block
- **Stages:** table: stage | changes | data and source of truth | interim risk | entry conditions | exit criteria | cutover and fallback | value and decommissioned
- **Dependencies:** table: dependency | needed by stage | owner
- **Decision points:** decision | needed before | reversible or not
- **Sequencing logic:** why this order, and the alternative order considered
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- Every stage is a runnable state; a stage that cannot run on its own is merged or split.
- No dates or durations unless the brief gives them; use relative sequence.
- Every interim arrangement has an end stage; none becomes permanent by default.
