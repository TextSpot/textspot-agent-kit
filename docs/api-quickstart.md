# TextSpot SMS API quickstart

Source: https://app.textspot.io/docs/api (read December 17, 2026). The API is version 1.

## Access

| | |
|---|---|
| Base URL | `https://app.textspot.io/api/v1` |
| Auth | `Authorization: Bearer <token>` |
| Format | JSON over HTTPS |
| Coverage | U.S. and Canada |
| Who can get a token | Every account, trials included. An owner or admin creates it in the app under Connect, API & MCP: choose REST API, pick scopes, copy the token. It is shown once |
| Cost | No API fee. Texts use plan credits: 1 per segment per recipient, 3 per MMS recipient, 0 for replies |
| Rate limits | 120 requests a minute per account, 30 sends a minute; `429` with `Retry-After` beyond that |
| Full reference | https://app.textspot.io/docs/api |

## Preview

`POST /messages/preview` sends nothing.

```json
{
  "to": { "contact_ids": ["c_YOUR_CONTACT_ID"] },
  "body": "Hi {firstName}, this is TextSpot. Your appointment is tomorrow at 9:30am. Reply C to confirm or R to reschedule."
}
```

Response (from TextSpot's own account, December 9, 2026):

```json
{
  "data": {
    "can_send": true,
    "errors": [],
    "warnings": [],
    "recipients": {
      "total": 1,
      "sendable": 1,
      "excluded_opted_out": 0,
      "excluded_undeliverable": 0,
      "new_contacts": 0
    },
    "message": {
      "encoding": "GSM-7",
      "segments": 1,
      "has_media": false,
      "sample": "Hi Lance, this is TextSpot. Your appointment is tomorrow at 9:30am. Reply C to confirm or R to reschedule."
    },
    "credits": { "estimated": 1, "available": 50000, "plan_limit": 25000 },
    "send_at": "2026-12-09T15:51:16+00:00"
  }
}
```

## Send

`POST /messages` with the same body and an `Idempotency-Key` header. Use `"to": { "list_id": "g_..." }` for a whole list. New sends usually start as `pending_review`.

### Node (fetch)

```js
const BASE = "https://app.textspot.io/api/v1";

async function textspot(path, body, idempotencyKey) {
  const res = await fetch(BASE + path, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.TEXTSPOT_TOKEN}`,
      "Content-Type": "application/json",
      ...(idempotencyKey ? { "Idempotency-Key": idempotencyKey } : {}),
    },
    body: JSON.stringify(body),
  });
  if (res.status === 429) {
    throw new Error(`Rate limited; retry after ${res.headers.get("Retry-After")}s`);
  }
  const json = await res.json();
  if (!res.ok) throw new Error(`TextSpot ${res.status}: ${JSON.stringify(json)}`);
  return json.data;
}

export async function sendReminder(contactId, appointmentId, body) {
  const message = { to: { contact_ids: [contactId] }, body };
  const preview = await textspot("/messages/preview", message);
  if (!preview.can_send) throw new Error(JSON.stringify(preview.errors));
  return textspot("/messages", message, `appt-${appointmentId}-reminder`);
}
```

### Other send options

The send body takes these fields (preview takes the same ones):

| Field | What it does |
|---|---|
| `to` | Exactly one of `contact_ids`, `phone_numbers` or `list_id`. Up to 1,000 ids or numbers per request. |
| `to.phone_numbers` | Raw numbers in any U.S. or Canadian format. Numbers that are not contacts yet are added as contacts. |
| `body` | The text, up to 1,600 characters. Merge tags such as `{firstName}` are allowed. |
| `media_url` | An https URL of a picture to send by MMS. |
| `send_at` | An ISO 8601 time, with any offset, to schedule the send. Leave it out to send now. |
| `allow_overage` | `true` to confirm a send that goes past the plan's credits. Without it the send is refused with `overage_confirmation_required`. |

```json
{
  "to": { "phone_numbers": ["+16165550123"] },
  "body": "Your order is ready for pickup.",
  "media_url": "https://example.com/receipt.png",
  "send_at": "2026-12-20T09:00:00-05:00"
}
```

- `POST /contacts/{id}/messages` is a shortcut for one contact. It takes `body`, `media_url`, `send_at` and `allow_overage`.
- A send's `status` is one of `pending_review`, `held_for_review`, `scheduled`, `sending`, `sent`, `rejected` or `cancelled`. The two review statuses are normal for a new send.
- `GET /messages/{id}` returns delivery `stats`. `GET /messages/{id}/recipients` returns each text's delivery status.
- `DELETE /messages/{id}` cancels a send that has not started.
- A send that cannot go out is refused with `422` and the first blocking `code`.

## Contacts and lists

Source for this section and the next: the API reference at https://app.textspot.io/docs/api (read December 15, 2026).

| Call | Notes |
|---|---|
| `POST /contacts` | Creates or updates by `phone_number` (required). Optional `first_name`, `last_name`, `custom_fields` keyed by custom field id (`cf_...`), and `list_ids` (up to 50; adds to lists, never removes). Returns `201` when created, `200` when the number already existed. |
| `GET /contacts` | Newest first. Filters: `phone_number` (exact), `list_id`, `q` (name or phone search), `opted_out`, `updated_since` (ISO 8601). |
| `GET /contacts/{id}` | One contact. |
| `PATCH /contacts/{id}` | Partial update of `phone_number`, `first_name`, `last_name`, `custom_fields`. |
| `DELETE /contacts/{id}` | Deletes the contact. |
| `POST /contacts/{id}/opt-out` | Opts the contact out. There is no opt-in call. |
| `GET /contacts/{id}/messages` | The conversation with a contact. |
| `GET /lists`, `POST /lists` | List (search by name with `q`) or create with `name` and optional `description`. |
| `GET`, `PATCH`, `DELETE /lists/{id}` | Read, rename or delete a list. Deleting keeps the contacts. A list used by a keyword returns `409 list_has_keywords`. |
| `GET /lists/{id}/contacts` | The list's members. |
| `POST /lists/{id}/contacts` | Add up to 1,000 members with `contact_ids`, or with `contacts` (each needs `phone_number`; created or updated first). Returns `added`, `already_in_list` and `created` counts. |
| `DELETE /lists/{id}/contacts/{contact}` | Removes the member; the contact is kept. |

A contact comes back as `id`, `phone_number`, `first_name`, `last_name`, `opted_out`, `undeliverable`, `custom_fields`, `list_ids`, `created_at`, `updated_at`. A list comes back as `id`, `name`, `description`, `contact_count`, `created_at`, `updated_at`.

## Conventions

- **Ids** are opaque strings with a type prefix: contacts `c_`, lists `g_`, sends `d_`, texts `m_`, custom fields `cf_`, webhooks `wh_`.
- **Times** are ISO 8601. Responses are in UTC.
- **Pagination:** list endpoints return `{ "data": [...], "next_cursor": "..." }`. Pass `cursor=<next_cursor>` for the next page and stop when `next_cursor` is `null`. `limit` is 1 to 100, default 25.
- **Errors** look like `{ "error": { "code": "...", "message": "...", "details": {} } }`. Match on `code`. Validation errors use `validation_failed`, with field messages in `details`.
- **Scopes:** a token only has the scopes picked when it was created (`account:read`, `contacts:read`, `contacts:write`, `custom_fields:write`, `lists:read`, `lists:write`, `messages:read`, `messages:send`, `webhooks:manage`). A call outside them returns `403 forbidden_scope`. `GET /me` lists the token's scopes.

## What the API covers

- **Contacts:** create or update by phone number, edit, delete, search, filter, opt out.
- **Lists:** create, rename, delete, add and remove members, list members.
- **Sends:** preview, send to contacts, phone numbers or a list, schedule, MMS image, cancel a scheduled send.
- **Results:** list sends, per-recipient delivery, inbound messages, full conversation with a contact.
- **Custom fields:** list, create, rename, delete (`POST`, `PATCH`, `DELETE /custom-fields`).
- **Reference data (read-only):** keywords, templates.
- **Webhooks:** create, update, delete, rotate the signing secret, send a test event.
- **Account:** sending status, credit usage, token permissions.

## Limits

- REST API tokens work only on `/api/v1`. MCP tokens work only on `/mcp`. OAuth sign-in is for the MCP server, not the REST API.
- To change a token's scopes, create a new token and revoke the old one.
- No sandbox; preview is the safe test.
- Not for one-time passcodes.
- Templates and keywords are read-only.
