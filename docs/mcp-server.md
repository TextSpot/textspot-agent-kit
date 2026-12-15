# TextSpot MCP server

Source: https://textspot.io/sms-mcp-server/ (read December 15, 2026). Beta.

The MCP server is for a person texting their contacts from an AI app, with an approval step. To make an app send texts on its own, use the REST API instead (`api-quickstart.md`).

| | |
|---|---|
| Address | `https://app.textspot.io/mcp` |
| Transport | Remote HTTP, hosted by TextSpot |
| Auth | Header `Authorization: Bearer YOUR_MCP_TOKEN` |
| Token | Issued on request to paid plans; separate from an API token |

## Claude Code

```bash
claude mcp add --transport http textspot https://app.textspot.io/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

## Other apps

Add a remote (HTTP) MCP server with the address and header above. This works in Cursor, VS Code and other apps that accept a request header. ChatGPT does not work yet, because its connectors sign in with OAuth.

## Tools (17)

`search_contacts`, `get_contact`, `upsert_contact`, `opt_out_contact`, `list_lists`, `create_list`, `add_contacts_to_list`, `list_custom_fields`, `list_templates`, `preview_message`, `send_message`, `cancel_scheduled_message`, `get_message_report`, `list_messages`, `list_inbound_messages`, `get_conversation`, `get_account`

## Guardrails

- Every send needs a fresh preview and the user's yes; a preview older than 10 minutes must be redone.
- Opted-out and undeliverable contacts are skipped. Contacts can be opted out, never in.
- Every send passes content review.
- A send past the plan's credits needs explicit confirmation.
- Templates and keywords are read-only.
