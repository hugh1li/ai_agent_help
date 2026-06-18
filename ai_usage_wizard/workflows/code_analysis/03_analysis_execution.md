# Phase 3: Analysis Execution

## Purpose

Read the target code and collect grounded evidence against the analysis question.

## Agent Rules

- Read only. Do not propose or make changes.
- Cite every finding with file path and line number.
- Record what was read, not just what was found.
- Flag ambiguous or incomplete evidence rather than inferring.
- If a finding contradicts the stated question, record it — do not suppress it.

## Steps

1. Read primary files in scope order.
2. For each file, note: structure, entry points, dependencies, patterns, anomalies.
3. Cross-reference against secondary files (tests, configs, docs).
4. Collect positive evidence (supports the hypothesis).
5. Collect contradictory evidence (complicates or refutes the hypothesis).
6. Identify gaps: areas in scope that could not be evaluated and why.

## Produce

- raw findings list: claim + file:line evidence for each
- contradictions or complications
- evidence gaps

## Stop / Continue

Stop if the code is significantly more complex than the scope suggested. Re-scope before continuing.
