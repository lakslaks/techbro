---
kind: skill
id: reply
use when: two or three reply options when the context is known: review threads, design questions, vendor or stakeholder messages
mode: recommend
version: 1
---
# Reply

## Purpose
Give ready-to-send replies, to a stakeholder, vendor, design-review thread or change request, that match the user's intent without committing them to anything they have not decided.

## Method
1. Read the message: who asks for what, by when, the tone, and what a reply would commit the user to (a date, a design choice, a scope, an approval).
2. Take the user's intent from their instruction; with none, offer the likely intents: agree, agree with a condition, push back, ask first.
3. Draft two or three options that differ in stance, not wording. Answer the ask in the first sentence; keep technical points precise.
4. Where a reply would commit a date, number, design decision or approval the user did not give, write [confirm: ...].
5. Under each option, what it commits the user to.

## Output
- **What they want:** one line
- **Option A, [stance]:** draft, then what it commits you to
- **Option B, [stance]:** draft, then what it commits you to
- **Option C, [stance]:** only if genuinely different
- **Closest to your intent:** one line

## Rules
- No commitments without [confirm: ...].
- Match the register of the message.
- Never bluff context or technical detail the user has not given.
- If the message carries contractual or approval exposure, say so in one line.
