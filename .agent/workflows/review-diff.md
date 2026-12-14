# Review a change

Use this as a reusable checklist. Confirm your Antigravity release supports project workflows in this location and format. Otherwise paste these instructions into the agent.

Review the current diff against the stated requirements. Do not edit files. First inspect the full diff and relevant surrounding code. Focus on concrete defects and, in order of importance:

- Incorrect behavior, regressions, and unhandled edge cases
- Data loss, authorization, privacy, and security risks
- Missing or misleading tests and error handling
- Compatibility and maintainability concerns directly caused by this change

For each finding, report severity, file/line, impact, and concise evidence or reproduction. Do not invent hypothetical findings. If there are no findings, state what you reviewed and what could not be verified. A review is not a substitute for running tests or human approval.
