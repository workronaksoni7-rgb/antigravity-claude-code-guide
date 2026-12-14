# 1. From zero to your first useful task

This guide sets up a safe, repeatable coding loop in Antigravity. Use the official installation flow and your organization's setup instructions; exact screens, supported operating systems, plans, model names, and feature availability can change.

## Before opening a project

- Install Antigravity from [antigravity.google](https://antigravity.google/) and sign in.
- Install your project's normal runtime and package manager (for example, Node, Python, or Java) using the project's own instructions.
- Make sure Git is available. For existing work, start from a clean working tree or create a branch. Do not put credentials in the repository.
- Choose a project you are authorized to access. Review the repository's README and contributor/security instructions.

## Open and orient

1. Open the project root, not an arbitrary nested directory. Trust only folders you understand.
2. Let the agent inspect the project before requesting edits. Ask it to summarize the language, architecture, key files, test commands, and any uncertainty. Correct mistaken assumptions.
3. Look at the repository yourself: check the current branch and uncommitted changes, and locate the package/build/test commands. Do not let an agent overwrite work that predates the task.
4. Add project-specific guidance from [the starter rule](../.agent/rules/00-project-context.md). Check the Rules documentation in your installed version; this repository's example path and Markdown format may need adjustment to match current discovery behavior.

## Your first task prompt

Start with a small, measurable change. For example:

```text
Inspect this repository and identify the existing pattern for [feature area].
Implement [one specific behavior] in the smallest relevant scope.
Acceptance criteria:
- [observable outcome]
- [edge case]
Before editing, summarize your plan and the files likely to change. Do not modify
unrelated files. Run the narrowest relevant tests, report their exact results,
and identify anything you could not verify. Do not commit.
```

A strong task includes the desired behavior, boundaries, and a way to verify it. Avoid prompts such as “fix everything,” “make it production ready,” or “clean up the repo” without a definition of done.

## The first-task loop

1. **Orient:** Ask for a concise map of relevant code and existing conventions. Verify important claims in the source.
2. **Plan:** Agree on the smallest change that satisfies the acceptance criteria. For a tiny task, a one-sentence plan is enough.
3. **Implement:** Let the agent make a focused change. Ask it to explain design choices when they affect behavior.
4. **Verify:** Run the repository's actual lint, type-check, tests, or build as applicable. Read the output; do not accept “tests pass” without knowing what ran.
5. **Review:** Inspect the complete diff, including generated files, configuration, and untracked files. Check for scope creep, secrets, and behavior changes.
6. **Checkpoint:** Keep, edit, or discard changes using normal Git operations. Commit only after your own review.

Use Antigravity's editor, agent, terminal, and other features as available in your release. Do not assume its UI or approval controls exactly match another coding assistant.

## When something goes wrong

- **Wrong direction:** Stop and restate the expected behavior and excluded scope. Ask the agent to explain its current assumptions before more edits.
- **Tests fail:** Share the relevant failure output, ask for a diagnosis and a minimal fix, then rerun the same test. Do not hide a failure by weakening the assertion.
- **Unexpected edits:** Inspect `git status` and the diff; preserve your own work. Restore only specific files you intentionally want to discard.
- **Agent cannot find a file or command:** Confirm the workspace root, repository instructions, and installed dependencies. Do not grant broader system access as a workaround.
- **Task spans several features:** Split it into changes with independent acceptance criteria and verification.

Next: [Professional workflow](02-pro-workflow.md).
