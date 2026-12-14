# 2. Professional workflow

The goal is not to write the longest instruction file. It is to make the repository's important constraints easy to find, keep each task testable, and review what the agent actually changed.

## Persistent project context

Adapt [`.agent/rules/00-project-context.md`](../.agent/rules/00-project-context.md) to record durable facts: language and framework, architectural boundaries, commands that really work, formatting and test conventions, and behaviors that must remain stable. Keep it short, specific, and maintained.

The `.agent/rules/` location and Markdown sample in this repository are intended as a starting point, not a promise about Antigravity's current configuration schema. Check the installed release's official Rules documentation for supported locations, activation modes, limits, and precedence. If the editor does not load the sample automatically, paste the relevant guidance into the task or use the supported settings UI. Do not assume instructions from another product are automatically read.

Do not put secrets, private data, large generated documentation, or transient task plans in persistent rules. For temporary requirements, include them in the task prompt instead.

## Write tasks that stay bounded

A useful feature/debug task states:

- **Outcome:** what a user or caller should observe.
- **Context:** entry points, known patterns, and relevant constraints.
- **Acceptance criteria:** observable success and important edge cases.
- **Boundaries:** files or behaviors that must not change, if known.
- **Verification:** the real tests/commands to run and what to report.

Ask for an inspection and plan before broad or risky changes. Keep tasks small enough to understand the resulting diff. If the agent discovers a larger required change, have it stop and explain the dependency before expanding scope.

## Feature loop

Use [the feature workflow prompt](../.agent/workflows/implement-feature.md) as a reusable checklist. Prefer the narrowest implementation that fits established patterns. Request tests for new behavior and regressions, not tests that merely restate a constant or implementation detail. Confirm tests cover the acceptance criteria, and report any untested area plainly.

## Debug loop

1. Reproduce the failure or state the evidence and uncertainty if it is intermittent.
2. Trace the behavior through the existing code before changing it.
3. Form a testable root-cause hypothesis.
4. Add or identify a focused regression test, then make the smallest fix.
5. Rerun the failing test and relevant neighboring checks; inspect the diff for unrelated edits.

Do not accept a guessed root cause just because a patch makes one test green. Preserve useful logs and failure output without sharing credentials or personal data.

## Review loop

Use [the review workflow prompt](../.agent/workflows/review-diff.md). Review requirements and risk before style. Look for incorrect behavior, data loss, authorization mistakes, unsafe input handling, missing error paths, and regressions; then inspect test quality and maintainability. Verify each finding in the diff and source. A coding agent's self-review is not an independent approval.

## Git checkpoints

- Check branch, status, and diff before work and before committing.
- Use a task-specific branch for changes that should be isolated.
- Keep commits small and descriptive; never include `.env`, tokens, private keys, or unrelated local changes.
- Use a worktree only if you know how your Git tooling isolates changes and can review the right tree.
- Do not let multiple agents edit the same files concurrently. Give parallel tasks separate ownership and integrate them deliberately.

## Quality gates

Choose checks based on the change: unit/integration tests, formatter, linter, type checker, build, and manual smoke test. Run the smallest relevant checks first, then broader checks for high-impact changes. Record the command and result. If a check is unavailable or fails for an environment reason, say so—do not describe it as passed.

Next: [Advanced practice](03-advanced.md).
