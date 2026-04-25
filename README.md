# AgentGate for Jira - Claude Code Plugin

Human-in-the-loop Jira integration for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Read, create, and update Jira issues with built-in approval workflows — all changes are reviewed by a human before being applied.

## What this plugin provides

- **Session hooks** — Automatically loads project context when you start a Claude Code session
- **`/jira` skill** — A comprehensive skill that teaches Claude Code how to interact with Jira using the `jd` CLI, including reading issues, proposing changes, managing workflows, and tracking work

## Prerequisites

1. **AgentGate Forge app** installed on your Atlassian instance — available on the [Atlassian Marketplace](https://marketplace.atlassian.com/apps/588250174/agentgate-supervised-access-for-ai-agents-to-jira?hosting=cloud&tab=overview)
2. **jd-cli** installed:
   ```bash
   npm install -g @orbiscend/agentgate-for-jira
   ```
3. **Authentication configured**:
   ```bash
   jd auth
   ```

## Installation

```bash
# Add the marketplace source (one-time)
/plugin marketplace add orbiscend/agentgate-claude-plugin

# Install the plugin
/plugin install agentgate-for-jira@orbiscend-agentgate-claude-plugin
```

## How it works

All Jira modifications go through an **approval workflow**:

1. Claude proposes changes using `jd` commands
2. Changes are queued as **pending** — nothing is written to Jira yet
3. A human reviews and approves/rejects via the Review UI or CLI
4. Only approved changes are applied to Jira

Claude can read Jira freely but cannot write directly — it always proposes changes for human review.

## Learn more

- [AgentGate on Atlassian Marketplace](https://marketplace.atlassian.com/apps/588250174/agentgate-supervised-access-for-ai-agents-to-jira?hosting=cloud&tab=overview)
- [jd-cli on npm](https://www.npmjs.com/package/@orbiscend/jd-cli)
