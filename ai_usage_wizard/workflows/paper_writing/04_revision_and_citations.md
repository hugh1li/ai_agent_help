# Phase 4: Revision and Citations

## Purpose

Improve prose clarity and consistency, and resolve all `[CITE]` markers with human-supplied sources.

## Agent Rules

- Do not add, remove, or change claims during revision — only improve how they are expressed.
- Do not invent or guess citations. The human must supply the source for each `[CITE]`.
- Flag any revision that changes meaning rather than silently making it.
- Do not resolve a `[CITE]` with a plausible-sounding reference — mark it unresolved if no source is given.

## Revision Passes

Run separately to avoid conflating different concerns:

1. **Clarity pass**: improve sentence structure, reduce jargon, improve flow. No claim changes.
2. **Consistency pass**: ensure terminology, notation, and argument framing are consistent across sections.
3. **Citation pass**: for each `[CITE]`, either insert the human-supplied source or flag as unresolved.

## Citation Resolution Format (human provides)

```text
[CITE] — claim text
Source: [author, title, year, URL or DOI]
Format: [citation style if not already established]
```

## Produce

- revised section or full draft
- list of meaning changes flagged for human review
- list of unresolved `[CITE]` markers remaining
- consistency notes across sections

## Stop / Continue

Do not finalize until all `[CITE]` markers are resolved or explicitly accepted as unresolved by the human.
