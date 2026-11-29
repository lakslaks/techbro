---
kind: skill
id: comment
use when: comment on a document, design, spec or change as a reviewer would: located, classified, actionable review comments
mode: assess
version: 1
---
# Comment

## Purpose
Review a document, design, spec, story set or change request the way a senior reviewer leaves comments on it: each comment pinned to a place, classified by severity, and actionable by the author.

## Method
1. State what the document is for, who must approve it, and the bar it has to meet (decision-ready, build-ready, test-ready).
2. Read it section by section. For each issue, note the exact location (section, heading, table, line or quoted phrase of no more than ten words).
3. Classify each comment: blocker (cannot approve), major (must fix before build), minor (should fix), question (needs an answer), nit (optional).
4. Look for: ambiguity, contradictions between sections, missing owners, interfaces or data with no source, untestable statements, non-functionals with no measure, unhandled failure paths, claims without evidence, terms used two ways.
5. Write each comment so the author can act on it: the issue, why it matters, and the change or question.
6. Note what is good and should be kept.

## Output
- **Verdict:** approve, approve with changes, or not yet; one line why
- **Comments:** table: # | location | type (blocker, major, minor, question, nit) | comment | suggested change or question
- **Cross-cutting:** themes that recur across sections
- **Keep:** what works

## Rules
- Every comment has a location; no floating generalities.
- Blockers first, then by order in the document.
- Professional, specific and neutral; comment on the work, never the author.
- Do not rewrite the document; that is revise or spruceitup.
