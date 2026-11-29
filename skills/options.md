---
kind: skill
id: options
use when: author three genuinely different options for a problem, with what each one bets on technically and commercially
mode: recommend
version: 1
---
# Options

## Purpose
Author three genuinely different options for meeting the goal, each with the bet it makes, so a decision turns on what really separates them.

## Method
1. Goal, hard constraints (regulatory, contractual, platform, budget, date) and the decision criteria implied by the brief.
2. Generate more than three approaches; keep three that differ in kind: build, buy or reuse; central or federated; batch or real time; change the process or change the system; now or staged.
3. For each option:
   - approach in two or three lines, with the components and interfaces it touches
   - the bet: what must be true for it to win (volumes, vendor roadmap, skills, rule interpretation)
   - rough cost, time and effort
   - what it makes easy later, what it rules out, and its lock-in
   - operability: who runs it and what new failure modes it brings
   - main risk and the early signal that the bet is failing
4. Check that a reasonable person could choose each one.
5. Name the axis the choice really turns on.

## Output
- **Goal, constraints, criteria:** short block
- **Options:** one section each: approach, the bet, cost and time, opens up, rules out, operability, main risk, early warning
- **Side by side:** table: option | bet | cost | time | reversibility | lock-in | main risk
- **The real choice:** one or two lines
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- No straw men; "do nothing" only as a real contender, then as a fourth row.
- Do not recommend; ranking belongs to a later step (matrix, adr, memo).
- Costs and timings are rough orders, marked as assumptions unless the brief gives them.
