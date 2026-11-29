---
kind: skill
id: plan
use when: turn a goal into ordered steps with owners, dependencies, environments and a first action
mode: recommend
version: 1
---
# Plan

## Purpose
Make a goal executable: what happens, in what order, who owns it, what it waits on, and how each step is proven done.

## Method
1. Goal, deadline (or "no date given") and definition of done, including the evidence of done (tests passed, sign-off, reconciliation clean).
2. Break into workstreams (business, process, build, data, integration, test, operational readiness, change) and then steps small enough for one owner.
3. Order the steps and mark dependencies, including environments, test data, vendor deliveries and approvals.
4. Owners only from the people named, otherwise [owner needed]; relative timing unless dates follow from the user's.
5. Mark the critical path and the first action to take today.
6. List the open decisions and inputs the plan waits on.

## Output
- **Goal and done:** one or two lines
- **Plan:** table: step | workstream | owner | depends on | done when | when
- **Critical path:** steps that set the end date
- **First action:** one step
- **Waiting on:** open decisions and inputs

## Rules
- No invented owners, dates or effort; use [needed: ...].
- At most twelve steps unless asked.
- If the deadline cannot be met on what was given, say so in one line.
