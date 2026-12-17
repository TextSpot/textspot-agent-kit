# Publishing checklist (maintainers)

Not for end users. Delete or keep private as you prefer.

## Before making the repo public

- [ ] Optional: replace `.claude-plugin/icon.png` with a sharper logo. It is the site icon (512 px), which was upscaled from a 169 px original.
- [ ] Fill the gaps listed under "Unverified" below from the API reference.
- [ ] Run `claude plugin validate --strict .`.

## Channels, in order

1. **Official MCP Registry** (self-serve, no review). `server.json` uses the name `io.textspot/sms`, so you prove control of textspot.io:
   - `mcp-publisher login dns --domain textspot.io` and add the apex TXT record it prints (`v=MCPv1; k=ed25519; p=<public key>`), or
   - serve the same string at `https://textspot.io/.well-known/mcp-registry-auth` (200, no redirect) and use `login http`.
   - Then `mcp-publisher publish`. OAuth shipped December 17, 2026, so `server.json` has no `headers` block (version 0.2.0).
2. **Context7**: submit the public repo at https://context7.com/add-library, then claim it.
3. **Your own Claude Code marketplace**: works the moment the repo is public; nothing to submit.
4. **cursor.directory**: https://cursor.directory/plugins/new, paste the repo URL.
5. **Smithery / Glama**: self-serve listings for the remote server.
6. **Now that OAuth is live**: Claude connectors directory and plugin bundle (https://claude.ai/directory/manage), the ChatGPT directory, then builder catalogs (Lovable partners, Replit partnerships, Vercel Marketplace).

## Unverified

Checked against the reference at app.textspot.io/docs/api on December 15, 2026, and now in the docs:

- [x] Request shape for sending to raw phone numbers (`to.phone_numbers`), scheduling (`send_at`) and MMS media (`media_url`).
- [x] Contact and list endpoint paths and fields.
- [x] The event ID header (`TextSpot-Event-Id`) and the signature format (`TextSpot-Signature: sha256=<hex>`).
- [x] The MCP endpoint speaks Streamable HTTP (an `initialize` POST returned a JSON-RPC result, protocol `2025-06-18`).

Still open:

- The fields inside each webhook event's `data` object. The reference documents only the envelope.
- Builder UI steps in `guides/ai-builders.md` come from vendor docs via search summaries, not hands-on tests.
