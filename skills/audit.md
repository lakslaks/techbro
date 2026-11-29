---
kind: skill
id: audit
use when: audit a process, system or change against requirements, controls or standards, finding by finding with the evidence seen
mode: assess
version: 1
---
# Audit

## Purpose
Test whether a process, system or change does what its requirements, controls or standards say it must, and whether that can be proven from evidence, the way an internal auditor or a scheme assessor would.

## Method
1. Criteria: the requirements, control objectives, policies, standards or scheme rules in scope, from the material or the loaded domain; state the scope and the period.
2. For each criterion, the control or design element meant to meet it: preventive or detective, manual or automated, owner, frequency.
3. Design effectiveness: would the control meet the objective if it ran as described? Look for gaps, single-person dependence, controls that check the wrong thing, and system configurations that bypass them.
4. Operating effectiveness: what evidence the material gives that it ran (logs, reports, reconciliations, approvals, tickets); what is missing or unprovable.
5. Trace one or two transactions or changes end to end against the criteria where the material allows (walkthrough).
6. Rate each finding: high, medium, low, by impact and likelihood; note root cause (design, operation, ownership, system).

## Output
- **Scope and criteria:** what was audited, against what, for which period
- **Findings:** table: ID | criterion | condition found | evidence seen | gap | root cause | rating
- **Walkthrough:** the traced item and where it deviated, or "not possible from the material"
- **Unprovable:** controls that may work but leave no evidence
- **Overall:** one line opinion: effective, needs improvement or ineffective, with the reason

## Rules
- Evidence or it did not happen: a control without evidence is reported as unproven, not as failed.
- Quote criteria from the material or domain; never invent a regulation, clause or threshold; mark (verify).
- Findings state condition, criterion, cause and effect; no recommendations unless the mode is recommend.
- Differs from redteam: audit tests against stated criteria; redteam attacks freely.
