---
kind: domain
id: settlements.fast
aliases: fast payments, fast transfer, faster payments, fps, instant payments, real-time payments, rtp, fednow, sct inst, upi, imps, paynow
version: 2
---
# Settlements: fast and instant

Only the sections that differ from settlements. All other sections are inherited. Covers instant retail rails (for example FAST in Singapore, Faster Payments in the UK, RTP and FedNow in the US, SCT Inst in Europe, UPI and IMPS in India). Rail-specific rules come from the user.

## Vocabulary (adds)
- Instant credit transfer: payee credited within seconds, typically 24x7x365.
- Proxy or alias addressing: phone number, email, national ID or virtual address mapped to an account.
- Transaction and per-customer limits set by the scheme or bank (verify).

## Funds, settlement & liquidity
- Settlement model varies: real-time gross in central bank money, or deferred net with prefunding or collateral (verify per rail).
- Payments are usually irrevocable once accepted; fraud recovery relies on detection before sending, or on scheme reimbursement rules (verify per jurisdiction).
- Where settlement is deferred net, participants carry exposure until settlement and must manage prefunding across weekends and holidays.

## Risk & controls (adds)
- Real-time fraud and scam controls before acceptance; payee name checks; mule detection on inbound.

## Non-functional & resilience
- Typically 24x7x365, not business-day bound: always-on operations for fraud screening, sanctions, liquidity, support and change windows.
- Strict end-to-end timeouts set by the scheme; status uncertainty on timeout must be resolved (verify per rail).
- Availability targets and degraded-mode behaviour (verify per rail).

## Review signals (adds)
- Liquidity and prefunding over weekends and holidays?
- Timeout handling and status enquiry?
- Fraud decision inside the scheme's time budget?
