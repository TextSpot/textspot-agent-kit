# TextSpot agent kit

Everything an AI coding agent needs to add [TextSpot](https://textspot.io) business text messaging to an app, and to text your contacts from an AI assistant.

TextSpot is a texting app with a REST API on top: contacts, lists, opt-outs, a shared reply inbox, carrier registration and content review come with the account. Every send starts with a preview that shows who gets the text and what it costs. Every account can use the API and the MCP server, trials included. Owners and admins create API tokens in the app under Connect, API & MCP, and AI assistants connect by signing in to TextSpot (OAuth). Not for one-time passcodes. U.S. and Canada.

## What is here

| Path | What it is | Who uses it |
|---|---|---|
| `skills/textspot-sms/SKILL.md` | Agent Skill: how to add TextSpot SMS to an app | Claude Code, and any agent that reads Agent Skills |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin bundling the skill and the hosted MCP server | Claude Code |
| `server.json` | Listing for the official MCP Registry | `mcp-publisher` |
| `docs/` | API quickstart, webhooks, MCP server, in markdown | Agents, Context7, Lovable connector knowledge |
| `context7.json` | Tells Context7 what to index | Context7 |
| `rules/textspot.mdc` | Cursor rule | Cursor |
| `AGENTS-snippet.md` | Paste-in block for `AGENTS.md` or `CLAUDE.md` | Any coding agent |
| `guides/ai-builders.md` | Setup in Lovable, Replit, Bolt, v0, Cursor, Claude Code | People |

## Install

```bash
# Claude Code plugin (skill + MCP server)
claude plugin marketplace add TextSpot/textspot-agent-kit
claude plugin install textspot@textspot
# then run /mcp in Claude Code, pick textspot and choose Authenticate

# Skill only, for any agent
npx skills add TextSpot/textspot-agent-kit
```

## Links

- SMS API: https://textspot.io/sms-api/
- MCP server: https://textspot.io/sms-mcp-server/
- API reference: https://app.textspot.io/docs/api
- MCP setup guide: https://app.textspot.io/docs/mcp
- Privacy: https://textspot.io/privacy-policy/
