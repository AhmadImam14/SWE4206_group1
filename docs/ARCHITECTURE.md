# Customer support system architecture

Gradio provides two tabs in one application. FastAPI receives requests from
both tabs and owns ticket storage. The agent decides whether a customer
question can be answered from a single FAQ. Ollama runs Qwen2.5-3B-Instruct
locally for eligible enquiries.

```mermaid
flowchart TD
    Chat[Customer Support] --> Client[Shared Gradio HTTP client]
    Staff[Staff Dashboard] --> Client
    Client --> API[FastAPI]
    API -->|Chat message| Adapter[Agent adapter]
    Adapter --> Pipeline[Message pipeline]
    Pipeline --> Classifier[Intent classifier]
    Pipeline --> Retriever[FAQ retriever]
    Retriever --> KB[(Company FAQ JSON)]
    Pipeline --> Router[Routing rules]
    Pipeline -->|Eligible enquiry| Wrapper[Qwen wrapper]
    Wrapper -->|Local HTTP| Model[Ollama running Qwen2.5 3B]
    Pipeline -->|Reply and escalation decision| API
    API -->|Ticket operations| Store[(SQLite)]
```

## From customer question to staff queue

1. [Customer Support](../app/chat.py) sends the latest message through the
   [HTTP client](../app/api_client.py) to `POST /chat`. FastAPI trims and
   validates the text.
2. The [adapter](../backend/agent_client.py) calls the [pipeline](../agent/pipeline.py).
   The [decision rules](AI_PIPELINE.md) combine intent, FAQ relevance and
   explicit requests for staff. An accepted FAQ answer returns with a null
   `ticket_id`. No record is written.
3. If the message needs staff, [FastAPI](../backend/main.py) saves one open
   ticket with the message, category, department and UTC timestamp. Chat
   displays the returned ID. For example, “You charged me twice” goes to
   Billing without calling Qwen.
4. The [Staff Dashboard](../app/dashboard.py) filters the queue, loads
   details by database ID and saves status changes with PATCH. Staff can move
   a ticket from Open to In progress to Resolved. After a confirmed save,
   the dashboard reloads the active filter.

**Talk to a Human** uses `POST /tickets` for an independent request or a
follow-up to an answered FAQ. For the latest message with a confirmed ticket,
the same session displays the existing ID. Independent submissions from
separate sessions may create duplicates.

## Runtime and data boundaries

| Resource | Configuration | What persists |
| --- | --- | --- |
| Gradio | `python -m app.gradio_app` | Conversation history and the latest handoff belong to the session. New Session clears chat state. |
| API | `API_BASE_URL` defaults to `http://127.0.0.1:8000` | Each chat request contains one message. The ticket holds that message and metadata. |
| FAQ | [company_kb.json](../knowledge_base/company_kb.json) | Six fictional policies are cached in memory. Restart FastAPI after edits. |
| Ollama | `OLLAMA_MODEL` defaults to `qwen2.5:3b` | Ollama manages model weights outside Git. Each call includes the current question and one candidate answer. |
| SQLite | `TICKETS_DB` defaults to `data/tickets.db` | Tickets survive restarts when the same file is used. Missing parent directories are created on demand. |

## Failure handling

If the model is unavailable, the pipeline requests staff help. If SQLite
fails, the API returns HTTP 503. If a response is lost, check the queue before
resending. The dashboard distinguishes an empty queue from a failed load.
Keep both services on localhost and use fictional messages because anyone
with access can read and update tickets.

See the [API reference](API_DOCUMENTATION.md), [model setup](MODEL_CARD.md)
and [browser checks](FAQ_AND_TICKET_TESTS.md).
