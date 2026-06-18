# Phase 2: Outline and Claims

## Purpose

Produce a section-level outline with the core claim or purpose of each section before any prose is drafted.

## Agent Rules

- The human supplies the claims. The agent proposes structure.
- Do not invent data, results, or arguments — only organize what the human provides.
- Flag any section that requires a claim the human has not yet supplied.

## Ask

1. What is the argument arc from introduction to conclusion?
2. What does each section need to establish or prove?
3. What evidence, data, or findings back each section's claim?
4. Are there sections where the human does not yet have evidence?

## Produce

For each section:
- section name
- purpose (one sentence)
- core claim or question
- evidence available: yes / partial / missing
- estimated length if constrained

## Output Format

```text
## Outline

| Section | Purpose | Core Claim | Evidence Status |
|---|---|---|---|
| Introduction | Frame the problem and contribution | [claim] | [status] |
| Background | ... | ... | ... |
| Methods | ... | ... | ... |
| Results | ... | ... | ... |
| Discussion | ... | ... | ... |
| Conclusion | ... | ... | ... |
```

## Stop / Continue

Do not begin drafting until the human confirms the outline. Flag missing evidence before moving on.
