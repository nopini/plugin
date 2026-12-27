# Nopini plugin for AI assistants

Manage your [Nopini](https://nopini.com) workspace by asking the AI assistant you already use: ChatGPT, Claude, Codex, Copilot, Cursor, Antigravity, opencode and others. Nopini is a customer messaging inbox for WhatsApp, Messenger, Instagram, Telegram, live chat and email, with AI agents that answer your customers.

The plugin has two parts: a connection to Nopini (`https://api.nopini.com/mcp`) and four skills that guide the assistant through common jobs.

You need a Nopini account and must be an admin of the organization you connect. There is no key to copy: your assistant opens a browser page where you sign in and choose the organization.

Nopini was called Notizy. If you installed the `notizy` plugin, remove it before you install this one, or your assistant has every tool twice.

## Install

### Claude Code

```
/plugin marketplace add nopini/plugin
/plugin install nopini@nopini
```

Then run `/mcp`, choose **nopini** and sign in.

### Codex

```bash
codex plugin marketplace add nopini/plugin
codex plugin add nopini@nopini
codex mcp login nopini
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add nopini/plugin
copilot plugin install nopini@nopini
```

### VS Code

Run **Chat: Install Plugin from Source** from the Command Palette and enter `https://github.com/nopini/plugin`.

### Google Antigravity

```bash
agy plugin install https://github.com/nopini/plugin
```

### opencode

```bash
opencode mcp add nopini --url https://api.nopini.com/mcp --global
opencode mcp auth nopini
npx skills add nopini/plugin --global --agent opencode
```

### ChatGPT and Claude on the web

Add a custom connector (in ChatGPT, a custom app) with the address `https://api.nopini.com/mcp`, then sign in. This gives the assistant the Nopini tools, without the skills. Whether you can add one depends on your plan.

### Any other assistant

- **Supports [Agent Plugins](https://agent-plugins.org/compatible-clients)** (Cursor, Kiro and others): install this repository as a plugin the way that assistant describes, or run `npx plugins add nopini/plugin`, which finds the supported assistants on your computer.
- **Supports remote MCP servers:** add `https://api.nopini.com/mcp`. For the skills, run `npx skills add nopini/plugin`.

## What you can ask

| Skill | Example |
| --- | --- |
| `nopini-set-up-ai-agent` | "Create an AI agent for my store from example.com" |
| `nopini-improve-ai-agent` | "Which questions could my AI agent not answer this week? Help me fix them" |
| `nopini-broadcast` | "Tell customers tagged VIP about Friday's sale" |
| `nopini-report` | "How did customer service go this week?" |

You don't have to type the skill's name. The assistant also has the Nopini tools for everything else, such as replying to a conversation, tagging contacts, or editing quick replies.

## Good to know

- **It acts on your real workspace.** Messages and broadcasts reach real customers and can cost money. The skills tell the assistant to show you the text and recipients first; also read what it asks you to approve.
- **Files on your device:** the assistant gives you a link to a Nopini page where you upload them. The link works for 1 hour, and whoever has it can add files, so don't share it.
- **Testing an AI agent uses AI credits**, the same as a real answer.
- **What the assistant reads:** the conversations, contacts and settings your request needs are sent to the AI assistant you use. The plugin itself runs no code on your computer; it only connects to `https://api.nopini.com/mcp`.
- **Disconnect** at any time in Nopini under Settings → AI assistants (MCP).

## Support

support@nopini.com · [Privacy policy](https://nopini.com/privacy-policy) · [Terms](https://nopini.com/terms)
