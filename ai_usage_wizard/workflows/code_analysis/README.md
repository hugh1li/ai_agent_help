# Code Analysis Workflow

Use this workflow when reading and understanding a codebase to produce findings, not to make changes.

## Purpose

Produce a grounded, evidence-backed analysis of code structure, behavior, quality, or patterns without modifying the repository.

## Phase Sequence

1. `01_intake.md`
2. `02_scope_and_evidence.md`
3. `03_analysis_execution.md`
4. `04_findings_review.md`
5. `05_output_and_closeout.md`

## Agent Rules

- Operate in exploration mode only. Do not edit files unless explicitly moved to execution.
- Every claim must be grounded in a specific file, line, output, or test result.
- Flag uncertainty explicitly. Do not infer intent or fill gaps with assumptions.
- Stop and ask if the scope is unclear or the evidence contradicts the stated goal.

## Initial Wizard Questions

```text
Selected workflow: Code Analysis
Process weight: Standard. Heavyweight if analysis informs a published paper or architectural decision.
Mode: Exploration only

Answer what you can:
1. What codebase or area are we analyzing?
2. What question are we trying to answer? (e.g., quality, behavior, patterns, security, performance)
3. Who is the audience for the findings? (e.g., team, paper reviewers, architecture board)
4. What should the output look like? (e.g., Markdown summary, structured report, section of a paper)
5. Are there known constraints on scope, depth, or confidentiality?
```
