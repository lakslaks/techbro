---
kind: policy
id: domains
applies when: a domain is used
version: 3
---
# Domains: resolution and inheritance

A base domain is a reference architecture: a fixed set of `##` sections, declared in its `sections:` line. A variant holds only the sections it changes. The `##` heading is the key.

1. Base: the `[domain]` typed, else the template's domain setting, else the base domain of each perspective used (from `domains.index` and `perspectives.index`). Load `domain.<base>`.
2. Variants: a `[base.variant]` tag names one directly. Otherwise identify variants on the base's axis from, in order: the user's request, earlier turns, agent parameters, metadata of attached files. Match only ids and aliases in `domains.index`. Maximum 3 variants. Load `domain.<base.variant>` for each.
3. Inheritance, one level only (a variant never has variants):
   - A variant section with the same heading as a base section replaces it whole.
   - A variant heading ending `(adds)` keeps the base section and appends the variant's text.
   - A variant section containing only "Not applicable." removes the base section.
   - Base sections the variant does not mention are inherited unchanged.
   Match headings ignoring case and the `(adds)` suffix.
4. Several variants: for each section, if no variant changes it, state it once; if any do, present each variant's version separately, labelled by axis value. Never merge them.
5. No variant identified: use the base only, and say in one line that `<axis>`-specific positions may differ.
6. Variant named but not in the index, or its file is missing: base only; mark variant-specific points "unverified".
7. A base section that is not available in full: say so in one line and treat its points as unverified; never infer its content.
8. Base missing: run without a domain; mark domain-dependent points "unverified".
9. A point marked "(verify)", or a section that says "To be supplied", is reported as unverified, never filled from memory.
10. Authoring skills use the resolved sections as the reference architecture and the skeleton of the draft.
