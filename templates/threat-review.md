---
kind: template
id: threat-review
use when: threat-model a system or flow and plan the fixes
expression: @@threatmodel //risk:5 //financialcrime:4 > @@plan //risk:4=recommend
domain: payments
max-steps: 
followup:
version: 1
---
