# S Bank Dispute Agent: Data Model (v1)

## Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ CARD : holds
    CARD ||--o{ TRANSACTION : makes
    MERCHANT ||--o{ TRANSACTION : receives
    CUSTOMER ||--o{ DISPUTE_CASE : files
    TRANSACTION ||--o{ DISPUTE_CASE : "is disputed in"
    DISPUTE_CASE ||--o{ EVIDENCE : collects
    DISPUTE_CASE ||--o{ RECOMMENDATION : gets
    RECOMMENDATION ||--o| JUDGE_REVIEW : "may get"
    DISPUTE_CASE ||--o| DECISION : "ends with"
    DISPUTE_CASE ||--o{ AUDIT_EVENT : logs
```

## Records

| Record | Key fields | Notes |
|---|---|---|
| Customer | customer_id, name, tier, account_opened_at | Read-only to the agent |
| Card | card_id, customer_id, last4, status | Full card number is never stored here, only last 4 |
| Transaction | txn_id, card_id, merchant_id, amount, currency, posted_at, channel | channel = in-store, online, recurring |
| Merchant | merchant_id, name, category_code, country, dispute_rate | dispute_rate helps spot risky merchants |
| DisputeCase | case_id, customer_id, txn_id, reason_code, customer_text, status, filed_at, due_at | due_at comes from the filing deadline check |
| Evidence | evidence_id, case_id, source, summary, fetched_at | source = which MCP tool produced it |
| Recommendation | rec_id, case_id, outcome, refund_amount, confidence, reasons, model_version | outcome = refund, partial refund, deny, need more info |
| JudgeReview | review_id, rec_id, score, verdict, notes | Only for risky or low-confidence cases |
| Decision | decision_id, case_id, analyst_id, final_outcome, overrode_agent, decided_at | Made by a person on Dana's team |
| AuditEvent | event_id, case_id, step, actor, payload_hash, created_at | Append-only, never edited |

## Reason codes
- `FRAUD_NOT_ME`: customer says they didn't make it
- `NOT_RECEIVED`: paid but goods or service never came
- `DUPLICATE`: charged twice
- `WRONG_AMOUNT`: charged more than agreed
- `CANCELLED_RECURRING`: charged after cancelling

## Case status
`NEW` → `INVESTIGATING` → `RECOMMENDED` → `IN_REVIEW` → `DECIDED` → `CLOSED`

## Rules baked into the model
- `customer_text` is stored after masking, so no card numbers reach the LLM.
- `overrode_agent` lets us measure how often people disagree with the agent.
- Every change to a case writes an AuditEvent first.
