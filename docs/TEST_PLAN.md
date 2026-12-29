# Customer support test plan

The [three use cases](USE_CASES.md) cover supported FAQs, reported problems
and human handoffs. Use fictional messages and a separate database for each
rehearsal. The automated workflow tests create temporary SQLite databases.

## Verified baseline

The following checks cover the application merged into team `dev` at
[`937657e`](https://github.com/Abdulh2022/SWE4206_group1/pull/14).

| Check | Result | Scope |
| --- | --- | --- |
| Offline pytest | 135 passed, 6 skipped | Only the six local Ollama FAQ cases were skipped. |
| Full pytest with Qwen2.5 3B | 141 passed | The same suite with all six live FAQ cases enabled. |
| Dependencies and lint | Passed | `python -m pip check` and `ruff check .` |
| [GitHub Actions](https://github.com/Abdulh2022/SWE4206_group1/actions/runs/52386964979) | Passed | Python 3.11 lint and offline tests on the merge commit. |
| [Demo rehearsal](DEMO_SCRIPT.md) | 5 messages verified through FastAPI | Two FAQ answers, three open tickets, then two open and one in progress after the Billing update. |

The local runs used Python 3.12. Two dependency warnings concern Starlette's
multipart import and the AnyIO BlockingPortal alias. The offline and live
rows overlap. Browser interactions are checked separately from pytest.

## Repeat the tests

Install the [project dependencies](../README.md#setup). Use PowerShell at the
repository root with the environment activated. Before the second run, start
Ollama and confirm `qwen2.5:3b` appears in `ollama list`.

```powershell
python -m pip check
ruff check .
$env:RUN_LIVE_QWEN = "0"
python -m pytest -q -rs
$env:OLLAMA_MODEL = "qwen2.5:3b"
$env:RUN_LIVE_QWEN = "1"
python -m pytest -q
Remove-Item Env:RUN_LIVE_QWEN
```

## Acceptance checks

| ID | Exercise | Pass condition |
| --- | --- | --- |
| T01 · UC-01 | Ask each of the six known FAQ questions. | Reply matches the entire approved answer, with no stored ticket. |
| T02 · UC-02 | Report a duplicate charge and a server failure. | Each handoff has a distinct ID. The stored category and department match the chat response. |
| T03 · UC-03 | Ask for a person, then ask about corporate pricing. | General Support receives a request and an enquiry respectively. |
| T04 · UC-03 | Create a manual ticket, list newest first, filter, update and reopen in a fresh process. | The same ID moves from open to in progress to resolved and retains its final status. |
| T05 | Simulate an unavailable model on a supported FAQ. | The API escalates and saves exactly one ticket. |
| T06 | Send whitespace, empty text and messages of 1, 2,000 and 2,001 characters to both POST routes. | Trimmed lengths from 1 through 2,000 succeed. Invalid requests return 422 without a write. |
| T07 | Try an unknown ID, an invalid status and unavailable storage. | Responses are 404, 422 and 503 respectively. Storage failure returns no ticket ID. |
| T08 | Check classification, retrieval and routing. | Lowercase categories and departments match the API. Weak or missing knowledge triggers a handoff. |
| T09 | Compare chat and dashboard IDs, repeat a manual handoff, then interrupt and restart FastAPI. | The same confirmed submission keeps its ID. An unavailable queue displays an error. Confirmed updates survive restart. |

Follow the [browser walkthrough](FAQ_AND_TICKET_TESTS.md#check-the-customer-chat)
for T09. Compare the [open](evidence/phase4-open.png) and
[resolved](evidence/phase4-resolved.png) views of the same ticket. The
[defect log](BUG_LOG.md) records the original failures and regression checks.

## Independent evaluation still pending

Prepare 20 previously unseen messages, five per intent. Record the expected
intent, department and escalation decision before testing. Report the three
match counts separately out of 20. For model calls, also check whether the
reply preserved every policy condition. Keep these results separate from
the six known FAQs and the scripted demo.
