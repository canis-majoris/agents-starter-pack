# AGENTS.md — Repository Guardrails (read first)

## Prime directive

Ship changes that are:

1. correct by behavior (tests),
2. consistent with repo conventions,
3. minimal-diff and reviewable.

## Non-negotiable quality gates (must be green)

- unit/integration tests: `{{FILL: test command}}`
- lint/format: `{{FILL: lint command}}`
- typecheck/build: `{{FILL: typecheck/build command}}`

If commands are unknown, discover them from package scripts / makefiles / CI config, then update this file.

## Default workflow (TDD + auditability)

1. Produce an ExecPlan in PLANS.md for any task > 30 minutes.
2. Write/adjust tests FIRST for the requested behavior.
   - Confirm new tests fail for the right reason.
3. Implement smallest change to pass tests.
4. Refactor only if it reduces complexity without changing behavior.
5. Add/adjust docs/changelog if behavior changes.

## Spec style (behavioral, not implementation)

- Define acceptance criteria as observable behavior.
- Prefer black-box tests over white-box tests.
- Include edge cases and negative cases.

## Code style principles

- Prefer clarity > cleverness.
- Keep functions small; avoid implicit coupling.
- No new "god objects".
- Avoid expanding public API unless necessary.
- Favor typed boundaries and explicit invariants.

## Change management

- Keep diffs small; split large work into stacked PRs.
- Don’t “drive-by” reformat unrelated files.
- If you must touch many files, explain why in the plan.

## When stuck

- Stop and write down:
  1. what you tried,
  2. what failed,
  3. the most likely root causes,
  4. the smallest experiment to verify.
