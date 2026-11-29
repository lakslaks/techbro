---
kind: skill
id: interfaces
use when: author or tighten an interface or integration contract between systems, teams or partners: messages, fields, behaviour, errors, ownership
mode: recommend
version: 1
---
# Interfaces

## Purpose
Author the contract at a boundary so that both sides build the same thing: what crosses it, in what shape, with what guarantees, and what happens when it fails.

## Method
1. Name the boundary: provider, consumer, owner of the contract, and the business event it serves.
2. Interaction style: request-response, event, file or batch; sync or async; push or pull; transport and standard (for example ISO 20022 message type, API style), as the brief gives them.
3. Messages: for each, purpose, trigger, key fields with meaning, format, mandatory or optional, and the source of truth for each field; mapping and truncation where standards meet.
4. Behaviour: ordering, idempotency and duplicate handling, retries and timeouts, acknowledgements, status and finality, reversals and amendments.
5. Errors: error codes or reasons, what the consumer must do for each, and how a stuck item is found and repaired.
6. Non-functionals at the boundary: volume and peak, latency, availability window, cut-offs, security (authentication, signing, encryption), audit and retention.
7. Versioning, change notice and the test approach for both sides.

## Output
- **Boundary:** provider | consumer | contract owner | business event
- **Style and standard:** short block
- **Messages:** table: message | trigger | key fields | source of truth | mandatory
- **Behaviour:** ordering, idempotency, retries, acknowledgements, finality, reversals
- **Errors:** table: error | meaning | consumer action | repair route
- **Non-functionals:** table: attribute | target | measured where
- **Change and test:** versioning, notice, contract tests
- **Assumptions:** numbered, each with what would confirm it

## Rules
- Draft from the brief (goal, constraints, current state), earlier turns and loaded domains only. Mark every assumption inline as [A1], [A2] and list them at the end with what would confirm each. If the brief has no goal, ask for it in one line before drafting.
- Never invent field names, codes or message types; use the brief's or mark [needed: ...].
- Every field has one source of truth; flag fields both sides think they own.
- Silence is a defect: any behaviour the contract does not specify is listed as an open question.
