---
kind: domain
id: payments.a2a
aliases: a2a, account to account, bank transfer, credit transfer, direct debit, open banking, pay by bank, request to pay
version: 2
---
# Payments: account-to-account

Only the sections that differ from payments. All other sections are inherited.

## Vocabulary (adds)
- Push (credit transfer): payer's bank sends funds. Pull (direct debit): payee collects under a mandate.
- Mandate: payer's authority for a payee to collect; amendment, cancellation and evidence rules come from the scheme.
- Open banking payment initiation: a third party initiates a credit transfer from the payer's account with consent.
- Request to pay: payee asks; payer approves and pushes.
- Return, reject, recall: scheme-defined ways a credit transfer or debit comes back.
- In A2A, authorisation is the payer's consent and bank authentication, not a card-style authorisation message.

## Actors & roles (adds)
- Payment initiation service provider and account servicing payment service provider in open banking.
- Mandate holder and collecting service user for direct debits.

## Lifecycle & flow (adds)
- Credit transfers on instant rails are usually irrevocable once accepted; recovery depends on cooperation or scheme rules (verify per rail).
- Direct debit lifecycle: mandate set-up, advance notice, collection, refund rights for the payer under scheme or law (verify per scheme).

## Review signals (adds)
- Authorised push payment fraud exposure and reimbursement rules (verify per jurisdiction)?
- Account and name checks before payment (confirmation of payee or equivalent)?
- Mandate lifecycle and evidence?
