# User Stories: S Bank Card Dispute & Fraud Resolution Agent

**Format:** As a *[role]*, I want *[goal]*, so that *[benefit]*.
**Priority:** P1 = must have for MVP, P2 = should have, P3 = nice to have.

## Customer

| ID | User story | Priority |
|---|---|---|
| US-01 | As a **customer**, I want to report a charge I didn't make, so that I get my money back quickly. | P1 |
| US-02 | As a **customer**, I want status updates on my dispute, so that I know where it stands without calling. | P2 |
| US-03 | As a **customer**, I want to upload receipts in the app, so that my case doesn't stall. | P2 |

## Dispute analyst

| ID | User story | Priority |
|---|---|---|
| US-04 | As an **analyst**, I want all of a case's data on one screen, so that I don't jump between five systems. | P1 |
| US-05 | As an **analyst**, I want a recommendation with reasons and a confidence score, so that I can approve or override it quickly. | P1 |
| US-06 | As an **analyst**, I want the reason code suggested at intake, so that I don't type it in by hand. | P1 |
| US-07 | As an **analyst**, I want chargeback forms filled in for me, so that I only review and submit. | P2 |
| US-08 | As an **analyst**, I want merchant pushback cases flagged, so that they don't sit until the deadline. | P2 |

## Head of fraud operations

| ID | User story | Priority |
|---|---|---|
| US-09 | As the **head of fraud operations**, I want alerts before a deadline is missed, so that we don't lose money we could recover. | P1 |
| US-10 | As the **head of fraud operations**, I want small, clear cases under $50 refunded automatically, so that analysts focus on hard cases. | P1 |
| US-11 | As the **head of fraud operations**, I want a weekly sample of auto-refunds to review, so that we catch mistakes. | P2 |
| US-12 | As the **head of fraud operations**, I want a dashboard of case time, missed deadlines and money recovered, so that I can prove results. | P3 |

## Compliance and security

| ID | User story | Priority |
|---|---|---|
| US-13 | As a **compliance officer**, I want every decision logged with its data, reasons and approver, so that audits pass. | P1 |
| US-14 | As a **compliance officer**, I want denials and loss notices to always need a human, so that customers are treated fairly. | P1 |
| US-15 | As the **CISO**, I want the agent to access only the data it needs, so that customer data stays protected. | P1 |

## Acceptance criteria (example)

**US-10: Auto-refund small, clear cases**
- [ ] Only cases under $50 are eligible.
- [ ] Only clear fraud or obvious double charges qualify.
- [ ] Customers with more than 3 disputes in 6 months are sent to an analyst.
- [ ] Every auto-refund is written to the audit log.
- [ ] A weekly random sample is flagged for human review.
