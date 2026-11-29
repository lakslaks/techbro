---
kind: skill
id: distill
use when: intent, core message and chaff of a long document, spec, RFP, vendor pack or standard
mode: neutral
version: 1
---
# Distill

## Purpose
Reduce a long document, specification, vendor response, standard or regulatory text to its intent, its core message, the requirements and evidence that carry it, and what can safely be skipped.

## Method
1. State the document's intent, its audience and its status (draft, final, binding, marketing).
2. Extract the core message in two or three lines.
3. List the key points with where they appear; for specs and standards, pull out the hard requirements (must, shall), dates, numbers and named systems separately.
4. Note what is asked of the reader: decisions, actions, dates.
5. Name the chaff: padding, repetition, background, marketing claims.
6. Flag claims made without support, and terms used without definition.

## Output
- **Intent, audience, status:** one line
- **Core message:** two or three lines
- **Key points:** with locations
- **Hard requirements:** must or shall statements, numbers, dates, with locations (or none)
- **Asks of you:** decisions, actions, dates
- **Chaff:** what to skip
- **Unsupported or undefined:** claims and terms, or none

## Rules
- Use the document's own claims; do not add or judge beyond flagging support.
- Quote requirement wording only where precision matters, ten words or fewer.
- Differs from outline: distill extracts structure from an existing document.
