---
kind: domain
id: payments
axis: flow
aliases: payments, payment processing, payment flow, psp
sections: Scope & boundaries; Vocabulary; Actors & roles; Capabilities; Lifecycle & flow; Information & messages; Funds, settlement & liquidity; Rules & obligations; Risk & controls; Non-functional & resilience; Review signals
version: 2
---
# Payments (base reference architecture)

Holds across payment flows. Variants (payments.cards, payments.a2a, payments.xb) replace a section by using its heading, extend it with "(adds)", or remove it with "Not applicable.". Points marked (verify) and sections marked "To be supplied" are reported as unverified.

## Scope & boundaries
- Covers the end-to-end life of a payment: initiation, validation, authorisation, screening, routing, clearing, settlement, posting, reconciliation, exceptions and reporting.
- Out of scope here: rail-specific mechanics (settlements domains), contract and law (legal domains).
- Our footprint (edit first): role [merchant | PSP | acquirer | issuer | bank | platform]; rails and schemes [list]; partners [acquirer, processor, partner bank, scheme, FX provider]; house terms [internal names]; fixed items [terms or rules confirmed as unchangeable].

## Vocabulary
- Authorisation: agreement to pay and authentication of the payer. Not settlement.
- Clearing: exchange of transaction data between parties. Settlement: movement of funds between institutions.
- Posting: booking to customer and internal ledgers. Reconciliation: matching what was expected to what moved.
- Exceptions: refunds, returns, rejections, recalls, chargebacks, investigations. A refund is not a chargeback.
- Finality: the point after which a payment cannot be unwound by the system. Float: funds held between collection and payout.
- Straight-through processing (STP): no manual touch from initiation to posting.

## Actors & roles
- Payer and payee; their payment service providers (sending and receiving); intermediaries and processors; scheme or system operator; settlement agent; regulators.
- Internal roles: product owner, payment operations, treasury, fraud and financial crime, compliance, technology run teams, finance.
- Each actor's liability for loss (fraud, credit, liquidity, operational) is named, never assumed.

## Capabilities
- Channel and initiation: capture, consent, authentication, bulk and API initiation.
- Payment validation and enrichment: format, reference data, account and name checks, duplicate detection.
- Financial crime: sanctions screening, fraud scoring, AML monitoring.
- Orchestration and routing: rail selection, limits, scheduling, cut-off management, warehousing.
- Clearing and scheme connectivity: message build, submission, acknowledgement, status.
- Settlement and liquidity management (see Funds, settlement & liquidity).
- Posting and accounting: customer ledger, internal ledgers, general ledger feeds.
- Exceptions and investigations: repair queues, returns, recalls, disputes, enquiries.
- Reconciliation and control: payment-to-settlement-to-ledger matching, breaks management.
- Reference and static data: participants, BICs and sort codes, calendars, fees, limits.
- Reporting and data: customer statements, regulatory and scheme reporting, MI, audit trail.

## Lifecycle & flow
- Stages: initiate > validate > authorise and authenticate > screen > route > clear > settle > post > reconcile > report; exceptions branch from any stage.
- Each stage has its own timing, owner, status and failure mode; a design names all of them.
- End-to-end status must be known at every point: accepted, pending, rejected, settled, returned.
- Idempotency: every stage must survive retries without paying twice.

## Information & messages
- Standards: ISO 20022 (pain, pacs, camt families) and legacy or proprietary formats, with mappings at each boundary (verify per rail and scheme).
- Unique end-to-end identifiers (for example UETR, end-to-end ID) carried unchanged through the chain.
- Structured party, address and remittance data; truncation and loss when mapping richer to poorer formats.
- Reference data quality decides STP rate; a single owned source per reference dataset.
- Audit trail: every state change time-stamped and attributable.

## Funds, settlement & liquidity
- Where the money sits at each moment, and who is exposed, is named for every flow.
- Settlement model and timing come from the rail (settlements domains).
- Cost stack: rail or interchange fees, scheme fees, processor margin, fraud and dispute losses, operations, cost of funding float and liquidity.
- Safeguarding of customer funds where the operator is a non-bank (verify per jurisdiction).

## Rules & obligations
- Fixed: accounting identities, law and regulation, scheme rules, contract terms, measured facts. Habit: default routing, batch timing, fee structure. Check the contract before calling a rule a habit.
- Typical obligation areas: licensing and permissions; AML, KYC and sanctions; strong customer authentication; PCI scope; data protection and residency; consumer protection and complaint handling; operational resilience. Specific rules come from legal variants (verify).

## Risk & controls
- Risk types: fraud, financial crime, credit, liquidity, settlement, operational, technology and cyber, third party, conduct, model.
- Key controls: limits, segregation of duties, maker-checker on manual payments and static data, screening, duplicate checks, reconciliations, access management, change control, monitoring and alerting.
- Every control has an owner, a frequency and evidence; paper-only controls are findings.

## Non-functional & resilience
- Size for peaks, not averages: cut-offs, month end, salary days, campaigns, holidays.
- Targets for throughput, latency, availability, recovery time and point, and retention are set per flow (To be supplied; verify).
- Important business services mapped end to end with impact tolerances; degraded modes and manual fallbacks defined and tested.
- Observability: end-to-end tracing by payment identifier; business-level alerts (stuck, delayed, rejected rates).

## Review signals
- Are authorise, clear, settle and reconcile each named with timing and owner?
- Where are funds between debit and credit, and who is exposed?
- Duplicate, retry, timeout and reversal handling at every boundary?
- Data truncation and mapping at standard boundaries?
- Screening points and fraud checks before irrevocability?
- Reconciliation coverage and who works the breaks?
- Peak volume, cut-offs and degraded mode tested?
