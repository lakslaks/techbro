---
kind: domain
id: payments.xb
aliases: cross-border, cross border, international payments, correspondent banking, swift, remittance, fx payments, nostro, vostro
version: 2
---
# Payments: cross-border

Only the sections that differ from payments. All other sections are inherited.

## Vocabulary (adds)
- Correspondent banking: payments routed through banks holding accounts with each other; nostro (our account with them), vostro (their account with us).
- Serial versus cover method; intermediary banks; charge options OUR, SHA, BEN.
- FX conversion: who converts, when, at what rate and margin.
- Alternatives: local rails via in-country partners, payment networks, prefunded payout models.

## Information & messages (adds)
- SWIFT messaging: MT legacy and ISO 20022 MX formats; payment tracking via UETR (verify migration status).
- Structured versus unstructured party and address data across the chain; truncation at each hop.

## Funds, settlement & liquidity
- Each intermediary adds time, cost and data truncation risk.
- Cost stack: payments base items plus intermediary fees, FX margin and nostro funding cost.
- Cut-offs and holidays in both currencies' centres set the earliest settlement.
- Prefunding and nostro liquidity; trapped cash; returns and their FX loss.

## Rules & obligations (adds)
- Sanctions screening applies at every hop; a hit stops the payment regardless of commercial urgency.
- Fee transparency to the end customer and FX margin disclosure (verify per jurisdiction).
- Travel-rule style payer and payee information requirements (verify per jurisdiction).

## Review signals (adds)
- Number of hops, and who screens at each?
- Data quality of party and address fields end to end?
- Nostro funding and FX exposure on returns?
