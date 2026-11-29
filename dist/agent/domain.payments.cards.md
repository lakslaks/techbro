---
kind: domain
id: payments.cards
aliases: cards, card payments, card scheme, acquiring, issuing, interchange, chargeback, visa, mastercard, amex
version: 2
---
# Payments: cards

Only the sections that differ from payments. All other sections are inherited.

## Vocabulary (adds)
- Four-party model: cardholder, issuer, merchant, acquirer, with the scheme in the middle. Three-party schemes combine issuer and acquirer.
- Interchange: paid by the acquirer to the issuer; scheme fees: paid to the scheme; merchant service charge: what the merchant pays the acquirer.
- Authorisation versus capture; partial and incremental authorisations; refunds versus reversals.
- Chargeback: scheme-governed dispute raised by the issuer; reason codes, time limits and evidence rules come from the scheme.
- Tokenisation, 3-D Secure, PCI DSS scope.

## Lifecycle & flow (adds)
- Authorisation, clearing and settlement are separate messages and events; settlement is usually deferred and net.
- Dispute lifecycle: retrieval, chargeback, representment, pre-arbitration, arbitration (verify per scheme).

## Funds, settlement & liquidity
- Card cost stack: interchange + scheme fees + acquirer or processor margin + fraud and chargeback losses; regulated interchange caps exist in some regions (verify).
- Scheme settlement is deferred and net through settlement banks; merchant funding timing is set by the acquirer contract (verify).
- Where the money sits at each moment, and who is exposed, is named for every flow.

## Rules & obligations (adds)
- Scheme rules bind participants through contract; treat them as fixed unless the scheme says otherwise.
- Dispute timeframes and liability shifts are scheme- and region-specific (verify).
- PCI DSS applies wherever card data is stored, processed or transmitted.

## Review signals (adds)
- Who carries chargeback and fraud liability; liability shift conditions?
- PCI scope creep from storing or passing card data?
- Authorisation versus capture timing, and expiry of authorisations?
