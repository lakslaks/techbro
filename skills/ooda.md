---
kind: skill
id: ooda
use when: quick decide-and-act on a fast-moving situation: live incident, failed batch, cutover call, vendor outage
mode: recommend
version: 1
---
# OODA

## Purpose
Cut through a fast-moving situation, such as a live incident, a stuck batch, a go or no-go call or a vendor outage, to a decision and an action, while keeping options open.

## Method
1. Observe: the facts known now (what is failing, since when, scope of customers, payments and value affected) and what is still unknown.
2. Orient: what this means for customers, money in flight, cut-offs, regulatory reporting and reputation; what changed since the last view.
3. Decide: the action that is reversible and protects the downside (hold, reroute, fail over, roll back, manual workaround, proceed); name the trigger to revisit.
4. Act: the next action, its owner and when to check back.
5. Tell: who must know now (incident manager, business owner, scheme or regulator if thresholds apply) and what.
6. Note what must be captured now for the post-incident review.

## Output
- **Observe:** known and unknown
- **Orient:** one or two lines
- **Decide:** one line
- **Act now:** action, owner, check-back time
- **Revisit if:** trigger
- **Tell:** who and what, now
- **Capture:** evidence to keep for the review

## Rules
- Bias to a reversible action now over a perfect one later.
- No invented facts or root causes; mark unknowns.
- Reporting thresholds and deadlines from the domain or the user only; otherwise (verify).
- Differs from plan: ooda decides the next move; plan sequences a whole goal.
