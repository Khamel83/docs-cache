# OpenClaw

Personal AI assistant / multi-platform AI agent gateway. Runs on your own devices, integrates with WhatsApp, Telegram, Slack, Discord, iMessage, and others.

**Version**: 2026.4.12 | **Source**: https://github.com/openclaw/openclaw | **Docs**: https://openclaw.ai

## Configuration

Main config: `~/.openclaw/openclaw.json` (JSON5 supported).

### Telegram Channel

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      dmPolicy: "pairing",        // pairing | allowlist
      allowFrom: ["123456789"],   // Numeric Telegram user IDs
      groupPolicy: "allowlist",
      streaming: "partial",       // off | partial | block | progress
      textChunkLimit: 4000,
      capabilities: { inlineButtons: "allowlist" },
      actions: { sendMessage: true, deleteMessage: true, reactions: true },
      // Forum topic routing:
      groups: {
        "-1001234567890": {
          topics: {
            "1": { agentId: "main" },
            "42": { agentId: "coder", requireMention: false },
          },
        },
      },
    },
  },
}
```

### Multi-Agent Setup

Each agent gets its own workspace directory with independent identity, memory, and context.

```json5
{
  agents: {
    list: [
      { id: "main", workspace: "~/.openclaw/workspace" },
      { id: "marcus", workspace: "~/.openclaw/workspace-marcus" },
      { id: "eagle", workspace: "~/.openclaw/workspace-eagle" },
    ],
  },
  bindings: [
    { agentId: "main", match: { channel: "telegram", accountId: "default" } },
    { agentId: "marcus", match: { channel: "telegram", accountId: "marcus" } },
    { agentId: "eagle", match: { channel: "telegram", accountId: "eagle" } },
  ],
  channels: {
    telegram: {
      accounts: {
        default: { botToken: "...", dmPolicy: "pairing" },
        marcus:  { botToken: "...", dmPolicy: "allowlist", allowFrom: ["tg:123456789"] },
        eagle:   { botToken: "...", dmPolicy: "allowlist", allowFrom: ["tg:123456789"] },
      },
    },
  },
}
```

### Agent-to-Agent Communication

```json
{
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["main", "marcus", "eagle"]
    }
  }
}
```

Agents use `sessions_list`, `sessions_history`, `sessions_send` tools to coordinate.

## Workspace Files

Agent workspace (e.g. `~/.openclaw/workspace/`) contains:

| File | Purpose |
|------|---------|
| `SOUL.md` | Agent identity, personality, absolute constraints |
| `AGENTS.md` | Operating instructions, startup procedures |
| `IDENTITY.md` | Name, creature/avatar, vibe |
| `USER.md` | Information about the user |
| `MEMORY.md` | Persistent memory / long-term context |
| `CONTEXT.md` | Generated daily context (calendar, notes, etc.) |
| `BOOTSTRAP.md` | Startup rituals |
| `HEARTBEAT.md` | Periodic self-check instructions |
| `TOOLS.md` | Tool usage notes |
| `memory/YYYY-MM-DD.md` | Daily memory logs |
| `skills/<skill>/SKILL.md` | Custom skills |

### Workspace File Templates

```bash
cp docs/reference/templates/AGENTS.md ~/.openclaw/workspace/AGENTS.md
cp docs/reference/templates/SOUL.md ~/.openclaw/workspace/SOUL.md
cp docs/reference/templates/TOOLS.md ~/.openclaw/workspace/TOOLS.md
```

## Skills

Skills teach agents how to use specific tools. Each skill is a directory with a `SKILL.md`:

```
~/.openclaw/workspace/skills/
  my-skill/
    SKILL.md
```

### SKILL.md Format

```markdown
---
name: my-skill
description: What this skill does
---

# My Skill

Instructions for the agent on when and how to use this skill.
```

### Install Skills

```bash
openclaw skills install <skill-slug>
```

## Models

Configured in `agents.defaults.model` and per-agent. Supports multiple providers:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "google/gemini-2.5-flash-lite",
        fallbacks: ["ollama/llama3.2:latest"]
      }
    }
  }
}
```

## Gateway

```json5
{
  gateway: {
    port: 18789,
    mode: "local",       // local | remote
    bind: "loopback",    // loopback only
    tailscale: { mode: "serve" },
    auth: { mode: "token", allowTailscale: true }
  }
}
```

## Delegate Architecture

Route specific channels/accounts to a delegate agent with restricted tools:

```json5
{
  agents: {
    list: [
      { id: "main", workspace: "~/.openclaw/workspace" },
      { id: "delegate", workspace: "~/.openclaw/workspace-delegate", tools: { deny: ["browser", "canvas"] } },
    ],
  },
  bindings: [
    { agentId: "delegate", match: { channel: "whatsapp", accountId: "org" } },
    { agentId: "main", match: { channel: "telegram" } },
  ],
}
```

## Bindings

Bindings route inbound messages to specific agents based on:
- `channel` - telegram, whatsapp, discord, slack
- `accountId` - specific account within a channel
- `peer.kind` - dm or group
- `peer.id` - specific group/user ID
- `guildId` - Discord guild
- `teamId` - Slack team

## Current Installation (oci-dev)

- **Version**: 2026.4.12
- **Config**: `~/.openclaw/openclaw.json`
- **Workspace**: `~/.openclaw/workspace/`
- **Primary model**: ZAI GLM-4.7 (free), fallback Ollama local
- **Current agent**: Single "main" agent (Talon - DevOps orchestrator)
- **Telegram**: Enabled with pairing DM policy
- **Gateway**: Port 18789, loopback, Tailscale serve
- **Systemd**: Not yet set up (runs ad-hoc)

---

## Related Docs

- [Claude Code](../claude-code/) - Coding agent alternative
- [OpenRouter](https://openrouter.ai/docs) - LLM routing provider

## Annotations

> No annotations yet.
