# Customer support use cases

These three scenarios cover the group demo. The [FAQ records](../knowledge_base/company_kb.json)
use fictional policies pending product-owner confirmation. The [test plan](TEST_PLAN.md)
covers both the API and Gradio. See the [demo script](DEMO_SCRIPT.md) for the live walkthrough.

## UC-01 · Answer a supported enquiry

**Customer goal** — Find out when the company opens without waiting for staff.

1. Ask “What are your opening hours?”
2. The agent identifies an enquiry and retrieves KB001. Qwen checks the question against the FAQ.
3. The customer sees “We open at 8 AM WAT on weekdays.”

**Acceptance** — The response contains the complete FAQ, `escalate=false`
and `ticket_id=null`. The queue length stays unchanged. If Qwen is unavailable
or alters the policy, follow UC-03 instead.

## UC-02 · Route a reported problem

**Customer goal** — Get a duplicate charge reviewed by Billing.

1. Send “You charged me twice”.
2. The agent classifies the message as a complaint and selects Billing.
3. FastAPI creates one open ticket and returns its ID. Staff can retrieve the
   original message using that ID.

**Acceptance** — The queue grows by exactly one. The chat response and saved
ticket agree on the ID, `complaint` category and Billing department. The
response makes no promise that a refund was issued. A technical fault such
as “My server is not working” follows the same flow as a `report` for
Technical Support.

## UC-03 · Request and complete a human handoff

**Customer and staff goal** — Preserve a question for staff when the customer
asks for a person or the agent has insufficient information.

1. Send “I want to speak to a person” or ask “Do you offer corporate pricing?”
2. The API records a General Support ticket. The explicit request has category
   `request`. The uncovered question remains an `enquiry`.
3. Staff locate the record by ID, mark it `in_progress`, then mark it `resolved`.
4. Reopen the same database and look up the ID again.

**Acceptance** — One handoff creates one record. The resolved ticket leaves the
open queue, appears under resolved and retains its status after restart.
If saving fails, the customer must see an error without a success confirmation.

**Manual handoff** — After an answered FAQ, leave the composer empty and
select **Talk to a Human**. Chat reuses the last question and its department
in [POST /tickets](API_DOCUMENTATION.md) with category `request`. Selecting
the button again for the same confirmed message in the same session shows
the existing ID. Separate sessions can create separate tickets.
