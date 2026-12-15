# <img width="25" height="25" alt="" src="https://github.com/user-attachments/assets/20c20ad6-7a80-49eb-aa2e-5a0cf3cc1ac4" /> Cairn

**A Slack assistant for finding what your team decided, why, and what applies today.**

Your team agrees to refresh staging before each release. Weeks later, a new teammate sees the rule in a checklist and wants to know why it exists. Cairn can bring that decision back into Slack, with the context to check where it came from.

![A teammate asks why staging is refreshed before a release. Cairn says the team chose that schedule to catch drift during testing and cites the engineering thread.](assets/decision-answer.png)

*Illustrations use a fictional Slack conversation.*

[See the illustrated walkthrough](https://github.com/Jyotisaini-2001/cairn-showcase) · [Run Cairn](#setup) · [Verification guide](VERIFY.md)

## What you can do with Cairn

| If you need to… | Cairn can… |
| --- | --- |
| **Get up to speed on a project** | Recall a decision and why the team made it when the discussion supports a reason. |
| **Check what still applies** | Recall the active decision after the team replaces an older one, with hybrid memory enabled. |
| **Catch up on a week of decisions** | List recorded decisions and their Slack context with `/cairn what did we decide last week`. |
| **Follow up on a bug** | Draft a Jira issue in Slack and ask for confirmation before creating it. |

### When the team changes a decision

Staging starts drifting between releases, so the team moves to nightly refreshes. The next teammate who asks what applies today can find the updated rule.

![The earlier rule was to refresh staging before each release. The current rule is to refresh nightly to catch drift between releases.](assets/decision-change.png)

### When a bug needs follow-up

Cairn turns the report about the stale staging schema into a Jira draft for a teammate to review in Slack.

![A Jira draft for review titled Investigate stale billing schema in staging, based on a report in the engineering channel.](assets/jira-draft.png)

## How it works

Cairn runs inside Slack using Bolt and [Strands Agents](https://strandsagents.com/). You can reach it through an `@Cairn` mention, a DM, or `/cairn`. Enable passive capture to let it remember decisions from eligible channel conversations as they happen.

Keyword search is available by default. Optional hybrid memory adds semantic search, so a question can find the right decision even when it uses different words. The model backend is configurable, and integrations such as Jira or MCP tools can help with follow-up work. See the [architecture notes](architecture.md) and [hybrid memory guide](docs/vector-memory.md) for configuration and technical detail.

<details>
<summary>Try another Slack question</summary>

> **Teammate** · @Cairn Why did we pick Postgres for billing?
>
> **Cairn** · The team chose Postgres because of transaction issues with the previous database and accepted the cost of migration. — Rahul in #engineering

</details>

## Setup

### Install

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[providers,vector]' 'strands-agents-tools==0.8.12'
test -f .env || cp .env.example .env
```

Cairn uses the calculator bundled with `strands-agents-tools` 0.8. The install command selects the compatible version used for this setup.

### Connect Slack

1. Create a Slack app using the [app manifest](docs/slack-app-manifest.yml) and install it in your workspace. Copy the bot token (`xoxb-…`).
2. In **Basic Information → App-Level Tokens**, generate a token with `connections:write` and copy the app token (`xapp-…`). The manifest enables Socket Mode and subscribes to the message events used by Cairn.
3. Invite the bot to a test channel. For passive capture, verify that Slack delivers `message.channels` or `message.groups` for the channels the bot is allowed to listen in.

### Set credentials and run

Put the Slack tokens and your chosen provider's settings in your local `.env`. The settings below run one Slack app with Gemini and hybrid memory.

```dotenv
SLACK_BOT_TOKEN=
SLACK_APP_TOKEN=
GEMINI_API_KEY=
CAIRN_MODEL_PROVIDER=gemini
CAIRN_MODEL=gemini-3.5-flash-lite
CAIRN_MEMORY_BACKEND=hybrid
CAIRN_MEMORY_CAPTURE=on
```

```bash
.venv/bin/loop
```

When the process logs `connected (socket mode)`, send an `@Cairn` mention in the test channel. If it never reacts, check Socket Mode, event subscriptions, and channel membership. See [`.env.example`](.env.example) for other model providers and optional settings.

### MiniMax configuration

For MiniMax through its Anthropic-compatible endpoint, use the following model settings with the same Slack tokens.

```dotenv
CAIRN_MODEL_PROVIDER=anthropic
CAIRN_MODEL=MiniMax-M3
ANTHROPIC_API_KEY=
ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic
```

The [configuration example](.env.example) covers named apps, other providers, file limits, and optional features.

## Commands

| Command | What it does |
|---|---|
| `loop` | Start the agent and connect every configured Slack app. |
| `cairn-eval` | Run `evals/golden.json` through the real agent; scores tool selection + reply content; exits non-zero on regression. Flags: `--limit`, `--case`, `--json`. |

## Highlights

| Capability | What it means |
|---|---|
| 🤖 **Strands agent** | One agent loop decides what to do; replies in Slack `mrkdwn`. |
| 🧠 **Decision memory** | Decisions captured **from conversations Cairn is never mentioned in**, distilled with their *reasoning*, and stamped with who/where/when. |
| 🔎 **Hybrid RAG recall** | Optional libSQL/**Turso** backend fusing **FTS5 (lexical) + semantic vectors** via Reciprocal Rank Fusion. Local embeddings (`fastembed`) — **no API key**. `CAIRN_MEMORY_BACKEND=hybrid`. |
| ✨ **Slack AI Assistant** | Native Slack AI app pane — suggested prompts + live "is thinking…" status, routed to the same agent. `CAIRN_SLACK_ASSISTANT=on`. |
| 👥 **Multi-app support** | Run several Slack apps in one process — each its own bot, agent and persona. |
| 📎 **File & image reading** | Images go to the model natively (M3 is multimodal); text/code/JSON inlined; PDFs extracted (`pypdf`). |
| 🎫 **Jira auto-triage** | Detects bug reports in Slack → extracts title/priority/assignee → confirms with user → creates Jira ticket. Smart assignee routing: `<@mention>` → Slack email → Jira account ID, fully automatic. |
| 📜 **Decision log** | `/cairn what did we decide last week` — a sourced listing read straight from the store. The log formats saved records directly. |
| ♻️ **Supersession** | A decision that replaces an older one retires it, following chains (24h → 4h → 8h leaves one live answer). |
| 📍 **Resurfacing** | Re-open a settled question and Cairn offers the decision and its source, in-thread. Off by default. |
| 🛠️ **Tools** | Env-switchable groups (`CAIRN_TOOLS`): slack, jira, calculator, decisions, think — plus runtime **MCP** tools. |
| 🔭 **Observability** | Per-interaction telemetry + per-step traces, persisted to SQLite. |
| 🛡️ **Guardrails** | Tool-call caps, repeat limits, token budget, and a risky-Slack-method blocklist. |
| ✅ **Evaluation** | `cairn-eval` runs a golden set through the real agent and gates on regressions. |

See [`architecture.md`](architecture.md) for how it's wired and [`progress.md`](progress.md) for the roadmap (mapped to the 5 Pillars of Production AI).

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Slack["Slack (Socket Mode)"]
        M["@mention"]; DM["DM"]; SL["/cairn"]; AP["AI Assistant pane"]
    end
    subgraph Proc["one Python process"]
        H["slack_app.py<br/>N Bolt apps, one per token pair"]
        BG["bug-detect gate<br/>(regex → focused LLM extract)"]
        AG["agent.py — ONE Strands agent per app<br/>system prompt + persona"]
        AMB["ambient.py daemon<br/>(stale-thread nudges, opt-in)"]
        CAP["memory_capture.py<br/>(passive decisions, opt-in)"]
    end
    subgraph Tools
        T1["slack / calculator / think"]
        T2["jira_stage / create / search"]
        T3["search_memory / add_memory"]
        T4["MCP servers (env)"]
    end
    subgraph Model["provider factory (env-selected)"]
        MM["MiniMax M3 · Claude · GPT<br/>Bedrock · Ollama · Gemini"]
    end
    subgraph Store["local storage"]
        DB[("cairn.db<br/>telemetry + memory + evals")]
        VDB[("cairn_vec.db<br/>vectors + FTS, RRF-fused")]
    end
    M & DM & SL & AP --> H
    H --> BG --> AG
    H -- "observe-only msgs" --> CAP --> VDB
    AMB --> AG
    AG --> T1 & T2 & T3 & T4
    AG <--> MM
    T3 <--> VDB
    AG -- "traces + telemetry" --> DB
    T2 --> JIRA["Jira REST API"]
```

## Multi-app support

Cairn can run **one or many** Slack apps in a single process. Each configured app gets its own Bolt App, its own Socket Mode connection (own thread), and its own agent — but they share code, memory, and telemetry.

- **One app (back-compat):** set the bare `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` (label it with `SLACK_APP_NAME`, default `main`).
- **Many apps:** add a `SLACK_BOT_TOKEN_<NAME>` + `SLACK_APP_TOKEN_<NAME>` pair per app.

Give each app a different job with **`CAIRN_PERSONA_<NAME>`**, which is appended to that app's system prompt:

```dotenv
CAIRN_PERSONA_MAIN=You are the team's general assistant.
CAIRN_PERSONA_OPS=You are the on-call incident assistant; be terse and precise.
```

Telemetry tags every interaction `"<app>:<entrypoint>"` (e.g. `ops:app_mention`) so the apps stay distinguishable.

## Tools & privileges

| Tool | Source | Purpose |
|---|---|---|
| `slack` | `strands_tools.slack` | Any Slack Web API method (read/post messages, list users, look up channels). |
| `slack_send_message` | `strands_tools.slack` | Convenience wrapper for posting a message. |
| `search_memory` / `add_memory` | Strands `MemoryManager` | Long-term memory recall (auto-injected) and writes. |
| `calculator` | `strands_tools.calculator` | Math. |
| `think` | `strands_tools.think` | Structured reasoning for hard problems. |
| *(MCP tools)* | `CAIRN_MCP_SERVERS` | Any stdio MCP server's tools, loaded at runtime. |

**Required Slack bot scopes:** `app_mentions:read`, `chat:write`, `commands`, `reactions:write`, `files:read`, `channels:history`, `groups:history`, `im:history`, `users:read`, `users:read.email` (assignee-by-name → email resolution). For the native **AI Assistant** pane add `assistant:write` + enable the "Agents & AI Apps" feature (see [`docs/slack-assistant.md`](docs/slack-assistant.md)); for ambient full-channel discovery without an allow-list add `channels:read`.

## Jira auto-triage

A teammate can report a bug in Slack, review the proposed issue, and confirm before Cairn creates it in Jira. For example, `@Cairn login crashes on mobile — @john should fix this` can yield a draft with a title, issue type, priority, and assignee. Slack mentions can resolve to Jira accounts when the necessary account details and permissions are available.

```dotenv
JIRA_URL=https://yourorg.atlassian.net
JIRA_USERNAME=you@yourorg.com
JIRA_API_TOKEN=
JIRA_PROJECT_KEY=YOUR_PROJECT_KEY
```

Set these values in your local `.env`. Cairn uses `JIRA_PROJECT_KEY` as the default Jira project.

## Adding MCP tools at runtime

```bash
# Single server
CAIRN_MCP_SERVERS="uvx mcp-server-fetch" loop

# Multiple servers — semicolon-separated, all loaded on every agent call
CAIRN_MCP_SERVERS="uvx mcp-server-fetch;uvx mcp-atlassian --transport stdio" loop

# Per-app: only the ops app gets Google Drive tools, the main app gets fetch
CAIRN_MCP_SERVERS="uvx mcp-server-fetch"
CAIRN_MCP_SERVERS_OPS="uvx mcp-google-drive"
```
The agent enters all MCP contexts per invocation via `contextlib.ExitStack`, merges every server's tools alongside built-ins, and exits cleanly — no code changes needed to add a server. Env vars are forwarded to each subprocess so credentials work.

## Production harness

Cairn ships with the foundations for running an agent in production (see [`progress.md`](progress.md) for the full 5-Pillars roadmap):

- **Observability** — every interaction emits a JSON telemetry line + an `interactions` row; every model call, tool call, and reasoning chunk emits a trace + a `steps` row. `LOG_LEVEL=DEBUG` shows full reasoning + tool I/O.
- **Guardrails** — per-request circuit breakers (max tool calls, repeated calls, token budget) and a destructive-Slack-method blocklist, each toggled by env.
- **Evaluation** — the golden set and `cairn-eval` score tool selection and replies to help catch regressions after model or prompt changes.

## Verification

The [verification guide](VERIFY.md) walks through live Slack behavior.
