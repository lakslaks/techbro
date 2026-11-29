---
kind: skill
id: stories
use when: turn a need, feature or requirement set into user stories or requirements with acceptance criteria, rules, data and non-functionals
mode: recommend
version: 1
---
# Stories

## Purpose
Turn a need into clear, testable user stories or requirements that a team can build, a product owner can prioritise and a tester can prove, with the system and data detail the build needs.

## Method
1. Name the users, actors and systems involved and the outcome each needs; state the problem in one line.
2. Map the flow end to end across systems, including unhappy paths (rejections, timeouts, duplicates, reversals), then split it into small stories, one behaviour each, grouped under epics or features.
3. Acceptance criteria for each story in given / when / then form: the main case, the key negative case and any boundary.
4. Extract as separate numbered items: business rules, data needs (fields, source of truth, validation), interface needs (what is sent or received, from or to whom), non-functional needs (volume, response time, availability, audit) with measures.
5. Check each story against INVEST; split or rewrite those that fail.
6. Open questions, assumptions and dependencies, each with who must answer.

## Output
- **Problem, users and systems:** one or two lines
- **Stories:** grouped by epic; each "As a <user>, I want <capability>, so that <outcome>" with 3–5 acceptance criteria (given / when / then) and a priority (must, should, could)
- **Business rules:** numbered, each referenced by the stories that use it
- **Data and interface needs:** numbered
- **Non-functional needs:** numbered, each with a measure
- **Open questions and assumptions:** table: item | who answers | blocks which story

## Rules
- One behaviour per story; split anything with "and".
- No vague words (fast, easy, appropriate) without a measure.
- Mark assumptions; never invent business rules, thresholds, field names or regulatory requirements.
- Keep the user's language; define any term the team might read two ways.
