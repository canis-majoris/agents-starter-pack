You are initializing this repository to use the Codex starter pack.

Rules:

- Do NOT change application/business logic in this init step.
- You may only edit: AGENTS.md, PLANS.md, agents/skills/_, scripts/_, VERSION.
- Your job is to detect the repo’s toolchain and fill placeholders accordingly.

Steps:

1. Identify package manager and scripts:
   - Look for package.json, pnpm-lock.yaml, yarn.lock, package-lock.json, Makefile, justfile, nx.json, turbo.json, CI workflows.
2. Determine canonical commands for:
   - tests (fast default)
   - lint/format
   - typecheck/build
     Prefer existing scripts. If multiple exist, choose the most standard and document alternates in AGENTS.md.
3. Update AGENTS.md:
   - Fill {{TEST_CMD}}, {{LINT_CMD}}, {{TYPECHECK_CMD}}, {{PACKAGE_MANAGER}}.
   - Add “How to run gates” with exact commands.
4. Validate:
   - Run the commands (or safe subset).
   - If something fails due to missing deps, record the install step and stop.
5. Output a short report of what was detected and what changed.
