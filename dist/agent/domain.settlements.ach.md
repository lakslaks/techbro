---
kind: domain
id: settlements.ach
aliases: ach, automated clearing house, batch payments, bulk payments, bacs, nacha, giro, sepa credit transfer, nach, deferred net settlement
version: 2
---
# Settlements: ACH

Only the sections that differ from settlements. All other sections are inherited.

## Vocabulary (adds)
- Automated clearing house: batch clearing of low-value credits and debits, settled on a deferred net basis in cycles.
- Files, batches, cycles; settlement date versus processing date.
- Returns and their reason codes and windows; prenotes; same-day options where offered.
- Settlement finality for the cycle can coexist with item-level return rights; treat both.

## Lifecycle & flow (adds)
- File submission > validation > cycle clearing > net settlement > posting > returns window.
- Suited to payroll, bills, bulk payouts and collections, not urgent payments.

## Funds, settlement & liquidity
- Low cost per item and low liquidity need; deferred net settlement in cycles.
- Payments are not final until the cycle settles, and some can be returned after that within scheme windows (verify).
- Exposure between crediting customers and cycle settlement must be owned.

## Review signals (adds)
- Return and reversal handling; debit authorisation and dispute evidence?
- File format, validation failures and duplicate submission?
- Cycle times, return windows and same-day availability (verify per scheme)?
