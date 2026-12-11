# S Bank Dispute Agent: API (v1)

REST over HTTPS, JSON in and out. Every call needs a staff or service token. Every call writes an AuditEvent.

## Endpoints

| Method | Path | Who calls it | What it does |
|---|---|---|---|
| POST | `/disputes` | Customer app, analyst | Files a dispute, returns `case_id` |
| GET | `/disputes/{case_id}` | Analyst | Case details, status, evidence |
| POST | `/disputes/{case_id}/investigate` | System (queue) | Starts the agent on the case |
| GET | `/disputes/{case_id}/recommendation` | Analyst | Agent's outcome, reasons, confidence, judge score |
| POST | `/disputes/{case_id}/decision` | Analyst | Approve, change or reject the recommendation |
| GET | `/disputes?status=IN_REVIEW` | Analyst | Review queue, oldest due date first |
| GET | `/disputes/{case_id}/audit` | Compliance | Full audit trail for one case |

## Example: file a dispute

```json
POST /disputes
{
  "customer_id": "C-10293",
  "txn_id": "T-884120",
  "reason_code": "NOT_RECEIVED",
  "customer_text": "I paid for headphones on Nov 20 and they never arrived."
}
```

Response:

```json
{
  "case_id": "D-2026-000431",
  "status": "NEW",
  "due_at": "2027-01-10T23:59:00Z"
}
```

## Example: analyst decision

```json
POST /disputes/D-2026-000431/decision
{
  "final_outcome": "REFUND",
  "refund_amount": 129.99,
  "note": "Merchant has no tracking number."
}
```

## Errors

| Code | When |
|---|---|
| 400 | Missing field or unknown reason code |
| 403 | Caller not allowed to do this |
| 409 | Case not in the right status for this action |
| 422 | Filing deadline already passed |
