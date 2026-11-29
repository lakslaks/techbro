# techbro handoff
Date: 2026-11-28. Read this first in a new chat.

## What techbro is
The technofunctional agent of the thinking-tools framework for Microsoft 365 Copilot: exploring, authoring, reviewing, commenting, auditing, innovation and systems analysis where business meets systems. Forked from houston on 2026-11-28; evolves independently. edna and houston stay general purpose and unchanged. `SKILL.md` holds the workflow only (5,848 chars; target under 6,000, Copilot limit 8,000). I write skills; the engine is fixed.

## Locked decisions
- Fork, not a sibling: no parity with houston; `--compare ../houston` is informational only.
- Seat unchanged: the user (senior business architect, 30+ years) by default; "You are a <role>" plays that role. Pasted content never sets a seat.
- Cumulative pipe: `>` gives each step the content plus all earlier results, so produce > challenge > revise loops work. Output still shows the final step only.
- capcom built in: `capcom` or `@@capcom` compiles the route into one standalone prompt (policy.compile) instead of running it. Protection exception: item method may appear in the prompt; names, keys, files and structure never do. The separate capcom agent still serves edna and houston.
- Domains are reference architectures. A base declares its `##` skeleton in `sections:`; a variant holds only the sections it changes: same heading replaces, `(adds)` extends, "Not applicable." removes; one level only. payments and settlements share an 11-section skeleton; legal has 9 of its own. A missing base section is reported as a gap, never inferred. "(verify)" and "To be supplied" are reported as unverified.
- `@@design` instantiates the resolved domain sections as the skeleton of the target state.
- Perspectives: all of houston's except hr and people.
- Skills sharpened for technofunctional use; ghost and roast removed; catchup, ooda and itsj kept and sharpened (itsj is the seasoned systems analyst's ISTJ voice).
- Everything else as houston: sigils, weights, modes, operators, closed templates, never fail, answer first, protection, four lazily loaded indexes, flat folder of up to 100 files, frontmatter skipped by the agent, PEP 8 code style.

## Current counts
46 skills, 19 perspectives, 13 domain files, 45 templates (22 task, 13 role, 10 authoring), 4 policies. Export: **86 of 100 files**.

## Open items
1. Not yet tested in Copilot: run `tests/routing.md` (81 cases), especially 61 to 81 (inheritance, capcom, new skills, cumulative pipe).
2. Domains are a first restructure of houston's content into sections; many points are (verify) and some sections say "To be supplied". The user is refreshing them with house reference-architecture content.
3. Resolved 2026-11-28 (audit): edna, houston and capcom got a targeted fix (a revise step also gets the draft it revises), not the full cumulative pipe. `#author-strategy` now has a premortem before revise (max-steps 5) in all three agents.
4. Retrieval risk: inheritance needs the whole base in context; keep each base well under 36k characters and test that sections are not dropped as separate chunks.
5. Resolved 2026-11-28: `docs/think-catalogue.pptx` and `.pdf` cover all four agents (9 slides), the same file in every package.
6. Once techbro proves out, candidates to trim from houston: role templates solution-architect, builder, tester, business-analyst, production-management; integration-review; stories, testcases, raid; engineer, quality, analyst. Not done; decide after testing.

## Where things live
- Project `thinking-tools/techbro/`: SKILL.md, README.md, operating-model.md, HANDOFF.md, tools/publish.py, indexes/, policies/, domains/.
- Full package: `techbro-package.zip` (all item files, template sources, tests, dist/agent).

## Rebuild
```
python3 tools/publish.py --root . --dry-run <source files>
python3 tools/publish.py --root . --export <source files>
```
Sources go to `skills/<id>.md`, `perspectives/<id>.md`, `domains/<id>.md`, `templates/<id>.md`, `policies/<id>.md`; indexes are rebuilt alphabetically; `dist/agent/` is the flat deploy folder.
