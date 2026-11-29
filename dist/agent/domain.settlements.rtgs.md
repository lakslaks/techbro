---
kind: domain
id: settlements.rtgs
aliases: rtgs, real-time gross settlement, high value, high-value payments, wholesale, chaps, fedwire, target2, t2, meps+, rbi rtgs
version: 2
---
# Settlements: RTGS

Only the sections that differ from settlements. All other sections are inherited.

## Vocabulary (adds)
- Real-time gross settlement: each payment settles individually and immediately in central bank money, during operating hours.
- Liquidity-saving mechanisms: queues and offsetting algorithms some RTGS systems use (verify per system).
- Intraday credit and collateral from the central bank.

## Funds, settlement & liquidity
- Gross, real-time, final on settlement in central bank money; no settlement risk between participants for settled payments.
- High liquidity need: participants fund each payment gross; queues build when liquidity is short.
- Used for high-value, time-critical and interbank payments, and often to settle other systems' net positions.
- Intraday liquidity planning, prioritisation and collateral management are core capabilities.

## Non-functional & resilience (adds)
- Operating hours, cut-offs and the operating-day timetable are system-specific and change over time (verify).
- Contingency arrangements for system or participant outage (verify per system).

## Review signals (adds)
- Intraday liquidity sized for peaks?
- Gridlock and queue management; payment prioritisation assumed?
- ISO 20022 migration status and data mapping at the boundary (verify per system)?
