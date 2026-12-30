---
name: ship-spec
description: Execute a spec and ticket graph (from to-spec and to-tickets) using pstack discipline — runs architect once when shared boundaries are missing, ensures a verify-<app> skill exists before scaling out, loops the unblocked ticket frontier with fresh workers running tdd and live verification, cleans diffs with no-comments, checks measured numbers with benchmark-checklist, logs decisions with show-me-your-work, and closes with code-review and interrogate before opening a PR. Use for /ship-spec, "ship this spec", or "implement all tickets with pstack".
---

# Ship spec

Glue workflow connecting `to-spec` / `to-tickets` / `implement-spec` with `pstack` (`architect`, `poteto-mode`, `create-verification-skill`, `maintain-verification-skill`, `no-comments`, `benchmark-checklist`, `show-me-your-work`, `interrogate`). Point to those skills instead of duplicating their rules.

## Rules

- Keep one integration branch off the default branch. Never force-push shared branches, deploy to production, delete user data, or message people outside the run.
- Use isolated git worktrees for parallel ticket workers only when the harness supports them; when workers share one checkout, execute tickets sequentially or restrict parallel workers to strictly disjoint files.
- Stop only for irreversible actions, genuine product or preference forks no experiment can settle, or real dead ends. Keep mock boundaries limited to external systems you cannot run locally (OAuth providers, paid APIs, remote queues).

## Process

### 1. Ground the task graph

Read the parent spec, every linked ticket, blocking edges, and repo docs (`GLOSSARY.md`, ADRs, `AGENTS.md` / `CLAUDE.md` if present). Create an integration branch off the default branch (or resume the existing one) and initialize a `show-me-your-work` decision log for multi-ticket runs.

**Done when:** the dependency graph, initial unblocked frontier, and integration branch name are written down.

### 2. Run the architecture gate once

If the repo lacks shared core types, error/result unions, or module boundary contracts for the spec's central data shapes, run `architect` once on the integration branch before opening ticket workers. Skip this step when the repo already has them sketched and note the commit. Re-run `architect` later only if a ticket introduces a new high-risk boundary or exposes repeated type workarounds.

**Done when:** core types and boundaries exist on the integration branch (or the skip reason is recorded).

### 3. Ensure the verification lever exists

Look for a project-local `verify-<app>` skill (for example under `.agents/skills/`, `.cursor/skills/`, or `.claude/skills/`).

- If missing and the repo has a runnable surface, run `create-verification-skill` before scaling out past the first runnable ticket.
- If the repo has no runnable surface yet, build the first runnable ticket first, then run `create-verification-skill` (or `maintain-verification-skill` to upgrade an existing CLI/library verifier to drive the live UI/API).
- If present, run its `doctor` check first and fix breakage before taking feature tickets.

**Done when:** `verify-<app>` passes `doctor` and proves at least one real path end to end.

### 4. Loop the frontier

Repeat until every ticket in the graph is verified on the integration branch:

1. Pick the unblocked frontier (tickets whose blockers are all merged on the integration branch).
2. For each ticket, dispatch a fresh worker (or work the ticket cleanly in context if the harness cannot isolate subagents) with a sparse brief naming the spec, ticket, integration branch tip, relevant ADRs, and this kickoff line when `pstack` is installed: `Read <pstack>/skills/poteto-mode/worker.md before anything else.`
3. Each worker:
   - uses `tdd` (behavior-first red then green) for domain and API logic, and follows language best practices (`typescript-best-practices` for `.ts`/`.tsx`);
   - drives the real app with `verify-<app>` when user-facing UI, CLI, or HTTP behavior changes and captures durable proof artifacts;
   - runs `no-comments` on its diff and `benchmark-checklist` before reporting any measured latency, size, or accuracy number;
   - commits scoped changes cleanly with no unrelated edits and reports files changed, commands run, proof paths, and unverified manual checks.
4. Integrate each completed ticket onto the integration branch, resolve conflicts if any, re-run typecheck and affected checks after merging, and append one row to the `show-me-your-work` log (decision, why, evidence, result).
5. Refresh the frontier and continue.

**Done when:** every ticket in the graph is implemented, verified on the integration branch, and logged.

### 5. Close the loop

1. If routes, screens, CLI commands, or flows changed materially, run `maintain-verification-skill` so the verification CLI and Feature Map match the shipped app.
2. Run `code-review` across the full integration branch diff against the spec and repo standards. Run `interrogate` on auth, parsing, security, or high-stakes correctness modules.
3. Fix accepted findings in one fresh worker, then re-run typecheck, full test suite, and the `verify-<app>` smoke flow.
4. Push the integration branch and open a ready-for-review PR referencing the spec and tickets (or leave the branch ready locally if no remote is configured or pushing is blocked). Never close or mutate unrelated issues.

**Done when:** review fixes are green, verification artifacts exist after cleanup, and the PR URL (or local branch) is ready.

## Report

Lead with the goal and end state, then report:

- **Tickets:** table of ticket ID, status, commit SHA, and proof artifact path.
- **Reviews and checks:** typecheck, tests, `no-comments`, `code-review`, `interrogate`, and any `benchmark-checklist` caveats (hardware, sample size, error count).
- **Human checks left:** real accounts/OAuth apps/secrets, real mobile hardware feel, live third-party writes, and product taste calls that automation cannot prove.
