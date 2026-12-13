# SecGuardRail

**Guardrails for AI coding agents.** SecGuardRail checks each Claude Code, Cursor and Codex action before it runs: allow it, block it, or hold it for a person to approve. Every decision goes to an audit log you can verify and export.

```
agent wants to run:  git push --force origin main
SecGuardRail:        blocked by policy "Protect main"  ->  the agent sees the reason and stops
```

## What it checks

- **Shell commands, file reads and writes, MCP tool calls and prompts**, from Claude Code, Cursor and Codex CLI, against one set of policies.
- **Secrets:** prompts and commands that carry a credential are stopped, and credentials are redacted before anything is stored or sent to Slack.
- **Prompt injection:** tool results (web pages, files, MCP output) are scored where they enter the session; risky follow-up actions are held.
- **Approvals:** a hold opens a request in the dashboard; the Slack alert links straight to it.
- **Fail closed:** if SecGuardRail cannot answer, shell commands, file changes and MCP calls do not run (configurable per tool class).
- **Monitor mode:** see what a policy would have done before you enforce it.
- **Audit log:** per-workspace SHA-256 hash chain, CSV or NDJSON export with a checksum.

## Connect your agent

| Agent | Repository | How it connects |
| --- | --- | --- |
| Claude Code | [claude-code-hooks](https://github.com/secguardrail/claude-code-hooks) | HTTP hooks in `settings.json` |
| Cursor | [cursor-hooks](https://github.com/secguardrail/cursor-hooks) | `hooks.json` + a small hook script |
| Codex CLI (Windows) | [codex-hooks](https://github.com/secguardrail/codex-hooks) | Managed `requirements.toml`, installed by an administrator |
| Any other agent | [Policy Check API](https://secguardrail.com/docs?utm_source=github&utm_medium=org-profile&utm_campaign=docs#policy-check-api) | One HTTP call before the agent acts |


## Plans

Free for 1 developer. Starter, Team and Business add more developers, approvals with timeout, agent discovery, retention and legal hold. [Pricing](https://secguardrail.com/?utm_source=github&utm_medium=org-profile&utm_campaign=pricing#pricing) · [Request access](https://secguardrail.com/signup?utm_source=github&utm_medium=org-profile&utm_campaign=signup) · [Design partners](https://secguardrail.com/design-partners?utm_source=github&utm_medium=org-profile&utm_campaign=design-partners)

## Guides

- [AI coding agent security: hooks, sandboxes and gateways compared](https://secguardrail.com/ai-coding-agent-security?utm_source=github&utm_medium=org-profile)
- [Claude Code security for teams](https://secguardrail.com/claude-code-security?utm_source=github&utm_medium=org-profile)
- [Cursor hooks security](https://secguardrail.com/cursor-hooks-security?utm_source=github&utm_medium=org-profile)
- [Codex CLI security](https://secguardrail.com/codex-security?utm_source=github&utm_medium=org-profile)
- [MCP security for coding agents](https://secguardrail.com/mcp-security?utm_source=github&utm_medium=org-profile)
- [Coding agent hooks vs sandbox: what each one stops](https://secguardrail.com/coding-agent-hooks-vs-sandbox?utm_source=github&utm_medium=org-profile)
- [Prompt injection in coding agents](https://secguardrail.com/prompt-injection-coding-agents?utm_source=github&utm_medium=org-profile)

Security reports: info@secguardrail.com · [secguardrail.com](https://secguardrail.com/?utm_source=github&utm_medium=org-profile)
