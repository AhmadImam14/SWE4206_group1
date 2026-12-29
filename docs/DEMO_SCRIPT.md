# Five-minute demo of the Qwen support agent

Show how a customer gets an FAQ answer, how a complaint reaches the right
department and what happens when the knowledge base has no answer.

## Start the demo

Follow the [setup instructions](../README.md#setup) first. Use the repository
root and activate the same Python environment in both terminals. Keep the
demo local and use fictional data. The chat and staff tabs have no login.

1. Start Ollama. Run `ollama list` and check for `qwen2.5:3b`,
   the local tag for **Qwen2.5-3B-Instruct**. See the [model card](MODEL_CARD.md)
   if you need to import the model.
2. In the first PowerShell terminal, start FastAPI with a fresh demo database.
   Keep this terminal's database path if you restart the API.

   ```powershell
   $env:OLLAMA_MODEL = "qwen2.5:3b"
   $env:TICKETS_DB = Join-Path $env:TEMP ("support-demo-" + [guid]::NewGuid() + ".db")
   python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
   ```

3. In the second terminal, run `python -m app.gradio_app`. Open the local URL
   Gradio prints. The default API address is `http://127.0.0.1:8000`.
4. Check that **Staff Dashboard** shows no open tickets. Switch to
   **Customer Support** and send each message once.

## Live demo sequence

| Step | Message to type | What to show |
| --- | --- | --- |
| 1. Refund policy | `What is your refund policy?` | Qwen returns the approved 14-day refund policy. No ticket is created. |
| 2. Shipping | `How long does standard shipping take?` | The answer says 3 to 5 business days. The queue remains empty. |
| 3. Billing complaint | `I was charged twice for my order and I want this fixed immediately.` | Chat confirms a Billing ticket. Point out the ID. Staff must review the charge. |
| 4. Technical report | `The checkout page crashes whenever I apply a promo code.` | A second ticket reaches Technical Support with category `report`. |
| 5. Uncovered enquiry | `Do you offer corporate bulk pricing for government agencies?` | No FAQ covers this question. General Support receives the third ticket. |

Switch to **Staff Dashboard**. Show the three open tickets and match the
Billing ID with the chat confirmation. Select its row, show the submitted
message, choose **In progress** and click **Save status**. Two open tickets
remain. Filter by **In progress** to find the Billing ticket again.

## What to explain

- The API saves the submitted message and ticket metadata. Earlier chat turns
  stay in the Gradio session.
- Complaints, reports and requests always go to staff. If Ollama is unavailable
  or an answer differs from the approved FAQ, the agent also requests a handoff.
- English keyword rules can miss unfamiliar phrasing. The [test plan](TEST_PLAN.md)
  separates these rehearsed examples from an independent evaluation.
