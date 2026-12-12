# Exponential

**The open-source operating system for startups run by people and AI agents: goals, projects, meetings and decisions in one place.**

[Website](https://www.exponential.im) · [Docs](https://www.exponential.im/docs) · [Self-hosting](https://www.exponential.im/docs/self-hosting) · [X](https://x.com/be_exponential) · [LinkedIn](https://www.linkedin.com/company/108621153/)

Your team and your agents work from one shared record. Every project and action traces back to a goal, every agent's work is recorded against the person it works for, and decisions stay attached to the work they shaped. Use the agents you already have: Claude, Cursor or anything that speaks MCP.

## Start here

**The app.** Everything lives here. Use it at [exponential.im](https://www.exponential.im) or run it yourself.

| Repo | What it is |
|---|---|
| [**exponential**](https://github.com/exponential-im/exponential) | Goals and OKRs, projects and actions, meetings, decisions and a CRM, with an AI assistant built in. |

**Use it from your tools and agents.** Each one talks to the same workspace.

| Repo | What it is | Get started |
|---|---|---|
| [**exponential-mcp**](https://github.com/exponential-im/exponential-mcp) | Connect Claude, Cursor or any MCP client to your workspace. | `npx exponential-mcp init` |
| [**exponential-cli**](https://github.com/exponential-im/exponential-cli) | Work with Exponential from your terminal and scripts. | `npm install -g exponential-cli` |
| [**exponential-sdk**](https://github.com/exponential-im/exponential-sdk) | Typed TypeScript client for the Exponential API. | `npm install exponential-sdk` |
| [**skills**](https://github.com/exponential-im/skills) | Skills for teams that ship with AI agents: from an agreed plan to a merged pull request. | `npx skills@latest add exponential-im/skills` |

Guides: [MCP and SDK](https://www.exponential.im/docs/developers/mcp-and-sdk) · [CLI](https://www.exponential.im/docs/developers/cli)

**Around the app.** Optional pieces that plug into it.

| Repo | What it is |
|---|---|
| [**mastra**](https://github.com/exponential-im/mastra) | The Assistant: the agent service behind chat and Assign to Assistant, built on [Mastra](https://mastra.ai). Optional when you self-host. |
| [**alpha-chrome-plugin**](https://github.com/exponential-im/alpha-chrome-plugin) | Exponential Capture for Chrome: voice dictation, saving pages, and adding actions, contacts and time from your browser. |

## Run it yourself

Start your own copy in one click: Postgres, the app and the scheduler, with every secret generated for you.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/exponential)

Or run the images anywhere Docker runs: `ghcr.io/exponential-im/exponential-app` and `ghcr.io/exponential-im/exponential-scheduler`. See the [self-hosting guide](https://www.exponential.im/docs/self-hosting).

## Contribute

Everything here is open source under [AGPL-3.0](https://github.com/exponential-im/exponential/blob/main/LICENSE), except [skills](https://github.com/exponential-im/skills), which is MIT. Read the [contributing guide](https://github.com/exponential-im/exponential/blob/main/CONTRIBUTING.md), report bugs in [Issues](https://github.com/exponential-im/exponential/issues), and ask questions in [Discussions](https://github.com/exponential-im/exponential/discussions).
