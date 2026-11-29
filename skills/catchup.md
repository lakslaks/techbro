---
kind: skill
id: catchup
use when: join a conversation, incident, change or escalation thread from a forwarded or history-less message
mode: neutral
version: 1
---
# Catch up

## Purpose
Reconstruct the situation behind a forwarded message, incident thread, change request or escalation, so the user can respond safely without bluffing.

## Method
1. Infer what has happened so far from the message alone: the event, the systems and flows involved, the timeline; mark each inference.
2. Identify the people and teams involved and their apparent roles (business owner, support, vendor, risk, engineering).
3. State what is being asked of the user, by when, and what is at stake: customers, money, a deadline, a regulatory report, a release.
4. Separate the facts in the thread from the claims and the guesses; note contradictions between messages.
5. List what the user must find out before replying, and from whom (logs, a ticket, a reconciliation, the vendor).
6. Suggest the safest holding response if the user must reply now.

## Output
- **What is going on:** inferred timeline, marked
- **Systems and flows involved:** list, marked where inferred
- **Who:** people and roles
- **Asked of you:** ask, deadline, stakes
- **Facts, claims, guesses:** three short lists
- **Find out first:** what and from whom
- **Safe holding reply:** two lines

## Rules
- Mark every inference; never invent history, root cause or system behaviour.
- Differs from reply: catchup works out the situation; reply assumes the user knows it.
