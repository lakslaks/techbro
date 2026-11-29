---
kind: domain
id: settlements
axis: rail
aliases: settlement, settlements, clearing, rail, payment rail, payment system
sections: Scope & boundaries; Vocabulary; Actors & roles; Capabilities; Lifecycle & flow; Information & messages; Funds, settlement & liquidity; Rules & obligations; Risk & controls; Non-functional & resilience; Review signals
version: 2
---
# Settlements (base reference architecture)

Holds across settlement rails. Variants (settlements.rtgs, settlements.ach, settlements.fast) replace a section by using its heading, extend it with "(adds)", or remove it with "Not applicable.". Points marked (verify) and sections marked "To be supplied" are reported as unverified.

## Scope & boundaries
- Covers clearing and settlement between institutions on a payment system: access, message exchange, settlement, liquidity and the participant's operations.
- Out of scope here: customer-facing flow (payments domains), law and contracts (legal domains).
- Our footprint (edit first): rails we use, directly or via a sponsor [list]; access model [direct | indirect via sponsor | via PSP]; settlement accounts and currencies [list].

## Vocabulary
- Gross settlement: each payment settled individually. Net settlement: obligations offset and settled as net positions at set times.
- Real-time versus deferred: when the settlement asset actually moves.
- Settlement asset: central bank money or commercial bank money.
- Finality: the point the system defines as irrevocable and unconditional.
- Direct versus indirect participation; sponsor or settlement bank.
- Cut-off, settlement cycle, operating hours, business-day calendar.
- Prefunding, collateral, intraday liquidity, settlement limits.

## Actors & roles
- System operator; settlement agent (often the central bank); direct participants; indirect participants and their sponsors; technical access providers; overseer or regulator.
- Internal: treasury and liquidity, payment operations, scheme relationship owner, technology run teams.

## Capabilities
- Scheme connectivity and message exchange; participant reference data.
- Submission, queue and status management; cut-off handling.
- Settlement position monitoring; liquidity management and funding; collateral.
- Settlement reconciliation and nostro or settlement account reconciliation.
- Contingency and fallback routing; participant failure handling.
- Scheme reporting, billing reconciliation, compliance with operating rules.

## Lifecycle & flow
- Submit > validate by the system > (queue) > clear > settle > confirm > reconcile.
- Status and finality notifications drive release of funds to customers.
- Operating day: start of day, intraday cycles or continuous settlement, cut-offs, end of day.

## Information & messages
- Message standard on the rail (ISO 20022 or legacy) and the mapping at our boundary (verify per rail).
- Status, confirmation and statement messages (for example pacs.002, camt.05x) used for reconciliation (verify per rail).
- Data truncation at boundaries; structured data requirements by the rail.

## Funds, settlement & liquidity
- Every rail trades speed, cost, liquidity need and risk; no rail wins on all four.
- Gross real-time settlement removes settlement risk and needs more liquidity; deferred net settlement saves liquidity and leaves exposure until settlement.
- Finality rules decide when a payment can be relied on and when funds can be released.
- Indirect participants inherit the sponsor's cut-offs, availability and limits.

## Rules & obligations
- Scheme operating rules bind participants through contract; treat them as fixed.
- Settlement finality protection and oversight regime (verify per jurisdiction).
- Access criteria, technical certification and change cycles set by the operator (verify per rail).

## Risk & controls
- Settlement, liquidity, credit (for net systems), operational and participant default risk.
- Controls: limits and caps, prefunding or collateral, reconciliation of positions to the settlement account, queue monitoring, contingency procedures.

## Non-functional & resilience
- Availability and operating hours set by the rail; our connection must meet them (verify per rail).
- Throughput at peak; contingency route if the rail or our connection fails; recovery within the rail's tolerance.
- Rail-specific limits, hours, cycles and fees: To be supplied per variant or by the user, never from memory.

## Review signals
- Where funds sit between payer debit and payee credit, and who is exposed?
- Cut-offs versus customer promises; weekend and holiday behaviour?
- Liquidity at peak; failure of a participant or the rail itself; contingency route?
- Message standard on the rail and data truncation at boundaries?
