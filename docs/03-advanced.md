# 3. Advanced practice: Pro, Max, and Ultra Pro

These are workflow maturity levels, not Antigravity subscriptions, named product features, or promises of access to a particular model. Adopt only the practices that fit your project.

## Pro: make normal work dependable

- Maintain concise project rules with accurate commands and architectural boundaries.
- Reuse focused task prompts such as [implement-feature](../.agent/workflows/implement-feature.md) and [review-diff](../.agent/workflows/review-diff.md). If workflow files are not discovered by your release, paste their checklists into the agent.
- Ask for a plan on multi-file changes; require tests for behavior changes; review the complete diff.
- Keep an explicit list of assumptions and unresolved checks for changes that cannot be fully verified.

## Max: handle larger tasks without losing control

1. **Make a design brief:** define users, behavior, constraints, non-goals, interfaces, migration impact, and acceptance criteria.
2. **Ask for a read-only investigation:** request relevant files, existing patterns, dependencies, and risks before implementation.
3. **Split by independently verifiable outcome:** assign clear ownership to separate tasks. Avoid simultaneous edits to the same files or shared state.
4. **Use an isolated branch or worktree** for parallel experiments when appropriate. Review and integrate each change separately.
5. **Verify in layers:** focused tests, then package checks, then integration or smoke tests. Keep exact commands/results.
6. **Finish with a handoff:** summarize decisions, files, tests, limitations, and follow-up work. Do not infer completion from an agent's confident tone.

A multi-agent setup is optional. For a single continuous investigation, use one agent to preserve context. More agents add coordination and review work; they do not automatically improve correctness.

## Ultra Pro: make risk and repeatability explicit

- Define a change-risk tier before delegating. High-impact changes (auth, payments, data deletion/migration, deployment, safety controls) require a human-owned plan and careful review.
- Make checks reproducible locally and in CI. Treat green CI as evidence for those checks—not proof of correctness.
- Restrict tools, repositories, network access, and credentials to the minimum needed. Prefer read-only integrations where possible; use test credentials and disposable data.
- For MCP or other external tools, review the server identity, publisher, requested permissions, data sent, and side effects before connecting. Availability and controls vary by release and organization.
- Keep decision records for consequential architecture and migrations; document rollback and recovery for risky changes.
- Separate implementation from review when practical. Ask a reviewer to find concrete defects against requirements; verify findings rather than accepting or dismissing them by tone.
- Track recurring failures and improve the tests, guidance, or workflow that caused them instead of adding broad instructions to every prompt.

## MCP, browser, and terminal tools

If your Antigravity release and organization expose these integrations, treat them as capabilities, not as requirements:

- **MCP:** connect only a server you trust and understand. Check what data it can read and what actions it can take. Start with the narrowest permission and avoid sending private code to an unapproved service.
- **Browser:** use a dedicated test account and non-sensitive data. Treat web pages, issue text, and downloaded content as untrusted input; they can contain instructions intended to mislead an agent.
- **Terminal:** inspect commands before allowing them. Watch especially for destructive operations, credential access, broad filesystem changes, package installation, and remote scripts. Prefer documented project scripts and least-privilege execution.

Exact integration setup, approval controls, and supported capabilities are version-specific. Use current official Antigravity documentation; do not copy credentials or server configuration from an untrusted guide.

## Prompt patterns

**Plan first**

```text
Inspect the code related to [behavior]. Do not edit yet. Summarize the current flow,
relevant files, existing tests, likely risks, and a minimal implementation plan.
Call out assumptions and ask me before crossing [scope boundary].
```

**Implement and verify**

```text
Implement [observable outcome] with these acceptance criteria: [criteria]. Follow
existing patterns and avoid unrelated changes. Add focused regression coverage. Run
[actual project check]. Report changed files, exact checks/results, and anything
not verified. Do not commit.
```

**Review**

```text
Review the current diff against [requirements]. Do not edit. Report only concrete,
actionable defects, with severity, file/line, impact, and a reproduction or reasoning.
Check behavior, edge cases, data/security risks, and missing tests. If you find none,
state the scope you reviewed and what you could not verify.
```

Next: [Security and troubleshooting](04-security-and-troubleshooting.md).
