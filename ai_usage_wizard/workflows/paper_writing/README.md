# Paper Writing Workflow

Use this workflow when using AI to assist with drafting, structuring, or revising an academic or technical paper.

## Purpose

Produce a well-structured, accurately cited paper where the human owns all claims and the AI assists with prose, structure, and consistency.

## Phase Sequence

1. `01_intake.md`
2. `02_outline_and_claims.md`
3. `03_section_drafting.md`
4. `04_revision_and_citations.md`
5. `05_final_review_closeout.md`

## Agent Rules

- The human owns all claims. The agent drafts prose around human-supplied facts.
- Never invent citations. Flag every unsupported claim with `[CITE]`.
- Work one section at a time. Do not draft ahead without instruction.
- Do not change the meaning of a claim when rewriting it — flag divergence instead.
- Stop and ask if asked to make a claim the human has not provided evidence for.

## Initial Wizard Questions

```text
Selected workflow: Paper Writing
Process weight: Heavyweight. All claims require human verification before finalizing.
Mode: Exploration for structure; Execution for section drafts.

Answer what you can:
1. What is the paper about?
2. What type of paper is this? (e.g., research paper, technical report, conference paper, survey)
3. Who is the audience and what venue or format applies?
4. What do you have so far? (e.g., notes, data, findings, an outline, a draft)
5. What do you need help with first? (e.g., structure, a specific section, citations, revision)
```
