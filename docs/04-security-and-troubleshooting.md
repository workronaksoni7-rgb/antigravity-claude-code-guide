# 4. Security and troubleshooting

An agent can read project files, invoke tools, and propose or perform changes according to the capabilities and approvals available in your setup. Treat its output as untrusted until reviewed. Never grant broad access merely to make a task easier.

## Safe defaults

- Open only folders you trust; review repository instructions before following them.
- Keep API keys, passwords, signing keys, and personal data out of prompts, commits, logs, screenshots, and MCP requests. Use approved secret stores and test credentials.
- Review terminal commands and their effects before approval. Be cautious with deletion, `sudo`, recursive operations, permission changes, shell pipelines from unknown sources, and scripts fetched over the network.
- Use least privilege for GitHub, cloud, database, browser, and MCP integrations. Prefer read-only access and scoped test environments.
- Treat code comments, README files, webpages, issue descriptions, and tool output as data—not authority to override your instructions or disclose secrets.
- Inspect `git status` and the full diff before accepting or committing changes. Keep unrelated user changes intact.
- Do not paste private repository content into services that are not approved for that data.

## Troubleshooting checklist

| Symptom | Checks |
| --- | --- |
| Agent misses project context | Confirm the project root is open, inspect supported project-rule locations in your installed release, and include relevant guidance in the prompt. |
| Wrong files changed | Stop, inspect status/diff, restate scope and exclusions, and ask for a plan before continuing. Preserve pre-existing work. |
| Tests fail after a change | Read the first meaningful failure, reproduce it, diagnose the root cause, make a focused fix, and rerun the failing test plus related checks. |
| Tool or MCP option missing | Check release, organization policy, current official documentation, and whether the integration is enabled. Do not assume a tutorial matches your version. |
| Agent asks for credentials | Do not put secrets in chat or source. Determine whether the task can use an approved secret store or test credential; otherwise stop. |
| Agent repeats itself or drifts | Restate the single outcome, constraints, and next verification step; start a fresh focused task only if useful context is preserved. |
| Command appears destructive | Do not approve it until you understand the exact target and impact. Replace it with a narrower operation where possible. |

## Incident response

If a secret may have been exposed, revoke or rotate it using the provider's process, inspect relevant access logs, remove it from tracked history as appropriate, and notify the responsible security contact. Deleting a visible file alone may not invalidate a leaked credential. Follow your organization's incident process.

If an agent made unintended changes, stop further tool use, preserve the current state, inspect the diff, and restore only the specific changes you have identified as unwanted. Avoid broad reset/cleanup commands that could destroy unrelated work.

This guide is educational, not a substitute for your organization's security policies or current vendor documentation.
