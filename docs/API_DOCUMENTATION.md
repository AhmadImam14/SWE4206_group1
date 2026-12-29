# Ticket API reference

[FastAPI](../backend/main.py) validates each request against the
[ticket schemas](../backend/schemas.py). Chat calls the [agent](AI_PIPELINE.md).
Only the API writes to [SQLite](../backend/storage.py).

## Local setup

Follow the [setup instructions](../README.md#setup). Start Ollama with
`qwen2.5:3b` available for live FAQ answers. From the project root in an
activated PowerShell environment, start the API with a fresh database.
Use fictional data because these endpoints have no login.

```powershell
$env:TICKETS_DB = Join-Path $env:TEMP ("support-" + [guid]::NewGuid() + ".db")
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open [Swagger UI](http://127.0.0.1:8000/docs). Keep the same database path
to test persistence. The default path is `data/tickets.db` under the project root.
Send JSON bodies with `Content-Type: application/json`.

| Method and path | Input | Success |
| --- | --- | --- |
| `GET /health` | None | 200, `{"status":"ok"}`. Checks the API process only. |
| `POST /chat` | Required `message` | 200, reply and nullable `ticket_id` |
| `POST /tickets` | Required `message`, optional `category` and `department` | 201, new open ticket with `id` |
| `GET /tickets` | Optional `?status=open`, `in_progress` or `resolved` | 200, newest ID first, empty array if none match |
| `GET /tickets/{ticket_id}` | Integer ID | 200, one ticket |
| `PATCH /tickets/{ticket_id}` | Integer ID and required `status` | 200, updated ticket |

## Chat and automatic handoff

Send `{"message":"What are your opening hours?"}` to `POST /chat`.
The successful FAQ path leaves the database unchanged.

```json
{
  "reply": "We open at 8 AM WAT on weekdays.",
  "category": "enquiry",
  "department": "General Support",
  "escalate": false,
  "ticket_id": null
}
```

Send `{"message":"You charged me twice"}` to the same endpoint.
A successful escalation already includes the saved ID. Do not submit a
second ticket. All IDs and timestamps below are illustrative.

```json
{
  "reply": "This needs a member of our Billing team.",
  "category": "complaint",
  "department": "Billing",
  "escalate": true,
  "ticket_id": 1
}
```

## Manual handoff and staff actions

For an independent handoff, send this body to `POST /tickets`.

```json
{"message":"Please review my account","category":"request","department":"General Support"}
```

The response is a complete ticket. Read `id` here and `ticket_id` from chat.

```json
{
  "id": 2,
  "message": "Please review my account",
  "category": "request",
  "department": "General Support",
  "status": "open",
  "created_at": "2026-12-28T12:00:00+00:00"
}
```

1. Find the record in `GET /tickets?status=open`. Use its ID, independent of row order.
2. Send `{"status":"in_progress"}` to `PATCH /tickets/2`, substituting the real ID.
3. Send `{"status":"resolved"}` to the same path. Verify the returned ID and status.
4. Check `GET /tickets/2` and `GET /tickets?status=resolved`. The ID should
   disappear from the open filter. The API accepts any valid status in any order.

## Validation and errors

- Both POST endpoints strip leading and trailing whitespace before checking
  that `message` contains 1–2,000 characters. Whitespace alone fails validation.
- For manual tickets, `category` defaults to `enquiry`. Other valid categories
  are `complaint`, `report` and `request`. Gradio's manual button sends `request`.
- `department` defaults to `General Support`. Other valid departments are
  `Billing`, `Technical Support` and `Complaints`.
- A ticket ID must be an integer from 1 through 9,223,372,036,854,775,807.

| HTTP status | When it happens | How to respond |
| --- | --- | --- |
| 404 | GET or PATCH cannot find a valid ID. The response is `{"detail":"Ticket not found"}`. | Refresh the list and check the ID. |
| 422 | A field, filter or ID fails validation. | Inspect FastAPI's `detail` list and correct the input. |
| 503 | SQLite cannot complete an operation. The response is `{"detail":"Ticket storage is unavailable. Please try again later."}`. | Restore storage. Verify the queue before resubmitting an unconfirmed write. |

An unavailable model triggers a staff handoff when storage works. A timeout
after submission can leave the outcome unknown. Each successful independent
POST can create a new record. Check the queue before retrying.
