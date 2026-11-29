---
kind: skill
id: artifacts
use when: table, diagram or visual instead of prose: sequence, component, state, data flow or comparison
mode: neutral
version: 1
---
# Artifacts

## Purpose
Present the content as the table or diagram a technofunctional reader would expect, instead of prose.

## Method
1. Pick the form that fits: table for comparisons and inventories; sequence for interactions over time between actors and systems; component or context view for structure; state for lifecycles (a payment's statuses); data flow for where data moves and is stored; tree for hierarchies such as capability maps.
2. Render it in text. Use Mermaid when the user asks for a diagram or the content is a sequence, state or flow; otherwise a markdown table or indented text.

## Output
- **Artifact:** the table or diagram

## Rules
- Use only the content given; no new facts, components or steps.
- Label every arrow with what moves.
