# TextSpot MCP server

Source: https://app.textspot.io/docs/mcp (read December 17, 2026).

The MCP server is for a person texting their contacts from an AI app, with an approval step. To make an app send texts on its own, use the REST API instead (`api-quickstart.md`).

| | |
|---|---|
| Address | `https://app.textspot.io/mcp` |
| Transport | Streamable HTTP, hosted by TextSpot |
| Auth | Sign in with TextSpot (OAuth 2.1 with dynamic client registration), or the header `Authorization: Bearer YOUR_MCP_TOKEN` |
| Who can connect | Any account, trials included. You must be an owner or admin |

## Sign in with TextSpot (recommended)

Add the server URL to the assistant. It opens a TextSpot page where you approve the connection. There is no token to copy, and you can disconnect at any time in TextSpot under Connect, API & MCP.

**Claude (claude.ai and Claude Desktop):** Settings, Connectors, Add custom connector. Name it TextSpot, enter the URL, click Connect and then Allow.

**Claude Code:**

```bash
claude mcp add --transport http textspot https://app.textspot.io/mcp
```

Then run `/mcp`, select textspot and choose Authenticate.

**Cursor**, in `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "textspot": { "url": "https://app.textspot.io/mcp" }
  }
}
```

Click "Needs login" next to the server.

**Other assistants:** any client that supports MCP authorization can connect with only the URL. Discovery is at `https://app.textspot.io/.well-known/oauth-protected-resource/mcp`.

A connection made this way can use every tool, with your role. It stops working if you are no longer an owner or admin.

## MCP token

For assistants without OAuth support, and for scripts. In TextSpot open Connect, API & MCP, click Create token, choose MCP server and pick scopes (Full access or Read only). The token is shown once. MCP tokens work only on `/mcp`; REST API tokens work only on `/api/v1`.

```bash
claude mcp add --transport http textspot https://app.textspot.io/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

## Tools (19)

| Tools | Scope |
|---|---|
| `get_account` | `account:read` |
| `search_contacts`, `get_contact`, `list_custom_fields` | `contacts:read` |
| `upsert_contact`, `opt_out_contact` | `contacts:write` |
| `create_custom_field`, `update_custom_field` | `custom_fields:write` |
| `list_lists` | `lists:read` |
| `create_list`, `add_contacts_to_list` | `lists:write` |
| `get_conversation`, `list_inbound_messages`, `list_messages`, `get_message_report`, `list_templates`, `preview_message` | `messages:read` |
| `send_message`, `cancel_scheduled_message` | `messages:send` |

## Guardrails

- `send_message` only works with a `preview_token` from `preview_message`. The token can be used once, expires after 10 minutes, and matches only the exact recipients, text, media, send time and overage choice that were previewed.
- The assistant must show the preview and get the user's yes before sending.
- One MCP send reaches at most 500 contacts. Larger sends go through the app or the REST API.
- Opted-out and undeliverable contacts are skipped. Contacts can be opted out, never in.
- Every send passes content review, and trial limits, credits and overage rules apply as they do in the app.
- Templates and keywords are read-only.

## Errors

| Error | Meaning |
|---|---|
| `401` | Missing, wrong, expired or revoked token or connection |
| `403 invalid_token_type` | A REST API token was used. Create an MCP server token |
| `403 forbidden_role` | The user is no longer an owner or admin |
| `403 account_inactive` | No active subscription or trial |
| `403 api_access_disabled` | TextSpot turned off API access for the account |
| `preview_token_invalid`, `preview_mismatch` | Preview again with the final recipients and text |
