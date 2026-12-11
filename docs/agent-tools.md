# S Bank Dispute Agent: Agent Tools (MCP, v1)

All tools are read-only. Each returns only the fields a case needs, with card numbers masked to the last 4 digits. Every call is logged with the case ID.

| Tool | Input | Returns | Used for |
|---|---|---|---|
| `get_transaction` | txn_id | amount, merchant, date, channel, card last4 | The disputed charge |
| `list_recent_transactions` | card_id, days (max 90) | Short list of charges | Duplicates, patterns, "was this card used normally?" |
| `get_customer_profile` | customer_id | tier, account age, past disputes count | Spotting repeat or first-time disputers |
| `get_merchant_profile` | merchant_id | category, country, dispute rate | Risky merchants |
| `get_card_status` | card_id | active, lost, stolen, frozen | Fraud claims |
| `get_dispute_history` | customer_id | Past cases and outcomes | Context, not a reason to deny |
| `get_policy` | reason_code | Bank rules and refund limits for that reason | Grounding the recommendation |

## What the agent can't do
- No tool writes, refunds, freezes or contacts anyone.
- No tool returns a full card number, address or date of birth.
- No free-form database queries.

## Tool call limits
- Max 10 tool calls per case. Past that, the case goes to a person with "needs more info".
- A tool error is recorded as evidence, never hidden.
