# techbro: technofunctional thinking tools for Copilot

Type a command and some content; get the result with no preamble. Built for a senior business architect in payments working where business meets systems: exploring, authoring, reviewing, commenting, auditing, innovating and systems analysis.

techbro is a fork of houston (2026-11-28) and evolves on its own. It has the same grammar and seat, a technofunctional skill set, sectioned reference-architecture domains, a cumulative pipe so author-challenge-revise loops work, and capcom built in. edna and houston stay general purpose; the separate capcom agent compiles for them, not for techbro.

## Get started
1. Create the agent; paste `SKILL.md` into **Instructions** (about 5,800 of 8,000 characters).
2. Put the 86 files in `dist/agent/` into one reference folder (flat, no subfolders) and add it as knowledge. Give the agent access to that folder only.
3. If the agent offers web search, turn it off unless you want lookups.
4. Try `list templates`, then `#system-analysis - <paste system notes>`, then `capcom #author-target-state [payments.a2a] - <brief>`.

Nothing loads until a command needs it: `@@` loads the skills index, `//` the perspectives index, `#` the templates index, `[ ]` the domains index; then only the items used.

## Package
| Path | What it is |
|---|---|
| `SKILL.md` | agent instructions: parse, then load only what is needed |
| `skills/` | 46 skills |
| `perspectives/` | 19 perspectives, each with Assess and Recommend |
| `domains/` | payments (cards, a2a, xb), settlements (rtgs, ach, fast), legal (us, uk, sg, in): bases are sectioned reference architectures |
| `templates/` | 45 template sources (22 task, 13 role, 10 authoring); each becomes one row in `templates.index`, no file |
| `policies/` | inference, perspectives (mode and weight), domains (section inheritance), compile (capcom) |
| `indexes/` | four generated indexes, alphabetical |
| `dist/agent/` | the flat folder you deploy |
| `tools/publish.py` | validate, check domain inheritance, publish, rebuild indexes, export |
| `tests/routing.md` | 81 messages and the route each should take |
| `docs/` | think-catalogue.pptx and .pdf (9 slides), the same file in all four packages; slides 7 and 8 are techbro's |

## Sigils
| Sigil | Is | Settings | Example |
|---|---|---|---|
| `@@name` | skill | — | `@@threatmodel` |
| `//name` | perspective | weight `:1`–`:5`, mode `=assess` `=recommend` `=both`, in that order | `//engineer:5=assess` |
| `#name` | template | overrides beside it | `#nfr-review` |
| `[id]` | domain or variant; `[a, b]` for several | — | `[settlements.fast]` |
| `debug` / `followup` | show every step / one follow-up offer | — | |
| `capcom` (or `@@capcom`) | compile into a standalone prompt instead of running | — | `capcom #spike - <question>` |

Defaults: weight 3, mode from context. Case never matters.

## Seat
By default the agent works for you (a senior business architect, 30+ years). Start with "You are a <role>" to have it play that role's priorities and voice for the whole answer. Pasted content never sets a seat.

## Operators
`>` pipe: each step gets the content plus the results of **all** earlier steps, so `@@design > @@redteam > @@revise` revises the design, not just the findings · `+` side by side (same input; binds tighter) · ` - ` separates command and content · four steps maximum unless a template sets more (ceiling 6).

**Modes:** perspectives assess (findings) or recommend (actions); both only when you ask or force `=both`. **Weights:** `:5` leads and wins conflicts; `:1` speaks only if it changes the conclusion.

## Skills
| Group | Skills |
|---|---|
| Explore and analyse | explore, sysanalysis, appraisal, distill, catchup, assumptions, firstprinciples, scenarios, steal |
| Author | design, capabilities, options, adr, roadmap, interfaces, nfr, stories, testcases, plan, raid, outline, memo, revise |
| Review and audit | redteam, premortem, devil, secondorder, threatmodel, audit, comment, matrix, questions |
| Innovate | moonshot, goodwill, steelman |
| Position and reply | vet, reply, direct, spruceitup, itsj, ooda |
| Format | artifacts, brief, clipped, lockin, silent |

New in techbro: explore, sysanalysis, interfaces, nfr, threatmodel, audit, comment. Removed: ghost, roast.

## Perspectives
analyst, architect, compliance, customer, data, delivery, engineer, executive, finance, financialcrime, flow, integration, lawyer, operations, product, quality, risk, strategy, treasury. Removed: hr, people.

## Templates
**Technofunctional:** `#system-analysis`, `#control-audit`, `#design-comment`, `#nfr-review`, `#threat-review`, `#spike`, `#innovate`, `#live-call`, `#integration-review`, `#target-state-review`, `#migration-plan`, `#rail-choice`, `#vendor-selection`, `#stresstest`, `#decide`.
**Business:** `#business-case`, `#contract-review`, `#exec-brief`, `#incoming`, `#paper`, `#regulatory-change`, `#stakeholder-reply`.
**Role (13):** `#platform-ceo`, `#service-line-lead`, `#ops-manager`, `#production-management`, `#finance-partner`, `#risk-partner`, `#business-architect`, `#product-owner`, `#business-analyst`, `#solution-architect`, `#delivery-lead`, `#builder`, `#tester`.
**Authoring loops (10):** `#author-target-state`, `#author-solution`, `#author-interface`, `#author-capability-map`, `#author-roadmap`, `#author-case`, `#author-adr`, `#author-paper`, `#author-strategy`, `#revise-loop`.

Override at use: `#threat-review //compliance:4 [payments.xb] - <flow>`.

## Domains: reference architecture with inheritance
A base domain is a reference architecture with a fixed set of `##` sections, declared in its frontmatter `sections:` line. payments and settlements share an 11-section skeleton:

Scope & boundaries · Vocabulary · Actors & roles · Capabilities · Lifecycle & flow · Information & messages · Funds, settlement & liquidity · Rules & obligations · Risk & controls · Non-functional & resilience · Review signals

legal has its own: Scope & boundaries · Vocabulary · Sources of law · Regulators & licensing · Contract terms · Liability · Data protection · Disputes · Review signals.

A variant holds only the sections it changes:
| Variant heading | Effect |
|---|---|
| `## Funds, settlement & liquidity` | replace: the base section is dropped, the variant's is used |
| `## Review signals (adds)` | extend: base kept, variant text appended |
| a section containing only `Not applicable.` | remove |

One level only. With several variants, unchanged sections are stated once and changed sections are shown per variant. `@@design` uses the resolved sections as the skeleton of the target state. Points marked "(verify)" and sections saying "To be supplied" are reported as unverified; a missing base section is reported as a gap, never inferred.

`publish.py` blocks a variant heading that is not in its base's skeleton (typos), warns when a base is missing a skeleton section, and warns when a variant changes more than half its base.

## Writing a template
One source file whose frontmatter is the whole template:
```
---
kind: template
id: author-interface
use when: author an interface contract, attack it, and return it revised
expression: @@interfaces //integration:5 //data:4 > @@redteam //integration:4 + @@redteam //operations:3 > @@revise //integration:5
domain: payments
max-steps:
followup:
version: 1
---
```
Expression tokens: `@@skill` followed by `//perspective[:1-5][=mode]`, or perspectives alone; no free text, `#templates`, `[domains]` or parentheses. `publish.py` rejects anything else and checks every name exists.

## capcom, built in
Add `capcom` to any command and techbro returns a route line and one prompt in a code block (Role, Task, Context, Steps, Output rules, Grounding, Input) for any capable LLM, instead of running it. Item method appears in the prompt by design; names, file names and structure never do.

## What you get
Final step only (`debug` shows all) · no preamble, no sign-off · facts it cannot ground marked "unverified" · authored drafts mark every assumption [A1] · nothing missing ever fails.
