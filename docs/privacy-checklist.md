# S Bank Dispute Agent: Privacy Checklist (v1)

S Bank is a fictional bank. All data in this project is synthetic. The checklist follows Canadian privacy principles (PIPEDA) as if the system were going live.

## Data we use and why

| Data | Why we need it | Sent to the LLM? |
|---|---|---|
| Customer ID, tier, account age | Context for the decision | Yes |
| Customer name | Letters to the customer | No |
| Card last 4 digits | Identify the card | Yes |
| Full card number | Never needed | Never stored here |
| Transaction amount, date, merchant | Core of the dispute | Yes |
| Customer's dispute text | Their side of the story | Yes, after masking |
| Address, date of birth, phone | Not needed for disputes | No |
| Past disputes count and outcomes | Spot repeat disputes | Yes, counts only |

## Checklist

### Collect only what's needed
- [ ] Every field above has a written reason
- [ ] Tools return only listed fields, nothing extra
- [ ] Free text is masked for card numbers, emails and phone numbers before the LLM sees it

### Limit who sees it
- [ ] Analysts see only cases in their queue
- [ ] Compliance sees audit logs, not raw customer text by default
- [ ] No one can open a case on their own account

### LLM provider
- [ ] Provider doesn't train on our data (checked in their terms)
- [ ] Data stays in an approved region
- [ ] Prompts and outputs are logged on our side, with the same masking

### Keep and delete
- [ ] Closed cases kept for 7 years (typical bank record rule), then deleted
- [ ] Audit log kept as long as the case
- [ ] Test and demo data is synthetic only

### Customer rights
- [ ] Customer can ask what data was used in their case
- [ ] Every decision has plain-language reasons a customer can read
- [ ] A person made the final decision, and that's on record

### Breach readiness
- [ ] Alert if output guardrails catch a data leak
- [ ] Contact and steps for reporting a breach written in the runbook

## Open questions for Dana and compliance
1. Exact retention period S Bank uses for dispute records
2. Which LLM regions are approved
3. Whether the customer is told an AI helped prepare the recommendation
