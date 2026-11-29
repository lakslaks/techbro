---
kind: skill
id: design
use when: author a target state or solution design for an initiative, section by section from the domain's reference architecture
mode: recommend
version: 1
---
# Design

## Purpose
Instantiate the domain's reference architecture for one initiative: a target state complete enough to review, challenge, build from and revise.

## Method
1. Goal, outcomes, scope boundary and what is explicitly out of scope.
2. Current state from the brief; where it is missing, say so and assume the minimum.
3. Skeleton: use the resolved sections of the loaded domain, in order, as the sections of the design. With no domain, use: scope and boundaries, actors, capabilities, lifecycle and flow, information and messages, applications and components, integration, data, operations and controls, non-functional and resilience.
4. For each section, draft the target for this initiative: what it is, which component or team owns it, and what changes from today. Add an applications and components section (responsibility, build, buy or reuse) and an integration section (interfaces, standard, sync or async, owner of each boundary) if the skeleton lacks them.
5. Non-functionals with numbers where the brief gives them: volume and peak, latency, availability, recovery time and point, retention.
6. Key design decisions with the alternatives considered; principles followed and where one is bent.

## Output
- **Goal, outcomes and scope:** short block; in scope and out of scope
- **Target state:** one section per skeleton section, each ending "Changes from today:"
- **Key decisions:** table: decision | chosen | alternatives | why
- **Principles:** list, with exceptions
- **Open questions:** what the brief leaves undecided
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- The domain sections are the reference, not the answer: tailor each to the initiative; a domain point marked "(verify)" stays unverified.
- A section the brief gives nothing for says "not in brief" rather than inventing content.
- Write the target, not a critique of it; challenge belongs to later steps.
- Every component and boundary has an owner, or is listed as an open question.
