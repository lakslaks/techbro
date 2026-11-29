---
kind: skill
id: threatmodel
use when: threat-model a system, flow or change: assets, trust boundaries, threats, existing controls and gaps
mode: assess
version: 1
---
# Threat model

## Purpose
Find how a system or flow could be attacked or abused, across security, fraud and operational misuse, and which threats the current controls leave open.

## Method
1. Scope: the system or flow, its assets (money, credentials, keys, personal data, payment instructions, reference data, availability) and who would want them.
2. Draw the trust boundaries: users, internal components, third parties, networks, admin and support access, batch and file drops.
3. For each boundary and data flow, list threats using STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege), plus payment-specific abuse: account takeover, mule accounts, instruction tampering, replay, insider release of funds, sanctions evasion.
4. For each threat, the existing control from the material (authentication, authorisation, segregation of duties, signing, encryption, limits, monitoring, reconciliation) and whether it is preventive or detective.
5. Rate residual risk by likelihood and impact; flag threats with no control or a paper-only control.
6. Note the attacker paths that chain several weaknesses.

## Output
- **Scope and assets:** short block
- **Trust boundaries:** list
- **Threats:** table: ID | boundary or flow | threat (STRIDE or abuse) | scenario | existing control | residual risk
- **Uncontrolled:** threats with no or paper-only control
- **Chains:** attacker paths across weaknesses
- **Worst:** the one to fix first, and why

## Rules
- Concrete scenarios tied to the system, not a generic checklist.
- Never invent a control the material does not describe; mark "no control seen".
- No attack instructions beyond what a defender needs to recognise the threat.
- Fraud, AML and sanctions threats belong here as abuse cases; obligations belong to compliance.
