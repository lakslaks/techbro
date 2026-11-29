---
kind: skill
id: testcases
use when: derive test scenarios (positive, negative, edge, end to end, non-functional) with data and expected results from requirements, stories or a design
mode: recommend
version: 1
---
# Test cases

## Purpose
Turn requirements, stories or a design into a risk-based set of test scenarios that prove it works, show where it fails, and protect what already works.

## Method
1. List the behaviours to prove, tracing each to its requirement or acceptance criterion.
2. Rank by risk: impact of failure times likelihood; spend most cases on the top.
3. For each behaviour: positive, negative, edge and boundary cases; add error handling, duplicates, reversals, timeouts, retries, out-of-order messages, concurrency, cut-off and day-end rollover where they apply.
4. Each case: preconditions, data, brief steps and a single expected result, including the expected state in every system touched.
5. End-to-end and reconciliation scenarios across systems; the regression areas the change touches.
6. Non-functional tests (performance at peak, volume, failover and recovery, security, audit trail), with the environments and data each needs.

## Output
- **Scope and risk:** what is tested, ranked by risk
- **Scenarios:** table: ID | requirement | behaviour | type | preconditions | data | expected result | priority
- **End to end and regression:** cross-system scenarios and existing areas to retest
- **Non-functional and environments:** what is needed and why
- **Gaps:** requirements that cannot be tested as written, each with the question that fixes it

## Rules
- Every case has a single, checkable expected result.
- Cover failure as hard as success.
- Never invent rules; mark assumed data, thresholds or behaviours.
- Trace every case to a requirement; flag requirements with no case.
