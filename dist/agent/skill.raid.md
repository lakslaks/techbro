---
kind: skill
id: raid
use when: build a log of risks, assumptions, issues and dependencies for a plan, project, release or migration, with owners and actions
mode: neutral
version: 1
---
# RAID

## Purpose
Pull the risks, assumptions, issues and dependencies out of a plan, design or delivery into one log a delivery lead can run week to week and escalate from.

## Method
1. Read the plan, design, dates and people for anything that could go wrong, is taken for granted, is already wrong, or relies on someone outside the team: vendors, other programmes, environments, test data, scheme or regulatory dates, platform teams.
2. Sort each into R, A, I or D; turn an unvalidated assumption the plan depends on into a risk.
3. Rate: risks by likelihood and impact; issues by impact and urgency; dependencies by date needed and confidence.
4. Give each an owner, a mitigation or next action, a due date and the escalation trigger.
5. Link items that drive each other.
6. Pick the items for the next status meeting and those to escalate now.

## Output
- **RAID log:** table: ID | type | item | rating | owner | mitigation or next action | due | escalate when | linked to
- **Escalate now:** items needing a decision above the delivery lead, each with the decision needed
- **Top three for status:** one line each
- **Assumptions to validate:** who validates and by when

## Rules
- One item per row; no duplicates across types.
- An issue is happening now; a risk might happen; a dependency is something we need from someone else.
- Owner is a named role, never "the team"; mark unknown owners as unassigned.
- Ground every item in the material or earlier turns; mark inferred items.
