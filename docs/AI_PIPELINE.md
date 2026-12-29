# How the agent decides when to answer

“How do I cancel?” and “Please cancel my subscription” both match the
same cancellation FAQ. The first asks for instructions. The second asks
staff to act on an account. Only the first can reach Qwen.

The [FastAPI adapter](../backend/agent_client.py) calls the [pipeline](../agent/pipeline.py)
for each chat message. It combines the [classifier](../agent/classifier.py),
[retriever](../agent/retriever.py), [router](../agent/router.py) and
[Qwen wrapper](../agent/qwen_wrapper.py). See the [architecture](ARCHITECTURE.md)
for the complete path from chat to storage.

## Follow one message

| Message | Intent and score | FAQ and score | Routing decision |
| --- | --- | --- | --- |
| How do I cancel? | enquiry · 0.85 | KB005 · 1.00 | Ask Qwen for cancellation instructions |
| Please cancel my subscription | request · 0.95 | KB005 · 1.00 | Send to General Support |
| You charged me twice | complaint · 0.95 | No match · 0 | Send to Billing |
| My server is not working | report · 0.95 | No match · 0 | Send to Technical Support |
| What methods of payment do you accept? | enquiry · 0.85 | KB002 · 0.75 | Ask Qwen about payment methods |
| Do you offer corporate pricing? | enquiry · 0.85 | No match · 0 | Send to General Support |

### 1. Identify the intent

`classify(message)` returns a `Classification` with `intent` and `confidence`.
The classifier folds case, removes apostrophes and extracts English letters
and digits. The first matching rule wins. Scores are fixed values assigned by
the rules, so a score of 0.95 does not imply 95% accuracy.

| Priority | Rule | Result |
| --- | --- | --- |
| 1 | Complaint, then fault report, then explicit action or human request | Matched intent at 0.95 |
| 2 | The word “request”, except questions starting “how do I request” or “how can I request” | request at 0.90 |
| 3 | Recognised question opening | enquiry at 0.85 |
| 4 | Recognised FAQ phrase such as “opening hours” | enquiry at 0.70 |
| 5 | No match | enquiry at 0.20, below the routing threshold |

### 2. Retrieve one FAQ

`retrieve(message)` searches the six fictional entries in
[company_kb.json](../knowledge_base/company_kb.json). Each entry has a unique
ID, topic, department, keywords and answer. The retriever validates and caches
the file on first successful load. Restart the process after editing it.

- A whole keyword phrase inside the message scores **1.00**.
- If every significant term of a phrase appears in any order, the entry scores
  **0.75**. This rule requires at least two terms after removing filler words.
- No matches, multiple matching entries or an unreadable or invalid file
  produce the same safe result, even if one entry scored higher than another.

```json
{"found": false, "score": 0.0, "entry_id": null, "context": "", "department": "General Support"}
```

On a hit, `context` contains the complete answer. The department on a miss
is a fallback. The router can still recognise a duplicate charge as Billing.

### 3. Decide whether to call the model

The pipeline passes the original message, intent, confidence and retrieval
score to the router. A direct request for a person takes priority. Complaints,
reports and requests go to staff even with a perfect FAQ match.

An enquiry needs **confidence ≥ 0.55** and **retrieval score ≥ 0.60**.
Both cutoffs are inclusive. For an eligible enquiry, the FAQ department
replaces General Support when the message has no more specific destination.

### 4. Check the answer and hand off

`generate_answer(question, context)` asks Qwen to copy the complete answer
or return `NEEDS_HUMAN`. The wrapper compares the output with the FAQ after
trimming outer whitespace. Changing “8 AM WAT” to “8 AM EST” or dropping
“on weekdays” triggers escalation. A correct paraphrase also fails this check.

The pipeline also checks figures, days, negation and word overlap. Blank,
unsupported or uncertain replies and `ModelUnavailable` all lead to staff.
Exact wording still cannot guarantee that the FAQ answers the question.
For example, a question about holiday hours may match normal opening hours.

The pipeline returns `reply`, `category`, `department` and `escalate`.
Only the API can confirm a saved ticket. The model cannot cancel a subscription,
issue a refund or change a ticket.

## Try the decision locally

Run this from the repository root. It needs neither Ollama nor the backend.

```python
from agent.classifier import classify
from agent.retriever import retrieve

for message in ("How do I cancel?", "Please cancel my subscription"):
    intent = classify(message)
    match = retrieve(message)
    print(intent.intent, intent.confidence, match.entry_id, match.score)
```

```text
enquiry 0.85 KB005 1.0
request 0.95 KB005 1.0
```

For live inference, see the [model card](MODEL_CARD.md). For API and browser checks,
see the [ticket rehearsal](FAQ_AND_TICKET_TESTS.md).
