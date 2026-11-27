# RedReplier plugin for Claude Code

Find leads in public conversations on Reddit, Hacker News, X, Bluesky and Facebook from Claude Code. RedReplier watches for your keywords and scores every mention 0 to 100 for relevance, so the agent can surface the real leads and skip the noise.

## What this repo is

This repo is the RedReplier plugin for Claude Code, and nothing else: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` and one skill in [`skills/redreplier/`](./skills/redreplier). The plugin connects to the hosted MCP server at `https://mcp.redreplier.com/mcp` and signs in with OAuth. Its skill only calls MCP tools and ships no script.

Hermes Agent users install from [RedReplier/hermes-plugin](https://github.com/RedReplier/hermes-plugin) with `hermes plugins install redreplier`.

Everything else lives in [RedReplier/agent](https://github.com/RedReplier/agent): the agent skill for `npx skills add`, the source of the MCP server, and the Gemini CLI extension.

| You use | Install |
| --- | --- |
| Claude Code | `/plugin install redreplier --marketplace RedReplier/claude-plugin` |
| Hermes Agent | `hermes plugins install redreplier`, from [RedReplier/hermes-plugin](https://github.com/RedReplier/hermes-plugin) |
| Gemini CLI | `gemini extensions install https://github.com/RedReplier/agent` |
| Claude Desktop, Cursor, ChatGPT or any MCP client | Add `https://mcp.redreplier.com/mcp` as a remote server |
| Cursor, Codex, Windsurf or any agent with skills | `npx skills add RedReplier/agent` |

## Install in Claude Code

```
/plugin install redreplier --marketplace RedReplier/claude-plugin
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add RedReplier/claude-plugin
/plugin install redreplier
```

## Setup

1. Create an account at [redreplier.com/signup](https://redreplier.com/signup) and add the websites you want to monitor.
2. In Claude Code, run `/mcp`, pick `redreplier` and sign in with the email you use on RedReplier.

The plugin talks to RedReplier only through its MCP server at `mcp.redreplier.com`, signed in with OAuth. It never asks for a key and reads nothing from your machine.

## Example prompts

- "Show me this week's best leads, score 70 and above."
- "Why did this Reddit thread score 85? Draft a reply I can post."
- "Add 'social media scheduler' and 'buffer alternative' as keywords for my website."
- "Approve the top three mentions and reject the rest."
- "How many Hacker News mentions did we get this month?"
- "Send me an email digest every 4 hours."
- "Write a description for https://example.com and start monitoring it."

## Tools

19 tools. Mentions come from Reddit, Hacker News, X, Bluesky and Facebook. Slack, Telegram, Notion and Linear alerts are set up in the RedReplier app.

### Workspaces and websites

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_workspaces` | List the workspaces the sign-in can act in; pass an id as `workspaceId` to any other tool | No |
| `list_websites` | List monitored websites with their keywords and statuses | No |
| `get_website` | Get one website with its keywords | No |
| `create_website` | Add a website to monitor, with optional keywords and description | Yes |
| `update_website` | Change a website's name, description or ignore list | Yes |
| `delete_website` | Stop monitoring a website | Yes |
| `analyze_website` | Write a description of a website from its URL with AI | Yes |

### Keywords

| Tool | What it does | Changes data |
| --- | --- | --- |
| `add_keywords` | Add keywords to a website; those that fit the plan go active, the rest wait as pending | Yes |
| `edit_keyword` | Reword a keyword; it is graded again and keeps its slot | Yes |
| `disable_keyword` | Stop monitoring a keyword; its mentions stay | Yes |
| `enable_keyword` | Turn a disabled keyword back on; it waits as pending when the plan is full, and never charges | Yes |
| `delete_keyword` | Delete a keyword and every mention it produced | Yes |
| `keyword_change_usage` | Keyword-edit allowance and usage | No |

### Mentions

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_mentions` | List AI-scored mentions, filtered by status, relevance, minimum score, keyword, source and date | No |
| `count_mentions` | Count mentions with the same filters | No |
| `update_mention_status` | Approve, reject or send a mention back to the inbox | Yes |
| `explain_mention` | Why a mention scored the way it did, with tags and a drafted reply | Yes |

### Alerts

| Tool | What it does | Changes data |
| --- | --- | --- |
| `get_alert_settings` | Email alert settings: on or off, cadence and the plan's fastest cadence | No |
| `update_alert_settings` | Turn email alerts on or off and set the cadence | Yes |

## Roles, permissions and safety

- Every call runs with the signed-in member's role in the workspace. Reads need `workspace.read`; every change needs `redreplier.write`, which Admin and Editor hold.
- Read-only tools carry `readOnlyHint`, so clients that confirm writes ask before adding websites or keywords, triaging mentions or changing alerts.
- Keywords count against your RedReplier plan. Adding one never charges: keywords beyond the plan wait as pending.
- Mentions are public posts. `analyze_website` reads the website's public pages.

## FAQ

**How do I sign in?**
Run `/mcp` in Claude Code, pick `redreplier` and sign in with the email you use on RedReplier. The plugin uses OAuth only.

**Can the agent post replies for me?**
No. It drafts a reply with `explain_mention`; you post it yourself.

**Will adding keywords charge me?**
No. Keywords that fit the plan go active, the rest wait as pending until you upgrade in the app.

**Which sources does it watch?**
Reddit, Hacker News, X (Twitter), Bluesky and Facebook.

**Can I use RedReplier outside Claude Code?**
Yes. Hermes Agent installs from [RedReplier/hermes-plugin](https://github.com/RedReplier/hermes-plugin). Claude Desktop, ChatGPT, Cursor, Windsurf, VS Code, Codex and Gemini CLI connect to the same server at `https://mcp.redreplier.com/mcp`. The setup for each is in [RedReplier/agent](https://github.com/RedReplier/agent#setup-by-client).

## Links

- Product: [redreplier.com](https://redreplier.com)
- AI agents: [redreplier.com/features/agents](https://redreplier.com/features/agents)
- Hermes Agent plugin: [RedReplier/hermes-plugin](https://github.com/RedReplier/hermes-plugin)
- Skill, MCP server and Gemini extension: [RedReplier/agent](https://github.com/RedReplier/agent)
- Privacy policy: [redreplier.com/privacy](https://redreplier.com/privacy)

## License

MIT
