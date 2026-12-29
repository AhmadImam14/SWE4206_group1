# Ticket and agent defect log

All five findings below have been fixed and retested in the code merged by
[PR #14](https://github.com/Abdulh2022/SWE4206_group1/pull/14) at `937657e`.
These IDs identify local findings. GitHub issue numbers and sign-offs are separate.

| ID | Impact | Severity | Status | Fix |
| --- | --- | --- | --- | --- |
| API-01 | Supported FAQs created unnecessary tickets | High | Verified | [290a99d](https://github.com/Abdulh2022/SWE4206_group1/commit/290a99d) |
| API-02 | Whitespace-only messages entered the queue | Medium | Verified | `290a99d` |
| API-03 | Storage failures returned HTTP 500 | High | Verified | `290a99d` |
| API-04 | Unknown departments were accepted | Medium | Verified | `290a99d` |
| QA-01 | Six tests disagreed with the API contract | Medium | Verified | [38c62cf](https://github.com/Abdulh2022/SWE4206_group1/commit/38c62cf) |

## Reproduce the regression checks

Use the environment in the [test plan](TEST_PLAN.md). From the repository
root, run the following to exercise the [ticket workflow](../tests/test_ticket_workflow.py),
[classifier](../tests/test_classifier.py) and [router](../tests/test_router.py).
The live cases require Ollama with `qwen2.5:3b`.

```powershell
$env:RUN_LIVE_QWEN = "1"
python -m pytest -q tests/test_ticket_workflow.py tests/test_classifier.py tests/test_router.py
Remove-Item Env:RUN_LIVE_QWEN
```

## Original behavior and retest evidence

The original backend observations apply to [PR #6](https://github.com/Abdulh2022/SWE4206_group1/pull/6)
at `94b55d5`. Each workflow test now uses its own SQLite database and the
application's actual agent adapter.

### API-01 · Unnecessary handoff

Asking “What are your opening hours?” previously saved a General Support ticket
because the adapter always escalated. The adapter now delegates to the pipeline.
`test_live_faq` verified all six approved answers, each with a null ticket ID
and an empty queue. `test_ticket_lifecycle` verified that a duplicate charge
still creates a Billing ticket.

### API-02 · Whitespace-only messages

Sending three spaces to either POST route previously created a record.
Both request schemas now strip surrounding whitespace before checking length.
`test_trim_before_length_validation` verified HTTP 422 for blank input and
2,001 characters, with no writes. Padded messages of 1 and 2,000 characters
were accepted and stored trimmed.

### API-03 · Storage failure

A database path under a missing directory previously produced HTTP 500.
`test_missing_directory_created` verified automatic directory creation.
`test_failed_write_does_not_confirm_ticket` used a directory as the database
file to force an error. Both automatic and manual handoffs returned HTTP 503
with no confirmation ID. A subsequent write succeeded after restoring storage.

### API-04 · Invalid department

A manual ticket with department `Unknown` previously returned HTTP 201.
`test_department_contract` verified HTTP 422 for unknown and blank departments,
acceptance of all four supported values and the default `General Support`
when the field is omitted.

### QA-01 · Inconsistent intent and department labels

Six checks from [PR #9](https://github.com/Abdulh2022/SWE4206_group1/pull/9)
at `294f684` expected title-case intents or the department `General`.
The updated tests use lowercase categories and `General Support`. They compare
both sets of labels against the API schema and verify the reason for each
handoff. All 17 classifier and router checks passed.
