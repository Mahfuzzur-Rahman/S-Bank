# Project Charter: S Bank Card Dispute & Fraud Resolution Agent

| | |
|---|---|
| **Client** | S Bank, Fraud Operations |
| **Business owner** | Dana, Head of Fraud Operations |
| **Sprint** | Sprint 0 |
| **Status** | Draft |

## 1. Problem statement

S Bank's analysts handle about **1,200 card disputes a week** by hand across **five disconnected systems**. A simple case takes **30 to 45 minutes**, and **8% of cases miss their deadline**, costing the bank about **$800,000 a year** in money it can no longer recover. We need to automate the routine work so analysts can focus on complex cases and stop missing deadlines.

## 2. Goals (within 6 months)

1. Cut simple case handling time from 30 to 45 minutes to **under 10 minutes**.
2. Cut missed deadlines from 8% to **under 1%**.
3. Handle about **one third of disputes automatically**.
4. Recover most of the **$800,000 a year** lost to missed deadlines.

## 3. Scope

### In scope
- Automatic dispute intake with a suggested reason code
- A single case view combining data from all five systems
- AI recommendation with reasons and a confidence score
- Evidence gathering and chargeback form preparation
- Deadline tracking with early alerts
- Customer status updates
- Auto-refund for small, clear cases (under $50, clean history)
- A complete, tamper-proof audit log

### Out of scope (always handled by a human)
- Denying a customer's dispute
- Decisions on suspected first-party fraud
- Closing or restricting customer accounts
- Telling a customer they have lost their case

## 4. Stakeholders

| Stakeholder | Role |
|---|---|
| Dana, Head of Fraud Operations | Business owner, final sign-off |
| Dispute analysts (15) | Primary users |
| CISO | Security and data access sign-off |
| Compliance | Card network rules and consumer protection |
| Model Risk | Review and testing of AI decisions |

## 5. Success measures

| Measure | Today | Target | Data source |
|---|---|---|---|
| Simple case handling time | 30 to 45 min | Under 10 min | Case management timestamps |
| Missed deadlines | 8% | Under 1% | Deadline tracker |
| Disputes handled automatically | 0% | About 33% | Audit log |
| Money lost to missed deadlines | About $800K / year | Mostly recovered | Finance reports |

## 6. Key constraints

- Above $50, a human approves every decision.
- Customers with more than 3 disputes in 6 months always go to an analyst.
- Every decision, its data, reasons and approver is logged and kept for at least 7 years.
- Go-live needs approval from Dana, the CISO, Compliance and Model Risk.
