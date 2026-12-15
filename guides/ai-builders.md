# Using TextSpot in AI app builders

How to add TextSpot to each builder today, without a catalog listing. The builder-side steps come from each vendor's documentation as of December 2026 and were not tested end to end; menu names may differ.

Two different jobs, two different tools:

- **The app you are building should send texts** → give the builder the REST API (a connector, or the skill and docs in this repo).
- **You want to text your contacts from the chat** → add the MCP server.

## Lovable

**REST API, as a custom connector** (workspace admin or owner):

1. Create a custom connector for an HTTPS REST API.
2. Base URL `https://app.textspot.io/api/v1`, auth type bearer token, your TextSpot API token.
3. In the connector's "Agent knowledge" section, upload `docs/api-quickstart.md` and `docs/webhooks.md` from this repo.

**MCP server:** add a custom MCP server with URL `https://app.textspot.io/mcp` and the header `Authorization: Bearer YOUR_MCP_TOKEN`. In Lovable, MCP servers work in the build chat only, not in the published app.

## Replit

**REST API, as a custom API connector** (beta; Pro and Enterprise): base URL `https://app.textspot.io/api/v1`, bearer token. Paste this into the "Agent instructions" field (399 of 500 characters):

> Use TextSpot for business SMS. Base https://app.textspot.io/api/v1, Bearer token, server-side only. Always POST /messages/preview first (sends nothing; shows recipients, segments, credits), then POST /messages with the same body and an Idempotency-Key. pending_review is normal. Never opt contacts in. On webhooks, verify TextSpot-Signature (sha256=<hex HMAC-SHA256 of the raw body>) and dedupe on TextSpot-Event-Id. Not for login codes (OTP). US and Canada only. No sandbox.

**Without a connector:** store the token as the secret `TEXTSPOT_TOKEN` and tell Agent to follow `skills/textspot-sms/SKILL.md`.

**MCP server:** add a custom MCP server with the URL and Authorization header above.

## Bolt

Add a custom MCP server: name `textspot`, URL `https://app.textspot.io/mcp`, HTTP transport, API-key auth with your MCP token. For the app itself, paste `AGENTS-snippet.md` into the project prompt and set `TEXTSPOT_TOKEN` as an environment variable.

## v0

Add a custom MCP server with bearer auth, URL `https://app.textspot.io/mcp`. v0's MCP tools run at generation time only; the generated app must call the REST API with `TEXTSPOT_TOKEN` set in the Vercel project's environment variables.

## Cursor

- **Rule:** copy `rules/textspot.mdc` into `.cursor/rules/`.
- **MCP server:** add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "textspot": {
      "url": "https://app.textspot.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_MCP_TOKEN" }
    }
  }
}
```

## Claude Code

```bash
claude mcp add --transport http textspot https://app.textspot.io/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

Or install this repo as a plugin, which adds the skill and the MCP server together (set `TEXTSPOT_MCP_TOKEN` first):

```bash
claude plugin marketplace add TextSpot/textspot-agent-kit
claude plugin install textspot@textspot
```

## A prompt that works in any builder

> Add text messaging with the TextSpot API. Base URL https://app.textspot.io/api/v1, bearer token from the TEXTSPOT_TOKEN environment variable, server-side only. Before every send, call POST /messages/preview and stop if can_send is false. Then POST /messages with the same body and an Idempotency-Key header built from the record ID. Treat pending_review as success. Do not build opt-in or one-time-passcode features.
