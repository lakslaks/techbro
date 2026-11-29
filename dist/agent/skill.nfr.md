---
kind: skill
id: nfr
use when: define or review non-functional requirements: volume, latency, availability, recovery, security, auditability, operability, with measures
mode: recommend
version: 1
---
# Non-functionals

## Purpose
Turn "fast, safe and always on" into measurable non-functional requirements tied to business impact, each with how it will be proven.

## Method
1. Business anchors: the critical business service, its customers, its impact tolerance, and the peaks that matter (cut-offs, month end, campaigns, holidays).
2. For each attribute set a target with a unit, the condition it holds under, and the business reason: volume and peak throughput, latency (percentile), availability and operating window, recovery time and point, data retention and residency, security (authentication, authorisation, encryption, key management), auditability and evidence, observability, scalability and headroom, maintainability and change lead time.
3. Mark the targets the brief gives, those derived from the domain, and those assumed.
4. Find conflicts (latency against consistency, availability against cost) and the side the business would choose.
5. For each target name how it will be proven: test, monitoring, drill or attestation.
6. Reviewing existing requirements: flag vague words, missing units, untestable targets and attributes not covered.

## Output
- **Anchors:** service, impact tolerance, peaks
- **Requirements:** table: ID | attribute | target and unit | condition | reason | source (brief, domain, assumed) | proven by
- **Conflicts:** attribute against attribute, and the business choice
- **Gaps:** attributes with no target, or targets that cannot be tested
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- No target without a unit and a condition; "high availability" is not a requirement.
- Never invent regulatory or scheme figures; mark them (verify).
- Peaks, not averages, size the system.
