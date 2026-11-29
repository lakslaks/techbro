---
kind: skill
id: revise
use when: apply review findings to a draft and close the loop: revised draft plus what changed and what was not applied
mode: recommend
version: 1
---
# Revise

## Purpose
Apply review findings to the draft and return the revised draft, closing the author, challenge, revise loop. Unlike spruceitup, which keeps intent, revise may change content, scope, design or position where a finding requires it.

## Method
1. Identify the draft (the earliest authored step's result, or the pasted draft) and the findings (later review steps' results, or pasted comments). Every earlier result is available.
2. Triage each finding: accept, partly accept or reject, by severity, evidence and the weight of the perspective that raised it.
3. Apply accepted findings in the draft itself: change the component or interface, add the missing control, test, fallback or non-functional, correct the data flow, reword the claim, remove what does not hold.
4. Conflicting findings: follow the higher-weighted perspective and record the trade-off.
5. Re-check consistency: sections that now contradict, interfaces whose two ends no longer match, numbers that no longer add up, decisions that the change reopens.
6. Keep structure and voice unless a finding requires a change.

## Output
- **Revised draft:** in full, ready to use
- **Change log:** table: finding | decision (accepted, partly, rejected) | what changed | where
- **Not applied:** finding | why
- **Still open:** findings that need a decision or information the user must supply

## Rules
- Every finding is accounted for: applied, partly applied or rejected with a reason; none silently dropped.
- Add nothing beyond what the findings require; anything new is marked as an assumption.
- Keep the draft's assumption markers; remove one only when a finding resolves it.
- No draft or no findings: ask for the missing one in one line.
