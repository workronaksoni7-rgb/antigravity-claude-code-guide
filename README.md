# Antigravity, Claude Code-style: the complete guide

Build a reliable, reviewable, **Claude Code-inspired coding workflow in Google Antigravity**—from your first workspace to professional, multi-step engineering work.

> **Important distinction:** Antigravity and Claude Code are different products. This guide adapts useful habits—repository-wide context, planning, tool use, test-driven iteration, and human review—to Antigravity. It does not install Claude Code, change the model, or promise identical commands, tools, or behavior. Product names and UI labels can change; confirm them in your installed Antigravity release.

## Start here

1. Install Antigravity from [the official site](https://antigravity.google/) and sign in using the account and plan you intend to use. Availability, model choices, quotas, and features can vary by region and change over time.
2. Open a **trusted project folder** (or clone a repository first). Start with a small project or a clean Git branch.
3. Read [`docs/01-from-zero.md`](docs/01-from-zero.md) and follow its first-task loop.
4. Copy the project guidance in [`.agent/rules/00-project-context.md`](.agent/rules/00-project-context.md) and adapt it. The `.agent/rules/` and `.agent/workflows/` examples are project-local conventions; check your Antigravity version's Rules and Workflows documentation to confirm discovery and invocation behavior.
5. Use the included [`implement-feature`](.agent/workflows/implement-feature.md) and [`review-diff`](.agent/workflows/review-diff.md) workflow prompts, or paste their contents into your agent if workflow discovery differs in your release.

## The operating loop

**Orient → Plan → Change → Verify → Review → Commit.** Give the agent a bounded outcome and the repository context; ask it to inspect before editing; require tests or explain what could not be tested; inspect every diff and command result yourself. The agent can help with engineering work, but you remain responsible for the code and any commands it runs.

## Guide map

| Guide | What it covers |
| --- | --- |
| [From zero](docs/01-from-zero.md) | Install, open a project, first prompt, test, inspect, and recover |
| [Professional workflow](docs/02-pro-workflow.md) | Persistent context, task design, feature/debug/review loops, Git, and quality gates |
| [Advanced practice](docs/03-advanced.md) | MCP, browser and terminal tools, large tasks, parallelism, repeatability, and skill levels |
| [Security and troubleshooting](docs/04-security-and-troubleshooting.md) | Safe permissions, secrets, prompt injection, risky commands, and common failures |

## Skill levels

- **Starter:** one small task, one agent, explicit acceptance criteria, manual diff review.
- **Pro:** repository rules, focused reusable workflows, narrow changes, relevant tests, and deliberate Git checkpoints.
- **Max / Ultra Pro:** only when the project warrants it—structured plans, isolated worktrees or branches, independently reviewable task slices, least-privilege tool integrations, CI-backed verification, and documented handoffs. “Max” and “Ultra Pro” are learning tracks, **not Antigravity product tiers or guaranteed capabilities**.

## What this guide does not promise

It does not reproduce Claude Code's interface, agent runtime, model access, or billing. It does not assume Antigravity exposes every MCP server, terminal approval setting, browser capability, model, or workflow command in every release. Verify availability and keep integrations optional. See the [security guide](docs/04-security-and-troubleshooting.md) before granting tools access to a real project.

## Contributing

Improvements should be practical, version-aware, and safe by default. Avoid publishing credentials, private code, or unverified product-specific claims. See [Contributing](CONTRIBUTING.md).
