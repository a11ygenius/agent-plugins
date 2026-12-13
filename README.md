<img src="assets/icon.png" width="72" alt="">

# A11yGenius for your coding agent

Run WCAG checks, inspect findings and verify fixes. Pair your agent with an open dashboard tab to follow its work.

## 1. Install the Plugin

**Claude Code**

```
/plugin marketplace add a11ygenius/agent-plugins
/plugin install a11ygenius@a11ygenius
```

**OpenAI Codex**

```sh
codex plugin marketplace add a11ygenius/agent-plugins
codex plugin add a11ygenius@a11ygenius
```

**Google Antigravity**

```sh
agy plugin install https://github.com/a11ygenius/agent-plugins
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/a11ygenius/agent-plugins
```

## Connect your agent

For a live walkthrough, open the [dashboard](https://a11ygenius.com/dashboard), select **Connect an AI agent**, and give the one-time code only to your trusted agent. Ask it to highlight a finding, then disconnect. The pairing endpoint is `https://a11ygenius.com/api/bridge/mcp`.

For account audits, configure your client's private Authorization header for `https://a11ygenius.com/api/mcp` with a Bearer API key from [settings](https://a11ygenius.com/settings/api). Hosted scans require an eligible plan. Use OAuth only when offered by the server. Never commit a key or paste it in chat.

For free source and Git diff checks, add [@a11ygenius/mcp](https://www.npmjs.com/package/@a11ygenius/mcp) as a local stdio server with `npx -y @a11ygenius/mcp`. Rendered localhost scans send a snapshot to A11yGenius and require account access.

Hosted tools may be unavailable during early access. The local source checks work independently.
