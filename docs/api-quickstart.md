# TextSpot SMS API quickstart

Source: https://textspot.io/sms-api/ (read December 15, 2026). The API is a version 1 beta, so fields can change.

## Access

| | |
|---|---|
| Base URL | `https://app.textspot.io/api/v1` |
| Auth | `Authorization: Bearer <token>` |
| Format | JSON over HTTPS |
| Coverage | U.S. and Canada |
| Who can get a token | Accounts on a paid plan, on request during the beta |
| Cost | No API fee. Texts use plan credits: 1 per segment per recipient, 3 per MMS recipient, 0 for replies |
| Rate limits | 120 requests a minute per account, 30 sends a minute; `429` with `Retry-After` beyond that |
| Full reference | https://app.textspot.io/docs/api (requires login) |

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

## What the API covers

- **Contacts:** create or update by phone number, edit, delete, search, filter, opt out.
- **Lists:** create, rename, delete, add and remove members, list members.
- **Sends:** preview, send to contacts, phone numbers or a list, schedule, MMS image, cancel a scheduled send.
- **Results:** list sends, per-recipient delivery, inbound messages, full conversation with a contact.
- **Reference data (read-only):** custom fields, keywords, templates.
- **Webhooks:** create, update, delete, rotate the signing secret, send a test event.
- **Account:** sending status, credit usage, token permissions.

## Beta limits

- No self-serve tokens or OAuth yet.
- No sandbox; preview is the safe test.
- Not for one-time passcodes.
- Templates, keywords and custom fields are read-only.
