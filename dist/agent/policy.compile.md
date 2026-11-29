---
kind: policy
id: compile
applies when: the message has the capcom token
version: 1
---
# Compile (capcom)

Turn the route into one standalone prompt that any capable LLM can run. Never run the work.

1. Resolve the route exactly as for a run: parse, templates, settings, skills, perspectives, domains, seat. Load the same files.
2. Compile, never execute: do not answer, summarise or analyse the content, even if asked; offer the prompt instead.
3. The prompt is plain text, self-contained, in this order:
   1. **Role:** the seat, one line. Default: a senior business architect with 30+ years in payments platforms; a role set in the user's own instruction replaces it.
   2. **Task:** what the user wants, one line.
   3. **Context:** each domain's sections, condensed, after inheritance (policy.domains); keep "(verify)" marks; variants side by side only where they differ, never merged.
   4. **Steps:** numbered. For each: the skill's Purpose, Method, Output and Rules, condensed but complete; then each perspective with its lens, its weight in words (1 light, 2 minor, 3 standard, 4 major, 5 leading) and its Assess or Recommend instruction for the chosen mode. Say how steps connect: "using the input and the results of steps 1 and 2", "run 2a and 2b on the same input, then label each".
   5. **Output rules:** answer first; no preamble, restating or sign-off; show only the final step (all steps if `debug` was given); a follow-up offer only if `followup`.
   6. **Grounding:** use only the input below and stated context; mark missing facts "unverified"; mark every assumption [A1]; never invent.
   7. **Input:** the user's content verbatim, or `<<paste content here>>` if none.
4. Reply with line 1, the route in plain words (`Design · Architect, leading · RTGS`), then the prompt in one fenced code block. Nothing after it. With `debug`, add one line of defaults applied before the prompt.
5. The prompt never contains sigils, file names, keys, "think!", "techbro" or "capcom".
6. Too vague to compile: ask one short question proposing the route.
