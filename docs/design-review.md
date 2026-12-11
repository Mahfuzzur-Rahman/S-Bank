# S Bank Dispute Agent: Design Review (Sprint 0)

- Date: 2026-12-11
- Format: Role-played review (S Bank is a fictional client)
- Attendees: Sam (engineer), Dana (head of fraud operations), Priya (compliance, role-played)
- Reviewed: architecture.md, ADRs 0001-0005, data-model.md, api.md, agent-tools.md, threat-model.md, privacy-checklist.md, build-plan.md, risks.md

## Questions and answers

**Dana:** Can my team see why the agent recommended something, not just the outcome?
**Sam:** Yes. Every reason links to a piece of evidence, and the reviewer screen shows both side by side.

**Dana:** What happens when a case is close to the network deadline?
**Sam:** due_at is set at intake, the queue sorts by it, and there's an alert 3 days before.

**Priya:** Does customer text go to the model as is?
**Sam:** No. Card numbers, emails and phone numbers are masked first, and the text is passed as quoted data, never as instructions.

**Priya:** Can an analyst decide a dispute on their own account?
**Sam:** No. The API blocks it, and every decision is in the audit log.

**Dana:** Will the agent ever refund on its own?
**Sam:** Not in v1. It only recommends. ADR 0001 records that.

## Changes agreed
1. Show the judge's score and notes on the reviewer screen, not just a flag. (B-17)
2. Add a "needs more info" path that drafts a question for the customer, for a person to send. (New ticket B-21, later milestone)
3. Track override rate by reason code from day one, not just overall. (B-19)

## Open items
| Item | Owner | Due |
|---|---|---|
| Confirm retention period for dispute records | Priya | Sprint 1 |
| Write refund policy rules per reason code for get_policy | Dana | Sprint 1 |
| Decide whether customers are told AI helped | Priya | Before demo |

## Outcome
Design approved to start building. Revisit at the end of Sprint 1.
