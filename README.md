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

## Integrations and runtime options

### Jira follow-up

Set `JIRA_URL`, `JIRA_USERNAME`, `JIRA_API_TOKEN`, and `JIRA_PROJECT_KEY` in `.env`. When Cairn stages a bug report, review the proposed title, priority, and assignee in Slack before confirming creation.

### Multiple Slack apps and the Assistant pane

A single process can run multiple apps. Set a `SLACK_BOT_TOKEN_<NAME>` and `SLACK_APP_TOKEN_<NAME>` pair for each app. Use `CAIRN_PERSONA_<NAME>` to customize its role. For Slack's optional AI Assistant pane, see the [Assistant setup guide](docs/slack-assistant.md).

### Connecting MCP tools

Set `CAIRN_MCP_SERVERS` to a trusted stdio server command. Use semicolons to separate servers or set `CAIRN_MCP_SERVERS_<NAME>` for a specific Slack app.

```bash
CAIRN_MCP_SERVERS="uvx mcp-server-fetch" .venv/bin/loop
```

## Verification

| Command | Purpose |
| --- | --- |
| `.venv/bin/loop` | Start Cairn and connect to Slack. |
| `.venv/bin/cairn-eval` | Run the golden eval set against the configured model. |

The [verification guide](VERIFY.md) walks through live Slack behavior. Cairn also records interaction telemetry and supports tool-call limits, repeat limits, and token budgets. See the [architecture notes](architecture.md) for details.
